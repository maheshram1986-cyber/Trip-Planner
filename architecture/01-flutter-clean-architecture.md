# Flutter Clean Architecture
## UAE AI Family Trip Planner — Enterprise Architecture

**Version:** 1.0 | **Date:** June 2026

---

## 1. Architecture Philosophy

The app follows **Clean Architecture** (Robert C. Martin) adapted for Flutter, enforcing strict dependency rules:

```
Presentation → Domain ← Data
```

- **Outer layers depend on inner layers. Never the reverse.**
- The **Domain layer** is pure Dart — zero Flutter, zero Firebase, zero HTTP.
- All cross-layer communication uses **abstractions (interfaces/abstract classes)**.
- Every layer is independently unit-testable.

### Why Clean Architecture for this app?
| Concern | How Clean Architecture Solves It |
|---|---|
| AI itinerary logic is complex | Domain layer isolates business rules from UI and data |
| Multiple data sources (Firebase, REST, local DB) | Repository pattern abstracts all data concerns |
| Offline-first requirement | Data layer handles caching transparently |
| 9-person team working in parallel | Layer boundaries prevent merge conflicts |
| Future B2B white-label | Domain layer is platform-agnostic; swap UI/data freely |

---

## 2. Layer Definitions

### 2.1 Domain Layer (innermost — pure Dart)

The core business logic. Has **no dependencies** on Flutter, Firebase, HTTP, or any external package.

**Contains:**
- **Entities** — immutable business objects (`Trip`, `Attraction`, `Itinerary`, `UserProfile`)
- **Repository interfaces** — abstract contracts the Data layer must fulfil
- **Use Cases** — single-responsibility business operations
- **Value Objects** — validated domain primitives (`EmirateId`, `BudgetTier`, `AgeGroup`)
- **Domain Events** — events that cross bounded contexts
- **Failures** — typed error hierarchy using Either<Failure, T>

```dart
// Example: Pure domain entity — no JSON, no annotations
class Itinerary extends Equatable {
  final ItineraryId id;
  final UserId userId;
  final List<ItineraryDay> days;
  final TripProfile profile;
  final DateTime generatedAt;
  final ItineraryStatus status;

  const Itinerary({
    required this.id,
    required this.userId,
    required this.days,
    required this.profile,
    required this.generatedAt,
    required this.status,
  });

  // Domain logic lives HERE, not in services or UI
  bool get requiresHeatAdvisory =>
      days.any((day) => day.hasOutdoorActivitiesDuring(const TimeRange(10, 17)));

  Itinerary withDayReplaced(ItineraryDay newDay) {
    return Itinerary(
      id: id,
      userId: userId,
      days: days.map((d) => d.date == newDay.date ? newDay : d).toList(),
      profile: profile,
      generatedAt: generatedAt,
      status: ItineraryStatus.modified,
    );
  }

  @override
  List<Object?> get props => [id, userId, days, profile, generatedAt, status];
}
```

### 2.2 Data Layer

Implements repository interfaces. Handles:
- Remote API calls (REST, Firebase)
- Local persistence (Hive, SQLite)
- Caching strategy
- Data models (DTOs) with serialisation
- Data source orchestration

```dart
// Repository implementation — decides whether to use cache or network
class ItineraryRepositoryImpl implements ItineraryRepository {
  final ItineraryRemoteDataSource _remote;
  final ItineraryLocalDataSource _local;
  final NetworkInfo _networkInfo;
  final CachePolicy _cachePolicy;

  @override
  Future<Either<Failure, Itinerary>> getItinerary(ItineraryId id) async {
    if (await _networkInfo.isConnected) {
      try {
        final remoteDto = await _remote.fetchItinerary(id.value);
        await _local.cacheItinerary(remoteDto);
        return Right(remoteDto.toDomain());
      } on ServerException catch (e) {
        return Left(ServerFailure(e.message));
      }
    } else {
      final cached = await _local.getCachedItinerary(id.value);
      if (cached != null) return Right(cached.toDomain());
      return const Left(CacheFailure('No cached itinerary available offline'));
    }
  }
}
```

### 2.3 Presentation Layer

Contains Flutter widgets, Riverpod providers, and view models. Knows nothing about data sources.

- **Pages** — full-screen routes
- **Widgets** — reusable UI components
- **Providers** — Riverpod state (AsyncNotifier, Notifier, Provider)
- **View Models / States** — immutable state classes

```dart
// Use case call from a Riverpod AsyncNotifier
@riverpod
class ItineraryNotifier extends _$ItineraryNotifier {
  @override
  FutureOr<Itinerary?> build() => null;

  Future<void> generate(TripProfile profile) async {
    state = const AsyncLoading();
    final result = await ref.read(generateItineraryUseCaseProvider)(
      GenerateItineraryParams(profile: profile),
    );
    state = result.fold(
      (failure) => AsyncError(failure, StackTrace.current),
      AsyncData.new,
    );
  }
}
```

---

## 3. Use Case Design

Every use case follows the **Command/Query Separation** principle:

```dart
// Base use case contract
abstract class UseCase<Type, Params> {
  Future<Either<Failure, Type>> call(Params params);
}

abstract class StreamUseCase<Type, Params> {
  Stream<Either<Failure, Type>> call(Params params);
}

// Concrete use case
class GenerateItineraryUseCase implements UseCase<Itinerary, GenerateItineraryParams> {
  final ItineraryRepository _repository;
  final AiPlannerRepository _aiPlanner;
  final AttractionRepository _attractions;
  final WeatherRepository _weather;
  final PrayerTimeRepository _prayerTimes;

  GenerateItineraryUseCase({
    required ItineraryRepository repository,
    required AiPlannerRepository aiPlanner,
    required AttractionRepository attractions,
    required WeatherRepository weather,
    required PrayerTimeRepository prayerTimes,
  })  : _repository = repository,
        _aiPlanner = aiPlanner,
        _attractions = attractions,
        _weather = weather,
        _prayerTimes = prayerTimes;

  @override
  Future<Either<Failure, Itinerary>> call(GenerateItineraryParams params) async {
    // Gather enrichment data in parallel
    final results = await Future.wait([
      _weather.getForecast(params.profile.primaryEmirate, params.profile.dateRange),
      _prayerTimes.getPrayerSchedule(params.profile.primaryEmirate, params.profile.dateRange),
      _attractions.getEligibleAttractions(params.profile),
    ]);

    // All-or-nothing: fail fast if any dependency fails
    for (final result in results) {
      if (result.isLeft()) return result.map((_) => throw StateError('unreachable'));
    }

    final weatherForecast = (results[0] as Right).value as WeatherForecast;
    final prayerSchedule = (results[1] as Right).value as PrayerSchedule;
    final attractions = (results[2] as Right).value as List<Attraction>;

    // Domain-level enrichment before handing to AI
    final context = ItineraryGenerationContext(
      profile: params.profile,
      weather: weatherForecast,
      prayerSchedule: prayerSchedule,
      eligibleAttractions: attractions,
      heatAdvisoryDays: weatherForecast.daysExceeding(38),
    );

    return _aiPlanner.generateItinerary(context);
  }
}
```

### Complete Use Case Catalogue

| Module | Use Case | Input | Output |
|---|---|---|---|
| Itinerary | `GenerateItineraryUseCase` | `TripProfile` | `Itinerary` |
| Itinerary | `ModifyItineraryUseCase` | `ItineraryId`, `ModificationRequest` | `Itinerary` |
| Itinerary | `GetSavedItineraryUseCase` | `ItineraryId` | `Itinerary` |
| Itinerary | `SaveItineraryUseCase` | `Itinerary` | `void` |
| Itinerary | `ShareItineraryUseCase` | `ItineraryId` | `ShareLink` |
| Itinerary | `ExportItineraryPdfUseCase` | `ItineraryId` | `File` |
| Attraction | `SearchAttractionsUseCase` | `AttractionFilter` | `List<Attraction>` |
| Attraction | `GetAttractionDetailUseCase` | `AttractionId` | `AttractionDetail` |
| Attraction | `GetCuratedCollectionsUseCase` | `UserProfile` | `List<Collection>` |
| Dining | `SearchRestaurantsUseCase` | `DiningFilter` | `List<Restaurant>` |
| Dining | `GetNearbyDiningUseCase` | `Location`, `DiningFilter` | `List<Restaurant>` |
| AI Chat | `SendChatMessageUseCase` | `ChatMessage`, `ItineraryId?` | `Stream<ChatResponse>` |
| AI Chat | `GetChatHistoryUseCase` | `SessionId` | `List<ChatMessage>` |
| Auth | `SignInWithGoogleUseCase` | `void` | `User` |
| Auth | `SignInWithAppleUseCase` | `void` | `User` |
| Auth | `SignOutUseCase` | `void` | `void` |
| Auth | `GetCurrentUserUseCase` | `void` | `User?` |
| Profile | `SaveTripProfileUseCase` | `TripProfile` | `void` |
| Profile | `GetTripProfileUseCase` | `void` | `TripProfile?` |
| Weather | `GetWeatherForecastUseCase` | `Emirate`, `DateRange` | `WeatherForecast` |
| Prayer | `GetPrayerTimesUseCase` | `Emirate`, `Date` | `PrayerTimes` |
| Booking | `GetTicketAvailabilityUseCase` | `AttractionId`, `Date` | `TicketAvailability` |
| Booking | `PurchaseTicketUseCase` | `TicketOrder` | `TicketConfirmation` |
| Booking | `GetUserBookingsUseCase` | `UserId` | `List<Booking>` |

---

## 4. Entity Design

### Core Entities

```dart
// Value object with validation
class BudgetTier extends Equatable {
  final String _value;

  const BudgetTier._(this._value);

  static const budget = BudgetTier._('budget');
  static const midRange = BudgetTier._('mid_range');
  static const luxury = BudgetTier._('luxury');

  static Either<Failure, BudgetTier> fromString(String value) {
    return switch (value) {
      'budget' => const Right(BudgetTier.budget),
      'mid_range' => const Right(BudgetTier.midRange),
      'luxury' => const Right(BudgetTier.luxury),
      _ => Left(ValidationFailure('Invalid budget tier: $value')),
    };
  }

  // AED per person per day ranges
  (double min, double max) get dailyRange => switch (this) {
        BudgetTier.budget => (100.0, 300.0),
        BudgetTier.midRange => (300.0, 700.0),
        BudgetTier.luxury => (700.0, double.infinity),
        _ => throw StateError('Exhaustive'),
      };

  @override
  List<Object?> get props => [_value];
  @override
  String toString() => _value;
}

// Domain entity with business logic
class TravelerGroup extends Equatable {
  final List<Adult> adults;
  final List<Child> children;
  final List<Senior> seniors;

  const TravelerGroup({
    required this.adults,
    required this.children,
    required this.seniors,
  });

  int get totalSize => adults.length + children.length + seniors.length;

  // Domain knowledge: minimum age validation
  bool canAttend(Attraction attraction) {
    if (attraction.minimumAge == null) return true;
    return children.every((c) => c.age >= attraction.minimumAge!);
  }

  bool get hasToddler => children.any((c) => c.age <= 3);
  bool get hasSenior => seniors.isNotEmpty;
  bool get needsAccessibility => hasSenior || seniors.any((s) => s.mobilityLimited);

  AgeGroup get dominantChildAgeGroup {
    if (children.isEmpty) return AgeGroup.noChildren;
    final avgAge = children.map((c) => c.age).reduce((a, b) => a + b) / children.length;
    return switch (avgAge) {
      < 4 => AgeGroup.toddler,
      < 8 => AgeGroup.youngChild,
      < 13 => AgeGroup.child,
      _ => AgeGroup.teen,
    };
  }

  @override
  List<Object?> get props => [adults, children, seniors];
}
```

---

## 5. Error Handling Architecture

```dart
// Typed failure hierarchy — domain-owned
sealed class Failure extends Equatable {
  final String message;
  const Failure(this.message);
  @override
  List<Object?> get props => [message];
}

// Network failures
final class ServerFailure extends Failure {
  final int? statusCode;
  const ServerFailure(super.message, {this.statusCode});
  @override List<Object?> get props => [message, statusCode];
}

final class NetworkFailure extends Failure {
  const NetworkFailure([super.message = 'No internet connection']);
}

// Domain failures
final class ValidationFailure extends Failure {
  final String field;
  const ValidationFailure(super.message, {this.field = ''});
  @override List<Object?> get props => [message, field];
}

final class AttractionNotEligibleFailure extends Failure {
  final AttractionId attractionId;
  final String reason;
  const AttractionNotEligibleFailure(super.message, {
    required this.attractionId,
    required this.reason,
  });
}

final class AiGenerationFailure extends Failure {
  const AiGenerationFailure(super.message);
}

// Auth failures
final class AuthFailure extends Failure {
  const AuthFailure(super.message);
}

final class UnauthorizedFailure extends Failure {
  const UnauthorizedFailure([super.message = 'Authentication required']);
}

// Cache/storage failures
final class CacheFailure extends Failure {
  const CacheFailure(super.message);
}
```

### Error to UI Mapping

```dart
extension FailureX on Failure {
  String toUserMessage() => switch (this) {
    NetworkFailure() => 'No internet connection. Your saved itinerary is still available.',
    ServerFailure(statusCode: 503) => 'Our AI is taking a short break. Please try again in a moment.',
    AiGenerationFailure() => 'Could not generate itinerary. Try adjusting your preferences.',
    AuthFailure() => 'Please sign in to save your trip.',
    CacheFailure() => 'Could not load saved data.',
    ValidationFailure(:final field) => 'Please check your $field entry.',
    _ => 'Something went wrong. Please try again.',
  };

  bool get isRetryable => switch (this) {
    NetworkFailure() || ServerFailure(statusCode: 503) => true,
    _ => false,
  };
}
```

---

## 6. Dependency Injection Architecture

All dependencies are wired via **Riverpod providers**, grouped by layer:

```dart
// ─── Infrastructure Providers ─────────────────────────────────────
@riverpod
Dio dio(DioRef ref) {
  final dio = Dio(BaseOptions(baseUrl: AppConfig.apiBaseUrl));
  dio.interceptors.addAll([
    AuthInterceptor(ref.read(authTokenProviderProvider)),
    RetryInterceptor(dio),
    LoggingInterceptor(),
  ]);
  return dio;
}

@riverpod
FirebaseFirestore firestore(FirestoreRef ref) => FirebaseFirestore.instance;

// ─── Data Source Providers ─────────────────────────────────────────
@riverpod
ItineraryRemoteDataSource itineraryRemoteDataSource(ItineraryRemoteDataSourceRef ref) =>
    ItineraryRemoteDataSourceImpl(ref.watch(dioProvider));

@riverpod
ItineraryLocalDataSource itineraryLocalDataSource(ItineraryLocalDataSourceRef ref) =>
    ItineraryLocalDataSourceImpl(ref.watch(hiveBoxProvider('itineraries')));

// ─── Repository Providers ──────────────────────────────────────────
@riverpod
ItineraryRepository itineraryRepository(ItineraryRepositoryRef ref) =>
    ItineraryRepositoryImpl(
      remote: ref.watch(itineraryRemoteDataSourceProvider),
      local: ref.watch(itineraryLocalDataSourceProvider),
      networkInfo: ref.watch(networkInfoProvider),
    );

// ─── Use Case Providers ────────────────────────────────────────────
@riverpod
GenerateItineraryUseCase generateItineraryUseCase(GenerateItineraryUseCaseRef ref) =>
    GenerateItineraryUseCase(
      repository: ref.watch(itineraryRepositoryProvider),
      aiPlanner: ref.watch(aiPlannerRepositoryProvider),
      attractions: ref.watch(attractionRepositoryProvider),
      weather: ref.watch(weatherRepositoryProvider),
      prayerTimes: ref.watch(prayerTimeRepositoryProvider),
    );
```

---

## 7. Bounded Contexts

The app is divided into six bounded contexts, each with its own domain model:

```
┌─────────────────────────────────────────────────────────────┐
│                    UAE Trip Planner App                       │
├──────────────┬──────────────┬──────────────┬────────────────┤
│   Planning   │  Discovery   │   Booking    │    Cultural    │
│   Context    │   Context    │   Context    │    Context     │
│              │              │              │                │
│  Itinerary   │  Attraction  │   Ticket     │  PrayerTime    │
│  TripProfile │  Restaurant  │   Hotel      │  DressCode     │
│  AIChat      │  Collection  │   Tour       │  Etiquette     │
├──────────────┼──────────────┼──────────────┼────────────────┤
│     Auth     │   Weather    │                               │
│   Context    │   Context    │                               │
│              │              │                               │
│    User      │  Forecast    │                               │
│  UserProfile │  Alert       │                               │
└──────────────┴──────────────┴───────────────────────────────┘
```

Each context is a feature module in the folder structure with its own domain, data, and presentation layers.
