# 12 Honest Pre-SOC 2 Security Questionnaire Answers (SIG Lite / CAIQ)

> Copy-ready, audit-safe compensating answers for B2B startups under 200 people. Zero hallucinated controls.

Free browser-local `.xlsx` / `.csv` analyzer (zero server upload, first 15 rows export free): https://sigsheet-0ss.pages.dev/tools/questionnaire-analyzer/

## 1. How to answer 'Do you have a SOC 2 Type II report?' without SOC 2
**Category:** Compliance

**Direct Answer:** State plainly that you do not hold a SOC 2 Type II report yet, specify your target audit window, and immediately attach inherited cloud SOC 2 attestations plus your active security controls.

> No. [Company] does not currently hold a SOC 2 Type II report. We maintain documented access, encryption, and change-management controls aligned with AICPA Trust Services Criteria and target formal SOC 2 Type I readiness in [Target Quarter]. Core infrastructure runs on [AWS / GCP], whose SOC 2 Type II report covers physical and host-layer controls under the shared responsibility model.

**Why procurement rejects vague answers:** Writing 'SOC 2 compliant' or 'SOC 2 ready' without an auditor-signed report triggers instant disqualification during follow-up verification.

**Supporting evidence to attach:**
- Cloud provider SOC 2 Type II / ISO 27001 bridge letter or public compliance summary (AWS Artifact / GCP Compliance Reports).
- A 1-page Security Overview detailing encryption, MFA enforcement, backups, and subprocessors.
- Screenshot or policy excerpt proving mandatory MFA and peer-reviewed pull requests.

## 2. How to answer 'Is customer data encrypted at rest and in transit?'
**Category:** Data Protection

**Direct Answer:** Confirm that all customer data is encrypted in transit using TLS 1.2 or higher and encrypted at rest using AES-256 managed through your cloud provider's KMS.

> Yes. All data transmitted between client browsers, APIs, and internal services is encrypted in transit using TLS 1.2 or TLS 1.3 with HSTS enforced. All production databases, object storage, and automated backups are encrypted at rest using AES-256 via cloud-native key management (AWS KMS / GCP Cloud KMS), with key access restricted to production service roles.

**Why procurement rejects vague answers:** Answering only 'Yes, encrypted' without naming cipher strength (AES-256), transport version (TLS 1.2+), and backup coverage causes follow-up back-and-forth.

**Supporting evidence to attach:**
- Database encryption setting screenshot (e.g., RDS/Supabase Storage Encryption Enabled).
- SSL Labs A/A+ test output for your production domain.
- Data Protection section of your Security Overview.

## 3. How to answer 'Provide your latest third-party penetration test' when none exists
**Category:** Application Security

**Direct Answer:** Disclose that an external penetration test has not been completed yet, name the automated SAST and dependency scanning running in your CI/CD pipeline today, and give a planned test window.

> Not yet completed by an external firm. To mitigate application risk today, every pull request undergoes mandatory peer review plus automated static analysis (SAST), secret scanning, and daily dependency vulnerability alerts (Dependabot / npm audit) with critical patches deployed within 7 days. Our first independent third-party web application penetration test is scoped for [Target Quarter].

**Why procurement rejects vague answers:** Claiming an internal developer review or automated scanner counts as a 'third-party penetration test' fails technical scrutiny immediately.

**Supporting evidence to attach:**
- CI/CD workflow configuration showing automated SAST / dependency scanning.
- Documented vulnerability remediation SLA table (Critical <= 7 days, High <= 30 days).
- Written quote or target schedule if an external test is booked.

## 4. How to answer 'Do you have a documented Incident Response Plan?' as a small team
**Category:** Operations

**Direct Answer:** Confirm that you maintain a written Incident Response Plan led by your CTO or engineering lead, with explicit triage steps and a 72-hour customer notification commitment.

> Yes. [Company] maintains a written Incident Response Plan owned by the CTO and on-call engineering lead. The plan defines severity tiers, immediate containment (credential revocation and traffic isolation), root-cause investigation, and post-incident review. For any confirmed security incident affecting customer data, affected customers are notified without undue delay and no later than 72 hours after verification.

**Why procurement rejects vague answers:** Promising '24/7 dedicated SOC team' when you have 8 employees exposes you to misrepresentation risk; reviewers only need clear ownership and a notification SLA.

**Supporting evidence to attach:**
- One-page Incident Response Runbook with named incident commander role.
- Dedicated security contact email (security@yourdomain.com).
- Alerting configuration proof (Sentry, CloudWatch, or PagerDuty).

## 5. How to answer 'Do you support SAML 2.0 SSO, MFA, and RBAC?'
**Category:** Identity & Access

**Direct Answer:** Separate internal staff access (mandatory MFA, least privilege, same-day offboarding) from customer-facing authentication (email/OAuth/MFA today, SAML 2.0 SSO on Enterprise plans or roadmap).

> Internal access: 100% of employee access to cloud infrastructure, source code, and production databases requires hardware or TOTP MFA, role-based least privilege, and same-day revocation upon offboarding. Customer access: Our application supports role-based permissions and [MFA / Google OAuth today; SAML 2.0 SSO is available on Enterprise tiers / scheduled for Target Quarter].

**Why procurement rejects vague answers:** Blurring internal workforce MFA with customer-facing SSO confuses reviewers into thinking your engineers lack MFA on production.

**Supporting evidence to attach:**
- Identity provider policy screenshot showing enforced MFA for all staff.
- Offboarding checklist showing immediate token and account revocation.

## 6. How to answer physical data center and server rack security questions on cloud
**Category:** Infrastructure

**Direct Answer:** Explain that you operate zero on-premise servers and inherit physical data center access control, environmental safeguards, and NIST SP 800-88 media destruction from your public cloud provider.

> Inherited via cloud infrastructure (not applicable to company offices). [Company] operates 100% on [AWS / GCP / Cloudflare] with zero on-premise production servers. Physical facility access, biometric controls, CCTV monitoring, redundant power/cooling, and NIST SP 800-88 media destruction are managed by the cloud provider and audited under their SOC 2 Type II and ISO 27001 reports. Company endpoints enforce full-disk encryption and automatic screen lock.

**Why procurement rejects vague answers:** Leaving physical security rows blank or answering bare 'N/A' without explaining cloud inheritance makes procurement send the sheet back.

**Supporting evidence to attach:**
- Cloud provider compliance page link (AWS / GCP / Cloudflare SOC 2 & ISO 27001).
- Endpoint policy note confirming FileVault/BitLocker full-disk encryption.

## 7. How to answer 'Do you perform background checks and annual security training?'
**Category:** People Security

**Direct Answer:** State truthfully which hiring checks are performed where permitted by local law, and emphasize mandatory confidentiality agreements, least-privilege production access, and documented security onboarding.

> All personnel sign binding confidentiality and IP assignment agreements prior to system access and complete documented security onboarding covering phishing, credential hygiene, and data handling, reviewed annually. Pre-employment reference and identity verification are conducted for all hires; criminal background screening is [conducted for all US roles via Checkr / scoped to roles with production data access where legally permitted].

**Why procurement rejects vague answers:** Claiming universal global criminal checks when hiring internationally violates local labor laws in several jurisdictions and raises credibility flags.

**Supporting evidence to attach:**
- Employee Security Policy / Acceptable Use Policy acknowledgment log.
- Confidentiality (NDA) template header.

## 8. How to answer 'What are your backup frequency, RPO, RTO, and DR tests?'
**Category:** Resilience

**Direct Answer:** Give your exact automated backup cadence, cloud point-in-time recovery window, realistic RPO/RTO targets, and the cadence of restore verification drills.

> Production databases run automated encrypted daily backups with point-in-time recovery (PITR) retained for [7-30] days across multiple availability zones. Our target Recovery Point Objective (RPO) is [1 hour / 24 hours] and Recovery Time Objective (RTO) is [4 hours / 24 hours]. Backup restoration into an isolated staging environment is tested [quarterly / semi-annually] and logged.

**Why procurement rejects vague answers:** Writing 'RTO: 5 minutes' without multi-region active-active failover collapses if an enterprise architect asks for your last failover log.

**Supporting evidence to attach:**
- Cloud managed database backup schedule screenshot.
- Date-stamped log of your latest staging restore verification.

## 9. How to answer 'How do you manage vulnerabilities, patching, and audit logs?'
**Category:** Application Security

**Direct Answer:** Specify your automated scanning tools, concrete patching SLAs by severity, and centralized immutable log retention duration.

> Code repositories run continuous automated dependency and secret scanning (GitHub Dependabot / code scanning) on every pull request. Confirmed vulnerabilities are remediated under defined SLAs: Critical within 7 days, High within 30 days, and Medium within 90 days. Production authentication, admin actions, and infrastructure logs are aggregated centrally with restricted write-once access and retained for [90-365] days.

**Why procurement rejects vague answers:** Saying 'we update packages regularly' without numeric SLAs or log retention days fails standard SIG Lite grading.

**Supporting evidence to attach:**
- Vulnerability Remediation SLA table.
- Sample redacted audit log retention setting screenshot.

## 10. How to answer 'How is customer data returned or destroyed at contract end?'
**Category:** Privacy

**Direct Answer:** Commit to providing customer data export prior to termination, purging active production records within 30 days of written request, and letting encrypted backups expire on their rolling retention schedule.

> Customers may export their data in standard machine-readable formats (CSV/JSON) throughout the subscription term. Upon contract termination or verified deletion request, [Company] permanently deletes customer data from active production systems within 30 days and issues written confirmation upon request. Encrypted disaster-recovery backups cycle out automatically within [30-90] days.

**Why procurement rejects vague answers:** Promising 'instant deletion from all backups within 24 hours' is technically untrue for standard immutable cloud snapshots.

**Supporting evidence to attach:**
- Data Processing Addendum (DPA) deletion clause.
- Privacy Policy retention schedule.

## 11. How to answer 'How do you review and disclose third-party subprocessors?'
**Category:** Third-Party Risk

**Direct Answer:** Maintain a public subprocessor register listing each vendor's name, purpose, and region, and verify their SOC 2 or ISO 27001 status plus signed DPA before sending customer data.

> [Company] limits third-party subprocessors strictly to vetted enterprise infrastructure providers (such as AWS/Cloudflare, Stripe/Paddle, and transactional email providers). Before onboarding any subprocessor that handles customer data, we review their SOC 2 Type II or ISO 27001 attestation and execute a Data Processing Addendum (DPA). A current subprocessor list is published on our Trust Page with advance notice prior to material changes.

**Why procurement rejects vague answers:** Hiding core infrastructure vendors or forgetting analytics/email vendors causes legal redlines during DPA review.

**Supporting evidence to attach:**
- Published Subprocessor List table (Vendor, Purpose, Hosting Region).
- Executed DPA list summary.

## 12. How to answer 'Do you train AI models on customer data?' in 2026 questionnaires
**Category:** AI Governance

**Direct Answer:** State explicitly whether customer inputs are excluded from foundation model training by contract, name every AI subprocessor used, and clarify data retention duration.

> No. [Company] does not use customer data to train, fine-tune, or improve public or shared foundation AI models. Where AI features are enabled, inference runs solely over enterprise/commercial API tiers with contractual zero-training guarantees (and zero-data-retention where supported), or strictly within the user's browser with zero server transmission.

**Why procurement rejects vague answers:** Using consumer-grade AI endpoints or leaving AI subprocessor data retention ambiguous is the #1 deal blocker in 2026 enterprise reviews.

**Supporting evidence to attach:**
- AI Subprocessor disclosure with API commercial no-training terms reference.
- Explicit opt-out or client-side processing architecture note.
