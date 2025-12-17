# Wiki Navigation
- [Overview](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Overview)
- [Architecture](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Architecture)
- [UX Flow](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/UX-Flow)
- [Database Schema](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Database-Schema)
- [Metrics](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Metrics)
- [API Documentation](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/API-Documentation)
- [Backend Services](https://github.com/vpaulino26/Local-Event-Discovery-Social-Planner/wiki/Backend-Services)

# Welcome to the Metrics page
## Description - HEART Framework
This document will define the metrics used to evaluate user experience and success of our app by using the HEART framework. Metrics are measurements collected through Firebase Authentication, analytics, firestore, and in-app surveys. Each corresponding to a HEART category and reflects whether the goals are being met.

## Happiness
Happiness measures overall user satisfaction with the goal being to ensure users enjoy their experience of discovering and sharing events.
### Metrics
* Average app store rating
   * Target >= 4.5
* Net Promoter Score (NPS)
   * Question: "How likely are you to recommend Eventure to a friend?"

## Engagement
Measures how frequently users interact with the app
*DAU/WAU Ratio
   *Daily/Weekly active users tell how many people are using the app each day/week
*Average session duration
   *Measures how long users stay on the app

- **Event Interaction Rate**
  - Average number of events viewed, shared, or discussed per user per week

- **Chat Activity**
  - Average number of group chat messages per user per week

---

## 🚀 Adoption

Measures how efficiently new users begin using Eventure and all it's features.

- **New User Signups**
  - Source: Firebase Authentication sign_up event
  - Tracked daily / weekly / monthly

- **Early Event Interaction Rate**
  - % of users who view or interact with an event within first 24 hours

- **Onboarding Completion Rate**
  - % of users who complete onboarding steps (interest selection, first event view)

---

## 🔄 Retention

Measures long-term user return and continued usage.

- **7-Day Retention Rate**
- **30-Day Retention Rate**
  - % of users returning after initial install

- **Calendar Usage Retention**
  - % of users adding ≥1 event to calendar per week

- **Notification Open Rate**
  - Measures re-engagement effectiveness of push notifications

---

## ✅ Task Success

Measures how efficiently users complete core actions.

### Metrics
- **Median Time to Add Event to Calendar**
  - Time from “Add to Calendar” tap to successful calendar update

- **Calendar Add Success Rate**
  - % of calendar additions completed without errors

- **Error-Free Event Discovery Rate**
  - % of users able to find and view event details without failure or abandonment

---


## Collection
### Happiness Metrics
- **NPS (Net Promoter Score)**: Could be collected via in-app survey presented to users after they complete their first successful event discovery (end of Golden Path). A modal dialog appears asking "How likely are you to recommend Eventure to a friend or colleague?" with a 0-10 rating scale. Response is stored in Firestore collection `nps_responses` with fields: `user_id`, `score` (0-10), `timestamp`, `user_journey_stage` ("post_golden_path"). An optional follow-up question "What's the primary reason for your score?" captures qualitative feedback in field `feedback_text`. NPS calculated monthly by categorizing responses: Promoters (9-10), Passives (7-8), Detractors (0-6), using formula: NPS = % Promoters - % Detractors. Dashboard visualization created using Firebase Analytics custom event `nps_survey_completed` with parameters `score` and `category`.

### Adoption Metrics (cam)
- **Adoption (New User Signups)**: Tracked automatically through Firebase Authentication. Each new account creation is recorded with Firebase automatic event `sign_up` which includes parameters `method` (email/password), `timestamp`, and `user_id`. Retrieved from Firebase Authentication dashboard under "Users" tab showing user creation dates. Growth tracked as new authenticated users per day/week/month. No additional implementation needed - Firebase Auth handles this automatically.

### Median Time to Add Event to Calendar
- Tracking how long it takes after clicking the 'add event to calendar' button for user's calendar to update

### CTR for an Event on the Golden Path
- This is done with Firebase Analytics custom event

### Interest Selection Screen Metric (Thomas)

- Interest Selection Completion Rate: Tracked with Firebase Analytics custom event interest_selection_completed triggered once a user finalizes their interest choices during onboarding.
- Parameters: user_id, num_interests_selected, time_to_complete, timestamp
- Storage: Firestore collection user_interest_metrics
- Purpose: Measures onboarding engagement and user willingness to personalize recommendations early in their journey