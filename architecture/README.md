# Architecture Documentation
## UAE AI Family Trip Planner

**Version:** 1.0 | **Date:** June 2026 | **Stack:** Flutter · Node.js · Firebase · AWS · Claude API

---

## Documents

| # | Document | Description |
|---|---|---|
| 01 | [Flutter Clean Architecture](01-flutter-clean-architecture.md) | Layer definitions, use case catalogue, entity design, DI wiring, error hierarchy |
| 02 | [Folder Structure](02-folder-structure.md) | Full `lib/` tree, feature module layout, internal packages, pubspec dependencies |
| 03 | [Riverpod State Management](03-riverpod-state-management.md) | Provider taxonomy, all notifiers (auth, itinerary, chat streaming, prayer, booking), scoping rules |
| 04 | [Firebase Integration](04-firebase-integration.md) | Auth, Firestore schema + rules, Storage, FCM, Remote Config, App Check, Analytics |
| 05 | [API Architecture](05-api-architecture.md) | REST + SSE endpoints, Claude tool-use backend, Retrofit client, caching, rate limits |
| 06 | [Security Design](06-security-design.md) | Token security, cert pinning, encryption, GDPR/PDPL, OWASP Mobile Top 10, PCI-DSS |
| 07 | [Deployment Strategy](07-deployment-strategy.md) | Flavors, CI/CD (GitHub Actions), ECS blue/green, Play Store + App Store release tracks |

---

## Architecture at a Glance

```
Flutter App (Clean Architecture)
│
├── Presentation     Riverpod AsyncNotifier / StreamNotifier
│   └── Pages + Widgets
│
├── Domain           Pure Dart — zero external dependencies
│   ├── Entities     Itinerary, Attraction, TripProfile, PrayerTimes...
│   ├── Use Cases    GenerateItinerary, SendChatMessage, PurchaseTicket...
│   └── Repositories (abstract interfaces)
│
└── Data             Implements repositories
    ├── Remote       Dio + Retrofit → REST API / SSE stream
    ├── Firebase     Firestore, Auth, Storage, FCM
    └── Local        Hive (AES-256) + FlutterSecureStorage

Backend (Node.js on AWS ECS Fargate)
│
├── API Gateway      Rate limiting · JWT validation · WAF
├── AI Service       Claude API (claude-sonnet-4-6) · Tool use · SSE streaming
├── Content Service  PostgreSQL (attractions, restaurants) + Redis cache
├── Booking Service  Stripe + GetYourGuide APIs
└── Worker Service   FCM push · PDF export · Stripe webhooks

Infrastructure
├── AWS ECS Fargate  Auto-scaling · Blue/Green deploy · Multi-AZ
├── Aurora PostgreSQL Multi-AZ · 5-min PITR
├── ElastiCache Redis Session cache · Rate limit counters
├── Firebase         Auth · Firestore · Storage · Analytics · Crashlytics
└── GitHub Actions   PR checks → Staging → Prod (manual approval gate)
```

---

## Key Design Decisions

| Decision | Choice | Rationale |
|---|---|---|
| State management | Riverpod 2.x + code-gen | Type-safe, testable, scales to large team |
| Cross-platform | Flutter (single codebase) | iOS + Android from one repo; Arabic RTL support |
| AI provider | Claude API (claude-sonnet-4-6) | Best-in-class instruction following; tool use for DB grounding |
| Local storage | Hive + AES-256 | Offline-first; fast; encrypted at rest |
| Auth | Firebase Auth + short-lived JWT | Industry standard; Google + Apple login required for stores |
| Payments | Stripe (client-side tokenisation) | PCI-DSS compliance without touching card data |
| Deployment | AWS ECS Fargate | Serverless containers; no cluster management |
| Error handling | `Either<Failure, T>` (fpdart) | Typed errors; no unhandled exceptions |
