# Riverpod State Management Design
## UAE AI Family Trip Planner — Enterprise Architecture

**Version:** 1.0 | **Date:** June 2026

---

## 1. State Management Philosophy

All state is managed with **Riverpod 2.x code-generation** (`@riverpod` annotations).  
Four guiding principles:

| Principle | Rule |
|---|---|
| **Single source of truth** | Each piece of state lives in exactly one provider |
| **Immutable state** | All state classes are `freezed` value objects — no mutation in place |
| **Unidirectional data flow** | UI → Notifier method → use case → repository → state update → UI rebuild |
| **Scoped invalidation** | Providers are invalidated/refreshed at the smallest possible scope |

---

## 2. Provider Type Selection Guide

```
Which provider type should I use?
│
├── Does it expose a Stream from Firebase / WebSocket?
│   └── YES → @riverpod + StreamNotifier (or stream provider)
│
├── Does it perform async work (HTTP, DB)?
│   └── YES → @riverpod + AsyncNotifier
│
├── Is it simple computed/derived state (no async)?
│   └── YES → @riverpod (plain provider, returns computed value)
│
├── Is it mutable synchronous state with methods?
│   └── YES → @riverpod + Notifier
│
└── Is it a one-time read with no caching needed?
    └── YES → @riverpod + FutureProvider (auto-dispose)
```

---

## 3. Provider Layer Map

```
┌─────────────────────────────────────────────────────────────────┐
│  PRESENTATION LAYER                                              │
│  AsyncNotifier / Notifier / StreamNotifier                       │
│  (itinerary, chat, auth, booking, discovery...)                  │
└────────────────────────┬────────────────────────────────────────┘
                         │ reads/watches
┌────────────────────────▼────────────────────────────────────────┐
│  USE CASE PROVIDERS                                              │
│  Provider<UseCase> — stateless, auto-disposed                    │
└────────────────────────┬────────────────────────────────────────┘
                         │ reads/watches
┌────────────────────────▼────────────────────────────────────────┐
│  REPOSITORY PROVIDERS                                            │
│  Provider<Repository> — long-lived, kept alive                   │
└────────────────────────┬────────────────────────────────────────┘
                         │ reads/watches
┌────────────────────────▼────────────────────────────────────────┐
│  DATASOURCE + INFRASTRUCTURE PROVIDERS                           │
│  Dio, Firebase, Hive, NetworkInfo, SecureStorage                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 4. Auth State

Auth is the root state — many other providers depend on it.

```dart
// ── Entity ────────────────────────────────────────────────────────
@freezed
class AuthState with _$AuthState {
  const factory AuthState.initial()                  = _Initial;
  const factory AuthState.loading()                  = _Loading;
  const factory AuthState.authenticated(AppUser user) = _Authenticated;
  const factory AuthState.unauthenticated()          = _Unauthenticated;
  const factory AuthState.error(String message)      = _Error;
}

// ── Provider ──────────────────────────────────────────────────────
@Riverpod(keepAlive: true)
class AuthNotifier extends _$AuthNotifier {
  @override
  Stream<AuthState> build() {
    // Mirror Firebase auth stream directly into state
    return ref
        .watch(firebaseAuthProvider)
        .authStateChanges()
        .map((user) => user == null
            ? const AuthState.unauthenticated()
            : AuthState.authenticated(user.toAppUser()));
  }

  Future<void> signInWithGoogle() async {
    state = const AsyncData(AuthState.loading());
    final result = await ref.read(signInWithGoogleUseCaseProvider).call(NoParams());
    state = result.fold(
      (failure) => AsyncData(AuthState.error(failure.toUserMessage())),
      (user)    => AsyncData(AuthState.authenticated(user)),
    );
  }

  Future<void> signInWithApple() async {
    state = const AsyncData(AuthState.loading());
    final result = await ref.read(signInWithAppleUseCaseProvider).call(NoParams());
    state = result.fold(
      (failure) => AsyncData(AuthState.error(failure.toUserMessage())),
      (user)    => AsyncData(AuthState.authenticated(user)),
    );
  }

  Future<void> signOut() async {
    await ref.read(signOutUseCaseProvider).call(NoParams());
    // Invalidate all user-scoped providers on sign-out
    ref.invalidate(itineraryNotifierProvider);
    ref.invalidate(bookingsNotifierProvider);
    ref.invalidate(tripProfileNotifierProvider);
  }
}

// ── Convenience derived providers ─────────────────────────────────
@riverpod
AppUser? currentUser(CurrentUserRef ref) {
  return ref.watch(authNotifierProvider).valueOrNull?.mapOrNull(
    authenticated: (s) => s.user,
  );
}

@riverpod
bool isAuthenticated(IsAuthenticatedRef ref) =>
    ref.watch(currentUserProvider) != null;
```

---

## 5. Trip Profile State

```dart
@freezed
class TripProfileState with _$TripProfileState {
  const factory TripProfileState({
    @Default(null) TripProfile? profile,
    @Default(false) bool isSaving,
    @Default(null) String? error,
  }) = _TripProfileState;
}

@Riverpod(keepAlive: true)
class TripProfileNotifier extends _$TripProfileNotifier {
  @override
  FutureOr<TripProfileState> build() async {
    // Load persisted profile on startup
    final saved = await ref
        .read(getTripProfileUseCaseProvider)
        .call(NoParams());
    return saved.fold(
      (_) => const TripProfileState(),
      (profile) => TripProfileState(profile: profile),
    );
  }

  void updateDates(DateRange range) => _update((p) => p.copyWith(dateRange: range));
  void updateGroup(TravelerGroup group) => _update((p) => p.copyWith(group: group));
  void updateInterests(Set<InterestCategory> interests) =>
      _update((p) => p.copyWith(interests: interests));
  void updateBudget(BudgetTier tier) => _update((p) => p.copyWith(budgetTier: tier));
  void updateDietary(DietaryPreference pref) =>
      _update((p) => p.copyWith(dietary: pref));

  void _update(TripProfile Function(TripProfile) updater) {
    final current = state.valueOrNull;
    if (current == null) return;
    final updated = updater(current.profile ?? TripProfile.empty());
    state = AsyncData(current.copyWith(profile: updated));
  }

  Future<void> save() async {
    final current = state.valueOrNull;
    if (current?.profile == null) return;
    state = AsyncData(current!.copyWith(isSaving: true));
    await ref.read(saveTripProfileUseCaseProvider).call(current.profile!);
    state = AsyncData(current.copyWith(isSaving: false));
  }

  bool get isComplete {
    final p = state.valueOrNull?.profile;
    return p != null &&
        p.dateRange != null &&
        p.group.totalSize > 0 &&
        p.interests.isNotEmpty &&
        p.budgetTier != null;
  }
}
```

---

## 6. Itinerary State — Core Feature

```dart
@freezed
class ItineraryState with _$ItineraryState {
  const factory ItineraryState.idle()                        = _Idle;
  const factory ItineraryState.generating()                  = _Generating;
  const factory ItineraryState.loaded(Itinerary itinerary)   = _Loaded;
  const factory ItineraryState.modifying(Itinerary current)  = _Modifying;
  const factory ItineraryState.error(Failure failure, {Itinerary? lastGood}) = _Error;
}

@riverpod
class ItineraryNotifier extends _$ItineraryNotifier {
  @override
  FutureOr<ItineraryState> build() async {
    // Attempt to restore last saved itinerary for current user
    final userId = ref.watch(currentUserProvider)?.id;
    if (userId == null) return const ItineraryState.idle();

    final result = await ref
        .read(getLatestItineraryUseCaseProvider)
        .call(GetLatestItineraryParams(userId: userId));

    return result.fold(
      (_) => const ItineraryState.idle(),
      (itinerary) => ItineraryState.loaded(itinerary),
    );
  }

  // ── Generate ────────────────────────────────────────────────────
  Future<void> generate() async {
    final profile = ref.read(tripProfileNotifierProvider).valueOrNull?.profile;
    if (profile == null) return;

    state = const AsyncData(ItineraryState.generating());

    final result = await ref
        .read(generateItineraryUseCaseProvider)
        .call(GenerateItineraryParams(profile: profile));

    state = result.fold(
      (failure) => AsyncData(ItineraryState.error(failure)),
      (itinerary) => AsyncData(ItineraryState.loaded(itinerary)),
    );

    // Auto-save on success
    if (state.valueOrNull is _Loaded) _persist();
  }

  // ── Natural-language modification via AI ───────────────────────
  Future<void> modifyWithChat(String userMessage) async {
    final current = _currentItinerary;
    if (current == null) return;

    state = AsyncData(ItineraryState.modifying(current));

    final result = await ref
        .read(modifyItineraryUseCaseProvider)
        .call(ModifyItineraryParams(
          itineraryId: current.id,
          userMessage: userMessage,
        ));

    state = result.fold(
      (failure) => AsyncData(ItineraryState.error(failure, lastGood: current)),
      (updated) => AsyncData(ItineraryState.loaded(updated)),
    );

    if (state.valueOrNull is _Loaded) _persist();
  }

  // ── Day-level operations ────────────────────────────────────────
  Future<void> regenerateDay(DateTime date) async {
    final current = _currentItinerary;
    if (current == null) return;

    final result = await ref
        .read(regenerateDayUseCaseProvider)
        .call(RegenerateDayParams(itineraryId: current.id, date: date));

    state = result.fold(
      (failure) => AsyncData(ItineraryState.error(failure, lastGood: current)),
      (updated) => AsyncData(ItineraryState.loaded(updated)),
    );
  }

  // ── Share / Export ──────────────────────────────────────────────
  Future<String?> shareItinerary() async {
    final current = _currentItinerary;
    if (current == null) return null;

    final result = await ref
        .read(shareItineraryUseCaseProvider)
        .call(ShareItineraryParams(itineraryId: current.id));

    return result.fold((_) => null, (link) => link.url);
  }

  // ── Internals ───────────────────────────────────────────────────
  Itinerary? get _currentItinerary =>
      state.valueOrNull?.mapOrNull(
        loaded: (s) => s.itinerary,
        modifying: (s) => s.current,
      );

  Future<void> _persist() async {
    final itinerary = _currentItinerary;
    if (itinerary == null) return;
    await ref
        .read(saveItineraryUseCaseProvider)
        .call(SaveItineraryParams(itinerary: itinerary));
  }
}
```

---

## 7. AI Chat State — Streaming Responses

```dart
@freezed
class ChatMessage with _$ChatMessage {
  const factory ChatMessage.user({
    required String id,
    required String content,
    required DateTime timestamp,
  }) = _UserMessage;

  const factory ChatMessage.assistant({
    required String id,
    required String content,
    required DateTime timestamp,
    @Default(false) bool isStreaming,
  }) = _AssistantMessage;

  const factory ChatMessage.error({
    required String id,
    required String content,
    required DateTime timestamp,
  }) = _ErrorMessage;
}

@riverpod
class ChatNotifier extends _$ChatNotifier {
  StreamSubscription? _streamSub;

  @override
  FutureOr<List<ChatMessage>> build() => [];

  Future<void> send(String userText) async {
    final userMsg = ChatMessage.user(
      id: const Uuid().v4(),
      content: userText,
      timestamp: DateTime.now(),
    );

    // Append user message immediately
    final messages = [...?state.valueOrNull, userMsg];
    state = AsyncData(messages);

    // Create streaming assistant placeholder
    final assistantId = const Uuid().v4();
    final placeholder = ChatMessage.assistant(
      id: assistantId,
      content: '',
      timestamp: DateTime.now(),
      isStreaming: true,
    );
    state = AsyncData([...messages, placeholder]);

    // Stream AI response token-by-token
    final itinerary = ref.read(itineraryNotifierProvider).valueOrNull
        ?.mapOrNull(loaded: (s) => s.itinerary);

    _streamSub = ref
        .read(sendChatMessageUseCaseProvider)
        .stream(SendChatParams(
          userMessage: userText,
          itineraryContext: itinerary,
        ))
        .listen(
      (chunk) => _appendChunk(assistantId, chunk),
      onDone: () => _finaliseMessage(assistantId),
      onError: (e) => _handleStreamError(assistantId, e),
    );
  }

  void _appendChunk(String id, String chunk) {
    final current = state.valueOrNull ?? [];
    state = AsyncData(current.map((m) {
      return m.mapOrNull(
        assistant: (a) => a.id == id ? a.copyWith(content: a.content + chunk) : a,
      ) ?? m;
    }).toList());
  }

  void _finaliseMessage(String id) {
    final current = state.valueOrNull ?? [];
    state = AsyncData(current.map((m) {
      return m.mapOrNull(
        assistant: (a) => a.id == id ? a.copyWith(isStreaming: false) : a,
      ) ?? m;
    }).toList());

    // If the AI modified the itinerary, trigger a refresh
    ref.invalidate(itineraryNotifierProvider);
  }

  void _handleStreamError(String id, Object error) {
    final current = state.valueOrNull ?? [];
    state = AsyncData(current.map((m) {
      return m.mapOrNull(
        assistant: (a) => a.id == id
            ? ChatMessage.error(id: id, content: 'Unable to respond. Please try again.', timestamp: DateTime.now())
            : a,
      ) ?? m;
    }).toList());
  }

  @override
  void dispose() {
    _streamSub?.cancel();
    super.dispose();
  }
}
```

---

## 8. Discovery & Attractions State

```dart
@freezed
class AttractionFilter with _$AttractionFilter {
  const factory AttractionFilter({
    @Default(null)  Emirate?              emirate,
    @Default([])    List<Category>        categories,
    @Default(null)  AgeGroup?             ageGroup,
    @Default(null)  PriceRange?           priceRange,
    @Default(false) bool                  indoorOnly,
    @Default(false) bool                  accessibleOnly,
    @Default('')    String                searchQuery,
  }) = _AttractionFilter;

  static const empty = AttractionFilter();
}

@riverpod
class AttractionsNotifier extends _$AttractionsNotifier {
  @override
  Future<List<Attraction>> build() =>
      ref.read(searchAttractionsUseCaseProvider)
         .call(const SearchAttractionsParams(filter: AttractionFilter.empty))
         .then((r) => r.getOrElse((_) => []));

  Future<void> applyFilter(AttractionFilter filter) async {
    state = const AsyncLoading();
    final result = await ref
        .read(searchAttractionsUseCaseProvider)
        .call(SearchAttractionsParams(filter: filter));
    state = result.fold(
      (f) => AsyncError(f, StackTrace.current),
      AsyncData.new,
    );
  }
}

// Derived: filter state lives separately so it can be watched independently
@riverpod
class AttractionFilterNotifier extends _$AttractionFilterNotifier {
  @override
  AttractionFilter build() => AttractionFilter.empty;

  void setEmirate(Emirate? emirate) =>
      state = state.copyWith(emirate: emirate);
  void toggleCategory(Category cat) =>
      state = state.categories.contains(cat)
          ? state.copyWith(categories: state.categories.where((c) => c != cat).toList())
          : state.copyWith(categories: [...state.categories, cat]);
  void setPriceRange(PriceRange? range) =>
      state = state.copyWith(priceRange: range);
  void setSearch(String query) =>
      state = state.copyWith(searchQuery: query);
  void reset() => state = AttractionFilter.empty;
}
```

---

## 9. Prayer Times State — Real-Time, Location-Aware

```dart
@Riverpod(keepAlive: true)
class PrayerTimesNotifier extends _$PrayerTimesNotifier {
  Timer? _midnightRefresh;

  @override
  Future<PrayerTimes> build() async {
    final emirate = await _resolveEmirate();
    final result = await ref
        .read(getPrayerTimesUseCaseProvider)
        .call(GetPrayerTimesParams(emirate: emirate, date: DateTime.now()));

    _scheduleMidnightRefresh();
    ref.onDispose(() => _midnightRefresh?.cancel());

    return result.fold(
      (f) => throw f,
      (t) => t,
    );
  }

  Future<Emirate> _resolveEmirate() async {
    // Use GPS emirate if available, else fall back to trip profile emirate
    final gpsEmirate = await ref.read(locationEmirateProvider.future);
    return gpsEmirate ??
        ref.read(tripProfileNotifierProvider).valueOrNull?.profile?.primaryEmirate ??
        Emirate.dubai;
  }

  void _scheduleMidnightRefresh() {
    final now = DateTime.now();
    final midnight = DateTime(now.year, now.month, now.day + 1);
    _midnightRefresh = Timer(midnight.difference(now), () => ref.invalidateSelf());
  }
}

// Next prayer derived provider — updates every minute
@riverpod
Prayer? nextPrayer(NextPrayerRef ref) {
  final times = ref.watch(prayerTimesNotifierProvider).valueOrNull;
  if (times == null) return null;
  final now = DateTime.now();
  return times.prayers.where((p) => p.time.isAfter(now)).firstOrNull;
}
```

---

## 10. Weather State

```dart
@riverpod
class WeatherNotifier extends _$WeatherNotifier {
  @override
  Future<WeatherForecast> build() async {
    // Cache for 3 hours — don't re-fetch on every rebuild
    final cached = ref.read(_weatherCacheProvider);
    if (cached != null && cached.fetchedAt.isAfter(
          DateTime.now().subtract(const Duration(hours: 3)))) {
      return cached.forecast;
    }

    final emirate = ref.read(tripProfileNotifierProvider)
        .valueOrNull?.profile?.primaryEmirate ?? Emirate.dubai;

    final result = await ref
        .read(getWeatherForecastUseCaseProvider)
        .call(GetWeatherParams(emirate: emirate));

    return result.fold((f) => throw f, (forecast) {
      ref.read(_weatherCacheProvider.notifier).set(forecast);
      return forecast;
    });
  }
}

// Derived: heat advisory active today?
@riverpod
bool heatAdvisoryActive(HeatAdvisoryActiveRef ref) {
  final forecast = ref.watch(weatherNotifierProvider).valueOrNull;
  if (forecast == null) return false;
  return forecast.today.maxTemperatureCelsius >= 38;
}
```

---

## 11. Booking State

```dart
@freezed
class BookingState with _$BookingState {
  const factory BookingState({
    @Default([])    List<Booking>       bookings,
    @Default(false) bool                isPurchasing,
    @Default(null)  TicketConfirmation? lastConfirmation,
    @Default(null)  String?             error,
  }) = _BookingState;
}

@riverpod
class BookingsNotifier extends _$BookingsNotifier {
  @override
  Future<BookingState> build() async {
    final user = ref.watch(currentUserProvider);
    if (user == null) return const BookingState();

    final result = await ref
        .read(getUserBookingsUseCaseProvider)
        .call(GetBookingsParams(userId: user.id));

    return result.fold(
      (_) => const BookingState(),
      (bookings) => BookingState(bookings: bookings),
    );
  }

  Future<void> purchaseTicket(TicketOrder order) async {
    final current = state.valueOrNull ?? const BookingState();
    state = AsyncData(current.copyWith(isPurchasing: true, error: null));

    final result = await ref
        .read(purchaseTicketUseCaseProvider)
        .call(PurchaseTicketParams(order: order));

    state = result.fold(
      (f) => AsyncData(current.copyWith(
        isPurchasing: false,
        error: f.toUserMessage(),
      )),
      (confirmation) => AsyncData(current.copyWith(
        isPurchasing: false,
        lastConfirmation: confirmation,
        bookings: [confirmation.toBooking(), ...current.bookings],
      )),
    );
  }
}
```

---

## 12. Provider Scoping and Lifecycle

```dart
// Family parameter — one provider instance per attraction ID
@riverpod
Future<AttractionDetail> attractionDetail(
  AttractionDetailRef ref,
  AttractionId id,         // ← family parameter
) async {
  final result = await ref
      .read(getAttractionDetailUseCaseProvider)
      .call(GetAttractionDetailParams(id: id));
  return result.fold((f) => throw f, (d) => d);
}

// Usage in widget — automatically cached and disposed when off-screen
final detail = ref.watch(attractionDetailProvider(attractionId));
```

### Lifecycle Rules

| Provider | keepAlive | Rationale |
|---|---|---|
| `authNotifierProvider` | `true` | Global, always needed |
| `tripProfileNotifierProvider` | `true` | Drives generation; must not reset |
| `prayerTimesNotifierProvider` | `true` | Shown on every screen |
| `itineraryNotifierProvider` | `true` | Main feature; expensive to regenerate |
| `attractionDetailProvider(id)` | `false` (auto-dispose) | Cache per-screen; GC on navigation away |
| `chatNotifierProvider` | `false` | Fresh session per chat open |
| `weatherNotifierProvider` | `false` | Cached internally; refetch on next open |

---

## 13. Testing Strategy for Providers

```dart
// Override any provider in tests with zero friction
void main() {
  test('generates itinerary from profile', () async {
    final container = ProviderContainer(overrides: [
      generateItineraryUseCaseProvider.overrideWith(
        (_) => FakeGenerateItineraryUseCase(
          result: Right(ItineraryFixtures.sevenDayDubai),
        ),
      ),
      tripProfileNotifierProvider.overrideWith(
        (_) => FakeTripProfileNotifier(profile: ProfileFixtures.mitchellFamily),
      ),
    ]);
    addTearDown(container.dispose);

    final notifier = container.read(itineraryNotifierProvider.notifier);
    await notifier.generate();

    final state = container.read(itineraryNotifierProvider).value;
    expect(state, isA<_Loaded>());
    expect((state as _Loaded).itinerary.days.length, equals(7));
  });
}
```
