# [Company Name]: 1-Page Security Overview (Pre-SOC 2 Trust Page)

- **Last Updated:** 2026-12-21
- **Security Contact:** security@yourcompany.com

> Tip: Send this 1-page Security Overview proactively *before* enterprise procurement emails a 300-row Excel sheet. Interactive A4 PDF / HTML generator (free, zero login): https://sigsheet-0ss.pages.dev/tools/trust-page-generator/

## 1. Cloud Infrastructure & Physical Security (Shared Responsibility)
- **Primary Cloud:** AWS (US East `us-east-1`)
- **Physical Controls:** Zero on-premise production servers. Physical access, CCTV, UPS, fire suppression, and NIST SP 800-88 hardware disposal are inherited from AWS under their SOC 2 Type II and ISO 27001 reports.
- **Endpoints:** 100% of company laptops enforce full-disk encryption (FileVault / BitLocker) and automatic screen lock.

## 2. Compliance Posture & Roadmap
- **Current Status:** No SOC 2 Type II report yet; formal SOC 2 Type I readiness targeted for `[Target Quarter]`.
- **Governance:** Documented access, encryption, incident response, and change-management controls aligned with AICPA Trust Services Criteria. All employees and contractors sign NDAs and complete annual security onboarding.

## 3. Data Encryption & Application Security
- **In Transit:** TLS 1.2 / TLS 1.3 with HSTS enforced on all external and internal API traffic.
- **At Rest:** AES-256 encryption via AWS KMS across all production databases, object storage, and automated backups.
- **SDLC:** Production and staging logically isolated; mandatory peer review plus CI/CD SAST & dependency scanning (Critical <= 7 days, High <= 30 days SLA).

## 4. Identity, Access Control & Logging
- **Staff Access:** 100% mandatory MFA, RBAC least privilege, zero shared production accounts, same-day offboarding revocation.
- **Customer Auth:** Google OAuth & TOTP MFA live today; SAML 2.0 SSO on Enterprise tier / roadmap.
- **Audit Logs:** Centralized immutable auth & admin logs retained for `[90-365]` days.

## 5. Backups, Incident Response & Data Deletion
- **Backups:** Daily encrypted backups with 30-day PITR across multi-AZ; target RPO <= 24h, RTO <= 24h; periodic staging restore tests logged.
- **Incident Response:** Written Incident Response Plan owned by CTO; confirmed customer-impacting incidents notified within 72 hours.
- **Deletion:** Self-serve CSV/JSON export anytime; permanent production purge within 30 days of contract termination or written request (rolling encrypted backups expire within 30-90 days).

## 6. AI Data Governance & Subprocessors (2026)
- **AI Policy:** Zero training or fine-tuning of public foundation models on customer data (contractual commercial API opt-out or client-side browser processing).
- **Subprocessors:** AWS (Hosting), Cloudflare (Edge/WAF), Stripe / Paddle (Billing), Postmark (Transactional Email).
