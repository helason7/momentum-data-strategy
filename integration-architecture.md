# 🔗 Integration Architecture — Momentum Product Analytics Platform

**Purpose:**  
This document explains how data flows between systems in Momentum’s MarTech stack — specifically **Segment**, **PostHog**, and **Customer.io** — to enable unified analytics, behavioral segmentation, and personalized engagement.

---

## 🧭 Overview

Momentum’s integration architecture is designed to:
- Collect consistent user interaction data
- Stream data in real-time across analytics and engagement platforms
- Maintain a single, trusted source of user identity and events

### Data Flow Summary

```
Web App / Backend
│
▼
Segment (Data Hub)
│
├──► PostHog (Product Analytics)
│
└──► Customer.io (Lifecycle Messaging)
```

---

## 🧩 1. Segment — Data Collection Layer

**Role:**  
Segment acts as the **central data collection hub** that receives all tracked events from the Momentum application.

### Responsibilities:
- Receives events via `analytics.track()`, `identify()`, and `page()` calls.
- Enriches data with user traits (e.g., plan type, role, signup method).
- Routes data to downstream destinations (PostHog and Customer.io).

### Typical Integration Code:
```javascript
analytics.identify("user_12345", {
  email: "user@momentum.io",
  plan_type: "Pro",
  role: "admin"
});

analytics.track("dashboard_viewed", {
  dashboard_name: "User Retention",
  filters_applied: ["last_30_days"]
});
```

### Output Example
```
{
  "userId": "user_12345",
  "event": "dashboard_viewed",
  "properties": {
    "dashboard_name": "User Retention",
    "filters_applied": ["last_30_days"]
  },
  "timestamp": "2025-10-29T07:42:10Z"
}
```

---

## 📊 2. PostHog — Product Analytics & Segmentation

**Role:**  
PostHog consumes events from Segment to provide behavioral analytics, funnel analysis, and cohort segmentation.

### Key Functions:
- Tracks product adoption metrics (e.g., retention, activation rate, churn rate)
- Enables creation of user segments based on event behavior
- Supports visualization of event flows and funnel drop-offs

### Example: Cohort Definition in PostHog
| **Cohort Name** |                       **Rule**                                 |
| --------------- | ---------------------------------------------------------------|
| “Active Users”  | Performed `dashboard_viewed` ≥ 5 times in last 14 days         |
| “Churn Risk”    | No `dashboard_viewed` in 30 days but `payment_failed` occurred |
| “Power Users”   | Used ≥ 3 features (`segment_created`, `report_generated`, `invite_sent`)    |

### Segment → PostHog Mapping
| **Segment Field** | **Mapped To (PostHog)** |
| ----------------- | ----------------------- |
| `userId`          | `distinct_id`           |
| `event`           | `event`                 |
| `properties`      | `properties`            |
| `traits`          | `person_properties`     |



## 💌 3. Customer.io — Messaging & Lifecycle Automation

**Role**:  
Customer.io is the engagement layer that uses Segment traits and PostHog cohorts to personalize lifecycle messaging.

### Data Sources:
- Segment Identify calls → Create/update user profiles in Customer.io
- PostHog Cohort Sync → Automatically updates campaign audiences

### Common Use Cases:

| **Trigger Source**          | **Message Type**    | **Example Campaign**            |
| --------------------------- | ------------------- | ------------------------------- |
| `user_signed_up`            | Welcome Email       | Send onboarding guide           |
| `payment_failed`            | Billing Reminder    | Notify user about payment retry |
| PostHog Cohort “Churn Risk” | Re-engagement Email | Offer discount or demo support  |


### Example Payload (from Segment → Customer.io):
```
{
  "userId": "user_12345",
  "traits": {
    "email": "user@momentum.io",
    "plan_type": "Pro",
    "last_active_at": "2025-10-29T07:42:10Z"
  }
}
```

### 🧠 Data Synchronization Logic

| **Direction**         | **Flow**                 | **Purpose**                     |
| --------------------- | ------------------------ | ------------------------------- |
| App → Segment         | `track()` / `identify()` | Collect raw behavioral data     |
| Segment → PostHog     | Event streaming          | Real-time product analytics     |
| Segment → Customer.io | Trait sync               | User profile & messaging triggers |
| PostHog → Customer.io | Cohort export            | Dynamic audience for campaigns  |


### ⚙️ Integration Governance

| **Aspect**                 | **Best Practice**                                     |
| -------------------------- | ----------------------------------------------------- |
| **Event Naming**           | Follow `[actor]_[action]` from taxonomy               |
| **Schema Validation**      | Maintain JSON schema per event                        |
| **PII Handling**           | Segment anonymizes IP and user traits where necessary |
| **Environment Separation** | Use separate workspaces for `staging` and `production`|
| **Monitoring**             | Segment Destination Delivery Metrics + PostHog ingestion logs |


### 🔐 Example Data Flow
```mermaid
graph TD

A[User Action in Web App] -->|track()| B[Segment SDK]
B -->|Event Stream| C[Segment Ingestion]
C -->|Destination Sync| D[PostHog]
C -->|Trait Sync| E[Customer.io]
D -->|Cohort Export| E
E -->|Trigger Campaign| F[Email/SMS Notifications]

```

### 🧾 Summary

| **System**      | **Primary Role**                    | **Data Type**         | **Integration Mode**   |
| --------------- | ----------------------------------- | --------------------- | ---------------------- |
| **Segment**     | Data pipeline & identity management | Raw events + traits   | SDK / API              |
| **PostHog**     | Product analytics & segmentation    | Event stream          | Segment destination    |
| **Customer.io** | Lifecycle automation                | User traits + cohorts | Segment + PostHog sync |
