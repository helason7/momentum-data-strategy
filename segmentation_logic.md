
---

### 🧠 `segmentation_logic.md`
```markdown
# Segmentation Logic

Defines the main user cohorts used for analytics dashboards and Customer.io campaigns.

| Segment | Definition | SQL Example |
|----------|-------------|--------------|
| **New Users** | Signed up in last 7 days | `WHERE signup_date >= NOW() - INTERVAL 7 DAY` |
| **Active Users** | ≥1 event in past 7 days | `WHERE COUNT(events) >= 1 AND timestamp >= NOW() - INTERVAL 7 DAY` |
| **Power Users** | Used feature ≥5 times in 30 days | `WHERE feature_name IN ('Dashboard Export','Custom Report') AND COUNT >= 5` |
| **Churn Risk** | No events in 30 days | `WHERE last_seen < NOW() - INTERVAL 30 DAY` |
| **High Value** | Total purchase > $500 | `WHERE SUM(amount) > 500` |

These cohorts can be used as PostHog cohorts or synced to Customer.io for automated messaging.
