# Momentum Analytics Data Case Study — README

## 📘 Overview
This repository contains the **core data deliverables** for the Momentum Product Analytics case study.  
The goal is to simulate realistic datasets and documentation that power a B2B SaaS analytics platform across **two markets: Singapore and Indonesia**.

Deliverables include:
- `sample_events.json` / `.csv` — Raw user events following **Segment Spec**.
- `sample_users.json` / `.csv` — User profiles compatible with **Customer.io**.
- Supporting docs: event tracking, segmentation logic, data governance, and integration architecture.

No backend or real-time ingestion pipeline is required; these datasets are designed for **front-end visualization, mock dashboards, and data testing**.

---

## 🧩 Data Overview

### 1. `sample_events.json` / `.csv`
Represents user actions tracked via Segment → PostHog → Customer.io pipeline.

| Field | Type | Example | Description |
|-------|------|----------|-------------|
| `type` | string | `"track"` | One of: `track`, `identify`, `page` |
| `userId` | string | `"user_023"` | Foreign key linking to `sample_users` |
| `event` | string | `"dashboard_viewed"` | Name of the tracked action |
| `timestamp` | string (ISO 8601 UTC) | `"2025-10-20T10:30:00Z"` | UTC time of event occurrence |
| `properties` | object | `{ "dashboard_name": "Engagement" }` | Event-specific metadata |
| `traits` | object | `{ "plan_type": "Pro" }` | User attributes (for identify events) |
| `context` | object | `{ "ip": "203.0.113.10" }` | Device / session context |

### 2. `sample_users.json` / `.csv`
Represents customer profiles synchronized to Customer.io.

| Field | Example | Description |
|--------|----------|-------------|
| `id` | `"user_023"` | Unique identifier |
| `email` | `"user_023@momentum.io"` | Primary contact |
| `first_name` | `"User23"` | Given name |
| `last_name` | `"Tan"` | Family name |
| `country` | `"Singapore"` | Market (SG / ID) |
| `plan_type` | `"Pro"` | Subscription level |
| `signup_date` | `"2025-09-10T00:00:00Z"` | ISO timestamp of account creation |
| `last_active` | `"2025-10-27T14:30:00Z"` | Latest activity timestamp |
| `lifetime_value` | `329.99` | Total revenue value |
| `email_opt_in` | `true` | Consent for marketing emails |
| `company` | `"TechSpark"` | Associated business entity |
| `job_title` | `"Product Manager"` | User role |

---

## 🕓 Timezone & Format Notes
- All timestamps follow **ISO 8601 UTC** format:  
YYYY-MM-DDTHH:MM:SSZ
- Example: `"2025-10-27T14:30:00Z"` = 10:30 PM (SGT / GMT+8).
- Both Singapore and Indonesia data are normalized to **UTC** to ensure consistency in analytics pipelines.
- Front-end systems can localize timestamps on the client side (e.g., `Intl.DateTimeFormat` or Moment.js).

---

## 🌏 Multi-Market Considerations
| Market | Data Source Example | Compliance |
|---------|--------------------|-------------|
| **Singapore (🇸🇬)** | High LTV customers; advanced plans (`Pro`, `Enterprise`) | PDPA (Personal Data Protection Act) |
| **Indonesia (🇮🇩)** | Free-tier and SMB users | PDP (Personal Data Protection Law 2022) |

Design assumptions:
- All personal data are pseudonymized and synthetic.
- Country attribute can be used for **regional segmentation**.
- Future architecture allows per-market data residency (SG → AWS Singapore, ID → Jakarta region).

---

## ⚙️ How to Use the Data

### Load in Python
```python
import pandas as pd

# Load datasets
events = pd.read_json("sample_events.json")
users = pd.read_json("sample_users.json")

# Join on userId
merged = events.merge(users, left_on="userId", right_on="id")

# Filter: Pro plan users in Singapore who viewed dashboard
filtered = merged[
  (merged["plan_type"] == "Pro") &
  (merged["country"] == "Singapore") &
  (merged["event"] == "dashboard_viewed")
]
print(filtered.head())
```
### Load in SQL (e.g., DuckDB or BigQuery)
```sql
SELECT 
  e.userId,
  u.email,
  e.event,
  e.timestamp,
  u.plan_type,
  u.country
FROM events e
JOIN users u ON e.userId = u.id
WHERE e.event = 'report_generated'
  AND u.country = 'Indonesia';
```
#### Quick Filters in Spreadsheet / BI Tools
- Filter by country for regional dashboards.
- Group by plan_type for retention analysis.
- Aggregate by event for product usage metrics.
---

#### 💡 Assumptions
1. Each user performs 3–8 events on average (identify + page + track).
2. Data generated between 2025-10-01 and 2025-10-29.
3. User IDs are unique and consistent across all datasets.
4. Lifetime Value (lifetime_value) represents mock USD billing totals.
5. No personally identifiable real-world data is used; all entries are synthetic and anonymized.
---
#### 🧠 Example Insights You Can Derive
- Engagement Frequency: Count of dashboard_viewed per user segment.
- Churn Risk: Users with no activity in past 14 days.
- Regional Adoption: Comparison of segment_created events between Singapore and Indonesia.
- Revenue Tier Segmentation: LTV distribution across plan types.
---
📦 Folder Structure
```kotlin
/momentum-data-strategy/
 ├─ sample_events.json
 ├─ sample_events.csv
 ├─ sample_users.json
 ├─ sample_users.csv
 ├─ event-tracking-plan.md
 ├─ segmentation-logic.md
 ├─ data-governance.md
 ├─ integration-architecture.md
 └─ README.md  ← (this file)
```
---
#### 🔐 Privacy & Compliance
All data generated are synthetic and PDPA/PDP-compliant by design:
- No real personal identifiers are used.
- All attributes are randomized or pseudo-real.
- Data retention and sharing rules can be customized per market.
---
#### ✅ Summary
This dataset simulates a unified data model for Momentum’s Product Analytics platform, enabling:
- Seamless analytics integration (Segment → PostHog → Customer.io)
- Cross-market insights (Singapore & Indonesia)
- Standardized timestamp handling and schema consistency
Use this as a foundation to test frontend visualizations, segmentation features, or product behavior analysis.

#### 🔗 Link
- [github](https://github.com/helason7/momentum-data-strategy)
- [gdrive](https://drive.google.com/drive/folders/1t6KAYc_X4e_ianrbcfEvjnekDoGs28KB)
- [linkedin](https://www.linkedin.com/in/fhad-saleh-5b4761168/)

> All these files were created using OpenAI / ChatGPT