# MVP Scope
## UAE AI Family Trip Planner

**Version:** 1.0 | **Date:** June 2026  
**Target Launch:** Q4 2026

---

## 1. MVP Philosophy

The MVP is designed to answer one question for the user with flying colours:

> **"Help me plan a great family trip to UAE — right now."**

It does not try to be a full booking platform, a social network, or a travel guide encyclopedia. It wins on one dimension: **the best AI-powered, UAE-specific family trip planner available on mobile.**

Every MVP feature is cut from three lenses:
1. **Core loop:** Can a new user go from zero to a personalized UAE itinerary in under 5 minutes?
2. **Trust builders:** Does the app demonstrate UAE expertise (halal, prayer times, heat, age limits) within the first session?
3. **Retention hook:** Is there a reason to open the app every day of the trip?

---

## 2. MVP Feature Set

### Module 1: Onboarding & Profile (5 questions, under 2 minutes)

| Feature | Detail |
|---|---|
| Trip dates input | Start/end date picker |
| Travel party builder | # adults, # children with individual ages, # seniors |
| Interest selector | 8 UAE-specific interests: Theme Parks, Desert Adventures, Beaches, Culture & Heritage, Shopping, Food & Dining, Nature, City Sightseeing |
| Budget selector | Budget (under AED 300/day), Mid-Range (AED 300–700/day), Luxury (AED 700+/day) |
| Dietary preference | Halal (default ON), Vegetarian, Vegan, No preference |
| Auth | Sign in with Google or Apple; guest mode allowed for planning, required for saving |

**Acceptance Criteria:**
- Onboarding completes in ≤ 5 taps / 2 minutes
- Profile saved locally + to cloud on sign-in
- Returning users skip onboarding; land on saved itinerary

---

### Module 2: AI Itinerary Engine

| Feature | Detail |
|---|---|
| Day-by-day itinerary generation | Powered by Claude API; grounded in verified attraction database |
| UAE-specific intelligence | Prayer time breaks, heat-aware scheduling (outdoor before 10am / after 5pm in summer), minimum age enforcement |
| Natural language chat editing | "Add more beach days", "Remove Abu Dhabi", "We have a toddler, adjust Day 3" |
| Itinerary structure | Each day shows: morning / afternoon / evening activities + dining suggestion + estimated cost |
| One-tap alternatives | Regenerate full day or single activity slot |
| Offline access | Generated itinerary cached locally; viewable without internet |

**Acceptance Criteria:**
- Itinerary generated in ≤ 10 seconds
- All activities validated against attraction DB (no hallucinated venues)
- Chat changes reflected in itinerary within 5 seconds
- At least one dining suggestion per day marked halal-verified
- Age warnings shown inline when an activity has a minimum age above any child in party

---

### Module 3: Attraction Database

| Feature | Detail |
|---|---|
| Database size | 500+ verified attractions at launch (expand to 2,000+ by Q2) |
| Data per attraction | Name, description, photos (min 3), opening hours, price (adult/child/family), minimum age, indoor/outdoor, accessibility, emirate, category, Google Maps link |
| Filters | Emirate, category, age group, price range, indoor/outdoor |
| Browse mode | Users can browse outside the itinerary flow |
| Freshness | Data reviewed weekly; "Last verified" date shown |

**Emirates Coverage at MVP:**
- Dubai: 200+ attractions
- Abu Dhabi: 150+ attractions
- Sharjah: 75+ attractions
- Ras Al Khaimah, Fujairah: 40+ each
- Ajman, Umm Al Quwain: 20+ each

---

### Module 4: Halal Dining & Restaurants

| Feature | Detail |
|---|---|
| Restaurant database | 300+ restaurants at launch, halal-verified where applicable |
| Default filter | Halal ON by default; togglable |
| Filters | Cuisine type (20+ categories), price range, child-friendly, near me, delivery available |
| Data per restaurant | Name, cuisine, price range, halal status (verified / assumed / not applicable), child-friendly badge, opening hours, location, Google Maps link, Zomato / TripAdvisor deep-link |
| Ramadan mode | Show iftar set menus, suhoor hours, alert if restaurant closed during day |

---

### Module 5: Maps & Navigation

| Feature | Detail |
|---|---|
| Itinerary map view | All day's stops pinned on map with numbered order |
| Transport between stops | Show options: Metro, Taxi (estimated AED), Careem / Uber (estimated AED), Walking (if <20 min) |
| Deep links | One tap opens Google Maps / Apple Maps / Careem for turn-by-turn |
| Intercity guide | Static guide for Dubai–Abu Dhabi bus, taxi, rental; Dubai–Sharjah; Dubai–RAK |

---

### Module 6: AI Chat Assistant

| Feature | Detail |
|---|---|
| Always-on chat | Accessible from any screen via floating button |
| Itinerary editing | Natural language changes to saved itinerary |
| UAE Q&A | Factual questions: "What time does Burj Khalifa open?", "Is Uber available in Abu Dhabi?" |
| Cultural guidance | "Is it OK to eat in public during Ramadan as a tourist?", "What should my wife wear at the Grand Mosque?" |
| Emergency assist | "Where is the nearest hospital?", "What's the tourist police number?" |
| Fallback | Clearly communicates when it cannot answer confidently; does not hallucinate |

---

### Module 7: Cultural Compass (UAE-Specific Trust Module)

| Feature | Detail |
|---|---|
| Prayer time widget | Daily Fajr–Isha times for current emirate; prominent on home screen |
| Dress code guide | Card-based guide: malls, mosques, beaches, desert, cultural sites |
| Behaviour guide | Photography rules, public displays of affection, alcohol consumption areas, noise rules |
| Etiquette tips | Greeting customs, tipping norms, bargaining at souks |
| Emergency contacts | Police 999, Ambulance 998, Tourist Police 800-TOURISM, DTCM helpline |
| Visa info | Entry requirements by nationality (linked to official GDRFA source) |

---

### Module 8: Weather & Alerts

| Feature | Detail |
|---|---|
| Daily weather card | Temperature, humidity, UV index, sunrise/sunset for trip location |
| Heat advisory | Auto-triggered when forecast exceeds 38°C; suggests indoor alternatives |
| Rain alert | Rare but impactful; triggers indoor alternatives for outdoor activities |
| Notification opt-in | User chooses: daily weather briefing, alerts only, or none |

---

### Module 9: Sharing & Persistence

| Feature | Detail |
|---|---|
| View-only share link | Web-viewable trip summary with map and day list |
| WhatsApp / iMessage share | One tap shares link |
| Itinerary save | Auto-saved to account; accessible across devices |
| Export to PDF | Simple day-by-day PDF for offline reference |

---

## 3. MVP Out of Scope

The following are explicitly excluded from MVP:

| Feature | Reason |
|---|---|
| In-app ticket purchasing | Requires merchant agreements; deferred to Q2 |
| Hotel search / booking | Complex integration; not core to planning |
| Arabic UI | High effort; deferred to Q2 (English + Arabic text in content) |
| User-generated reviews | Content moderation overhead; deferred |
| Real-time crowd data | API unavailable for most UAE attractions |
| Multi-user / co-edit itinerary | Complex sync; deferred to Q2 |
| Offline maps | Deferred to Q2; deep-link to Google Maps covers MVP need |
| Loyalty / rewards | Pre-revenue; not in MVP |
| Social feed / community | Not core to trip planning |
| Hindi / Urdu / French / Mandarin | Deferred post-Q2 |

---

## 4. MVP Technical Specifications

### Stack
| Layer | Technology |
|---|---|
| Mobile | React Native 0.74 (Expo managed workflow) |
| AI | Claude API (claude-sonnet-4-6), tool use for DB queries |
| Backend | Node.js + Express, deployed on AWS eu-central-1 (GDPR) + mirror in UAE |
| Database | PostgreSQL (attraction + restaurant data), Redis (session cache) |
| Auth | Firebase Auth (Google + Apple Sign-In) |
| Maps | React Native Maps (Google Maps SDK) |
| Weather | OpenWeatherMap API |
| Analytics | Firebase Analytics + Mixpanel |
| CMS | Notion DB (editorial) → automated export to PostgreSQL |
| Push notifications | Firebase Cloud Messaging |

### AI Prompt Architecture
- System prompt: UAE trip planning specialist with grounding instructions
- Tool use: `query_attractions(filters)`, `query_restaurants(filters)`, `get_prayer_times(emirate, date)`, `get_weather(emirate, date)`
- Guardrails: Output must reference only DB-validated venues; no invented facts
- Context window: Full itinerary passed on chat edits for coherence

---

## 5. MVP Launch Criteria (Definition of Done)

| Criteria | Target |
|---|---|
| Onboarding to itinerary in <5 minutes | 90% of test users in usability testing |
| Itinerary generation time | ≤10 seconds on 4G |
| Attraction data accuracy | ≥95% (verified by manual audit of 50 random attractions) |
| Halal restaurant data accuracy | 100% (zero false halal labelling) |
| App crash rate | <0.1% per session |
| App Store submission ready | iOS + Android |
| Prayer times accuracy | 100% match with UAE Ministry of Tolerance official times |
| Accessibility | WCAG 2.1 AA pass for core flows |
| Security review | Pass OWASP Mobile Top 10 audit |
| Content review | UAE cultural accuracy reviewed by local content reviewer |

---

## 6. MVP Launch Metrics (30-Day Post-Launch Targets)

| Metric | Target |
|---|---|
| Downloads | 10,000 |
| Registered users | 5,000 |
| Trip plans generated | 8,000 |
| Day-7 retention | 30% |
| App Store rating | ≥ 4.3 stars |
| Average session length | ≥ 6 minutes |
| NPS (in-app survey at Day 3) | ≥ 40 |
| Crash-free sessions | ≥ 99.5% |

---

## 7. MVP Timeline

| Milestone | Duration | End Date |
|---|---|---|
| Product design (wireframes + prototype) | 4 weeks | Week 4 |
| Attraction & restaurant data seeding (500+ records) | 6 weeks | Week 6 |
| Backend API + AI integration | 6 weeks | Week 8 |
| Mobile app development (React Native) | 8 weeks | Week 12 |
| Internal QA + bug fix | 2 weeks | Week 14 |
| Beta testing (50 users, 3 nationalities) | 2 weeks | Week 16 |
| App Store submission + review | 1 week | Week 17 |
| **Launch** | — | **Week 17** |

**Total: ~17 weeks from kickoff**

---

## 8. Team Requirements for MVP

| Role | Count | Notes |
|---|---|---|
| Product Manager | 1 | Owns roadmap, backlog, launch |
| UI/UX Designer | 1 | Mobile-first, Arabic RTL aware |
| React Native Developer | 2 | iOS + Android |
| Backend Developer | 1 | Node.js, AI integration |
| AI/Prompt Engineer | 1 | Claude API, prompt design, tool use |
| QA Engineer | 1 | Mobile testing |
| Data / Content Editor | 2 | Attraction + restaurant data seeding |
| UAE Cultural Consultant | 0.5 (contract) | Content accuracy review |
| Marketing / ASO | 1 | App Store listing, launch campaign |
