# 📊 Event Tracking Plan — Momentum Product Analytics Platform

**Purpose:**  
This tracking plan defines *where*, *when*, and *how* events are implemented in the Momentum analytics product.  
It builds on top of the [Event Taxonomy](./data-taxonomy.md) to ensure consistent instrumentation across platforms and integrations (Segment → PostHog → Customer.io).

---

## 🧩 Structure Overview

Each event includes:
- **Trigger** — the exact user action or system event
- **Platform / Location** — where it occurs (Web, Backend, etc.)
- **Properties** — metadata or context values to be sent
- **Destination** — connected MarTech systems
- **Validation** — how to test the tracking
- **Owner** — responsible team

---

## 🔹 Authentication Events

### 1. `user_signed_up`
- **Trigger:** When a new user completes the sign-up form or authenticates via OAuth (Google, Microsoft)
- **Platform:** Web App (Next.js / React)
- **Properties:**
  - `plan_type` (string) — selected plan, e.g., `"Pro"`, `"Enterprise"`
  - `signup_method` (string) — `"email"`, `"Google"`, `"LinkedIn"`
- **Destination:** Segment → PostHog → Customer.io
- **Validation:** Check event in Segment Debugger & PostHog Live Feed
- **Owner:** Growth / Product Team

---

### 2. `user_logged_in`
- **Trigger:** When user session is successfully created
- **Platform:** Web / Backend
- **Properties:**
  - `login_method` (string) — `"email"`, `"Google"`
  - `device` (string) — `"desktop"`, `"mobile"`
- **Destination:** Segment → PostHog
- **Validation:** Confirm PostHog shows event within 5 seconds of login
- **Owner:** Product / Engineering

---

### 3. `user_logged_out`
- **Trigger:** When user logs out manually or session expires
- **Platform:** Web
- **Properties:**
  - `session_duration` (integer, seconds)
- **Destination:** Segment → PostHog
- **Validation:** Ensure session_duration > 0 and user_id persists
- **Owner:** Engineering

---

## 🔹 Product Usage Events

### 4. `project_created`
- **Trigger:** On “Create Project” button click
- **Platform:** Web (React dashboard)
- **Properties:**
  - `project_name` (string)
  - `team_size` (integer)
- **Destination:** Segment → PostHog
- **Validation:** Confirm payload includes correct user_id and project_name
- **Owner:** Product Analytics

---

### 5. `dashboard_viewed`
- **Trigger:** When a dashboard page is loaded
- **Platform:** Web (Dashboard View)
- **Properties:**
  - `dashboard_id` (string)
  - `dashboard_name` (string)
  - `filters_applied` (array)
- **Destination:** Segment → PostHog
- **Validation:** Verify dashboard_id matches route parameter
- **Owner:** Data Team

---

### 6. `report_generated`
- **Trigger:** After user exports or runs a report
- **Platform:** Web
- **Properties:**
  - `report_type` (string)
  - `export_format` (string)
- **Destination:** Segment → PostHog
- **Validation:** Event fires after export completes successfully
- **Owner:** Data & Product Analytics

---

## 🔹 Engagement Events

### 7. `segment_created`
- **Trigger:** After user defines segment criteria and clicks “Save Segment”
- **Platform:** Web
- **Properties:**
  - `segment_name` (string)
  - `criteria_count` (integer)
- **Destination:** Segment → PostHog → Customer.io
- **Validation:** Confirm new cohort appears in PostHog within 1 minute
- **Owner:** Data Team

---

### 8. `segment_applied`
- **Trigger:** When user applies an existing segment to a dashboard or report
- **Platform:** Web
- **Properties:**
  - `segment_name` (string)
  - `affected_charts` (integer)
- **Destination:** Segment → PostHog
- **Validation:** Ensure correct dashboard_id and segment_name are logged
- **Owner:** Product Team

---

## 🔹 Collaboration Events

### 9. `comment_added`
- **Trigger:** After user posts a comment on a dashboard or report
- **Platform:** Web
- **Properties:**
  - `comment_length` (integer)
  - `target_type` (string) — `"dashboard"` or `"report"`
- **Destination:** Segment → PostHog
- **Validation:** Event fires only on successful comment submission
- **Owner:** Product Analytics

---

### 10. `invite_sent`
- **Trigger:** When a user invites a teammate
- **Platform:** Web
- **Properties:**
  - `invited_email` (string)
  - `role` (string)
- **Destination:** Segment → Customer.io
- **Validation:** Verify Customer.io receives event for triggered onboarding email
- **Owner:** Growth / Marketing

---

## 🔹 Billing Events

### 11. `subscription_upgraded`
- **Trigger:** When payment confirmation from Stripe webhook indicates plan change
- **Platform:** Backend
- **Properties:**
  - `previous_plan` (string)
  - `new_plan` (string)
  - `billing_cycle` (string)
- **Destination:** Segment → PostHog → Customer.io
- **Validation:** Confirm PostHog and Customer.io both show updated plan info
- **Owner:** Finance Ops / Data

---

### 12. `payment_failed`
- **Trigger:** Stripe webhook “invoice.payment_failed”
- **Platform:** Backend
- **Properties:**
  - `plan_type` (string)
  - `reason` (string)
- **Destination:** Segment → Customer.io
- **Validation:** Customer.io triggers “Payment Retry” email automation
- **Owner:** Finance Ops

---

## 🧠 QA & Validation Checklist

| Step | Description | Tool |
|------|--------------|------|
| 1️⃣ | Verify events appear in Segment Debugger | Segment |
| 2️⃣ | Confirm data delivery to PostHog with correct properties | PostHog Live Feed |
| 3️⃣ | Check if traits propagate to Customer.io | Customer.io Logs |
| 4️⃣ | Validate timestamp, user_id, and properties schema | JSON Validator / PostHog Console |

---

## 🔗 Integration Flow Summary
- **Segment** acts as the primary collection hub  
- **PostHog** handles analytics, cohorts, and product insights  
- **Customer.io** consumes user traits and cohorts for campaigns  

---
