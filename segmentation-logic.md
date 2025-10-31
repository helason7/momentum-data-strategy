# 🧮 Segmentation Logic — Momentum Product Analytics

**Purpose:**  
This document defines user segmentation logic used in Momentum’s Product Analytics platform to support activation, retention, and engagement analysis.

Segments are divided into:
- **Behavioral Segments (3)** — based on user actions or engagement
- **Demographic Segments (2)** — based on user attributes or profile data

---

## 🧠 1. Behavioral Segments

### Segment A: **“Active Users (14 Days)”**
**Definition:**  
Users who have viewed a dashboard at least 5 times in the last 14 days.

#### SQL Logic:
```sql
SELECT 
  user_id,
  COUNT(*) AS dashboard_views_14d
FROM events
WHERE event_name = 'dashboard_viewed'
  AND event_timestamp >= NOW() - INTERVAL 14 DAY
GROUP BY user_id
HAVING COUNT(*) >= 5;
```

#### PostHog Cohort Definition:
```yaml
name: Active Users (14 Days)
filter:
  event: dashboard_viewed
  count_operator: ">="
  count_value: 5
  timeframe: "14 days"
```

### Segment B: “Power Users”

#### Definition:
Users who have used at least 3 distinct core features (e.g., created segments, exported reports, invited teammates) in the past 30 days.

#### SQL Logic:
```sql
SELECT 
  user_id,
  COUNT(DISTINCT event_name) AS unique_features_used
FROM events
WHERE event_name IN ('segment_created', 'report_generated', 'invite_sent')
  AND event_timestamp >= NOW() - INTERVAL 30 DAY
GROUP BY user_id
HAVING COUNT(DISTINCT event_name) >= 3;
```

#### PostHog Cohort Definition:
```yaml
name: Power Users
filter:
  type: "performed_event"
  events:
    - segment_created
    - report_generated
    - invite_sent
  distinct_event_count: ">= 3"
  timeframe: "30 days"
```

### Segment C: “Churn Risk Users”

#### Definition:
Users who have not logged in for the last 30 days AND had a payment_failed event in the same period.

#### SQL Logic:
```sql
SELECT DISTINCT e1.user_id
FROM events e1
WHERE e1.event_name = 'payment_failed'
  AND e1.event_timestamp >= NOW() - INTERVAL 30 DAY
  AND e1.user_id NOT IN (
    SELECT user_id
    FROM events
    WHERE event_name = 'user_logged_in'
      AND event_timestamp >= NOW() - INTERVAL 30 DAY
  );
```
#### PostHog Cohort Definition:
```yaml
name: Churn Risk Users
filter:
  all:
    - event: payment_failed
      timeframe: "30 days"
    - NOT:
        event: user_logged_in
        timeframe: "30 days"
```

## 👥 2. Demographic Segments
### Segment D: “Enterprise Plan Users”

#### Definition:
Users on the Enterprise plan tier, often correlated with higher revenue potential.

#### SQL Logic:
```sql
SELECT user_id
FROM users
WHERE plan_type = 'Enterprise';
```
#### PostHog Cohort Definition:
```yaml
name: Enterprise Plan Users
filter:
  property: plan_type
  operator: "equals"
  value: "Enterprise"
```
### Segment E: “New Signups (Last 7 Days)”

#### Definition:
Users who signed up within the past 7 days.

#### SQL Logic:
```sql
SELECT user_id
FROM users
WHERE signup_date >= NOW() - INTERVAL 7 DAY;
```
#### PostHog Cohort Definition:
```yaml
name: New Signups (Last 7 Days)
filter:
  property: signup_date
  operator: "within_last"
  value: "7 days"
```

### 🧩 Segment Summary
| **Segment Name**          | **Type**    | **Criteria Summary**              | **Use Case**                  |
| ------------------------- | ----------- | --------------------------------- | ----------------------------- |
| Active Users (14 Days)    | Behavioral  | ≥5 dashboard views in 14 days     | Retention metric & engagement |
| Power Users               | Behavioral  | Used ≥3 core features in 30 days  | Identify high-value adopters  |
| Churn Risk Users          | Behavioral  | Payment failed + inactive 30 days | Target for reactivation       |
| Enterprise Plan Users     | Demographic | Plan type = Enterprise            | Account management focus      |
| New Signups (Last 7 Days) | Demographic | Signup ≤ 7 days ago               | Onboarding journey            |

---
### 🧠 Notes for Implementation
- All behavioral logic assumes data is stored in a central events table with columns:
event_id, user_id, event_name, event_timestamp, properties (JSONB)
- Demographic segments use the users table with columns:
user_id, email, plan_type, signup_date, country, company_size
- PostHog cohorts should sync automatically to Customer.io for message targeting via Segment.