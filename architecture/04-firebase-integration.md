# Firebase Integration Design
## UAE AI Family Trip Planner — Enterprise Architecture

**Version:** 1.0 | **Date:** June 2026

---

## 1. Firebase Services Overview

| Service | Purpose | Tier |
|---|---|---|
| Firebase Auth | User authentication (Google, Apple, email) | MVP |
| Cloud Firestore | User data, itineraries, bookings, chat history | MVP |
| Firebase Storage | Profile photos, exported PDFs | MVP |
| Firebase Messaging (FCM) | Push notifications (weather alerts, booking confirmations) | MVP |
| Firebase Analytics | User behaviour tracking | MVP |
| Firebase Crashlytics | Crash and ANR reporting | MVP |
| Firebase Remote Config | Feature flags, A/B config, kill switch | MVP |
| Firebase App Check | Prevent API abuse from unauthorized clients | MVP |
| Firebase Performance | App startup, HTTP, screen render monitoring | Phase 2 |
| Firebase Extensions | Stripe payment webhooks, email trigger | Phase 3 |

---

## 2. Project Structure

```
Firebase Project: uae-trip-planner-prod
├── Apps
│   ├── iOS (Bundle ID: com.uaetripplanner.app)
│   ├── Android (Package: com.uaetripplanner.app)
│   └── Web (for share-link companion)
├── Environments (separate Firebase projects)
│   ├── uae-trip-planner-dev
│   ├── uae-trip-planner-staging
│   └── uae-trip-planner-prod
└── Region: europe-west1 (closest compliant region; UAE data residency via Firestore rules)
```

**Multi-environment setup via Flutter flavors:**
```
--dart-define=FLAVOR=dev       → uses google-services-dev.json
--dart-define=FLAVOR=staging   → uses google-services-staging.json
--dart-define=FLAVOR=prod      → uses google-services.json
```

---

## 3. Firebase Auth

### 3.1 Supported Providers

```dart
// MVP providers
FirebaseAuth.instance — supports:
  ├── Google Sign-In        (primary)
  ├── Sign in with Apple    (required for iOS App Store)
  └── Anonymous             (guest mode — upgrades on save)

// Phase 2
  └── Email/Password        (with email verification)
```

### 3.2 Auth Repository Implementation

```dart
class FirebaseAuthDataSourceImpl implements AuthDataSource {
  final FirebaseAuth _auth;
  final GoogleSignIn _googleSignIn;

  // ── Stream ───────────────────────────────────────────────────────
  @override
  Stream<UserModel?> get authStateStream =>
      _auth.authStateChanges().map((u) => u?.toModel());

  // ── Google Sign-In ───────────────────────────────────────────────
  @override
  Future<UserModel> signInWithGoogle() async {
    final googleUser = await _googleSignIn.signIn();
    if (googleUser == null) throw const AuthException('Sign-in cancelled');

    final auth = await googleUser.authentication;
    final credential = GoogleAuthProvider.credential(
      accessToken: auth.accessToken,
      idToken: auth.idToken,
    );

    final userCredential = await _auth.signInWithCredential(credential);
    return _processUserCredential(userCredential);
  }

  // ── Apple Sign-In ────────────────────────────────────────────────
  @override
  Future<UserModel> signInWithApple() async {
    final nonce = _generateNonce();
    final appleCredential = await SignInWithApple.getAppleIDCredential(
      scopes: [
        AppleIDAuthorizationScopes.email,
        AppleIDAuthorizationScopes.fullName,
      ],
      nonce: sha256ofString(nonce),
    );

    final credential = OAuthProvider('apple.com').credential(
      idToken: appleCredential.identityToken,
      rawNonce: nonce,
    );

    final userCredential = await _auth.signInWithCredential(credential);
    return _processUserCredential(userCredential);
  }

  // ── Anonymous (guest) ────────────────────────────────────────────
  @override
  Future<UserModel> signInAnonymously() async {
    final cred = await _auth.signInAnonymously();
    return cred.user!.toModel();
  }

  // ── Upgrade anonymous → Google ───────────────────────────────────
  @override
  Future<UserModel> linkWithGoogle() async {
    final googleUser = await _googleSignIn.signIn();
    if (googleUser == null) throw const AuthException('Sign-in cancelled');
    final auth = await googleUser.authentication;
    final credential = GoogleAuthProvider.credential(
      accessToken: auth.accessToken,
      idToken: auth.idToken,
    );
    final linked = await _auth.currentUser!.linkWithCredential(credential);
    return _processUserCredential(linked);
  }

  // ── Token refresh ────────────────────────────────────────────────
  @override
  Future<String> getIdToken({bool forceRefresh = false}) async {
    final token = await _auth.currentUser?.getIdToken(forceRefresh);
    if (token == null) throw const UnauthorizedException();
    return token;
  }

  UserModel _processUserCredential(UserCredential cred) {
    final user = cred.user!;
    return UserModel(
      id: user.uid,
      email: user.email,
      displayName: user.displayName,
      photoUrl: user.photoURL,
      isAnonymous: user.isAnonymous,
      createdAt: user.metadata.creationTime ?? DateTime.now(),
    );
  }
}
```

### 3.3 Firebase Auth Security Rules (Custom Claims)

```javascript
// Set via Cloud Functions on user creation
admin.auth().setCustomUserClaims(uid, {
  tier: 'free',          // 'free' | 'explorer' | 'family'
  onboarded: false,
  region: 'uae',
});
```

---

## 4. Cloud Firestore

### 4.1 Data Model (Collections)

```
Firestore
│
├── users/{userId}
│   ├── displayName: string
│   ├── email: string
│   ├── photoUrl: string
│   ├── tier: 'free' | 'explorer' | 'family'
│   ├── createdAt: timestamp
│   ├── lastActiveAt: timestamp
│   ├── preferredLanguage: 'en' | 'ar'
│   └── profile/                          ← sub-collection
│       └── trip_profile                  ← single document
│           ├── interests: string[]
│           ├── budgetTier: string
│           ├── dietary: string
│           ├── group: map
│           └── updatedAt: timestamp
│
├── itineraries/{itineraryId}
│   ├── userId: string                    ← owner
│   ├── title: string
│   ├── status: 'active' | 'archived'
│   ├── shareToken: string | null
│   ├── profile: map                      ← TripProfile snapshot
│   ├── generatedAt: timestamp
│   ├── updatedAt: timestamp
│   └── days/                             ← sub-collection (1 doc per day)
│       └── {date_iso}/
│           ├── date: timestamp
│           ├── activities: Activity[]
│           └── diningId: string | null
│
├── bookings/{bookingId}
│   ├── userId: string
│   ├── attractionId: string
│   ├── type: 'ticket' | 'tour' | 'hotel'
│   ├── status: 'confirmed' | 'cancelled' | 'pending'
│   ├── qrCode: string
│   ├── date: timestamp
│   ├── amountAed: number
│   ├── ticketCount: map                  ← {adult: n, child: n}
│   └── createdAt: timestamp
│
├── chat_sessions/{sessionId}
│   ├── userId: string
│   ├── itineraryId: string | null
│   ├── createdAt: timestamp
│   └── messages/                         ← sub-collection
│       └── {messageId}
│           ├── role: 'user' | 'assistant'
│           ├── content: string
│           └── timestamp: timestamp
│
├── shared_itineraries/{shareToken}       ← public read, no auth
│   ├── itineraryId: string
│   ├── expiresAt: timestamp
│   └── viewCount: number
│
└── _public/                              ← read-only reference data
    ├── prayer_times/{emirate_date}
    ├── weather_cache/{emirate_date}
    └── app_config                        ← mirrors Remote Config
```

### 4.2 Firestore Repository Implementation

```dart
class ItineraryFirestoreDataSource implements ItineraryRemoteDataSource {
  final FirebaseFirestore _db;
  final FirebaseAuth _auth;

  String get _uid => _auth.currentUser!.uid;

  CollectionReference<Map<String, dynamic>> get _itineraries =>
      _db.collection('itineraries');

  // ── Save / Upsert ────────────────────────────────────────────────
  @override
  Future<void> saveItinerary(ItineraryModel model) async {
    final batch = _db.batch();

    // Write header doc
    final ref = _itineraries.doc(model.id);
    batch.set(ref, model.toFirestoreHeader(), SetOptions(merge: true));

    // Write each day as a sub-document
    for (final day in model.days) {
      final dayRef = ref.collection('days').doc(day.dateIso);
      batch.set(dayRef, day.toJson());
    }

    await batch.commit();
  }

  // ── Stream (real-time updates) ───────────────────────────────────
  @override
  Stream<ItineraryModel> watchItinerary(String itineraryId) {
    final ref = _itineraries.doc(itineraryId);
    return ref.snapshots().asyncMap((snap) async {
      if (!snap.exists) throw const NotFoundException('Itinerary not found');
      final days = await ref
          .collection('days')
          .orderBy('date')
          .get()
          .then((s) => s.docs.map((d) => DayModel.fromJson(d.data())).toList());
      return ItineraryModel.fromFirestore(snap.data()!, days);
    });
  }

  // ── Pagination ───────────────────────────────────────────────────
  @override
  Future<List<ItineraryModel>> getItinerariesPage({
    DocumentSnapshot? lastDoc,
    int limit = 10,
  }) async {
    Query query = _itineraries
        .where('userId', isEqualTo: _uid)
        .where('status', isEqualTo: 'active')
        .orderBy('updatedAt', descending: true)
        .limit(limit);

    if (lastDoc != null) query = query.startAfterDocument(lastDoc);

    final snap = await query.get();
    return snap.docs
        .map((d) => ItineraryModel.fromFirestoreHeader(d.data()))
        .toList();
  }
}
```

### 4.3 Firestore Security Rules

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // ── Helper functions ─────────────────────────────────────────
    function isAuth() {
      return request.auth != null;
    }
    function isOwner(userId) {
      return isAuth() && request.auth.uid == userId;
    }
    function isPremium() {
      return isAuth() &&
        request.auth.token.tier in ['explorer', 'family'];
    }
    function isValidItinerary() {
      return request.resource.data.keys().hasAll(['userId','title','status','generatedAt'])
          && request.resource.data.userId == request.auth.uid;
    }

    // ── Users ────────────────────────────────────────────────────
    match /users/{userId} {
      allow read, write: if isOwner(userId);

      match /profile/{doc} {
        allow read, write: if isOwner(userId);
      }
    }

    // ── Itineraries ──────────────────────────────────────────────
    match /itineraries/{itineraryId} {
      allow read:   if isOwner(resource.data.userId);
      allow create: if isAuth() && isValidItinerary();
      allow update: if isOwner(resource.data.userId);
      allow delete: if isOwner(resource.data.userId);

      match /days/{dayId} {
        allow read, write: if isOwner(
          get(/databases/$(database)/documents/itineraries/$(itineraryId)).data.userId
        );
      }
    }

    // ── Shared itineraries (public read) ─────────────────────────
    match /shared_itineraries/{shareToken} {
      allow read: if true;   // public
      allow write: if isAuth()
          && get(/databases/$(database)/documents/itineraries/$(resource.data.itineraryId))
               .data.userId == request.auth.uid;
    }

    // ── Bookings ─────────────────────────────────────────────────
    match /bookings/{bookingId} {
      allow read:   if isOwner(resource.data.userId);
      allow create: if isAuth() && request.resource.data.userId == request.auth.uid;
      allow update: if false;  // only Cloud Functions can update booking status
      allow delete: if false;
    }

    // ── Chat ─────────────────────────────────────────────────────
    match /chat_sessions/{sessionId} {
      allow read, write: if isOwner(resource.data.userId);

      match /messages/{messageId} {
        allow read, write: if isOwner(
          get(/databases/$(database)/documents/chat_sessions/$(sessionId)).data.userId
        );
      }
    }

    // ── Public reference data ─────────────────────────────────────
    match /_public/{document=**} {
      allow read: if true;
      allow write: if false;  // only backend service account
    }
  }
}
```

---

## 5. Firebase Storage

```
Storage Bucket: uae-trip-planner-prod.appspot.com
│
├── users/{userId}/
│   └── profile/
│       └── avatar.jpg          (max 5MB, compressed on upload)
│
├── itineraries/{itineraryId}/
│   └── exports/
│       └── itinerary_{date}.pdf
│
└── _system/                    ← backend writes only
    └── attraction_images/
        └── {attractionId}/
            ├── hero.webp
            └── thumb.webp
```

**Storage Security Rules:**
```javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /users/{userId}/{allPaths=**} {
      allow read:  if request.auth.uid == userId;
      allow write: if request.auth.uid == userId
                   && request.resource.size < 5 * 1024 * 1024
                   && request.resource.contentType.matches('image/.*|application/pdf');
    }
    match /_system/{allPaths=**} {
      allow read:  if request.auth != null;
      allow write: if false;
    }
  }
}
```

---

## 6. Firebase Cloud Messaging (FCM)

### 6.1 Notification Categories

| Category | Trigger | Foreground | Background |
|---|---|---|---|
| `weather_alert` | Backend detects heat ≥38°C for tomorrow | In-app banner | Push notification |
| `booking_confirmed` | Stripe webhook → Cloud Function | In-app sheet | Push + email |
| `prayer_reminder` | 15 min before next prayer (opt-in) | In-app widget update | Push |
| `itinerary_reminder` | Day before trip starts | In-app banner | Push |
| `trip_day_brief` | Morning of each trip day at 7:30 AM | In-app card | Push |
| `heat_advisory` | Max temp >38°C | In-app banner | Push |

### 6.2 FCM Integration

```dart
@Riverpod(keepAlive: true)
class NotificationService extends _$NotificationService {
  @override
  Future<void> build() async {
    await _requestPermission();
    await _initialiseToken();
    _listenToMessages();
  }

  Future<void> _requestPermission() async {
    final settings = await FirebaseMessaging.instance.requestPermission(
      alert: true,
      badge: true,
      sound: true,
      provisional: false,
    );
    debugPrint('FCM permission: ${settings.authorizationStatus}');
  }

  Future<void> _initialiseToken() async {
    final token = await FirebaseMessaging.instance.getToken();
    if (token != null) {
      // Save token to user's Firestore document
      await ref.read(userRepositoryProvider).saveFcmToken(token);
    }
    // Handle token refresh
    FirebaseMessaging.instance.onTokenRefresh.listen((newToken) {
      ref.read(userRepositoryProvider).saveFcmToken(newToken);
    });
  }

  void _listenToMessages() {
    // Foreground messages
    FirebaseMessaging.onMessage.listen((message) {
      ref.read(inAppNotificationProvider.notifier).show(message);
    });

    // Background message tap (app in background / terminated)
    FirebaseMessaging.onMessageOpenedApp.listen((message) {
      _handleNotificationTap(message);
    });
  }

  void _handleNotificationTap(RemoteMessage message) {
    final type = message.data['type'];
    final router = ref.read(appRouterProvider);
    switch (type) {
      case 'booking_confirmed':
        router.go(AppRoutes.myBookings);
      case 'weather_alert':
        router.go(AppRoutes.itinerary);
      case 'itinerary_reminder':
        router.go(AppRoutes.itinerary);
    }
  }
}
```

---

## 7. Firebase Remote Config

```dart
// All feature flags defined here — no hard-coded booleans in business logic
@freezed
class RemoteConfigValues with _$RemoteConfigValues {
  const factory RemoteConfigValues({
    @Default(true)  bool   chatEnabled,
    @Default(true)  bool   bookingEnabled,
    @Default(false) bool   arabicUiEnabled,       // Gradual rollout Phase 2
    @Default(false) bool   ramadanModeForced,      // Flip during Ramadan
    @Default(10)    int    maxItineraryDays,
    @Default(500)   int    maxChatMessagesPerDay,  // Rate limit free tier
    @Default('')    String maintenanceBannerText,
    @Default(false) bool   maintenanceMode,
  }) = _RemoteConfigValues;
}

@Riverpod(keepAlive: true)
class RemoteConfigNotifier extends _$RemoteConfigNotifier {
  @override
  Future<RemoteConfigValues> build() async {
    final rc = FirebaseRemoteConfig.instance;
    await rc.setConfigSettings(RemoteConfigSettings(
      fetchTimeout: const Duration(minutes: 1),
      minimumFetchInterval: const Duration(hours: 1),
    ));
    await rc.fetchAndActivate();

    return RemoteConfigValues(
      chatEnabled: rc.getBool('chat_enabled'),
      bookingEnabled: rc.getBool('booking_enabled'),
      arabicUiEnabled: rc.getBool('arabic_ui_enabled'),
      ramadanModeForced: rc.getBool('ramadan_mode_forced'),
      maxItineraryDays: rc.getInt('max_itinerary_days'),
      maintenanceBannerText: rc.getString('maintenance_banner_text'),
      maintenanceMode: rc.getBool('maintenance_mode'),
    );
  }
}
```

---

## 8. Firebase App Check

Prevents unauthorized clients from calling Firebase services.

```dart
// main.dart — before any Firebase call
await Firebase.initializeApp(options: DefaultFirebaseOptions.currentPlatform);

// App Check — DeviceCheck (iOS) + Play Integrity (Android) in prod
// Debug provider in dev/staging
await FirebaseAppCheck.instance.activate(
  androidProvider: kDebugMode
      ? AndroidProvider.debug
      : AndroidProvider.playIntegrity,
  appleProvider: kDebugMode
      ? AppleProvider.debug
      : AppleProvider.deviceCheck,
);
```

---

## 9. Firebase Analytics — Event Taxonomy

```dart
class AnalyticsEvents {
  // Onboarding
  static const onboardingStarted       = 'onboarding_started';
  static const onboardingCompleted     = 'onboarding_completed';
  static const onboardingAbandoned     = 'onboarding_abandoned';

  // Planning
  static const itineraryGenerated      = 'itinerary_generated';
  static const itineraryModified       = 'itinerary_modified';
  static const itineraryShared         = 'itinerary_shared';
  static const itineraryExported       = 'itinerary_exported';
  static const alternativeViewed       = 'alternative_viewed';

  // Discovery
  static const attractionViewed        = 'attraction_viewed';
  static const attractionFilterApplied = 'attraction_filter_applied';
  static const collectionOpened        = 'collection_opened';

  // Chat
  static const chatOpened              = 'chat_opened';
  static const chatMessageSent         = 'chat_message_sent';

  // Booking
  static const ticketCheckoutStarted   = 'ticket_checkout_started';
  static const ticketPurchased         = 'ticket_purchased';       // revenue event
  static const ticketPurchaseFailed    = 'ticket_purchase_failed';

  // Cultural
  static const prayerTimeViewed        = 'prayer_time_viewed';
  static const etiquetteGuideOpened    = 'etiquette_guide_opened';
}

// Typed tracking call
extension AnalyticsX on FirebaseAnalytics {
  Future<void> logItineraryGenerated({
    required int durationDays,
    required String primaryEmirate,
    required String budgetTier,
    required int adultCount,
    required int childCount,
  }) => logEvent(
    name: AnalyticsEvents.itineraryGenerated,
    parameters: {
      'duration_days':     durationDays,
      'primary_emirate':   primaryEmirate,
      'budget_tier':       budgetTier,
      'adult_count':       adultCount,
      'child_count':       childCount,
    },
  );
}
```

---

## 10. Firebase Crashlytics

```dart
// main.dart — wire up Flutter error handler
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(...);

  FlutterError.onError = FirebaseCrashlytics.instance.recordFlutterFatalError;

  PlatformDispatcher.instance.onError = (error, stack) {
    FirebaseCrashlytics.instance.recordError(error, stack, fatal: true);
    return true;
  };

  runApp(const ProviderScope(child: UaeTripPlannerApp()));
}

// Set user context on auth change for crash attribution
ref.listen(authNotifierProvider, (_, next) {
  next.valueOrNull?.mapOrNull(authenticated: (s) {
    FirebaseCrashlytics.instance.setUserIdentifier(s.user.id);
    FirebaseCrashlytics.instance.setCustomKey('tier', s.user.tier);
  });
});
```
