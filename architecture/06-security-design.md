# Security Design
## UAE AI Family Trip Planner — Enterprise Architecture

**Version:** 1.0 | **Date:** June 2026

---

## 1. Security Posture

The app handles PII (names, emails, travel itineraries, payment data) for international tourists, including minors. The threat model accounts for:

- **Data classification:** PII (high), payment data (critical), itinerary data (medium), public content (low)
- **Regulatory scope:** GDPR (EU visitors), UAE PDPL, PCI-DSS (payments via Stripe), Apple/Google store policies
- **Threat actors:** Credential stuffing bots, API abusers, rogue app builds, insider threats

---

## 2. Authentication & Authorisation

### 2.1 Authentication Architecture

```
Client                    API Backend              Firebase
  │                           │                       │
  │── Firebase IdToken ───────►│                       │
  │   (short-lived, 1h)        │── verify(token) ─────►│
  │                           │◄── {uid, email,        │
  │                           │     customClaims}       │
  │                           │                       │
  │◄── API AccessToken (15m) ──│                       │
  │    RefreshToken (30d,      │                       │
  │    stored in SecureStorage)│                       │
```

**Never store Firebase IdToken long-term.** Exchange it immediately for short-lived API access tokens.

### 2.2 Token Security

```dart
class TokenManager {
  final FlutterSecureStorage _storage;

  // Access token: short-lived (15 min), stored in SecureStorage
  Future<String?> getAccessToken() async {
    final token = await _storage.read(key: 'access_token');
    if (token == null) return null;
    if (_isExpired(token)) return await _refresh();
    return token;
  }

  // Refresh token: long-lived (30 days), stored in SecureStorage
  // SecureStorage uses Keychain (iOS) / EncryptedSharedPreferences (Android)
  Future<void> saveTokens(String access, String refresh) async {
    await Future.wait([
      _storage.write(key: 'access_token',  value: access),
      _storage.write(key: 'refresh_token', value: refresh),
    ]);
  }

  // Secure wipe on sign-out
  Future<void> clearAll() async {
    await Future.wait([
      _storage.delete(key: 'access_token'),
      _storage.delete(key: 'refresh_token'),
    ]);
  }

  bool _isExpired(String jwt) {
    final payload = _decodeJwtPayload(jwt);
    final exp = payload['exp'] as int;
    // Add 30s buffer to refresh before actual expiry
    return DateTime.now().millisecondsSinceEpoch / 1000 > exp - 30;
  }
}
```

### 2.3 Biometric Lock (Optional)

```dart
// App re-authentication after 15-min background interval
class AppLockService {
  final LocalAuthentication _localAuth;
  DateTime? _lastAuthTime;

  Future<bool> authenticateIfRequired() async {
    if (_lastAuthTime != null &&
        DateTime.now().difference(_lastAuthTime!) < const Duration(minutes: 15)) {
      return true; // Still within grace period
    }

    final didAuthenticate = await _localAuth.authenticate(
      localizedReason: 'Unlock UAE Trip Planner',
      options: const AuthenticationOptions(
        biometricOnly: false, // Allow PIN fallback
        stickyAuth: true,
      ),
    );

    if (didAuthenticate) _lastAuthTime = DateTime.now();
    return didAuthenticate;
  }
}
```

### 2.4 Role-Based Access Control (RBAC)

```
Firebase Custom Claims → API Gateway enforcement

Roles:
  anonymous        → read public endpoints only (attractions, prayer times)
  free             → + itinerary CRUD (max 3), basic chat
  explorer         → + unlimited itineraries, full chat, offline maps
  family           → + multi-user sharing, family hub
  admin            → + CMS write, user management (internal staff only)

Middleware enforcement:
```

```typescript
// Node.js middleware
function requireTier(minTier: Tier) {
  return (req: Request, res: Response, next: NextFunction) => {
    const userTier = req.user.claims.tier as Tier;
    if (TIER_RANK[userTier] < TIER_RANK[minTier]) {
      return res.status(403).json({
        type: 'https://api.uaetripplanner.com/errors/forbidden',
        title: 'Upgrade Required',
        status: 403,
        detail: `This feature requires ${minTier} tier or above.`,
        upgradeUrl: 'https://uaetripplanner.com/upgrade',
      });
    }
    next();
  };
}

// Usage
router.post('/v1/itineraries/generate', requireAuth, requireTier('free'), generateHandler);
router.get('/v1/itineraries/shared/:token', /* public */ sharedItineraryHandler);
```

---

## 3. Data Security

### 3.1 Data Classification

| Data Type | Classification | Storage | Encryption |
|---|---|---|---|
| Firebase ID token | Critical | Never persisted | TLS in transit |
| API access token | High | SecureStorage | AES-256 (OS keychain) |
| Refresh token | High | SecureStorage | AES-256 (OS keychain) |
| Payment card data | Critical | Never stored | Stripe handles entirely |
| User email | High | Firestore + SecureStorage | AES-256 at rest (Firebase) |
| Itinerary data | Medium | Firestore + Hive | TLS in transit, AES at rest |
| Prayer times / weather | Low | Hive | None required |
| Analytics events | Medium | Firebase Analytics | Anonymised UIDs only |

### 3.2 Encryption at Rest

```dart
// Hive encryption — AES-256 key stored in SecureStorage
class HiveService {
  static Future<void> initialize() async {
    await Hive.initFlutter();

    const secureStorage = FlutterSecureStorage(
      aOptions: AndroidOptions(encryptedSharedPreferences: true),
      iOptions: IOSOptions(accessibility: KeychainAccessibility.first_unlock),
    );

    // Generate key once, store it, reuse thereafter
    var encryptionKeyString = await secureStorage.read(key: 'hive_encryption_key');
    if (encryptionKeyString == null) {
      final key = Hive.generateSecureKey();
      await secureStorage.write(
        key: 'hive_encryption_key',
        value: base64UrlEncode(key),
      );
      encryptionKeyString = base64UrlEncode(key);
    }

    final encryptionKey = base64Url.decode(encryptionKeyString);
    final keySpec = HiveAesCipher(encryptionKey);

    // Register encrypted boxes for sensitive data
    await Hive.openEncryptedBox<String>('user_data', encryptionCipher: keySpec);
    await Hive.openEncryptedBox<dynamic>('itineraries', encryptionCipher: keySpec);

    // Non-sensitive data: unencrypted for performance
    await Hive.openBox<String>('attractions_cache');
    await Hive.openBox<String>('prayer_times_cache');
  }
}
```

### 3.3 Certificate Pinning

```dart
// Pin against our API TLS certificate's public key hash
class CertificatePinningInterceptor extends Interceptor {
  // SHA-256 hashes of our API server's public key (2 pins for rotation safety)
  static const _pinnedHashes = {
    'sha256/AbCdEfGhIjKlMnOpQrStUvWxYz0123456789AbCdEfA=', // primary
    'sha256/BcDeFgHiJkLmNoPqRsTuVwXyZaB0123456789BcDeFgB=', // backup
  };

  @override
  void onResponse(Response response, ResponseInterceptorHandler handler) {
    // Pinning is enforced at the OS level via SecurityConfig (Android)
    // and NSAppTransportSecurity (iOS) — this interceptor adds an extra layer
    final serverCert = response.extra['server_certificate_hash'] as String?;
    if (serverCert != null && !_pinnedHashes.contains(serverCert)) {
      handler.reject(
        DioException(requestOptions: response.requestOptions,
          error: 'Certificate pinning failure — possible MITM attack'),
      );
      return;
    }
    handler.next(response);
  }
}
```

**Android `network_security_config.xml`:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
  <domain-config cleartextTrafficPermitted="false">
    <domain includeSubdomains="true">api.uaetripplanner.com</domain>
    <pin-set expiration="2027-12-01">
      <pin digest="SHA-256">AbCdEfGhIjKlMnOpQrStUvWxYz0123456789AbCdEfA=</pin>
      <pin digest="SHA-256">BcDeFgHiJkLmNoPqRsTuVwXyZaB0123456789BcDeFgB=</pin>
    </pin-set>
  </domain-config>
</network-security-config>
```

---

## 4. API Security

### 4.1 Input Validation

```typescript
// Zod schema validation — all inputs validated at API boundary
import { z } from 'zod';

const GenerateItinerarySchema = z.object({
  profile: z.object({
    dateRange: z.object({
      start: z.string().date().refine(d => new Date(d) >= new Date(), 'Must be future date'),
      end:   z.string().date(),
    }).refine(r => new Date(r.end) > new Date(r.start), 'End must be after start')
     .refine(r => daysBetween(r.start, r.end) <= 30, 'Max 30-day itinerary'),
    group: z.object({
      adults:   z.array(z.object({ age: z.number().min(18).max(120) })).min(1),
      children: z.array(z.object({ age: z.number().min(0).max(17) })).max(8),
    }),
    interests:  z.array(z.enum(VALID_INTERESTS)).min(1).max(8),
    budgetTier: z.enum(['budget', 'mid_range', 'luxury']),
    dietary:    z.enum(['halal', 'vegetarian', 'vegan', 'none']),
    primaryEmirate: z.enum(VALID_EMIRATES),
  }),
});

// Middleware: validate before any business logic runs
function validate(schema: z.ZodSchema) {
  return (req: Request, res: Response, next: NextFunction) => {
    const result = schema.safeParse(req.body);
    if (!result.success) {
      return res.status(422).json(formatZodError(result.error));
    }
    req.body = result.data; // replace with sanitised data
    next();
  };
}
```

### 4.2 SQL Injection Prevention

All database access uses **parameterised queries** via Drizzle ORM — no raw string concatenation:

```typescript
// Safe — parameters bound separately
const attractions = await db
  .select()
  .from(attractionsTable)
  .where(and(
    eq(attractionsTable.emirate, emirate),
    gte(attractionsTable.minimumAge, minAge),
    lte(attractionsTable.priceAdultAed, maxPrice),
  ))
  .limit(limit)
  .offset(offset);
```

### 4.3 Rate Limiting & DDoS Protection

```typescript
import rateLimit from 'express-rate-limit';
import RedisStore from 'rate-limit-redis';

// Per-user rate limit (using Firebase UID as key)
const apiLimiter = rateLimit({
  windowMs: 60 * 1000, // 1 minute
  limit: (req) => TIER_LIMITS[req.user?.claims?.tier ?? 'anonymous'],
  keyGenerator: (req) => req.user?.uid ?? req.ip,
  store: new RedisStore({ client: redisClient }),
  standardHeaders: 'draft-7',
  handler: (_, res) => res.status(429).json({
    type: 'https://api.uaetripplanner.com/errors/rate-limited',
    title: 'Too Many Requests',
    status: 429,
    detail: 'Rate limit exceeded. Please wait before retrying.',
    retryAfter: 60,
  }),
});

// Stricter limit on expensive AI endpoint
const aiLimiter = rateLimit({
  windowMs: 24 * 60 * 60 * 1000, // 24 hours
  limit: (req) => AI_DAILY_LIMITS[req.user?.claims?.tier ?? 'anonymous'],
  keyGenerator: (req) => `ai:${req.user?.uid ?? req.ip}`,
  store: new RedisStore({ client: redisClient }),
});
```

### 4.4 Security Headers (Helmet.js)

```typescript
app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      connectSrc: ["'self'", 'https://api.anthropic.com', 'https://*.googleapis.com'],
      imgSrc:     ["'self'", 'data:', 'https://cdn.uaetripplanner.com'],
    },
  },
  hsts: { maxAge: 31536000, includeSubDomains: true, preload: true },
  noSniff: true,
  frameguard: { action: 'deny' },
  referrerPolicy: { policy: 'strict-origin-when-cross-origin' },
}));
```

---

## 5. Payment Security (PCI-DSS Compliance)

```
Card data flow: NEVER touches our backend

User enters card → Stripe.js / Stripe SDK tokenises IN STRIPE'S IFRAME
     → Stripe returns PaymentMethod ID
     → Client sends PaymentMethod ID to our backend
     → Our backend calls Stripe API server-side with PaymentMethod ID
     → Stripe returns PaymentIntent
     → Client confirms PaymentIntent in Stripe SDK
     → Stripe calls our webhook to confirm completion
     → We issue ticket (backend-to-backend only)
```

```dart
// Flutter — card never touches our code
Future<void> checkout(CheckoutResponse checkout) async {
  final paymentSheet = await Stripe.instance.initPaymentSheet(
    paymentSheetParameters: SetupPaymentSheetParameters(
      paymentIntentClientSecret: checkout.stripeClientSecret,
      merchantDisplayName: 'UAE Trip Planner',
      applePay: PaymentSheetApplePay(merchantCountryCode: 'AE'),
      googlePay: PaymentSheetGooglePay(merchantCountryCode: 'AE', testEnv: false),
      style: ThemeMode.system,
    ),
  );
  await Stripe.instance.presentPaymentSheet();
}
```

**Webhook signature verification (backend):**
```typescript
app.post('/webhooks/stripe', express.raw({ type: 'application/json' }), (req, res) => {
  const sig = req.headers['stripe-signature'] as string;
  let event: Stripe.Event;
  try {
    event = stripe.webhooks.constructEvent(req.body, sig, process.env.STRIPE_WEBHOOK_SECRET!);
  } catch (err) {
    return res.status(400).send(`Webhook Error: ${err.message}`);
  }

  if (event.type === 'payment_intent.succeeded') {
    fulfillBooking(event.data.object as Stripe.PaymentIntent);
  }
  res.json({ received: true });
});
```

---

## 6. Privacy & GDPR / UAE PDPL Compliance

### 6.1 Data Minimisation

```dart
// Only collect what's needed — no surplus fields
class TripProfile {
  // Collected: trip dates, group ages (not birthdays), interests, budget
  // NOT collected: exact home address, passport number, nationality (unless visa needed)
  final DateRange dateRange;
  final TravelerGroup group;        // ages only, not names
  final Set<InterestCategory> interests;
  final BudgetTier budgetTier;
  final DietaryPreference dietary;
}
```

### 6.2 Consent Management

```dart
@riverpod
class ConsentNotifier extends _$ConsentNotifier {
  @override
  ConsentState build() => ConsentState.fromStorage(
    ref.read(sharedPreferencesProvider),
  );

  void grantAnalytics(bool granted) {
    state = state.copyWith(analyticsConsented: granted);
    _persist();
    if (!granted) {
      FirebaseAnalytics.instance.setAnalyticsCollectionEnabled(false);
      FirebaseCrashlytics.instance.setCrashlyticsCollectionEnabled(false);
    }
  }

  void grantMarketing(bool granted) {
    state = state.copyWith(marketingConsented: granted);
    _persist();
  }
}
```

### 6.3 Right to Erasure (Data Deletion)

```typescript
// Cloud Function: full account deletion on user request
export const deleteUserData = onCall(async (request) => {
  const uid = request.auth?.uid;
  if (!uid) throw new HttpsError('unauthenticated', 'Sign in required');

  const batch = db.batch();

  // Delete all Firestore documents
  const itineraries = await db.collection('itineraries').where('userId','==',uid).get();
  itineraries.docs.forEach(doc => batch.delete(doc.ref));

  const bookings = await db.collection('bookings').where('userId','==',uid).get();
  bookings.docs.forEach(doc => batch.delete(doc.ref));

  const chats = await db.collection('chat_sessions').where('userId','==',uid).get();
  chats.docs.forEach(doc => batch.delete(doc.ref));

  batch.delete(db.collection('users').doc(uid));
  await batch.commit();

  // Delete Firebase Storage files
  await storage.bucket().deleteFiles({ prefix: `users/${uid}/` });

  // Delete Firebase Auth account
  await admin.auth().deleteUser(uid);

  // Schedule Stripe customer deletion
  await stripe.customers.del(await getStripeCustomerId(uid));

  return { deleted: true };
});
```

### 6.4 Privacy Notice Requirements

| Requirement | Implementation |
|---|---|
| Collection notice at onboarding | Consent screen before profile creation |
| Purpose limitation | Each data field justified in privacy policy |
| Data retention | Itineraries: 2 years inactive → auto-delete; Logs: 90 days |
| Third-party disclosure | Stripe, Firebase, Anthropic listed with links |
| Minor data handling | Children's ages stored as integers only; no names |
| Cross-border transfer | Documented transfer mechanisms (EU SCC for Firebase) |

---

## 7. Mobile App Security (OWASP Mobile Top 10)

| OWASP Risk | Mitigation |
|---|---|
| M1: Improper Credential Usage | No API keys in client code; all keys backend-only; `--dart-define` for build-time config |
| M2: Inadequate Supply Chain Security | Dependency audit in CI (`dart pub audit`); pinned transitive deps |
| M3: Insecure Authentication | Firebase Auth + short-lived JWT; biometric re-auth; no remember-me passwords |
| M4: Insufficient Input/Output Validation | Zod validation server-side; no `eval`; HTML-escape all user content |
| M5: Insecure Communication | TLS 1.3 enforced; certificate pinning; HSTS |
| M6: Inadequate Privacy Controls | Data minimisation; consent management; GDPR deletion |
| M7: Insufficient Binary Protections | ProGuard/R8 enabled; Flutter code obfuscation (`--obfuscate --split-debug-info`) |
| M8: Security Misconfiguration | No debug flags in prod; Firebase App Check; env-specific firebase configs |
| M9: Insecure Data Storage | Hive AES-256; FlutterSecureStorage for tokens; no sensitive data in SharedPreferences |
| M10: Insufficient Cryptography | AES-256 for local storage; RSA-OAEP for key exchange; no MD5/SHA1 |

### Code Obfuscation in Release Builds

```bash
# iOS release build
flutter build ipa \
  --obfuscate \
  --split-debug-info=build/debug_info/ios \
  --dart-define=FLAVOR=prod

# Android release build  
flutter build appbundle \
  --obfuscate \
  --split-debug-info=build/debug_info/android \
  --dart-define=FLAVOR=prod
```

**android/app/proguard-rules.pro:**
```
-keep class com.google.firebase.** { *; }
-keep class io.flutter.** { *; }
-dontwarn com.stripe.**
-keepattributes SourceFile,LineNumberTable
```

---

## 8. Backend Security

### 8.1 Secrets Management

```
All secrets stored in AWS Secrets Manager (never in code or env files):
  ├── anthropic/api-key
  ├── stripe/secret-key
  ├── stripe/webhook-secret
  ├── firebase/service-account
  ├── db/postgres-connection-string
  └── jwt/signing-key

Retrieved at runtime via AWS SDK — never logged, never in responses.
```

### 8.2 Dependency Security (Backend)

```json
// package.json — automated security in CI
{
  "scripts": {
    "audit": "npm audit --audit-level=high",
    "audit:fix": "npm audit fix"
  }
}
```

CI pipeline runs `npm audit` and fails the build on HIGH or CRITICAL vulnerabilities.

### 8.3 AWS WAF Rules

```
AWS WAF attached to API Gateway:
  ├── AWS Managed Rules: CommonRuleSet (XSS, SQLi, known-bad-inputs)
  ├── Rate-based rule: 2000 req/5min per IP → auto-block 1 hour
  ├── Geo-restriction: allow all (UAE is global tourist app)
  ├── Bot Control: CAPTCHA for suspicious patterns
  └── IP reputation list: block known-malicious IPs
```

---

## 9. Security Testing

| Test Type | Tool | Frequency |
|---|---|---|
| SAST (Static analysis) | `dart analyze`, `flutter_lints` | Every commit |
| Dependency audit | `dart pub audit`, `npm audit` | Every commit |
| DAST (Dynamic testing) | OWASP ZAP against staging API | Weekly |
| Penetration test | External security firm | Pre-launch + annually |
| Firestore rules test | Firebase Emulator Suite | Every PR |
| Secret scanning | GitHub Advanced Security | Every commit |
| Mobile binary analysis | MobSF | Pre-release |

---

## 10. Incident Response

```
Severity 1 (data breach / payment compromise)
  → PagerDuty alert → CTO + Security Lead within 5 min
  → Incident channel created → 72h GDPR notification SLA starts
  → Affected users notified within 24h

Severity 2 (service degraded / auth issues)
  → PagerDuty alert → On-call engineer within 15 min
  → Rollback or feature flag kill switch

Severity 3 (elevated error rate)
  → Slack alert → Engineering team within 1h
  → Investigation and patch in next sprint

Kill switches available via Firebase Remote Config:
  ├── maintenance_mode: true        → show maintenance screen to all users
  ├── chat_enabled: false           → disable AI chat (cost control / abuse)
  ├── booking_enabled: false        → disable bookings
  └── force_app_update: '2.1.0'    → force update gate
```
