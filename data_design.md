# Data Design

## Overview
Momentum is a B2B SaaS analytics platform designed to help non-technical teams understand user behavior, drive product adoption, and increase retention.

This document defines the foundational data model and schema relationships used across analytics, segmentation, and MarTech systems.

## Core Entities
| Entity | Description | Key Fields |
|--------|--------------|-------------|
| **User** | Represents an individual user | `user_id`, `email`, `signup_date`, `plan`, `country`, `last_seen` |
| **Event** | Tracks user actions | `event_id`, `user_id`, `event_name`, `timestamp`, `properties` |
| **ProductFeature** | Optional, defines available product features | `feature_id`, `name`, `category` |

## Relationships
- `User` 1 → N `Event`
- `ProductFeature` 1 → N `Event`

## Example User Record
```json
{
  "user_id": "u123",
  "email": "user@example.com",
  "plan": "Pro",
  "country": "Indonesia",
  "signup_date": "2025-09-01",
  "last_seen": "2025-10-27"
}
