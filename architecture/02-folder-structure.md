# Folder Structure
## UAE AI Family Trip Planner — Enterprise Flutter Project

**Version:** 1.0 | **Date:** June 2026

---

## 1. Top-Level Project Structure

```
uae_trip_planner/
├── android/                          # Android native project
├── ios/                              # iOS native project
├── web/                              # Web (share links / read-only companion)
├── lib/                              # All Dart source code
│   ├── main.dart                     # Entry point — minimal bootstrap
│   ├── app.dart                      # Root MaterialApp + ProviderScope
│   ├── core/                         # Shared infrastructure (non-feature)
│   ├── features/                     # Feature modules (bounded contexts)
│   └── l10n/                         # Localisation ARB files
├── test/                             # All tests (mirrors lib/ structure)
├── integration_test/                 # End-to-end integration tests
├── assets/                           # Static assets
├── packages/                         # Internal shared packages (monorepo)
├── docs/                             # Product documentation
├── architecture/                     # Architecture documents (this folder)
├── scripts/                          # CI/CD and automation scripts
├── analysis_options.yaml             # Lint rules (very strict)
├── pubspec.yaml
└── melos.yaml                        # Monorepo workspace config
```

---

## 2. lib/ — Complete Breakdown

### 2.1 core/ — Shared Infrastructure

```
lib/core/
├── config/
│   ├── app_config.dart               # Env-specific config (baseUrl, apiKeys via --dart-define)
│   ├── app_constants.dart            # App-wide constants
│   └── flavor_config.dart            # dev / staging / prod flavors
│
├── di/
│   └── providers.dart                # Core infrastructure Riverpod providers
│
├── error/
│   ├── failures.dart                 # Sealed Failure hierarchy
│   ├── exceptions.dart               # Raw exception types (data layer only)
│   └── error_handler.dart            # Global error → Failure mapper
│
├── network/
│   ├── dio_client.dart               # Dio setup + interceptors
│   ├── network_info.dart             # Connectivity checker
│   ├── interceptors/
│   │   ├── auth_interceptor.dart     # Attaches Bearer token
│   │   ├── retry_interceptor.dart    # Exponential backoff retry
│   │   ├── cache_interceptor.dart    # HTTP cache headers
│   │   └── logging_interceptor.dart  # Request/response logging (debug only)
│   └── api_endpoints.dart            # All endpoint constants
│
├── storage/
│   ├── hive_service.dart             # Hive initialisation + box registration
│   ├── secure_storage.dart           # flutter_secure_storage wrapper
│   └── shared_preferences_service.dart
│
├── navigation/
│   ├── app_router.dart               # GoRouter configuration
│   ├── app_routes.dart               # Route name constants
│   ├── route_guards.dart             # Auth guards, onboarding guards
│   └── deep_link_handler.dart        # Deep link parsing and routing
│
├── theme/
│   ├── app_theme.dart                # MaterialTheme light + dark
│   ├── app_colors.dart               # Design token colors
│   ├── app_text_styles.dart          # Typography scale
│   ├── app_spacing.dart              # Spacing system (4pt grid)
│   ├── app_shadows.dart              # Elevation shadows
│   └── app_theme_rtl.dart            # RTL-specific overrides (Arabic)
│
├── l10n/
│   ├── l10n.dart                     # Re-export of generated localizations
│   └── app_localizations_extension.dart # context.l10n extension
│
├── utils/
│   ├── date_time_utils.dart          # UAE timezone handling (Gulf Standard Time)
│   ├── currency_utils.dart           # AED formatting + conversion
│   ├── location_utils.dart           # UAE coordinate helpers
│   ├── image_utils.dart              # Cached image helpers
│   ├── either_extensions.dart        # Functional Either helpers
│   └── logger.dart                   # Structured logging wrapper
│
├── widgets/
│   ├── atoms/                        # Design system atoms
│   │   ├── uae_button.dart
│   │   ├── uae_text_field.dart
│   │   ├── uae_chip.dart
│   │   ├── uae_badge.dart
│   │   ├── uae_avatar.dart
│   │   └── uae_icon.dart
│   ├── molecules/                    # Composite components
│   │   ├── attraction_card.dart
│   │   ├── restaurant_card.dart
│   │   ├── day_timeline.dart
│   │   ├── prayer_time_widget.dart
│   │   ├── weather_card.dart
│   │   ├── budget_indicator.dart
│   │   └── loading_shimmer.dart
│   ├── organisms/                    # Full sections
│   │   ├── itinerary_day_card.dart
│   │   ├── filter_bottom_sheet.dart
│   │   ├── map_pins_overlay.dart
│   │   └── ai_chat_bubble.dart
│   ├── error/
│   │   ├── error_widget.dart
│   │   ├── network_error_widget.dart
│   │   └── empty_state_widget.dart
│   └── layout/
│       ├── responsive_layout.dart    # Phone / tablet layout switcher
│       ├── safe_scaffold.dart        # Scaffold + SafeArea + themed bg
│       └── scrollable_page.dart
│
└── usecase/
    ├── use_case.dart                 # Base UseCase<Type, Params> abstract class
    ├── stream_use_case.dart          # StreamUseCase abstract class
    └── no_params.dart                # NoParams singleton
```

---

### 2.2 features/ — Feature Modules

Each feature module mirrors the clean architecture layers:

```
features/<feature_name>/
├── domain/
│   ├── entities/
│   ├── repositories/           (abstract interfaces)
│   ├── usecases/
│   └── value_objects/
├── data/
│   ├── datasources/
│   │   ├── <name>_remote_data_source.dart
│   │   └── <name>_local_data_source.dart
│   ├── models/                 (DTOs with fromJson/toJson)
│   └── repositories/           (implementations)
└── presentation/
    ├── providers/              (Riverpod providers + notifiers)
    ├── pages/
    └── widgets/
```

#### Feature: planning (AI Itinerary)

```
lib/features/planning/
├── domain/
│   ├── entities/
│   │   ├── itinerary.dart
│   │   ├── itinerary_day.dart
│   │   ├── itinerary_activity.dart
│   │   ├── trip_profile.dart
│   │   ├── traveler_group.dart
│   │   └── generation_context.dart
│   ├── repositories/
│   │   ├── itinerary_repository.dart
│   │   └── ai_planner_repository.dart
│   ├── usecases/
│   │   ├── generate_itinerary_use_case.dart
│   │   ├── modify_itinerary_use_case.dart
│   │   ├── get_itinerary_use_case.dart
│   │   ├── save_itinerary_use_case.dart
│   │   ├── share_itinerary_use_case.dart
│   │   └── export_pdf_use_case.dart
│   └── value_objects/
│       ├── budget_tier.dart
│       ├── emirate.dart
│       ├── date_range.dart
│       └── interest_category.dart
├── data/
│   ├── datasources/
│   │   ├── itinerary_remote_data_source.dart
│   │   ├── itinerary_remote_data_source_impl.dart
│   │   ├── itinerary_local_data_source.dart
│   │   ├── itinerary_local_data_source_impl.dart
│   │   ├── ai_planner_remote_data_source.dart
│   │   └── ai_planner_remote_data_source_impl.dart
│   ├── models/
│   │   ├── itinerary_model.dart        (+ .g.dart generated)
│   │   ├── itinerary_day_model.dart
│   │   ├── itinerary_activity_model.dart
│   │   └── trip_profile_model.dart
│   └── repositories/
│       ├── itinerary_repository_impl.dart
│       └── ai_planner_repository_impl.dart
└── presentation/
    ├── providers/
    │   ├── itinerary_provider.dart         (AsyncNotifier)
    │   ├── trip_profile_provider.dart      (Notifier)
    │   ├── itinerary_modification_provider.dart
    │   └── planning_providers.dart         (barrel)
    ├── pages/
    │   ├── onboarding/
    │   │   ├── onboarding_page.dart
    │   │   ├── trip_dates_page.dart
    │   │   ├── traveler_setup_page.dart
    │   │   ├── interests_page.dart
    │   │   ├── budget_page.dart
    │   │   └── dietary_page.dart
    │   ├── itinerary/
    │   │   ├── itinerary_page.dart
    │   │   ├── itinerary_day_page.dart
    │   │   └── itinerary_share_page.dart
    │   └── generation/
    │       └── generating_itinerary_page.dart
    └── widgets/
        ├── itinerary_day_card.dart
        ├── activity_tile.dart
        ├── generation_animation.dart
        ├── traveler_counter.dart
        ├── interest_selector_grid.dart
        └── budget_selector.dart
```

#### Feature: discovery (Attractions & Collections)

```
lib/features/discovery/
├── domain/
│   ├── entities/
│   │   ├── attraction.dart
│   │   ├── attraction_detail.dart
│   │   ├── collection.dart
│   │   └── attraction_filter.dart
│   ├── repositories/
│   │   └── attraction_repository.dart
│   └── usecases/
│       ├── search_attractions_use_case.dart
│       ├── get_attraction_detail_use_case.dart
│       └── get_curated_collections_use_case.dart
├── data/
│   ├── datasources/
│   │   ├── attraction_remote_data_source_impl.dart
│   │   └── attraction_local_data_source_impl.dart
│   ├── models/
│   │   ├── attraction_model.dart
│   │   └── collection_model.dart
│   └── repositories/
│       └── attraction_repository_impl.dart
└── presentation/
    ├── providers/
    │   ├── attractions_provider.dart
    │   ├── attraction_detail_provider.dart
    │   └── collections_provider.dart
    ├── pages/
    │   ├── explore_page.dart
    │   ├── attraction_detail_page.dart
    │   └── collection_page.dart
    └── widgets/
        ├── attraction_card.dart
        ├── attraction_filter_bar.dart
        ├── collection_carousel.dart
        └── attraction_map_sheet.dart
```

#### Feature: dining

```
lib/features/dining/
├── domain/
│   ├── entities/
│   │   ├── restaurant.dart
│   │   ├── restaurant_detail.dart
│   │   └── dining_filter.dart
│   ├── repositories/
│   │   └── restaurant_repository.dart
│   └── usecases/
│       ├── search_restaurants_use_case.dart
│       └── get_nearby_dining_use_case.dart
├── data/ ...
└── presentation/
    ├── providers/
    │   ├── restaurants_provider.dart
    │   └── nearby_dining_provider.dart
    ├── pages/
    │   ├── dining_page.dart
    │   └── restaurant_detail_page.dart
    └── widgets/
        ├── restaurant_card.dart
        ├── halal_badge.dart
        ├── ramadan_banner.dart
        └── dining_filter_sheet.dart
```

#### Feature: ai_chat

```
lib/features/ai_chat/
├── domain/
│   ├── entities/
│   │   ├── chat_message.dart
│   │   ├── chat_session.dart
│   │   └── chat_response.dart
│   ├── repositories/
│   │   └── chat_repository.dart
│   └── usecases/
│       ├── send_message_use_case.dart
│       └── get_chat_history_use_case.dart
├── data/ ...
└── presentation/
    ├── providers/
    │   └── chat_provider.dart          (StreamNotifier for SSE streaming)
    ├── pages/
    │   └── chat_page.dart
    └── widgets/
        ├── chat_bubble.dart
        ├── chat_input_bar.dart
        ├── typing_indicator.dart
        ├── suggestion_chips.dart       (quick prompts)
        └── streaming_text.dart         (character-by-character AI response)
```

#### Feature: cultural_compass

```
lib/features/cultural_compass/
├── domain/
│   ├── entities/
│   │   ├── prayer_times.dart
│   │   ├── dress_code_rule.dart
│   │   └── etiquette_tip.dart
│   ├── repositories/
│   │   └── cultural_repository.dart
│   └── usecases/
│       ├── get_prayer_times_use_case.dart
│       └── get_etiquette_tips_use_case.dart
├── data/ ...
└── presentation/
    ├── providers/
    │   └── prayer_times_provider.dart
    ├── pages/
    │   ├── cultural_compass_page.dart
    │   ├── dress_code_page.dart
    │   └── etiquette_page.dart
    └── widgets/
        ├── prayer_time_card.dart
        ├── dress_code_card.dart
        └── emergency_contacts_card.dart
```

#### Feature: maps_navigation

```
lib/features/maps_navigation/
├── domain/
│   ├── entities/
│   │   ├── map_point.dart
│   │   ├── route_option.dart
│   │   └── transport_mode.dart
│   ├── repositories/
│   │   └── maps_repository.dart
│   └── usecases/
│       ├── get_route_options_use_case.dart
│       └── launch_external_navigation_use_case.dart
├── data/ ...
└── presentation/
    ├── providers/
    │   └── map_provider.dart
    ├── pages/
    │   └── itinerary_map_page.dart
    └── widgets/
        ├── transport_option_tile.dart
        ├── map_stop_pin.dart
        └── route_summary_card.dart
```

#### Feature: auth

```
lib/features/auth/
├── domain/
│   ├── entities/
│   │   └── app_user.dart
│   ├── repositories/
│   │   └── auth_repository.dart
│   └── usecases/
│       ├── sign_in_google_use_case.dart
│       ├── sign_in_apple_use_case.dart
│       ├── sign_out_use_case.dart
│       └── get_current_user_use_case.dart
├── data/
│   ├── datasources/
│   │   └── firebase_auth_data_source.dart
│   ├── models/
│   │   └── user_model.dart
│   └── repositories/
│       └── auth_repository_impl.dart
└── presentation/
    ├── providers/
    │   └── auth_provider.dart          (StreamNotifier on Firebase auth stream)
    ├── pages/
    │   ├── sign_in_page.dart
    │   └── profile_page.dart
    └── widgets/
        ├── google_sign_in_button.dart
        └── apple_sign_in_button.dart
```

#### Feature: booking

```
lib/features/booking/
├── domain/
│   ├── entities/
│   │   ├── ticket.dart
│   │   ├── ticket_order.dart
│   │   ├── ticket_confirmation.dart
│   │   └── booking.dart
│   ├── repositories/
│   │   └── booking_repository.dart
│   └── usecases/
│       ├── get_ticket_availability_use_case.dart
│       ├── purchase_ticket_use_case.dart
│       └── get_user_bookings_use_case.dart
├── data/ ...
└── presentation/
    ├── providers/
    │   ├── ticket_availability_provider.dart
    │   └── bookings_provider.dart
    ├── pages/
    │   ├── booking_page.dart
    │   ├── ticket_checkout_page.dart
    │   └── my_bookings_page.dart
    └── widgets/
        ├── ticket_card.dart
        ├── booking_confirmation_sheet.dart
        └── qr_ticket_widget.dart
```

#### Feature: weather

```
lib/features/weather/
├── domain/
│   ├── entities/
│   │   ├── weather_forecast.dart
│   │   └── weather_alert.dart
│   ├── repositories/
│   │   └── weather_repository.dart
│   └── usecases/
│       └── get_weather_forecast_use_case.dart
├── data/ ...
└── presentation/
    ├── providers/
    │   └── weather_provider.dart
    └── widgets/
        ├── weather_banner.dart
        └── heat_advisory_card.dart
```

---

### 2.3 l10n/ — Localisation

```
lib/l10n/
├── app_en.arb                        # English strings
├── app_ar.arb                        # Arabic strings
├── app_hi.arb                        # Hindi (Phase 2)
└── app_ur.arb                        # Urdu (Phase 2)
```

---

## 3. packages/ — Internal Shared Packages (Monorepo)

```
packages/
├── uae_design_system/                # Standalone design system package
│   ├── lib/
│   │   ├── src/
│   │   │   ├── tokens/               # Design tokens (colors, typography, spacing)
│   │   │   ├── components/           # Fully documented widget library
│   │   │   └── themes/               # Light / dark / high-contrast themes
│   │   └── uae_design_system.dart    # Public barrel export
│   ├── test/
│   └── pubspec.yaml
│
├── uae_analytics/                    # Analytics abstraction layer
│   ├── lib/
│   │   ├── src/
│   │   │   ├── analytics_service.dart      (abstract)
│   │   │   ├── mixpanel_analytics.dart
│   │   │   ├── firebase_analytics.dart
│   │   │   └── composite_analytics.dart    (fan-out)
│   │   └── uae_analytics.dart
│   └── pubspec.yaml
│
├── uae_maps/                         # Maps abstraction layer
│   ├── lib/
│   │   ├── src/
│   │   │   ├── maps_service.dart           (abstract)
│   │   │   └── google_maps_service.dart
│   │   └── uae_maps.dart
│   └── pubspec.yaml
│
└── uae_storage/                      # Storage abstraction
    ├── lib/
    │   ├── src/
    │   │   ├── storage_service.dart        (abstract)
    │   │   ├── hive_storage_service.dart
    │   │   └── secure_storage_service.dart
    │   └── uae_storage.dart
    └── pubspec.yaml
```

---

## 4. test/ — Test Structure

```
test/
├── core/
│   ├── network/
│   ├── utils/
│   └── theme/
├── features/
│   ├── planning/
│   │   ├── domain/
│   │   │   └── usecases/
│   │   │       ├── generate_itinerary_use_case_test.dart
│   │   │       └── modify_itinerary_use_case_test.dart
│   │   ├── data/
│   │   │   ├── datasources/
│   │   │   └── repositories/
│   │   └── presentation/
│   │       └── providers/
│   ├── discovery/
│   ├── dining/
│   ├── auth/
│   └── booking/
├── helpers/
│   ├── mock_providers.dart           # Common Riverpod test overrides
│   ├── test_fixtures.dart            # Fixture factory
│   └── golden_test_helpers.dart
└── widget_test.dart
```

---

## 5. assets/ — Static Assets

```
assets/
├── images/
│   ├── onboarding/                   # Onboarding illustrations
│   ├── emirates/                     # Per-emirate hero images
│   ├── placeholders/                 # Loading placeholders
│   └── icons/                        # Custom SVG icons
├── animations/
│   ├── generating_itinerary.json     # Lottie: AI generation animation
│   ├── empty_itinerary.json          # Lottie: empty state
│   └── success_booking.json          # Lottie: booking success
├── maps/
│   └── uae_emirate_boundaries.geojson
└── data/
    ├── emirates.json                 # Static emirate metadata
    ├── cuisines.json                 # Cuisine type list
    └── emergency_contacts.json       # Static emergency numbers
```

---

## 6. pubspec.yaml — Core Dependencies

```yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_localizations:
    sdk: flutter

  # State management
  flutter_riverpod: ^2.5.1
  riverpod_annotation: ^2.3.5

  # Navigation
  go_router: ^14.2.0

  # Network
  dio: ^5.4.3
  retrofit: ^4.1.0

  # Firebase
  firebase_core: ^3.2.0
  firebase_auth: ^5.1.0
  cloud_firestore: ^5.2.0
  firebase_storage: ^12.1.0
  firebase_messaging: ^15.0.0
  firebase_analytics: ^11.1.0
  firebase_crashlytics: ^4.0.0
  firebase_remote_config: ^5.0.0

  # Local storage
  hive_flutter: ^1.1.0
  flutter_secure_storage: ^9.2.2

  # Maps
  google_maps_flutter: ^2.6.1
  geolocator: ^12.0.0

  # UI
  cached_network_image: ^3.3.1
  lottie: ^3.1.2
  shimmer: ^3.0.0
  flutter_svg: ^2.0.10+1

  # Functional programming
  fpdart: ^1.1.0                      # Either, Option, TaskEither

  # Utils
  equatable: ^2.0.5
  freezed_annotation: ^2.4.1
  json_annotation: ^4.9.0
  intl: ^0.19.0
  url_launcher: ^6.3.0
  share_plus: ^10.0.0
  connectivity_plus: ^6.0.3
  permission_handler: ^11.3.1
  local_auth: ^2.3.0
  package_info_plus: ^8.0.2

  # Payments
  stripe_flutter: ^10.1.1

  # Auth
  google_sign_in: ^6.2.1
  sign_in_with_apple: ^6.1.2

  # PDF
  pdf: ^3.11.0
  printing: ^5.13.1

  # Internal packages
  uae_design_system:
    path: packages/uae_design_system
  uae_analytics:
    path: packages/uae_analytics

dev_dependencies:
  flutter_test:
    sdk: flutter
  riverpod_generator: ^2.4.0
  build_runner: ^2.4.11
  freezed: ^2.5.2
  json_serializable: ^6.8.0
  retrofit_generator: ^8.1.0
  mocktail: ^1.0.4
  golden_toolkit: ^0.15.0
  flutter_lints: ^4.0.0
  melos: ^6.1.0
```

---

## 7. Code Generation

```bash
# Generate all annotated code (models, providers, API clients)
flutter pub run build_runner build --delete-conflicting-outputs

# Watch mode during development
flutter pub run build_runner watch

# Melos bootstrap (install all package dependencies)
melos bootstrap

# Run all tests across packages
melos run test
```

Generated files follow the pattern:
- `*.g.dart` — JSON serialisation (json_serializable)
- `*.freezed.dart` — immutable data classes (freezed)
- `*.gr.dart` — API clients (retrofit)
- `*provider.g.dart` — Riverpod code gen providers
