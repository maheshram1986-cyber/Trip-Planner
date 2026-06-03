# API Architecture
## UAE AI Family Trip Planner — Enterprise Architecture

**Version:** 1.0 | **Date:** June 2026

---

## 1. API Architecture Overview

```
Mobile App (Flutter)
      │
      │  HTTPS / TLS 1.3
      ▼
┌─────────────────────────────────────────────┐
│         API Gateway (AWS API Gateway v2)     │
│         ├── Rate limiting                    │
│         ├── JWT validation                   │
│         ├── Request logging                  │
│         └── WAF integration                  │
└──────────────┬──────────────────────────────┘
               │
    ┌──────────┼──────────────┬──────────────────┐
    ▼          ▼              ▼                  ▼
┌───────┐ ┌────────┐  ┌────────────┐  ┌──────────────┐
│  AI   │ │Content │  │  Booking   │  │    User      │
│Service│ │Service │  │  Service   │  │   Service    │
│(Node) │ │(Node)  │  │  (Node)    │  │   (Node)     │
└───┬───┘ └───┬────┘  └─────┬──────┘  └──────┬───────┘
    │         │             │                 │
    ▼         ▼             ▼                 ▼
Claude    PostgreSQL     Stripe +         Firebase
  API    + Redis Cache   GetYourGuide       Auth +
(Anthropic)              + Viator          Firestore
```

---

## 2. API Design Principles

| Principle | Implementation |
|---|---|
| **REST + SSE** | REST for CRUD; Server-Sent Events for AI streaming responses |
| **Versioning** | URL path versioning: `/v1/`, `/v2/` |
| **Auth** | Firebase ID Token (JWT) in `Authorization: Bearer <token>` |
| **Idempotency** | `Idempotency-Key` header on POST/PUT mutation endpoints |
| **Pagination** | Cursor-based (`?cursor=<token>&limit=20`) |
| **Error format** | RFC 7807 Problem Details JSON |
| **Rate limiting** | Per-user, per-tier (free: 60 req/min; premium: 300 req/min) |

---

## 3. Base URL Structure

```
Production:  https://api.uaetripplanner.com/v1
Staging:     https://api-staging.uaetripplanner.com/v1
Development: http://localhost:3000/v1
```

---

## 4. Authentication Flow

```
Client                     API Gateway              Firebase Auth
  │                             │                        │
  │──── POST /auth/verify ─────►│                        │
  │     {firebaseIdToken}       │───── verifyIdToken ───►│
  │                             │◄──── {uid, claims} ────│
  │                             │                        │
  │     Issue short-lived JWT   │                        │
  │◄─── {accessToken (15m),     │                        │
  │      refreshToken (30d)} ───│                        │
  │                             │                        │
  │──── GET /itineraries ───────►│                        │
  │     Authorization: Bearer   │  validate JWT locally  │
  │     <accessToken>           │  (no Firebase round-trip)│
```

```dart
// Dio interceptor — auto-attach + refresh token
class AuthInterceptor extends Interceptor {
  final SecureStorageService _storage;
  final Dio _dio;

  @override
  Future<void> onRequest(
    RequestOptions options,
    RequestInterceptorHandler handler,
  ) async {
    final token = await _storage.read(StorageKeys.accessToken);
    if (token != null) {
      options.headers['Authorization'] = 'Bearer $token';
    }
    handler.next(options);
  }

  @override
  Future<void> onError(
    DioException err,
    ErrorInterceptorHandler handler,
  ) async {
    if (err.response?.statusCode == 401) {
      // Attempt token refresh once
      final refreshed = await _refreshToken();
      if (refreshed) {
        final opts = err.requestOptions;
        final token = await _storage.read(StorageKeys.accessToken);
        opts.headers['Authorization'] = 'Bearer $token';
        final response = await _dio.fetch(opts);
        return handler.resolve(response);
      }
    }
    handler.next(err);
  }
}
```

---

## 5. API Endpoint Catalogue

### 5.1 AI Planner Endpoints

#### `POST /v1/itineraries/generate`
Generate a new AI itinerary.

**Request:**
```json
{
  "profile": {
    "dateRange": { "start": "2026-12-20", "end": "2026-12-30" },
    "group": {
      "adults": [{ "age": 38 }, { "age": 41 }],
      "children": [{ "age": 5 }, { "age": 9 }, { "age": 13 }]
    },
    "interests": ["family_fun", "culture", "beaches"],
    "budgetTier": "mid_range",
    "dietary": "halal",
    "primaryEmirate": "dubai"
  }
}
```

**Response:** `201 Created`
```json
{
  "itineraryId": "itin_abc123",
  "title": "10 Days UAE Family Adventure",
  "days": [
    {
      "date": "2026-12-20",
      "dayNumber": 1,
      "theme": "Dubai Arrival & Marina",
      "activities": [
        {
          "id": "act_001",
          "attractionId": "attr_dubai_marina_walk",
          "name": "Dubai Marina Walk",
          "startTime": "18:00",
          "endTime": "20:00",
          "estimatedCostAed": { "adult": 0, "child": 0 },
          "notes": "Great evening walk, cooler after sunset",
          "minAge": null,
          "indoor": false
        }
      ],
      "dining": {
        "restaurantId": "rest_pier7",
        "name": "Pier 7",
        "mealType": "dinner",
        "halalVerified": true
      },
      "prayerBreaks": [
        { "prayer": "maghrib", "time": "17:42", "nearbyMosque": "Al Rahim Mosque" }
      ],
      "weatherNote": "Clear, 24°C — perfect for evening outdoors"
    }
  ],
  "estimatedTotalAed": 8500,
  "generatedAt": "2026-06-03T10:00:00Z"
}
```

---

#### `POST /v1/itineraries/{id}/chat` (SSE)
Modify itinerary via natural language — streams response.

**Request:**
```json
{ "message": "Add more beach time and remove the museum on Day 4" }
```

**Response:** `200 OK`, `Content-Type: text/event-stream`
```
data: {"type":"thinking","content":"Analysing your request..."}

data: {"type":"delta","content":"I've updated Day 4. "}

data: {"type":"delta","content":"Replaced the Dubai Museum with "}

data: {"type":"delta","content":"Kite Beach — great for kids!"}

data: {"type":"itinerary_updated","itineraryId":"itin_abc123","updatedDays":["2026-12-23"]}

data: [DONE]
```

---

#### `GET /v1/itineraries/{id}`
Retrieve a saved itinerary.

#### `GET /v1/itineraries` 
List user's itineraries (`?cursor=&limit=10`).

#### `PATCH /v1/itineraries/{id}`
Update itinerary metadata (title, status).

#### `DELETE /v1/itineraries/{id}`
Soft-delete itinerary.

#### `POST /v1/itineraries/{id}/share`
Generate a shareable view-only link.

**Response:**
```json
{
  "shareUrl": "https://uaetripplanner.com/trip/share/abc123xyz",
  "expiresAt": "2027-01-15T00:00:00Z"
}
```

#### `GET /v1/itineraries/shared/{shareToken}` (public, no auth)
Retrieve a shared itinerary for view-only web display.

---

### 5.2 Discovery Endpoints

#### `GET /v1/attractions`
```
Query params:
  emirate=dubai
  category=theme_park,beach
  maxAge=5          ← show only attractions suitable for age 5+
  minAge=0
  indoor=true
  priceMax=200
  q=burj            ← text search
  cursor=<token>
  limit=20
```

**Response:**
```json
{
  "data": [
    {
      "id": "attr_burj_khalifa",
      "name": "Burj Khalifa Observation Deck",
      "emirate": "dubai",
      "category": "landmark",
      "photos": ["https://cdn.uaetripplanner.com/attr/burj_khalifa/hero.webp"],
      "priceAed": { "adult": 149, "child": 119, "infant": 0 },
      "minimumAge": 0,
      "indoor": true,
      "openingHours": { "mon": "09:00-23:00", ... },
      "rating": 4.8,
      "halalFriendly": true,
      "accessibilityFeatures": ["wheelchair", "elevator"],
      "lastVerifiedAt": "2026-05-28"
    }
  ],
  "nextCursor": "eyJpZCI6ImF0dHJfMDUwIn0=",
  "totalCount": 847
}
```

#### `GET /v1/attractions/{id}`
Full detail including description, tips, nearby attractions, booking availability.

#### `GET /v1/collections`
Curated collections (`?group=family&emirate=dubai`).

---

### 5.3 Dining Endpoints

#### `GET /v1/restaurants`
```
Query params:
  halal=true           ← default
  cuisine=arabic,indian
  priceRange=mid
  childFriendly=true
  lat=25.2048&lng=55.2708&radius=2000   ← metres
  ramadanOpen=true
  limit=20&cursor=
```

#### `GET /v1/restaurants/{id}`
Full detail including menu highlights, reservation link, halal certificate.

---

### 5.4 Cultural & Utility Endpoints

#### `GET /v1/prayer-times`
```
Query params: emirate=dubai&date=2026-12-20
```

**Response:**
```json
{
  "emirate": "dubai",
  "date": "2026-12-20",
  "fajr": "05:12",
  "sunrise": "06:39",
  "dhuhr": "12:13",
  "asr": "15:22",
  "maghrib": "17:42",
  "isha": "19:12",
  "source": "UAE Ministry of Tolerance",
  "hijriDate": "18 Jumada II 1448"
}
```

#### `GET /v1/weather`
```
Query params: emirate=dubai&days=7
```

#### `GET /v1/etiquette`
Returns cultural tips, dress code rules, photography rules.

#### `GET /v1/emergency-contacts`
Static list of UAE emergency numbers.

---

### 5.5 Booking Endpoints

#### `GET /v1/bookings/availability`
```
Query params: attractionId=attr_burj_khalifa&date=2026-12-22
```

**Response:**
```json
{
  "attractionId": "attr_burj_khalifa",
  "date": "2026-12-22",
  "slots": [
    { "time": "10:00", "available": true, "priceAed": { "adult": 149, "child": 119 } },
    { "time": "12:00", "available": false },
    { "time": "14:00", "available": true, "priceAed": { "adult": 149, "child": 119 } }
  ]
}
```

#### `POST /v1/bookings/checkout`
Create Stripe PaymentIntent and hold tickets.

**Request:**
```json
{
  "attractionId": "attr_burj_khalifa",
  "date": "2026-12-22",
  "time": "10:00",
  "tickets": { "adult": 2, "child": 3 },
  "idempotencyKey": "uuid-v4-client-generated"
}
```

**Response:**
```json
{
  "checkoutId": "co_abc123",
  "stripeClientSecret": "pi_xxx_secret_yyy",
  "amountAed": 655,
  "expiresAt": "2026-06-03T10:15:00Z"
}
```

#### `POST /v1/bookings/confirm`
Called after Stripe payment succeeds client-side.

#### `GET /v1/bookings`
User's booking history with QR code URLs.

#### `DELETE /v1/bookings/{id}`
Cancel a booking (if cancellation policy allows).

---

## 6. Error Response Format (RFC 7807)

```json
{
  "type": "https://api.uaetripplanner.com/errors/validation-error",
  "title": "Validation Error",
  "status": 422,
  "detail": "The 'dateRange.start' must be a future date.",
  "instance": "/v1/itineraries/generate",
  "errors": [
    {
      "field": "profile.dateRange.start",
      "code": "PAST_DATE",
      "message": "Start date must be today or in the future"
    }
  ],
  "traceId": "trace-abc123"
}
```

**Error Code Catalogue:**

| HTTP Status | Error Type | Code |
|---|---|---|
| 400 | Bad request payload | `INVALID_REQUEST` |
| 401 | Missing/expired token | `UNAUTHORIZED` |
| 403 | Insufficient tier | `FORBIDDEN` |
| 404 | Resource not found | `NOT_FOUND` |
| 409 | Duplicate idempotency key | `CONFLICT` |
| 422 | Validation failure | `VALIDATION_ERROR` |
| 429 | Rate limit exceeded | `RATE_LIMITED` |
| 503 | AI service unavailable | `AI_SERVICE_UNAVAILABLE` |
| 500 | Unexpected server error | `INTERNAL_ERROR` |

---

## 7. AI Service — Claude API Integration

```typescript
// Node.js backend — AI service
import Anthropic from '@anthropic-ai/sdk';

const client = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY });

// Tools the AI can call to look up verified data
const tools: Anthropic.Tool[] = [
  {
    name: 'query_attractions',
    description: 'Search the verified UAE attraction database',
    input_schema: {
      type: 'object' as const,
      properties: {
        emirate:    { type: 'string', enum: ['dubai','abu_dhabi','sharjah','rak','fujairah','ajman','uaq'] },
        category:   { type: 'string' },
        minAge:     { type: 'number' },
        maxAge:     { type: 'number' },
        indoor:     { type: 'boolean' },
        priceMax:   { type: 'number' },
        limit:      { type: 'number' },
      },
      required: [],
    },
  },
  {
    name: 'query_restaurants',
    description: 'Search the verified halal-aware UAE restaurant database',
    input_schema: {
      type: 'object' as const,
      properties: {
        emirate:      { type: 'string' },
        cuisine:      { type: 'string' },
        halalOnly:    { type: 'boolean' },
        childFriendly:{ type: 'boolean' },
        priceRange:   { type: 'string', enum: ['budget','mid','luxury'] },
      },
      required: [],
    },
  },
  {
    name: 'get_prayer_times',
    description: 'Get official UAE prayer times for a given emirate and date',
    input_schema: {
      type: 'object' as const,
      properties: {
        emirate: { type: 'string' },
        date:    { type: 'string', description: 'ISO date YYYY-MM-DD' },
      },
      required: ['emirate', 'date'],
    },
  },
  {
    name: 'get_weather_forecast',
    description: 'Get weather forecast for itinerary planning',
    input_schema: {
      type: 'object' as const,
      properties: {
        emirate:   { type: 'string' },
        dateRange: { type: 'object', properties: { start: { type: 'string' }, end: { type: 'string' } } },
      },
      required: ['emirate', 'dateRange'],
    },
  },
];

// System prompt — UAE-specific grounding
const SYSTEM_PROMPT = `You are an expert UAE travel planner for families and tourists.

CRITICAL RULES:
- NEVER invent attraction names, addresses, prices, or opening hours. 
  ALWAYS use the query_attractions tool to get verified data.
- NEVER invent restaurant names or claim halal status without querying query_restaurants.
- ALWAYS call get_prayer_times for each day and schedule breaks around Dhuhr and Asr.
- In summer months (May–September), schedule outdoor activities ONLY before 10am or after 5pm.
- Enforce minimum age requirements for all attractions — never suggest an activity
  if any child in the group is below the minimum age.
- Default all restaurant suggestions to halal unless the user explicitly requests otherwise.
- All costs must be in AED.
- Be culturally sensitive: remind users about dress codes at mosques and cultural sites.`;

// SSE streaming endpoint
export async function generateItinerary(req: Request, res: Response) {
  res.setHeader('Content-Type', 'text/event-stream');
  res.setHeader('Cache-Control', 'no-cache');
  res.setHeader('Connection', 'keep-alive');

  const { profile } = req.body;

  const stream = await client.messages.stream({
    model: 'claude-sonnet-4-6',
    max_tokens: 8192,
    system: SYSTEM_PROMPT,
    tools,
    messages: [{ role: 'user', content: buildItineraryPrompt(profile) }],
  });

  for await (const event of stream) {
    if (event.type === 'content_block_delta' && event.delta.type === 'text_delta') {
      res.write(`data: ${JSON.stringify({ type: 'delta', content: event.delta.text })}\n\n`);
    }
    if (event.type === 'content_block_start' && event.content_block.type === 'tool_use') {
      res.write(`data: ${JSON.stringify({ type: 'thinking', content: `Looking up ${event.content_block.name}...` })}\n\n`);
    }
  }

  const finalMessage = await stream.finalMessage();
  const itinerary = parseAndSaveItinerary(finalMessage, profile, req.user.uid);
  res.write(`data: ${JSON.stringify({ type: 'itinerary_complete', itineraryId: itinerary.id })}\n\n`);
  res.write('data: [DONE]\n\n');
  res.end();
}
```

---

## 8. Retrofit API Client (Flutter)

```dart
// Auto-generated Dio client using Retrofit
@RestApi(baseUrl: '')   // baseUrl injected via Dio BaseOptions
abstract class TripPlannerApiClient {
  factory TripPlannerApiClient(Dio dio) = _TripPlannerApiClient;

  // ── Itineraries ──────────────────────────────────────────────────
  @POST('/v1/itineraries/generate')
  Future<ItineraryResponse> generateItinerary(
    @Body() GenerateItineraryRequest body,
    @Header('Idempotency-Key') String idempotencyKey,
  );

  @GET('/v1/itineraries/{id}')
  Future<ItineraryResponse> getItinerary(@Path('id') String id);

  @GET('/v1/itineraries')
  Future<PaginatedResponse<ItineraryResponse>> listItineraries(
    @Query('cursor') String? cursor,
    @Query('limit') int limit,
  );

  @PATCH('/v1/itineraries/{id}')
  Future<ItineraryResponse> patchItinerary(
    @Path('id') String id,
    @Body() Map<String, dynamic> patch,
  );

  @DELETE('/v1/itineraries/{id}')
  Future<void> deleteItinerary(@Path('id') String id);

  @POST('/v1/itineraries/{id}/share')
  Future<ShareLinkResponse> shareItinerary(@Path('id') String id);

  // ── Discovery ────────────────────────────────────────────────────
  @GET('/v1/attractions')
  Future<PaginatedResponse<AttractionResponse>> searchAttractions(
    @Queries() Map<String, dynamic> filters,
  );

  @GET('/v1/attractions/{id}')
  Future<AttractionDetailResponse> getAttraction(@Path('id') String id);

  @GET('/v1/collections')
  Future<List<CollectionResponse>> getCollections(
    @Query('group') String? group,
    @Query('emirate') String? emirate,
  );

  // ── Dining ───────────────────────────────────────────────────────
  @GET('/v1/restaurants')
  Future<PaginatedResponse<RestaurantResponse>> searchRestaurants(
    @Queries() Map<String, dynamic> filters,
  );

  // ── Cultural ─────────────────────────────────────────────────────
  @GET('/v1/prayer-times')
  Future<PrayerTimesResponse> getPrayerTimes(
    @Query('emirate') String emirate,
    @Query('date') String date,
  );

  @GET('/v1/weather')
  Future<WeatherForecastResponse> getWeather(
    @Query('emirate') String emirate,
    @Query('days') int days,
  );

  // ── Booking ──────────────────────────────────────────────────────
  @GET('/v1/bookings/availability')
  Future<AvailabilityResponse> getAvailability(
    @Query('attractionId') String attractionId,
    @Query('date') String date,
  );

  @POST('/v1/bookings/checkout')
  Future<CheckoutResponse> createCheckout(
    @Body() CheckoutRequest body,
    @Header('Idempotency-Key') String idempotencyKey,
  );

  @GET('/v1/bookings')
  Future<PaginatedResponse<BookingResponse>> getUserBookings(
    @Query('cursor') String? cursor,
  );
}
```

---

## 9. Caching Strategy

| Data | Cache Location | TTL | Invalidation |
|---|---|---|---|
| Attraction list (filtered) | Hive (local) | 24 hours | On app foreground + weekly backend push |
| Attraction detail | Hive | 48 hours | On explicit refresh |
| Restaurant list | Hive | 12 hours | On app foreground |
| Prayer times | Hive | 24 hours (per day) | Midnight auto-refresh |
| Weather forecast | Memory (Riverpod) | 3 hours | On app foreground |
| Saved itinerary | Hive + Firestore | Indefinite | On any modification |
| User profile | Hive + Firestore | Indefinite | On any update |
| Auth token | SecureStorage | 15 min (access), 30d (refresh) | On expiry / sign-out |

---

## 10. Rate Limiting

| Tier | Requests/min | AI generations/day | Chat messages/day |
|---|---|---|---|
| Anonymous | 20 | 1 | 10 |
| Free (registered) | 60 | 3 | 30 |
| Explorer | 200 | 10 | 100 |
| Family | 300 | 20 | 200 |

Rate limit headers returned on every response:
```
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 45
X-RateLimit-Reset: 1717401600
```
