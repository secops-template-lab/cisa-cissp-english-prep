# CISA Final Cram Sheet — Pre-Exam Compressed Memory Sheet

**Document ID:** CISA-FINAL-CRAM
**Version:** 1.0 · **Created:** 2026-12-20
**Exam outline referenced:** ISACA CISA Exam Content Outline, effective 1 August 2024
**Companion materials:** `00_CISA_Overview_and_Official_Outline.md` · `chapters/CH01`–`CH12` · `CISA_Question_Bank.xlsx`
**Use:** Read in the last 48 hours. Every line is a decision rule or a number the exam can test. Definitions are deliberately short; if a line is unfamiliar, go back to the matching chapter for the full explanation.

---

## 1. Exam Facts (Verified 2026-12-20)

- **150 multiple-choice questions · 240 minutes** (≈ 96 seconds per question) · computer-based at PSI centers or remote proctored.
- **Scaled score 200–800 · passing score 450.**
- **No penalty for wrong answers** — answer every question.
- **Domain-level results are informational only**; pass/fail is based on total scored items (pretest items are unscored).
- **Domain weights:** D1 Auditing Process **18%** · D2 Governance & Management of IT **18%** · D3 Acquisition, Development & Implementation **12%** · D4 Operations & Business Resilience **26%** · D5 Protection of Information Assets **26%**.
- **Languages** include English and Korean. **Official outline:** https://www.isaca.org/credentialing/cisa/cisa-exam-content-outline
- **All 240 questions in this track are original (Type C/D)** — none is a real ISACA exam item.

---

## 2. The CISA Decision Engine (6 Steps) and the Ten Traps

**Six steps, in order:**
1. **Audit objective** — what is being concluded?
2. **Auditor responsibility** — auditor evaluates/reports; management designs/operates/accepts risk.
3. **Business risk** — which risk is material to the objective?
4. **Evidence quality** — sufficient (quantity) and appropriate (relevance + reliability)?
5. **Control design and effectiveness** — does it address the risk, and did it operate?
6. **Independent, defensible action** — plan, test, report, escalate, follow up.

| Trap | Wrong answer sounds like | Right answer pattern |
|---|---|---|
| Auditor vs. operator | "Fix it now" | "Report the finding / recommend / follow up" |
| Existence ≠ effectiveness | "Policy exists / tool deployed" | "Evidence it operated over the period" |
| Weak evidence | "Management said / photocopy / verbal" | "Original, system-generated, direct, external, corroborated" |
| Scope limitation | "Skip test / accept assurance" | "Document → communicate → escalate → assess conclusion impact" |
| Risk ownership | "Close on a promise / auditor accepts" | "Management owns risk; escalate beyond appetite; verify remediation" |
| RTO/RPO/MTD | "RPO = recovery time" | "RTO = time to restore; RPO = data loss; MTD = max outage; RTO ≤ MTD" |
| Backup vs. restore | "Backup job success" | "Restore test, integrity, separate keys, immutable/offline copy" |
| Legacy reflex | "Every DevOps deploy needs manual CAB" | "Evaluate automated pipeline gates as the control of record" |
| Encryption ≠ key control | "Data is encrypted" | "Where are the keys? HSM/vault, separate, rotated" |
| Tool → turn it off | "IPS blocks business traffic → disable IPS" | "Tune, detect-only baseline, monitor exceptions" |

**Eliminate answer choices that:** make the auditor operate a control · accept risk for management · skip/accept weak evidence · are absolute ("all", "never", "guarantee", "eliminate risk") · address a technical issue instead of the audit objective · bypass governance/independence.

---

## 3. Domain 1 — Information System Auditing Process (18%)

- **Audit purpose:** independent assurance that IS are protected, controlled and provide value. **Reasonable assurance**, not absolute.
- **ITAF structure:** General **1000** (charter 1001, independence 1002, objectivity 1003, reasonable expectation 1004, due care 1005, proficiency 1006, assertions 1007, criteria 1008) · Performance **1200** (risk in planning 1201, scheduling 1202, engagement planning 1203, performance & supervision 1204, evidence 1205, other experts 1206, irregularities/illegal acts 1207) · Reporting **1400** (reporting 1401, follow-up 1402) · Guidelines 2000/2200/2400 (sampling **2208**). **ITAF 5th ed.** released 26 Feb 2026: digital trust, AI audit guidance, analytics, continuous assurance.
- **ISACA Code of Ethics (7):** support standards · objectivity/due care · lawful conduct · confidentiality · competency · disclose significant facts · professional education. Complaint → Report of Alleged Violation to ISACA.
- **Charter:** board/audit committee approved; purpose, authority, scope, access, independence, reporting lines. **Functional reporting → audit committee; administrative → senior management.**
- **Audit risk model:** **AR = IR × CR × DR.** Auditor controls **detection risk**. High control risk → more substantive testing. DR = AR ÷ (IR × CR).
- **Materiality:** lower threshold → more extensive procedures.
- **Audit types:** compliance (rules) · operational/performance (efficiency & effectiveness) · financial · integrated · forensic · readiness assessment (advisory, no opinion) · SOC 1 (financial reporting controls) · SOC 2 (Trust Services Criteria; Type 1 = point-in-time design; Type 2 = operating effectiveness over a period) · ISO/IEC 27001 certification.
- **Risk-based plan:** audit universe → risk scoring (business impact, threats, vulnerabilities, control maturity, prior findings, change, regulation) → prioritize → **audit committee approves** → revise for material change (ITAF 1202.3).
- **Controls:** preventive (block) · detective (find) · corrective (restore) · directive (instruct) · compensating · ITGC (access, change, operations, backup) · application (input, processing, output).
- **Evidence:** sufficiency = quantity; appropriateness = relevance + reliability. Reliability: auditor direct > indirect · external > internal · original > copy · system-generated (effective controls) > manual · documentary > oral · corroborated > single. **Inquiry alone never sufficient; management representation is not a substitute.**
- **Sampling:** tests of controls = attribute; substantive = variable. Statistical (quantified risk) vs. non-statistical. Sampling risk (wrong conclusion because sample not representative: **incorrect acceptance** = miss a problem; **incorrect rejection** = extra work) vs. **non-sampling risk** (wrong population/procedure/interpretation — remains at 100% testing).
- **Sample size ↑** when confidence ↑, expected deviation ↑, tolerable deviation ↓. Population size has minimal effect.
- **Evaluate attribute sample:** upper deviation rate vs. tolerable deviation rate → exceeds = no reliance → expand/substantive/report.
- **Projection (ratio):** (sample error ÷ sample value) × population value. Example: $2,000 ÷ $1,000,000 × $50,000,000 = **$100,000**.
- **MUS/PPS:** sampling unit = currency unit; biased toward large items. Discovery sampling: expect zero deviations. Stop-or-go: early stop.
- **ADA/CAATs:** first verify **data completeness & accuracy** (record counts, control totals, gaps, duplicates, reconciliation). Techniques: test data · **ITF** (dummy records in production) · parallel simulation (auditor software on real data) · EAM/SCARF · snapshot · GAS. Audit algorithms need validation (logic, bias, data, reproducibility).
- **Report contents (ITAF 2401):** standards statement · scope/period/nature/extent/limitations · summary of work · findings with evidence · management response + date · intended recipients & circulation restrictions · signatures/date. Finding format: **condition – criteria – cause – effect – recommendation**.
- **Conclusions:** unqualified · qualified (material, not pervasive: exception or scope limitation) · adverse (material + pervasive nonconformity) · disclaimer (material + pervasive limitation). Subsequent events: no duty to search; written representation.
- **Follow-up (1402):** verify planned & timely appropriate action; report to audit committee; **risk accepted beyond appetite → escalate to senior management + audit committee/board**; auditor never accepts risk.
- **QAIP:** internal = ongoing supervision/review; **external assessment at least every 5 years** (independent qualified assessor; IIA Standard 1312).

---

## 4. Domain 2 — Governance and Management of IT (18%)

- **Compliance is management's responsibility.** Auditor evaluates identification → policy → control → monitoring → remediation; seek legal/compliance corroboration.
- **Three lines of defense:** 1st business/IT owns risk · 2nd risk & compliance oversight/challenge · 3rd internal audit independent assurance. External audit is outside.
- **Governance vs. management:** governance = **evaluate, direct, monitor (EDM)**; management = plan/build/run/monitor (APO, BAI, DSS, MEA).
- **Bodies:** board → strategy, risk appetite, oversight · audit committee → audit charter/plan, findings, risk acceptance beyond appetite · IT steering committee → prioritize/oversee IT investments & alignment · CIO/CISO → strategy/program (security independent of IT operations) · PMO → standards/portfolio.
- **COBIT 2019:** **40 objectives**; domains **EDM** (governance) + **APO, BAI, DSS, MEA** (management); **7 governance components** (processes; organizational structures; information flows & items; people, skills & competencies; culture, ethics & behavior; policies & procedures; services, infrastructure & applications); capability levels 0–5; goals cascade; design factors. *(COBIT 7 launched 19 Nov 2026 — same five domains/40 objectives; COBIT 2019 available until 31 Dec 2027.)*
- **ISO/IEC 38500 (2024 edition):** governance of IT — model: evaluate, direct, monitor; 2024 edition aligned to ISO 37000 governance outcomes; 2015 edition's six principles: responsibility, strategy, acquisition, performance, conformance, human behaviour.
- **Policy hierarchy:** policy (what/why; board/SM approved) → standard (mandatory specifics) → procedure (step-by-step how) → guideline (advisory) → baseline (minimum config). Review at least annually + after major change. Exceptions: documented, risk-assessed, time-bound, owner-approved, reviewed.
- **Enterprise architecture:** baseline + target + transition roadmap; layers business/data/application/technology; TOGAF ADM; architecture review board; conformance + approved exceptions.
- **ERM vocabulary:** **capacity** (max bearable) > **appetite** (willing to pursue) > **tolerance** (allowed variation) > **limit** (quantified threshold). Inherent (before controls) vs. residual (after) → compare to appetite. Responses: avoid, mitigate, transfer, accept. **Risk owner = accountable manager.**
- **COSO ERM 2017 (5 components):** Governance & Culture · Strategy & Objective-Setting (defines risk appetite) · Performance · Review & Revision · Information, Communication & Reporting. **ISO 31000:2018** = principles/framework/process (guidance, not certifiable).
- **Quantitative risk (classic):** **SLE = asset value × exposure factor**; **ALE = SLE × ARO**. (Annualized loss expectancy; used to compare risk treatment costs.)
- **KRI = leading risk-exposure signal** (overdue critical patches, failed access reviews) · **KPI = achievement of objectives** (availability, resolution time). Effective KPI: tied to objective, reliable data, comparable over time, owner, thresholds, escalation.
- **Privacy:** lawfulness/fairness/transparency · purpose limitation · **minimization** · accuracy · storage limitation · integrity/confidentiality · accountability. Privacy by design (7 principles). Rights: **access** (copy), rectification, erasure, restriction, **portability**, objection, automated decisions. PIA/DPIA · DPO · records of processing · breach notification · cross-border safeguards. Pseudonymization ≠ anonymization ≠ encryption.
- **Data roles:** **owner** = accountable business executive (classification, access approval) · **steward** = day-to-day quality, definitions, standards · **custodian** = technical protection (DBA/IT). Classification: Public/Internal/Confidential/Restricted. Data quality: accuracy, completeness, timeliness, validity, consistency, uniqueness.
- **Vendor lifecycle:** business case → due diligence/risk assessment → selection (RFP with pre-defined weighted criteria, independent scoring) → contract → onboarding → ongoing monitoring → periodic review → exit.
- **Contract clauses:** SLA + remedies · **right to audit / regulatory access** · security & breach notification · data ownership, location, return, secure deletion · subcontractor approval & flow-down · BC/DR commitments · liability/indemnity/insurance · termination + **exit/transition assistance** · escrow (licensed software).
- **Third-party risks:** concentration (single provider/region), fourth-party (subcontractor), lock-in, exit readiness, supply-chain integrity. **Service credits ≠ risk resolved.**
- **SOC reports:** check scope, period, exceptions, **CUECs (user entity must implement them)**.
- **SLA/OLA/underpinning contract:** SLA customer target; OLA internal teams; underpinning contract third party. Validate the **measurement definition, source data and exclusions**.
- **QA vs QC:** QA = process, proactive, prevents defects; QC = output, detective, detects defects. CSA = management self-assessment, not independent audit evidence.
- **IT resource management:** competency/skills inventory mapped to roles & strategy; training, cross-training, succession; budget aligned to strategy; asset lifecycle.

---

## 5. Domain 3 — Acquisition, Development and Implementation (12%)

- **Charter** authorizes project (objectives, scope, sponsor, roles, authority). **Business case** justifies investment (options, TCO, benefits, risks, alignment); **sponsor/business owner accountable for benefits**; **PIR typically 6–12 months after go-live**.
- **Feasibility:** technical · economic · operational (people/process fit) · schedule · legal/regulatory.
- **Stage gates:** governance go/no-go at milestones; failing project should be stopped.
- **EVM:** **CV = EV − AC** · **SV = EV − PV** · **CPI = EV ÷ AC** · **SPI = EV ÷ PV** · **EAC = BAC ÷ CPI** · **ETC = EAC − AC** · **VAC = BAC − EAC**. Negative CV/SV = over budget / behind schedule. Example: PV 500k, EV 450k, AC 480k → CV −30k, SV −50k, CPI 0.94, SPI 0.90.
- **Methodologies:** waterfall (sequential, documentation, phase gates; stable requirements) · iterative · prototyping (working model, user refinement) · RAD (fast, user workshops) · spiral (risk-driven) · agile/scrum (sprints, backlog, definition of done) · **DevOps/CI-CD/DevSecOps (automated pipeline gates = control of record)**.
- **Auditor in DevOps:** evaluate peer review, automated tests, SAST/DAST/SCA, segregation developer ≠ deployer, pipeline access, immutable logs, deployment approval; do not insist on manual CAB tickets.
- **SDLC phases:** planning → requirements (functional + non-functional + security) → design (threat modeling) → development → testing → implementation → maintenance. **Requirements traceability matrix** links requirements to design, code, tests.
- **Segregation:** developers never deploy to production; independent code review; separate release role; segregated DEV/SIT/UAT/PROD; no production data in test without masking.
- **Application controls:** input (authorization, validation, batch/hash totals, sequence check, duplicate detection, check digit) · processing (run-to-run totals, reasonableness, limit, matching, error handling, referential integrity) · output (distribution, reconciliation, exception reports).
- **Interface completeness + exactly-once:** sequence check + **control totals reconciliation** + duplicate detection (unique transaction ID/idempotency).
- **Acquisition:** RFP pre-defined weighted criteria · COTS/SaaS vendor due diligence · SOC 2/ISO 27001 · right to audit · **source code escrow** · data return/exit · SLA · liability.
- **Implementation testing levels:** unit (developer) · integration (interfaces) · system (specifications, functional + non-functional) · **regression** (side effects on existing functionality) · **UAT (business users, realistic scenarios, formal sign-off by business owners)** · security (VA/PT) · performance/load/stress · pilot/parallel run.
- **Test evidence:** test cases + expected results, traceability, defect management, coverage, independent tester for critical systems, retained evidence; missing evidence = finding; "tested informally" is not evidence.
- **Go/no-go readiness:** UAT sign-off · critical defects closed/accepted · security & performance tests · rollback plan · training · support readiness · migration reconciled · formal decision.
- **Change types:** standard (pre-approved, low-risk, documented, logged) · normal (CAB approval) · **emergency (streamlined approval + retrospective review within defined window + documentation)**. CAB assesses/authorizes — does not design, implement or audit.
- **Configuration/release:** CI · CMDB · **baseline = approved state** · configuration audit detects drift/unauthorized change · version control + branch protection + peer review · release approval + post-deployment verification against approved package + backout.
- **Change freeze:** restrict non-emergency changes during critical periods (year-end close, regulatory reporting, peak payments).
- **Migration/data conversion:** extract → profile/clean → map → transform → load → **reconcile record counts AND financial totals/hashes** → trial conversion/parallel run → cut-off → sign-off. **Counts match ≠ accurate.**
- **PIR:** 6–12 months after go-live; benefits vs. business case, requirements, control effectiveness, operational stability, lessons learned; independent of project team; reported to governance.

---

## 6. Domain 4 — Operations and Business Resilience (26%)

### 6.1 Operations

- **Asset management:** inventory = ownership, location, classification, criticality, lifecycle; reconcile with discovery scans; **secure disposal = sanitization (clear/purge/destroy) + certificate + authorized + inventory update** (delete/format ≠ secure).
- **Scheduling:** restricted scheduler access · segregation operators vs. developers (no script writing by job runners) · **job dependency/predecessor-success conditions** · restart/recovery procedures · schedule changes through change control + logs · verify job success (return codes, control totals).
- **Interfaces:** data contract, authentication, encryption, **control totals reconciliation**, duplicate detection, error handling/reprocessing, monitoring, logging.
- **Availability:** **Availability = MTBF ÷ (MTBF + MTTR) × 100** (990 / 1000 = 99%). Downtime per 30-day month (43,200 min): **99% ≈ 7.2 h · 99.9% ≈ 43 min · 99.95% ≈ 21.6 min · 100% = 0**.
- **Capacity:** thresholds (e.g., 70/85/95%), utilization trends, forecast vs. business growth, action before limit; storage/CPU/memory/tablespace/bandwidth; SPOF elimination.
- **Incident vs. problem:** incident = restore service fast · **major incident** = high impact × urgency, escalation/communication · problem = root cause · **known error** = root cause known + workaround, permanent fix pending · **priority = impact × urgency**. Metrics: MTTR, MTTD, SLA compliance, backlog, **% incidents linked to problem records**, recurring incident rate.
- **Patch management:** inventory → monitor advisories → risk assess → test → approve → deploy within **risk-based timeline** (emergency timeline for critical internet-facing) → verify → exception: risk owner approval + compensating controls + expiry. Common finding: unpatched internet-facing systems, open-ended exceptions.
- **Log management (NIST SP 800-92):** log who/what/when/where/result + before/after values for sensitive changes; centralized; **append-only/WORM**; **NTP time sync**; restricted access; defined retention; **independent review** of exceptions; alert on logging failure.
- **SLA:** define measurement, source, exclusions, reporting, remedies; **validate the data and calculation**; service credits do not resolve operational risk.
- **Database (4A11):** DBA privileged access monitored and reviewed · **DB audit trail** (who/what/when/before-after) · no shared accounts · least privilege/JIT · separation DBA vs. app owner · masking/encryption · test data masked · backup/restore tested · DBMS patched.
- **EUC/shadow IT:** inventory critical EUC · owner · version control · input/output review (maker-checker) · access restriction · change documentation · test macros · compensating controls.

### 6.2 Business Resilience

- **BIA (business-process-owner led, IT supported):** critical processes, impact over time (financial, customer, legal, reputational), dependencies, criticality → outputs **RTO, RPO, MTD**. Review at least annually or on major change.
- **Definitions:** **RTO** = max time to restore · **RPO** = max data loss in time · **MTD/MAO** = max tolerable downtime before unacceptable impact · **RTO ≤ MTD** · RTO/RPO are **business decisions**.
- **Backups:** full · **incremental** = since last backup of any type (restore = full + all incrementals) · **differential** = since last full (restore = full + latest differential) · snapshot (point-in-time, may not be independent) · replication/journaling (low RPO; corruption replicates too; needs separate immutable copy).
- **Example:** full Sunday + daily incremental; corruption Thursday morning → restore Sunday full + Mon + Tue + Wed incrementals (**4 sets**).
- **3-2-1-1-0:** 3 copies, 2 media, 1 offsite, **1 offline/immutable**, **0 errors** (verified restores).
- **Restore testing is the proof** — verify data integrity and restore time against RTO; job success ≠ restorable; **keys stored separately from backups**; offsite media encrypted + secure transport + access control + chain of custody.
- **BCP:** enterprise-wide (people, facilities, technology, data, suppliers, communications); governance, activation authority/criteria, critical processes & recovery priorities, strategies, alternate sites, communications, testing, maintenance. Test **at least annually + after major change**; plan available when primary site is down (offsite/hard copy).
- **Alternate sites:** **hot** (fully configured, replicated, fastest, most expensive) · **warm** (partial, moderate) · **cold** (space/infrastructure only, cheapest, longest) · mobile · reciprocal agreement.
- **BCP/DRP tests (low → high assurance/risk):** checklist review → tabletop/walkthrough → simulation → parallel test → **full interruption test** (highest assurance, highest risk, management approval).
- **DRP:** subset of BCP for IT systems recovery; phases **activation/notification → recovery → reconstitution**; alternate site, restoration procedures, dependencies, vendor contacts. Recovery gap vs. RTO → report, remediate or business formally accepts risk, then retest.
- **Operational resilience:** anticipate, withstand, recover, adapt; no single point of failure; geographic diversity; third-party dependency; impact tolerances; regulator reporting and board oversight (DORA, Basel operational-resilience principles).

---

## 7. Domain 5 — Protection of Information Assets (26%)

### 7.1 Frameworks, governance, physical

- **ISO/IEC 27001:2022:** ISMS requirements; **Annex A 93 controls** — organizational 37, people 8, physical 14, technological 34. ISO/IEC 27002:2022 implementation guidance.
- **NIST CSF 2.0:** **Govern, Identify, Protect, Detect, Respond, Recover.** NIST SP 800-53 Rev. 5 control catalog (20 families). CIS Controls v8.1. PCI DSS v4.0.1.
- **Physical:** layered access · **mantrap** · badge + biometric/PIN · visitor escort + log · CCTV · access logs reviewed/recertified; **fire suppression clean agent/inert gas** (water damages electronics) + early detection; HVAC; water sensors; **UPS (short ride-through) + generator (extended, tested)**; media in fire-safe storage.
- **Logon banner:** legal notice that access is restricted to authorized users and activity may be monitored.

### 7.2 Identity and access management

- **Sequence:** identification → authentication → authorization → accountability.
- **Factors:** know (password/PIN) · have (smart card/token/FIDO2) · are (biometric) · somewhere you are · something you do. **MFA = different factor categories.**
- **Biometrics:** **FAR** (impostor accepted) vs **FRR** (legit rejected); easier threshold → **FAR ↑ FRR ↓**; **CER/EER** where FAR = FRR (lower = better).
- **Access models:** **DAC** (owner discretion) · **MAC** (labels/clearance) · **RBAC** (roles/job function) · **ABAC** (attributes: user, resource, action, environment) · rule-based (time etc.).
- **Lifecycle:** request → **owner approval** → least privilege/need-to-know → role template → periodic **review/recertification** (also on role change) → transfer: remove old/add new → **termination: disable immediately** + HR-to-access reconciliation.
- **Privileged access (PAM):** individual accounts (no shared/generic), vaulting, **just-in-time elevation**, approval, session recording, monitoring, review; break-glass accounts sealed + alerted.
- **SoD conflict unavoidable → compensating controls (independent review, dual control, monitoring) + time-bound documented risk acceptance.**
- **SSO/federation:** SAML 2.0 / OIDC / Kerberos; test trust configuration, assertion validation (signature, audience, expiry, destination), **MFA at IdP**, provisioning/deprovisioning, session management.
- **Passwords:** length over complexity; **salted slow hash (bcrypt/scrypt/Argon2/PBKDF2)**; never plaintext, reversible encryption, or unsalted MD5/SHA-1; lockout/rate limiting; breached-password checks.

### 7.3 Cryptography and PKI

- **Symmetric** = one shared key, fast, bulk data (**AES-128/256**). **Asymmetric** = public/private pair (**RSA-2048+**, **ECC P-256+**), slow, key exchange & signatures. **Hybrid** = asymmetric handshake/key exchange + symmetric session (TLS).
- **Hashing** = one-way fixed-length digest (**SHA-256/SHA-3**; MD5/SHA-1 weak), salt per password, **HMAC** keyed integrity. **Digital signature** = hash + private key → integrity, authenticity, non-repudiation.
- **States:** at rest (TDE, disk encryption) · in transit (TLS, IPsec, SSH) · in use.
- **Key management:** strong random generation → **HSM/key vault separate from data** → separation of duties → rotation → backup with split knowledge/dual control → destruction. Deprecated: DES, 3DES, RC4, MD5, SHA-1.
- **PKI:** **CA** (root → intermediate) issues certs; **RA** verifies identity; certificate binds **public key to identity** (issuer, validity, subject, serial, extensions); lifecycle enroll → issue → use → renew → **revoke (CRL/OCSP)** → expire; protect private key; monitor expiry.

### 7.4 Network, endpoint, DLP, monitoring

- **Zones:** internet → DMZ → internal → restricted. **Segmentation/micro-segmentation stops lateral movement.**
- **Firewall rule hygiene:** default deny; specific src/dst/service; **no any-any**; owner + justification; periodic review; logging.
- **IDS = passive detect/alert · IPS = inline detect/block.** Signature (known, fewer FP) vs. anomaly (unknown, more FP). Tune; detect-only before block.
- **WAF = HTTP/HTTPS application layer** (SQLi, XSS, OWASP Top 10). **NGFW** = stateful + app awareness + IPS. **NAC** = device posture.
- **Email:** **SPF** (authorized senders) · **DKIM** (signature) · **DMARC** (policy + reports). Secure email gateway for malware/spam.
- **Zero trust (NIST SP 800-207):** no implicit trust by network location; verify identity + device per request; least privilege; micro-segmentation; continuous monitoring.
- **Endpoint:** EPP/AV signature-based · **EDR** behavioral telemetry + investigation + response (isolate host, kill process) · tamper protection · coverage vs. asset inventory.
- **DLP:** network / endpoint / email / CASB; detection = keywords, regex, **exact data fingerprinting**, ML, labels; actions alert/block/quarantine/encrypt; **tune to reduce false positives**, integrate incident workflow, measure alert quality. Ignored alerts = no control.
- **SIEM:** centralize, normalize, correlate → alerts · **SOAR** playbooks · **UEBA** behavior baselines · SOC 24/7 tiered · **MTTD** (detect) · **MTTR** (respond/resolve) · log source completeness, time sync, integrity, retention (PCI: 12 months, 3 months immediately available) · **tool deployed ≠ monitored**.

### 7.5 Attacks, testing, incident response, forensics

- **Attacks:** malware (virus, worm, trojan, ransomware, rootkit, logic bomb, botnet) · phishing/spear/whaling/vishing/smishing/**BEC** · SQLi, XSS, CSRF · MITM, spoofing, DDoS · credential stuffing, password spraying, MFA fatigue, pass-the-hash · supply chain, insider, APT, zero-day. Map to **MITRE ATT&CK**.
- **VA** = identify/report vulnerabilities (scan/config review). **PT** = authorized **exploitation** demonstrating impact; black/gray/white box. **ROE:** written authorization, scope, timing, prohibited actions, emergency contacts, data handling, reporting — approved by management. **SAST/DAST/IAST/SCA/fuzzing**; red/blue/purple teams; annual for critical systems + remediation retest.
- **Incident response:** policy, plan/playbooks, **CSIRT**, communications, legal/regulator notification timelines. **NIST SP 800-61 Rev. 3 (April 2025) = CSF 2.0 functions** (Govern, Identify, Protect, Detect, Respond, Recover); classic phases Preparation → Detection & Analysis → Containment/Eradication/Recovery → Post-Incident (lessons learned).
- **Forensics:** preserve evidence · **order of volatility:** CPU registers/cache → RAM → network state/temp files → disk → backups/archives · **write blocker**, bit-by-bit image, **hash verification**, work on copies, **chain of custody**, secure storage, qualified examiner, independence.

### 7.6 Cloud, container, AI, mobile/IoT

- **Cloud models:** IaaS/PaaS/SaaS; public/private/hybrid/community (NIST SP 800-145).
- **Shared responsibility:** provider = physical/host/hypervisor; IaaS customer = guest OS/middleware/app/data; PaaS/SaaS provider = platform/app; **customer ALWAYS owns data, identities, access policies, configuration, logging settings, compliance accountability**.
- **Cloud assurance:** **SOC 2 Type 2** (Trust Services Criteria) · SOC 1 · ISO/IEC 27001 (scope/validity) · **CSA CCM v4.1 (207 controls, 17 domains)/CAIQ** · right to audit · **CUECs** · subcontractors · scope/period/exceptions.
- **Cloud controls:** least-privilege IAM (no long-lived keys, federation, MFA) · org guardrails blocking public access · **BYOK/HYOK** keys in HSM/vault · encryption in transit/at rest · network segmentation/private endpoints · centralized logging · **CSPM** continuous posture · **CASB** shadow cloud visibility/DLP · data residency (contract + config + attestation + monitoring) · immutable cross-account backups · exit/portability/deletion · concentration risk.
- **Virtualization:** hypervisor Type 1/2; VM escape, hypervisor patching, VM sprawl, insecure snapshots, exposed management plane; hypervisor hardening + restricted management access.
- **Containers/Kubernetes:** scan images · minimal trusted base · sign images · approved registry · no `latest` · non-root · RBAC least privilege · secrets manager (not plain env) · network policies · admission controllers · API server not public · audit logs · runtime detection.
- **Serverless:** bank owns code, dependencies, **execution role least privilege**, **input validation (event injection)**, logging/tracing; provider owns servers/OS.
- **AI:** **NIST AI RMF 1.0 = GOVERN · MAP · MEASURE · MANAGE**; trustworthy AI = valid/reliable, safe, secure/resilient, accountable/transparent, explainable, privacy-enhanced, fair with bias managed. **ISO/IEC 42001:2023 = AI Management System (AIMS)**.
- **Model risk:** inventory/owner · purpose/limits · data quality · independent validation · **bias/fairness testing** · explainability · human oversight · change control · **drift monitoring** · third-party due diligence. **GenAI risks:** hallucination, data leakage, prompt injection, insecure output, IP/training data, overreliance.
- **Mobile/BYOD:** MDM + MAM work profile · device encryption · compliance checks · **conditional access** · app vetting · jailbreak detection · remote wipe corporate data · BYOD privacy policy.
- **Wireless:** **WPA2/WPA3-Enterprise + 802.1X** unique credentials · separate isolated guest SSID · rogue AP detection/WIPS · disable WPS · WEP/weak PSK = bad.
- **IoT:** default credentials, unpatched firmware, no logging → inventory + segmentation + no internet by default + credential change + update plan + monitoring.
- **Shadow IT:** discover (CASB/SSO/network/expense) → risk-rank → approve with secure alternatives → DLP integration → policy + awareness. **RPA** = bot identity (credentials, change control, logging, SoD). **DLT/smart contracts:** governance, code review/change control, key management, privacy (avoid personal data on-chain), consensus/node governance, reconcile off-chain. **Quantum:** crypto inventory, crypto-agility.

---

## 8. Numbers to Memorize in 60 Seconds

| Item | Value |
|---|---|
| Questions / time / pass | 150 · 240 min · scaled **450/800** (range 200–800) |
| Domain weights | 18 / 18 / 12 / 26 / 26 |
| Seconds per question | 96 |
| Audit risk | AR = IR × CR × DR |
| Ratio projection | sample error ÷ sample value × population value |
| Availability | MTBF ÷ (MTBF + MTTR); 990/1000 = 99% |
| Downtime / 30-day month | 99% ≈ 7.2 h · 99.9% ≈ 43 min · 99.95% ≈ 21.6 min |
| EVM | CV = EV − AC · SV = EV − PV · CPI = EV/AC · SPI = EV/PV · EAC = BAC/CPI |
| Quantitative risk | SLE = asset value × EF · ALE = SLE × ARO |
| External QA (audit function) | at least every **5 years** |
| BCP/DR test | at least **annually** + after major change |
| PIR timing | **6–12 months** after go-live |
| Backup sets example | Sun full + Mon/Tue/Wed incremental = 4 sets (Thu morning failure) |
| 3-2-1-1-0 | 3 copies · 2 media · 1 offsite · 1 offline/immutable · 0 errors |
| ISO/IEC 27001 Annex A | 93 controls: 37 org · 8 people · 14 physical · 34 tech |
| COBIT 2019 | 40 objectives · 5 domains (EDM, APO, BAI, DSS, MEA) · 7 components |
| CSA CCM v4.1 | 207 controls · 17 domains |
| NIST CSF 2.0 | 6 functions: Govern, Identify, Protect, Detect, Respond, Recover |
| NIST AI RMF 1.0 | GOVERN, MAP, MEASURE, MANAGE |
| ITAF series | 1000 general · 1200 performance · 1400 reporting · 2000/2200/2400 guidelines (2208 sampling) |
| PCI DSS logging retention | 12 months, 3 months immediately available |

---

## 9. English Terminology — Must-Know Triplets

- **sufficiency / appropriateness / relevance** — quantity / quality / fit to assertion
- **inherent risk / control risk / detection risk** — before controls / controls fail / auditor misses
- **inherent risk / residual risk / risk appetite** — before controls / after controls / willingness to accept
- **risk capacity / risk appetite / risk tolerance** — max bearable / chosen / allowed variation
- **RTO / RPO / MTD** — restore time / data loss / max tolerable outage
- **incident / problem / known error** — restore / root cause / cause known + workaround
- **preventive / detective / corrective** — block / detect / restore
- **vulnerability assessment / penetration test / red team** — identify / authorized exploit / adversarial simulation
- **IDS / IPS / WAF** — detect / block inline / application layer
- **EDR / SIEM / SOAR** — endpoint detect & respond / log correlation / automated playbooks
- **DLP / CASB / CSPM** — data exfiltration / cloud usage control / cloud posture
- **SOC 1 / SOC 2 Type 1 / SOC 2 Type 2** — financial reporting / point-in-time design / operating effectiveness over period
- **RACI / SoD / least privilege / need-to-know** — responsibility matrix / separation / minimum access / job need
- **hashing / encryption / digital signature** — integrity one-way / confidentiality reversible / authenticity non-repudiation
- **CA / RA / CRL / OCSP** — issues certs / verifies identity / revocation list / revocation status
- **BCP / DRP / BIA / PIR** — enterprise continuity / IT recovery / impact analysis / post-implementation review
- **UAT / regression / go/no-go / cutover** — business acceptance / side-effect test / readiness decision / switchover
- **RPA / EUC / shadow IT / BYOD** — software bots / end-user computing / unapproved IT / personal devices
- **materiality / scope limitation / qualified / adverse / disclaimer** — threshold / evidence unavailable / except-for / material+pervasive nonconformity / material+pervasive limitation

---

## 10. Last 48-Hour Plan and Exam-Day Tactics

**Day −2:** Read Sections 2–8 of this sheet. Re-attempt only your flagged wrong questions in `CISA_Question_Bank.xlsx` (filter by chapter and difficulty) — do not take new full mocks.
**Day −1:** Read the "1-Minute Compressed Cram Notes" of the four weakest chapters (CH01–CH12). Sleep. Skim the Numbers table in the morning.
**Exam day:** 96 seconds/question; three-pass method — answer straightforward questions, flag long scenarios, return. Read the qualifier (FIRST/BEST/MOST/PRIMARY/EXCEPT/LEAST) before the options. If two options seem right, ask: *which one is the auditor's action, based on sufficient evidence, prioritized by business risk?* If still tied, choose the one that reports/escalates/verifies rather than operates/accepted/assumes. Answer every question — no penalty for wrong answers.

**Final sanity checks:**
- Auditor ≠ operator. Management owns controls and risk.
- Evidence before conclusion. Restore test before "backups work." Key management before "encrypted."
- All five domains are tested; Domains 4 and 5 together are 52% — never skip operational resilience, incident/problem, access management, network and crypto basics.
- When the stem describes a control exception: evaluate significance → expand/assess reliance → report → follow up.
- When the stem describes a risk beyond appetite: escalate to senior management and the audit committee/board.

---

*End of CISA Final Cram Sheet. Source authority: ISACA CISA Exam Content Outline (effective 1 Aug 2024), ISACA Certification Exam Candidate Guide, ISACA ITAF, ISACA Code of Professional Ethics; NIST CSF 2.0, SP 800-53r5, SP 800-30r1, SP 800-34r1, SP 800-61r3, SP 800-207, AI RMF 1.0; ISO/IEC 27001:2022, 27002:2022, 22301:2019, 31000:2018, 42001:2023; CSA CCM v4.1; OWASP Top 10; CIS Controls v8.1; PCI DSS v4.0.1.*
