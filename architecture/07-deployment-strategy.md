# Deployment Strategy
## UAE AI Family Trip Planner — Enterprise Architecture

**Version:** 1.0 | **Date:** June 2026

---

## 1. Deployment Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                     Three-Environment Pipeline                       │
│                                                                      │
│  Developer   →   dev (auto)   →   staging (auto)   →   prod (manual)│
│  commit           Firebase        Firebase             Firebase      │
│  + PR             Emulators +     Project-Staging +    Project-Prod  │
│                   Local API       AWS ECS Staging       AWS ECS Prod │
└─────────────────────────────────────────────────────────────────────┘
```

| Environment | Purpose | Trigger | Firebase Project | API URL |
|---|---|---|---|---|
| **dev** | Local development | Manual / hot-reload | `uae-trip-planner-dev` | `localhost:3000` |
| **staging** | Integration testing, QA | Merge to `develop` branch | `uae-trip-planner-staging` | `api-staging.uaetripplanner.com` |
| **prod** | Live users | Manual release tag | `uae-trip-planner-prod` | `api.uaetripplanner.com` |

---

## 2. Flutter App Release Strategy

### 2.1 Flavor Configuration

```dart
// lib/core/config/flavor_config.dart
enum Flavor { dev, staging, prod }

class FlavorConfig {
  final Flavor flavor;
  final String apiBaseUrl;
  final String appName;
  final bool enableLogging;
  final bool enableAnalytics;

  static late FlavorConfig _instance;
  static FlavorConfig get instance => _instance;

  static void initialise(FlavorConfig config) => _instance = config;
}

// main_dev.dart
void main() {
  FlavorConfig.initialise(FlavorConfig(
    flavor: Flavor.dev,
    apiBaseUrl: 'http://localhost:3000/v1',
    appName: 'UAE Planner DEV',
    enableLogging: true,
    enableAnalytics: false,
  ));
  runApp(const ProviderScope(child: UaeTripPlannerApp()));
}

// main_staging.dart
void main() {
  FlavorConfig.initialise(FlavorConfig(
    flavor: Flavor.staging,
    apiBaseUrl: 'https://api-staging.uaetripplanner.com/v1',
    appName: 'UAE Planner STAGING',
    enableLogging: true,
    enableAnalytics: false,
  ));
  runApp(const ProviderScope(child: UaeTripPlannerApp()));
}

// main.dart (production)
void main() {
  FlavorConfig.initialise(FlavorConfig(
    flavor: Flavor.prod,
    apiBaseUrl: 'https://api.uaetripplanner.com/v1',
    appName: 'UAE AI Trip Planner',
    enableLogging: false,
    enableAnalytics: true,
  ));
  runApp(const ProviderScope(child: UaeTripPlannerApp()));
}
```

### 2.2 Build Commands

```bash
# ── Development builds ────────────────────────────────────────────
flutter run --flavor dev -t lib/main_dev.dart

# ── Staging builds ────────────────────────────────────────────────
flutter build apk --flavor staging -t lib/main_staging.dart
flutter build ipa --flavor staging -t lib/main_staging.dart

# ── Production builds (CI only — never manual) ────────────────────
flutter build appbundle \
  --flavor prod \
  -t lib/main.dart \
  --obfuscate \
  --split-debug-info=build/debug_info/android \
  --dart-define=FLAVOR=prod

flutter build ipa \
  --flavor prod \
  -t lib/main.dart \
  --obfuscate \
  --split-debug-info=build/debug_info/ios \
  --dart-define=FLAVOR=prod
```

### 2.3 Version Strategy

```yaml
# pubspec.yaml
version: 1.0.0+1
#         │ │ │  └─ Build number (auto-incremented by CI)
#         │ │ └─── Patch (bug fixes)
#         │ └───── Minor (new features, backward-compatible)
#         └─────── Major (breaking changes / major redesign)
```

```bash
# CI auto-increments build number from git commit count
BUILD_NUMBER=$(git rev-list --count HEAD)
flutter build appbundle --build-number=$BUILD_NUMBER ...
```

---

## 3. CI/CD Pipeline (GitHub Actions)

### 3.1 Pipeline Overview

```
Push to any branch
      │
      ▼
┌─────────────────┐
│   PR Checks     │  (every PR)
│  ─────────────  │
│  dart analyze   │
│  dart format    │
│  flutter test   │
│  pub audit      │
│  Firestore      │
│  rules test     │
└────────┬────────┘
         │ (passes)
         ▼
   Merge to develop
         │
         ▼
┌─────────────────┐
│  Staging Deploy │  (auto)
│  ─────────────  │
│  Build APK+IPA  │
│  Upload to      │
│  Firebase App   │
│  Distribution   │
│  Deploy API to  │
│  ECS Staging    │
└────────┬────────┘
         │ (QA sign-off)
         ▼
   Create release tag vX.Y.Z
         │
         ▼
┌─────────────────┐
│  Prod Deploy    │  (manual approval gate)
│  ─────────────  │
│  Build AAB+IPA  │
│  Submit to      │
│  Play Store     │
│  (internal      │
│  track → prod)  │
│  Submit to      │
│  App Store      │
│  (TestFlight    │
│  → App Store)   │
│  Deploy API to  │
│  ECS Prod       │
└─────────────────┘
```

### 3.2 PR Checks Workflow

```yaml
# .github/workflows/pr_checks.yml
name: PR Checks

on:
  pull_request:
    branches: [develop, main]

jobs:
  analyze:
    name: Static Analysis & Tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.22.x'
          channel: 'stable'
          cache: true

      - name: Install dependencies
        run: flutter pub get

      - name: Verify formatting
        run: dart format --output=none --set-exit-if-changed .

      - name: Analyze code
        run: flutter analyze --fatal-infos

      - name: Security audit
        run: dart pub audit

      - name: Run unit tests
        run: flutter test --coverage --reporter=github

      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v4
        with:
          files: coverage/lcov.info
          fail_ci_if_error: true
          threshold: 80%   # Fail if coverage drops below 80%

  firestore_rules:
    name: Firestore Security Rules Tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20' }
      - run: npm ci
        working-directory: backend
      - name: Run Firestore rules tests
        run: npx firebase emulators:exec --only firestore "npm test"
        working-directory: backend
        env:
          FIREBASE_PROJECT: uae-trip-planner-dev

  api_tests:
    name: Backend API Tests
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: uae_planner_test
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        ports: ['5432:5432']
        options: --health-cmd pg_isready
      redis:
        image: redis:7
        ports: ['6379:6379']
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20' }
      - run: npm ci && npm run db:migrate:test && npm test
        working-directory: backend
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/uae_planner_test
          REDIS_URL: redis://localhost:6379
          JWT_SECRET: test-secret-not-real
```

### 3.3 Staging Deploy Workflow

```yaml
# .github/workflows/staging_deploy.yml
name: Deploy to Staging

on:
  push:
    branches: [develop]

jobs:
  deploy_api:
    name: Deploy API to ECS Staging
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id:     ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: eu-central-1

      - name: Build and push Docker image
        run: |
          IMAGE_TAG=${{ github.sha }}
          docker build -t $ECR_REGISTRY/uae-planner-api:$IMAGE_TAG ./backend
          docker push $ECR_REGISTRY/uae-planner-api:$IMAGE_TAG
          echo "IMAGE=$ECR_REGISTRY/uae-planner-api:$IMAGE_TAG" >> $GITHUB_ENV
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}

      - name: Deploy to ECS
        run: |
          aws ecs update-service \
            --cluster uae-planner-staging \
            --service api \
            --force-new-deployment \
            --region eu-central-1

  deploy_flutter_staging:
    name: Build & Distribute Flutter App (Staging)
    runs-on: macos-14
    needs: deploy_api
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with: { flutter-version: '3.22.x', cache: true }

      - name: Decode signing files
        run: |
          echo "${{ secrets.ANDROID_KEYSTORE_BASE64 }}" | base64 -d > android/app/keystore.jks
          echo "${{ secrets.IOS_P12_BASE64 }}" | base64 -d > ios/certs/dist.p12

      - name: Build Android APK (staging)
        run: |
          flutter build apk \
            --flavor staging -t lib/main_staging.dart \
            --dart-define=FLAVOR=staging

      - name: Build iOS IPA (staging)
        run: |
          flutter build ipa \
            --flavor staging -t lib/main_staging.dart \
            --export-options-plist ios/ExportOptionsStaging.plist

      - name: Distribute via Firebase App Distribution
        uses: wzieba/Firebase-Distribution-Github-Action@v1
        with:
          appId:       ${{ secrets.FIREBASE_ANDROID_APP_ID_STAGING }}
          serviceCredentialsFileContent: ${{ secrets.FIREBASE_SERVICE_ACCOUNT }}
          groups:      qa-team, internal-testers
          file:        build/app/outputs/flutter-apk/app-staging-release.apk
          releaseNotes: |
            Branch: ${{ github.ref_name }}
            Commit: ${{ github.sha }}
            ${{ github.event.head_commit.message }}
```

### 3.4 Production Release Workflow

```yaml
# .github/workflows/prod_release.yml
name: Production Release

on:
  push:
    tags: ['v[0-9]+.[0-9]+.[0-9]+']   # Only on semantic version tags

jobs:
  approval_gate:
    name: Manual Approval Required
    runs-on: ubuntu-latest
    environment: production   # Requires reviewer approval in GitHub environments
    steps:
      - run: echo "Approved for production release"

  deploy_api_prod:
    name: Deploy API to ECS Production
    runs-on: ubuntu-latest
    needs: approval_gate
    environment: production
    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id:     ${{ secrets.AWS_PROD_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_PROD_SECRET_ACCESS_KEY }}
          aws-region: eu-central-1

      - name: Blue/Green deploy to ECS
        run: |
          # CodeDeploy handles blue/green switch
          aws deploy create-deployment \
            --application-name uae-planner-api \
            --deployment-group-name prod \
            --revision revisionType=S3,...

  release_android:
    name: Release to Google Play
    runs-on: ubuntu-latest
    needs: deploy_api_prod
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with: { flutter-version: '3.22.x', cache: true }

      - name: Build App Bundle
        run: |
          BUILD_NUMBER=$(git rev-list --count HEAD)
          flutter build appbundle \
            --flavor prod -t lib/main.dart \
            --obfuscate \
            --split-debug-info=build/debug_info/android \
            --build-number=$BUILD_NUMBER \
            --dart-define=FLAVOR=prod

      - name: Upload to Play Store (internal track)
        uses: r0adkll/upload-google-play@v1
        with:
          serviceAccountJsonPlainText: ${{ secrets.GOOGLE_PLAY_SERVICE_ACCOUNT }}
          packageName: com.uaetripplanner.app
          releaseFiles: build/app/outputs/bundle/prodRelease/app-prod-release.aab
          track: internal          # internal → alpha → beta → production (staged rollout)
          status: completed
          mappingFile: build/app/outputs/mapping/prodRelease/mapping.txt

  release_ios:
    name: Release to App Store
    runs-on: macos-14
    needs: deploy_api_prod
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with: { flutter-version: '3.22.x', cache: true }

      - name: Build IPA
        run: |
          BUILD_NUMBER=$(git rev-list --count HEAD)
          flutter build ipa \
            --flavor prod -t lib/main.dart \
            --obfuscate \
            --split-debug-info=build/debug_info/ios \
            --build-number=$BUILD_NUMBER \
            --export-options-plist ios/ExportOptionsProd.plist

      - name: Upload to TestFlight
        run: |
          xcrun altool --upload-app \
            --type ios \
            --file build/ios/ipa/UAE\ Trip\ Planner.ipa \
            --apiKey ${{ secrets.APP_STORE_API_KEY }} \
            --apiIssuer ${{ secrets.APP_STORE_ISSUER_ID }}
```

---

## 4. Backend Infrastructure (AWS)

### 4.1 Production Infrastructure

```
AWS Region: eu-central-1 (Frankfurt) — primary
AWS Region: me-central-1 (UAE) — future data residency upgrade

┌────────────────────────────────────────────────────────────────┐
│  CloudFront CDN (static assets + API response caching)         │
└──────────────────────────┬─────────────────────────────────────┘
                           │
┌──────────────────────────▼─────────────────────────────────────┐
│  AWS API Gateway v2 (HTTP)                                      │
│  ├── WAF + Shield Standard                                      │
│  ├── Rate limiting                                              │
│  └── JWT authorizer (Lambda)                                    │
└──────────────────────────┬─────────────────────────────────────┘
                           │
┌──────────────────────────▼─────────────────────────────────────┐
│  ECS Fargate Cluster (auto-scaling)                             │
│  ├── API Service (Node.js)   target: 2–10 tasks                 │
│  │   CPU: 0.5 vCPU / Memory: 1GB per task                      │
│  ├── AI Service (Node.js)    target: 1–5 tasks                  │
│  │   CPU: 1 vCPU / Memory: 2GB per task (Claude API calls)      │
│  └── Worker Service          target: 1–3 tasks                  │
│      (FCM notifications, PDF generation, webhooks)              │
└──────────────────────────┬─────────────────────────────────────┘
                           │
           ┌───────────────┼───────────────┐
           ▼               ▼               ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  RDS Aurora  │  │  ElastiCache │  │  S3 Buckets  │
│  PostgreSQL  │  │  Redis 7     │  │  ────────── │
│  ─────────  │  │  ─────────── │  │  Attraction  │
│  Multi-AZ   │  │  Session cache│  │  images CDN  │
│  r6g.large  │  │  Rate limits  │  │  PDF exports │
│  100GB SSD  │  │  AI responses │  │  Debug info  │
└──────────────┘  └──────────────┘  └──────────────┘
```

### 4.2 Auto-Scaling Policy

```yaml
# ECS Service Auto Scaling
API Service:
  min: 2
  max: 10
  scaleOut:
    metric: CPUUtilization
    threshold: 70%
    cooldown: 60s
  scaleIn:
    metric: CPUUtilization
    threshold: 30%
    cooldown: 300s

AI Service:
  min: 1
  max: 5
  scaleOut:
    metric: SQSQueueDepth   # queue of pending AI requests
    threshold: 10 messages
    cooldown: 30s
```

### 4.3 Blue/Green Deployment

```
Production Deployment (zero-downtime):

  Traffic: 100% → Blue (current)
     │
     │  Deploy new version to Green
     ▼
  Traffic: 100% → Blue (current)
              Green (new) — health checks running
     │
     │  Health checks pass (90s)
     ▼
  Traffic: 10% → Green (canary)
           90% → Blue
     │
     │  Monitor error rates (5 min)
     │  If error rate < 0.1% → continue
     │  If error rate > 0.5% → auto-rollback to Blue
     ▼
  Traffic: 100% → Green
  Blue decommissioned after 30 min
```

### 4.4 Database Migration Strategy

```typescript
// Drizzle ORM migrations — versioned, forward-only in production
// backend/drizzle/migrations/0001_add_itinerary_share_token.sql

ALTER TABLE itineraries ADD COLUMN share_token VARCHAR(64) UNIQUE;
CREATE INDEX idx_itineraries_share_token ON itineraries(share_token);

// Migration applied automatically on ECS task startup:
// CMD: ["node", "-e", "require('./dist/db/migrate').runMigrations()"]
// Idempotent: drizzle tracks applied migrations in __drizzle_migrations table
```

---

## 5. App Store Deployment

### 5.1 Android Play Store Release Track Strategy

```
Internal Track (team only)
      │
      │  48h — QA sign-off
      ▼
Closed Testing / Alpha (50 beta users)
      │
      │  72h — no P1/P2 issues
      ▼
Open Testing / Beta (1,000 users)
      │
      │  1 week — metrics stable
      ▼
Production — Staged Rollout
      ├── 10% of users (Day 1)
      ├── 25% (Day 3, if crash-free sessions >99.5%)
      ├── 50% (Day 5)
      └── 100% (Day 7)
```

### 5.2 iOS App Store Release Strategy

```
TestFlight Internal (team)
      │
      │  48h — QA sign-off
      ▼
TestFlight External Beta (up to 10,000 testers)
      │
      │  5 days — no P1 issues
      ▼
App Store Review Submission
      │
      │  ~24-48h review time
      ▼
App Store — Phased Release (7 days)
      ├── Day 1:  1% of users
      ├── Day 2:  2%
      ├── Day 3:  5%
      ├── Day 4:  10%
      ├── Day 5:  20%
      ├── Day 6:  50%
      └── Day 7:  100%
```

### 5.3 App Store Metadata (ASO)

```yaml
iOS App Store:
  bundle_id: com.uaetripplanner.app
  app_name: "UAE AI Family Trip Planner"
  subtitle: "Your AI-powered UAE travel guide"
  keywords: "UAE travel,Dubai trip planner,family vacation,halal travel,Abu Dhabi"
  category: Travel
  content_rating: 4+
  supported_countries: all

Google Play Store:
  package_name: com.uaetripplanner.app
  app_name: "UAE AI Family Trip Planner"
  short_description: "Plan the perfect UAE family trip with AI"
  category: Travel & Local
  content_rating: Everyone
  target_sdk: 35 (Android 15)
  min_sdk: 31 (Android 12)
```

---

## 6. Monitoring & Observability

### 6.1 Monitoring Stack

```
Application Performance:
  ├── AWS CloudWatch — infrastructure metrics (CPU, memory, network)
  ├── Firebase Performance Monitoring — app startup, screen render, HTTP
  ├── Firebase Crashlytics — crash-free sessions, ANRs
  └── Datadog APM — distributed tracing across services

Business Metrics:
  ├── Firebase Analytics — user behaviour, funnels, retention
  ├── Mixpanel — custom event tracking, cohort analysis
  └── Custom dashboard (Grafana) — itineraries generated, bookings, revenue

Alerting (PagerDuty):
  ├── API error rate > 1% → P2 alert
  ├── API p99 latency > 3s → P2 alert
  ├── AI service timeout rate > 5% → P2 alert
  ├── Crash-free session rate < 99% → P1 alert
  ├── Payment failure rate > 2% → P1 alert
  └── Database CPU > 80% → P2 alert
```

### 6.2 Structured Logging

```typescript
// Every API request logs a structured record
logger.info({
  event: 'api_request',
  method: req.method,
  path: req.path,
  status: res.statusCode,
  durationMs: Date.now() - start,
  userId: req.user?.uid ?? 'anonymous',
  tier: req.user?.claims?.tier ?? 'anonymous',
  traceId: req.headers['x-trace-id'],
  // Never log: passwords, tokens, card data, full PII
});

// AI-specific logging
logger.info({
  event: 'ai_generation',
  model: 'claude-sonnet-4-6',
  inputTokens: usage.input_tokens,
  outputTokens: usage.output_tokens,
  durationMs: elapsed,
  emirate: profile.primaryEmirate,
  tripDays: profile.dateRange.days,
  userId: uid,   // hashed in prod logs: sha256(uid)
});
```

### 6.3 Health Check Endpoints

```typescript
// GET /health  — load balancer health check (no auth)
app.get('/health', (_, res) => res.json({ status: 'ok', timestamp: new Date() }));

// GET /health/deep  — full dependency check (internal only)
app.get('/health/deep', internalOnly, async (_, res) => {
  const [dbOk, redisOk, claudeOk] = await Promise.allSettled([
    db.execute(sql`SELECT 1`),
    redis.ping(),
    anthropic.messages.create({ model: 'claude-haiku-4-5-20251001', max_tokens: 1,
      messages: [{ role: 'user', content: 'ping' }] }),
  ]);

  const status = {
    database: dbOk.status === 'fulfilled' ? 'ok' : 'degraded',
    cache:    redisOk.status === 'fulfilled' ? 'ok' : 'degraded',
    ai:       claudeOk.status === 'fulfilled' ? 'ok' : 'degraded',
  };

  const allOk = Object.values(status).every(s => s === 'ok');
  res.status(allOk ? 200 : 503).json(status);
});
```

---

## 7. Disaster Recovery

| Scenario | RTO | RPO | Recovery Action |
|---|---|---|---|
| Single ECS task failure | 30 sec | 0 | ECS auto-replaces task |
| Full AZ outage | 2 min | 0 | ECS shifts to remaining AZs |
| Database primary failure | 1 min | <30 sec | Aurora auto-failover to read replica |
| Full region outage | 30 min | 15 min | DNS failover to dr-region (manual) |
| App Store rollback needed | 2 hours | — | Emergency release bypassing staged rollout |
| API emergency rollback | 5 min | — | ECS re-deploy previous task definition |

### Backup Policy

```
PostgreSQL (Aurora):
  ├── Automated backups: every 5 min (point-in-time recovery)
  ├── Daily snapshots: retained 30 days
  └── Cross-region snapshot copy: eu-west-1 (Ireland)

Firestore:
  ├── Daily export to GCS: retained 30 days
  └── Point-in-time recovery: 7 days (Firestore native)

S3 (attraction images, PDFs):
  └── Versioning enabled + lifecycle: 90 days → Glacier
```

---

## 8. Launch Readiness Checklist

```
Infrastructure
  ✅ ECS cluster deployed and load-tested (1,000 concurrent users)
  ✅ Database connection pooling configured (PgBouncer)
  ✅ Redis cluster in place
  ✅ CloudFront CDN configured for static assets
  ✅ WAF rules active
  ✅ SSL certificates valid (ACM)
  ✅ Domain DNS configured

Backend
  ✅ All API endpoints tested against staging
  ✅ Rate limiting verified
  ✅ Stripe webhooks configured and verified
  ✅ FCM push notifications tested on physical devices
  ✅ Firebase Security Rules tests passing (100%)
  ✅ GDPR data deletion endpoint verified

Mobile App
  ✅ iOS build passes App Store review requirements
  ✅ Android build passes Play Store policy checks
  ✅ Crash-free rate > 99.5% in beta (100+ testers)
  ✅ Accessibility audit passed (WCAG 2.1 AA)
  ✅ Arabic RTL layout verified on real devices
  ✅ Offline mode verified (flight-mode testing)
  ✅ Performance: itinerary generation < 10s on 4G

Security
  ✅ OWASP Mobile Top 10 audit passed
  ✅ Penetration test completed (no HIGH/CRITICAL open)
  ✅ Certificate pinning active in prod builds
  ✅ Secrets manager — no hardcoded secrets in codebase
  ✅ PCI-DSS SAQ-A completed (Stripe handles card data)

Business
  ✅ App Store listing approved (screenshots, metadata, privacy policy)
  ✅ Privacy policy live at uaetripplanner.com/privacy
  ✅ Terms of service live at uaetripplanner.com/terms
  ✅ UAE attraction data: 500+ venues verified
  ✅ Restaurant data: 300+ venues with halal status verified
  ✅ Support email/chat configured
  ✅ Monitoring dashboards configured (Grafana + Firebase)
  ✅ On-call rotation set up (PagerDuty)
```
