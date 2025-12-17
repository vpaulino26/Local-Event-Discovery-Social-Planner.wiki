# Wiki Navigation
- [Overview](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Overview)
- [Architecture](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Architecture)
- [UX Flow](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/UX-Flow)
- [Database Schema](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Database-Schema)
- [Metrics](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Metrics)
- [API Documentation](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/API-Documentation)
- [Backend Services](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Backend-Services)

# Welcome to the Backend Services page
# 🔧 Backend Services

## Purpose: 
Document the backend services used by Eventure, how the services are configured, and how they support app features (event discovery via Ticketmaster, authentication, security, metrics, and experimentation).

### 🎟️ Ticketmaster Discovery API (Event Data)

**Purpose:** Provide event listings based on user location, how far they will drive, and selected interests.

### How it’s used
- The app calls the **Ticketmaster Discovery API** to fetch events near a user-selected location.
- Results are displayed as event cards (name, date/time, venue, images, etc.).
- Filtering is applied using user preferences (ex: interests/categories) and/or date constraints.

### Notes
- API calls are performed from the app (client-side) and parsed into the app’s event model.
- Any caching/storage of “saved events” is handled in Firestore (details below).

### 

---

## 🔐 Authentication

**Purpose:** Identify users, protect user data, and enable personalized features (saving events, chats, onboarding preferences).

### Configuration
- **Service:** Firebase Authentication
- **Methods Used:** Email/Password, Google account signup/login

### Usage
Authentication is required for:
- Creating a user profile
- Saving onboarding selections (ex: interests, radius)
- Saving events to calendar / adding friends
- Any user-specific reads/writes in Firestore/Storage

### Integrations / Custom Logic
- `uid` is the primary identifier used in backend rules and document ownership checks.
- Access control is enforced via Firestore and Storage rules using `request.auth.uid`.

---

## 🧠 Custom Functions (FlutterFlow / App Logic)

Whilst we did not use cloud functions, we have many custom functions.
**Purpose:** Centralize common validation and date-handling logic used across the app (especially onboarding + calendar/event workflows).

### Functions defined
- `canAddInterest` *(bool)*  
- `hasMinimumInterests` *(bool)*  
- `hasLessThanThreeInterests` *(bool)*  
- `isInterestCountValid` *(bool)*  
- `getCalendarForMonth` *(CalendarDayStruct)*  
- `getNextMonthDateTime` *(DateTime)*  
- `getLastMonthDateTime` *(DateTime)*  
- `parseEventDate` *(DateTime)*  
- `filterEventsByDateString` *(SavedEventStruct)*  

### How they’re used
- **Onboarding validation:** ensure the user selects a valid number of interests before continuing.
- **Calendar support:** build the calendar month view and compute previous/next month boundaries.
- **Event parsing/filtering:** parse Ticketmaster date strings and filter saved events by date.

The first four functions are used during the onboarding process when the user is selecting their interests. They are needed to ensure that users pick at minimum three interests and at most 5. It was created this was to prevent users from being overloaded with events and not having any events appear in their feed.
The last five functions are used for the calendar feature. They display saved events for their respective day on the calendar.

---

## 🔒 Database + Storage Security

### Firestore (Database) Security
**Purpose:** Ensures users can only access/modify data they are authorized to see.

- **Service:** Cloud Firestore
- **Where rules are set:** Firebase Console → Firestore → Rules (and deployed via Firebase CLI if used)

Typical enforcement patterns:
- Require authentication (`request.auth != null`) for user-specific data
- Allow users to read/write only documents tied to their `uid`
- Allow read-only access to public event data (if stored)

---

### Firebase Storage Security (User Uploaded Content)

**Purpose:** Protect uploaded files (ex: profile photos) and prevent unauthorized writes.

**Where rules are set:** Firebase Console → Storage → **Rules**

Current Storage rules (summary):
- **Default deny** for all paths:
  - `allow read, write: if false;`
- **User folder rule** under `/users/{userId}/...`:
  - **Read:** allowed for any authenticated user  
    - `allow read: if request.auth != null;`
  - **Write:** only allowed if the authenticated user is the folder owner  
    - `allow write: if request.auth != null && request.auth.uid == userId;`

This enables:
- Users can upload/change files only in their own folder
- Authenticated users can view profile photos (useful for social features)

---

## 📊 Metrics / Analytics

**Purpose:** Collect product and UX metrics (HEART framework) to evaluate happiness, engagement, adoption, retention, and task success.

### Services Used
- **Firebase Analytics** for event logging and funnels
- **Firebase Authentication** for signup counts and user creation timestamps
- **Firestore** for storing survey responses and any custom metric documents

### Collection Approach
- **Automatic events** (Firebase provides):
  - sessions, engagement time, etc.
- **Custom Analytics events** (app-defined):
  - event views / clicks
  - onboarding completion
  - add-to-calendar actions
  - NPS survey completion

---

## 🧪 A/B Testing

**Purpose:** Compare variations of UI/UX to improve DAU, engagement, and retention.

### Experiments currently set up
- **Theme Color: Blue vs Green**
- **Main Color Theme: Blue vs Green**

### What’s being tested
- The impact of the app’s theme color on user behavior (ex: event interactions, onboarding completion, retention).

### Status / Observation
- The Firebase console shows **“Cannot calculate a p-value”**, which commonly happens when:
  - there are too few users assigned to variants, or
  - not enough conversion events have occurred yet.

### Metrics used to evaluate (examples)
- Event CTR (event card click-through rate)
- Onboarding completion rate
- Add-to-calendar conversion rate
- Session duration / engagement time

---
