[⬅️ Back to Main Guide](../README.md)

# 📚 Developer Knowledge Base

This folder contains all technical documentation, standards, and conventions required by the development team (Backend, Frontend, DevOps). Reading these documents is **mandatory** before starting development.

---

## 📌 1. API & Data Standards
- [**API Standards (`01_api_standards.md`)**](./01_api_standards.md): Response structures, HTTP codes, Pagination, Filtering, Authentication
- [**Event Catalog (`02_event_catalog.md`)**](./02_event_catalog.md): Complete list of system events (Pub/Sub) and their payload structures
- [**Data Dictionary (`03_data_dictionary.md`)**](./03_data_dictionary.md): Standard field formats, Enums (Order status, User types, etc.)
- [**Error Codes (`04_error_codes.md`)**](./04_error_codes.md): Table of application error codes and appropriate user-facing messages

## 🏗 2. Architecture & Infrastructure
- [**Architecture Overview (`05_architecture_overview.md`)**](./05_architecture_overview.md): System diagrams, Tech Stack, caching layers, and request flow
- [**Background Jobs (`06_background_jobs.md`)**](./06_background_jobs.md): List of Workers, Cron Jobs, and Queue strategy
- [**Caching Strategy (`07_caching_strategy.md`)**](./07_caching_strategy.md): Redis key structures, TTLs, and Invalidation patterns
- [**Deployment Guide (`13_deployment_guide.md`)**](./13_deployment_guide.md): Docker Compose setup guide, Environment structures (Dev, Staging, Prod)

## 🎨 3. Frontend Development
- [**Frontend Routing (`08_frontend_routing.md`)**](./08_frontend_routing.md): Complete list of Storefront, Admin, Vendor, and B2B URLs along with Guards
- [**State Management (`14_state_management.md`)**](./14_state_management.md): Using Zustand and React Query, Client-side caching patterns
- [**Form Validation (`09_form_validation_rules.md`)**](./09_form_validation_rules.md): Validation rules (Length, Regex, National ID, IBAN) for all forms
- [**Design System (`15_design_system.md`)**](./15_design_system.md): Colors, Typography, Spacing, and UI/UX standards

## 🔒 4. Security & Quality
- [**Security Checklist (`10_security_checklist.md`)**](./10_security_checklist.md): Security checklist (OWASP, Encryption, Tokens)
- [**Testing Strategy (`11_testing_strategy.md`)**](./11_testing_strategy.md): Strategy for Unit, Integration, E2E tests, and CI/CD
- [**Performance Benchmarks (`12_performance_benchmarks.md`)**](./12_performance_benchmarks.md): SLA targets (e.g., P95 < 500ms), Load testing, and Core Web Vitals goals
- [**Seed Data (`16_seed_data.md`)**](./16_seed_data.md): Definition of essential initial data for database setup
- [**Data Retention Policy (`17_data_retention_policy.md`)**](./17_data_retention_policy.md): Policies for archiving and deleting data over time
- [**GDPR Compliance (`18_gdpr_compliance.md`)**](./18_gdpr_compliance.md): User privacy requirements, Right to be forgotten, and Data export

---
> 💡 **Note**: To view product features separated by user roles (Guests, B2C, B2B, Vendor, Admin), refer to the [**`00_features_by_user_role.md`**](../01_foundation/00_features_by_user_role.md) file in the `docs` root.
