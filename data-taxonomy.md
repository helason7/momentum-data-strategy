# 📘 Event Taxonomy — Momentum Product Analytics Platform

**Purpose:**  
This document defines the standardized structure, naming conventions, and properties for all tracked events in the Momentum product analytics ecosystem.  
It ensures consistent, reliable, and scalable tracking across Segment → PostHog → Customer.io integrations.

---

## 🧩 Event Taxonomy Table

| **Category** | **Event Name** | **Description** | **Key Properties** | **Example Payload (JSON)** |
|---------------|----------------|-----------------|--------------------|-----------------------------|
| **Authentication** | `user_signed_up` | User successfully created account | `plan_type`, `signup_method` | ```json { "event": "user_signed_up", "properties": { "plan_type": "Pro", "signup_method": "Google" } } ``` |
|  | `user_logged_in` | User successfully login to apps | `login_method`, `device` | ```json { "event": "user_logged_in", "properties": { "login_method": "email", "device": "desktop" } } ``` |
|  | `user_logged_out` | User logout from apps | `session_duration` | ```json { "event": "user_logged_out", "properties": { "session_duration": 1830 } } ``` |
| **Product Usage** | `project_created` | User created new analytics project | `project_name`, `team_size` | ```json { "event": "project_created", "properties": { "project_name": "Customer Funnel", "team_size": 5 } } ``` |
|  | `dashboard_viewed` | User open dashboard page | `dashboard_id`, `dashboard_name`, `filters_applied` | ```json { "event": "dashboard_viewed", "properties": { "dashboard_name": "User Retention", "filters_applied": ["last_30_days"] } } ``` |
|  | `report_generated` | User generate report from dataset | `report_type`, `export_format` | ```json { "event": "report_generated", "properties": { "report_type": "cohort_analysis", "export_format": "csv" } } ``` |
| **Engagement** | `segment_created` | User created new segment | `segment_name`, `criteria_count` | ```json { "event": "segment_created", "properties": { "segment_name": "Active Users", "criteria_count": 3 } } ``` |
|  | `segment_applied` | Segment apllied to dashboard/report | `segment_name`, `affected_charts` | ```json { "event": "segment_applied", "properties": { "segment_name": "Trial Users", "affected_charts": 2 } } ``` |
| **Collaboration** | `comment_added` | User add comment to dashboard/report | `comment_length`, `target_type` | ```json { "event": "comment_added", "properties": { "target_type": "report", "comment_length": 87 } } ``` |
|  | `invite_sent` | User inviting new team member | `invited_email`, `role` | ```json { "event": "invite_sent", "properties": { "invited_email": "teammate@momentum.io", "role": "viewer" } } ``` |
| **Billing** | `subscription_upgraded` | User upgrade plan | `previous_plan`, `new_plan`, `billing_cycle` | ```json { "event": "subscription_upgraded", "properties": { "previous_plan": "Pro", "new_plan": "Enterprise", "billing_cycle": "annual" } } ``` |
|  | `payment_failed` | User payment failed | `plan_type`, `reason` | ```json { "event": "payment_failed", "properties": { "plan_type": "Pro", "reason": "card_declined" } } ``` |

---

## 🧭 Naming Convention

All event names follow the pattern:
```
[object]_[action]
```

Examples:
- `user_signed_up`
- `project_created`
- `report_generated`

This ensures readability and semantic clarity across systems.

---

## 📊 Data Hierarchy


---

## 🔗 Integration Context

| System | Role | Notes |
|---------|------|-------|
| **Segment** | Source of truth for all tracked events | Acts as central collection layer |
| **PostHog** | Event analytics + cohort segmentation | Uses events to build user behavior insights |
| **Customer.io** | Personalized messaging & campaign triggers | Uses PostHog cohorts and Segment traits to target users |

---

## 🧱 Governance

- Each new event **must be registered** in this document before implementation.  
- All property keys use **snake_case**.  
- Avoid dynamic event names (e.g., `clicked_{button}`).

---
