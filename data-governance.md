# 🛡️ Data Governance & Compliance — Momentum Product Analytics

**Purpose:**  
This document outlines Momentum’s approach to data governance and compliance with **Singapore’s PDPA (Personal Data Protection Act)** and **Indonesia’s PDP Law (Undang-Undang Perlindungan Data Pribadi)**.  
It defines principles, roles, and controls that ensure user data is collected, processed, and stored securely and lawfully.

---

## ⚖️ 1. Regulatory Framework Overview

| **Jurisdiction** | **Law / Regulation** | **Supervisory Authority** |
|------------------|----------------------|----------------------------|
| 🇸🇬 Singapore | Personal Data Protection Act (PDPA) 2012 | Personal Data Protection Commission (PDPC) |
| 🇮🇩 Indonesia | Undang-Undang Nomor 27 Tahun 2022 tentang Perlindungan Data Pribadi (UU PDP) | Kementerian Kominfo |

Both frameworks share core principles:
- Lawful and transparent data processing  
- Purpose limitation and data minimization  
- Accuracy and security safeguards  
- Individual rights (access, correction, deletion, consent)  
- Accountability and breach notification

---

## 🧭 2. Data Governance Objectives

Momentum’s data governance strategy ensures:

1. **Compliance:** Full adherence to PDPA and PDP Law obligations  
2. **Security:** Controlled access and encryption of sensitive data  
3. **Transparency:** Clear communication of data collection and usage purposes  
4. **Accountability:** Designated Data Protection Officers (DPO) for both jurisdictions  
5. **User Rights:** Mechanisms for access, correction, and deletion requests

---

## 🗂️ 3. Data Classification

| **Data Type** | **Examples** | **Sensitivity Level** | **Retention Policy** |
|----------------|---------------|------------------------|-----------------------|
| **Personal Identifiable Information (PII)** | Name, email, phone, company | High | 3 years post-account deletion |
| **Behavioral Data** | Events (`dashboard_viewed`, `report_generated`) | Medium | 18 months |
| **Transactional Data** | Subscription, payment status | High | 7 years (audit trail) |
| **Aggregated/Anonymized Data** | Usage metrics, funnel conversion | Low | Indefinite |

All personally identifiable data will be **tokenized** or **hashed** before analytics processing.

---

## 🔐 4. Compliance Principles

### **A. Consent & Purpose Limitation**
- Data is collected only with **explicit user consent** (checkbox or terms acceptance).
- Consent logs stored in `user_consent_log` table with timestamp and scope.
- Only required data is collected for analytics or engagement purposes.

### **B. Data Minimization**
- No sensitive identifiers (e.g., NRIC, KTP, phone) are used in analytics events.
- Email addresses are hashed before exporting to PostHog.

### **C. Access Control**
- Role-Based Access Control (RBAC) implemented in analytics platform.
- Admins can view aggregated metrics, not raw user data.

### **D. Data Residency & Transfer**
| **Scenario** | **Storage Location** | **Compliance Note** |
|---------------|----------------------|----------------------|
| App users in Singapore | AWS Singapore (ap-southeast-1) | Follows PDPA data transfer limits |
| App users in Indonesia | AWS Jakarta (ap-southeast-3) | Compliant with PDP Law data localization |
| Shared analytics pipeline | Regional replication via Segment | Data encrypted in transit (TLS 1.3) |

Cross-border data transfer follows **PDPA’s Transfer Limitation Obligation** and **PDP Law Article 56** with contractual safeguards (Data Processing Agreements).

### **E. Retention & Deletion**
- Users can request account deletion → triggers data purge in all systems (Segment, PostHog, Customer.io).
- Scheduled cleanup jobs run monthly to delete inactive user records.

---

## 🧱 5. Operational Controls

| **Control Area** | **Mechanism** | **Tool / System** |
|------------------|----------------|-------------------|
| **Consent Management** | Opt-in tracking toggle | Segment Consent Mode |
| **Data Encryption (at rest)** | AES-256 | AWS S3, RDS |
| **Data Encryption (in transit)** | TLS 1.3 | Segment → PostHog → Customer.io |
| **Audit Logs** | Access & export logs | AWS CloudTrail, PostHog Logs |
| **Data Masking** | Email, IP address hashing | Segment Function Middleware |
| **Anonymization** | Aggregation for analytics dashboards | PostHog Transformation |

---

## 👥 6. Roles & Responsibilities

| **Role** | **Responsibility** | **Location** |
|-----------|--------------------|--------------|
| Data Protection Officer (DPO) | Oversees compliance & breach notification | Singapore |
| Data Engineer | Implements encryption, retention policies | Indonesia |
| Product Manager | Defines purpose of data collection | Singapore |
| Data Specialist | Ensures analytics schema follows compliance | Indonesia |

---

## 🧾 7. User Rights Management

| **Right** | **Mechanism** | **Compliance Reference** |
|------------|----------------|----------------------------|
| Access | API endpoint `/user/data-access` | PDPA Sec. 21 / PDP Art. 6 |
| Correction | Profile update request | PDPA Sec. 22 |
| Deletion | “Delete Account” → auto purge | PDP Art. 10 |
| Consent Withdrawal | Preferences page toggle | PDPA Sec. 16 / PDP Art. 13 |
| Breach Notification | 72-hour disclosure to authority | PDPA Sec. 26D / PDP Art. 46 |

---

## 📋 8. Breach Response Plan

1. **Detection:** Monitoring triggers alert (via AWS GuardDuty or SIEM)
2. **Assessment:** DPO evaluates affected data and jurisdictions
3. **Containment:** Suspend impacted endpoints or integrations
4. **Notification:** Inform PDPC (SG) or Kominfo (ID) within 72 hours
5. **Remediation:** Apply patch or revoke compromised access tokens

---

## 📜 9. Documentation & Audit Readiness

- Maintain compliance documentation for all integrations (Segment, PostHog, Customer.io)
- Conduct annual **Data Protection Impact Assessment (DPIA)**
- Record of Processing Activities (ROPA) maintained in Notion / Confluence

---

## ✅ 10. Summary

Momentum’s dual-jurisdiction data governance ensures:
- PDPA (Singapore) and PDP (Indonesia) compliance alignment  
- Data transparency and user control  
- Secure and lawful cross-border data transfer  
- Minimal PII exposure across analytics systems  

---

**Last Updated:** October 2025  
**Owner:** Data Protection Officer — Momentum Product Analytics
