# CISSP 12-Chapter English Course — Overview and Official Exam Outline

**Track:** Track 2 — CISSP (12 Chapters, 240 Original Questions)
**Language:** English only
**Version:** 1.0 (built 2026-12-20)
**Exam Outline Basis:** ISC2 CISSP Exam Outline effective **April 15, 2024** (current for exams taken through **April 14, 2027**)
**Upcoming Outline:** ISC2 CISSP Exam Outline effective **April 15, 2027** (tracked in this document and flagged chapter by chapter)

> **Notice.** This course contains original study material. It does not reproduce live exam items, unauthorized exam dumps, or recalled questions. Question source types are labeled C (original exam-style question based on the official outline) or D (original scenario question based on verified topic trends). All references point to official ISC2, NIST, ISO, OWASP, IETF, and other authoritative public sources.

---

## 1. Official CISSP Exam Facts (2024 Outline)

The following facts are taken from the ISC2 CISSP Exam Outline effective April 15, 2024 and the ISC2 CISSP CAT information page.

| Item | Official Detail |
|---|---|
| Certification | Certified Information Systems Security Professional (CISSP) |
| Prerequisite experience | Minimum five years cumulative, full-time paid experience in two or more of the eight CISSP domains (a post-secondary degree in CS/IT may satisfy up to one year; an approved credential may satisfy up to one year; part-time and internships may count). Candidates without the experience may become an Associate of ISC2 and have six years to earn the experience. |
| Exam length | 3 hours maximum |
| Number of items | 100–150 items (Computerized Adaptive Testing) |
| Item format | Multiple-choice and advanced innovative items |
| Passing grade | 700 out of 1000 points |
| Exam languages | Chinese (Simplified), English, German, Japanese, Spanish |
| Testing | ISC2 Authorized PPC and PVTC Select Pearson VUE Testing Centers |
| Accreditation | ANSI/ISO/IEC Standard 17024 |

**Official source:** ISC2 CISSP Certification Exam Outline page — <https://www.isc2.org/certifications/cissp/cissp-certification-exam-outline>
**Official PDF (2024 outline):** <https://www.isc2.org/-/media/Project/ISC2/Main/Media/documents/exam-outlines/CISSP-Exam-Outline-April-2024-English.pdf>
**ISC2 CISSP CAT:** <https://www.isc2.org/certifications/cissp/cissp-cat>
**Exam refresh FAQ (April 2024):** <https://www.isc2.org/certifications/cissp/cissp-exam-refresh-faq>

---

## 2. CISSP Domains and Official Weights (Effective April 15, 2024)

| # | Domain (2024 Outline) | Official Weight | Mapped Chapters |
|---|---|---|---|
| 1 | Security and Risk Management | **16%** | CH01, CH02 |
| 2 | Asset Security | **10%** | CH03 |
| 3 | Security Architecture and Engineering | **13%** | CH04, CH05, CH06 |
| 4 | Communication and Network Security | **13%** | CH07 |
| 5 | Identity and Access Management (IAM) | **13%** | CH08 |
| 6 | Security Assessment and Testing | **12%** | CH09 |
| 7 | Security Operations | **13%** | CH10 |
| 8 | Software Development Security | **10%** | CH11 |
| | **Total** | **100%** | CH12 integrates all domains |

### 2.1 Official Domain Topics (Condensed from the 2024 ISC2 Exam Outline)

**Domain 1 — Security and Risk Management (16%)**
- 1.1 Understand, adhere to, and promote professional ethics: ISC2 Code of Professional Ethics; organizational code of ethics.
- 1.2 Understand and apply security concepts: confidentiality, integrity, availability, authenticity, and non-repudiation (the five pillars).
- 1.3 Evaluate and apply security governance principles: alignment to business strategy, organizational processes, roles and responsibilities, security control frameworks (ISO, NIST, COBIT, SABSA, PCI, FedRAMP), due care and due diligence.
- 1.4 Understand legal, regulatory, and compliance issues: cybercrimes and data breaches, licensing and intellectual property, import/export controls, transborder data flow, privacy (GDPR, CCPA, PIPL, POPIA), contractual and regulatory requirements.
- 1.5 Understand requirements for investigation types: administrative, criminal, civil, regulatory, industry standards.
- 1.6 Develop, document, and implement security policy, standards, procedures, and guidelines.
- 1.7 Identify, analyze, assess, prioritize, and implement Business Continuity (BC) requirements: Business Impact Analysis (BIA) and external dependencies.
- 1.8 Contribute to and enforce personnel security policies: screening and hiring, employment agreements, onboarding/transfers/termination, vendor/consultant/contractor agreements.
- 1.9 Understand and apply risk management concepts: threat and vulnerability identification, risk analysis and assessment, risk response and treatment, control types, control assessment, continuous monitoring, reporting, risk frameworks.
- 1.10 Understand and apply threat modeling concepts and methodologies.
- 1.11 Apply supply chain risk management (SCRM) concepts: product tampering, counterfeits, implants; third-party assessment and monitoring, minimum security requirements, service level requirements, silicon root of trust, physically unclonable function, software bill of materials.
- 1.12 Establish and maintain a security awareness, education, and training program: methods, periodic content review (cryptocurrency, AI, blockchain), program effectiveness evaluation.

**Domain 2 — Asset Security (10%)**
- 2.1 Identify and classify information and assets: ownership, inventory, asset management.
- 2.2 Establish information and asset handling requirements: data roles, collection, location, maintenance, retention, remanence, destruction, data and asset classification.
- 2.3 Provision information and assets securely.
- 2.4 Manage the data lifecycle: data states (in use, in transit, at rest).
- 2.5 Ensure appropriate asset retention: End of Life (EOL), End of Support.
- 2.6 Determine data security controls and compliance requirements: scoping and tailoring, standards selection, DRM, DLP, CASB.

**Domain 3 — Security Architecture and Engineering (13%)**
- 3.1 Research, implement, and manage engineering processes using secure design principles: threat modeling, least privilege, defense in depth, secure defaults, fail securely, Segregation of Duties, keep it simple and small, zero trust or trust but verify, privacy by design, shared responsibility, secure access service edge (SASE).
- 3.2 Understand fundamental concepts of security models: Biba, Star Model, Bell-LaPadula, and related models.
- 3.3 Select controls based upon systems security requirements.
- 3.4 Understand security capabilities of information systems: memory protection, Trusted Platform Module (TPM), encryption/decryption.
- 3.5 Assess and mitigate vulnerabilities of security architectures, designs, and solution elements: client-based, server-based, database, cryptographic, Immersive/ICS, cloud (SaaS, IaaS, PaaS), distributed, IoT, microservices/API, containerization, serverless, embedded, HPC, edge, virtualized systems.
- 3.6 Select and determine cryptographic solutions: cryptographic life cycle, cryptographic methods (symmetric, asymmetric, elliptic curves, quantum), PKI (including quantum key distribution), key management (rotation), digital signatures and certificates.
- 3.7 Understand methods of cryptanalytic attacks: brute force, ciphertext only, known plaintext, frequency analysis, chosen ciphertext, implementation attacks, side-channel, fault injection, timing, MITM, pass the hash, Kerberos exploitation, ransomware.
- 3.8 Apply security principles to site and facility design.
- 3.9 Design site and facility security controls: wiring closets/IDF, server rooms/data centers, media storage, evidence storage, restricted/work area security, utilities and HVAC, environmental issues, fire prevention/detection/suppression, power (redundant, backup).
- 3.10 Manage the information system lifecycle: stakeholders needs and requirements, requirements analysis, architectural design, development/implementation, integration, verification and validation, transition/deployment, operations and maintenance/sustainment, retirement/disposal.

**Domain 4 — Communication and Network Security (13%)**
- 4.1 Apply secure design principles in network architectures: OSI and TCP/IP models, IPv4/IPv6, secure protocols (IPsec, SSH, SSL/TLS), implications of multilayer protocols, converged protocols (iSCSI, VoIP, InfiniBand over Ethernet, Compute Express Link), transport architecture, performance metrics, traffic flows (north-south, east-west), physical segmentation, logical segmentation (VLANs, VPNs, VRF), micro-segmentation, edge networks, wireless (Bluetooth, Wi-Fi, Zigbee, satellite), cellular (4G, 5G), CDN, SDN, VPC, monitoring and management.
- 4.2 Secure network components: operation of infrastructure, transmission media, NAC systems, endpoint security.
- 4.3 Implement secure communication channels according to design: voice/video/collaboration, remote access, data communications, third-party connectivity.

**Domain 5 — Identity and Access Management (IAM) (13%)**
- 5.1 Control physical and logical access to assets: information, systems, devices, facilities, applications, services.
- 5.2 Design identification and authentication strategy (people, devices, services): groups and roles, AAA, MFA, passwordless authentication, session management, registration/proofing/establishment of identity.
- 5.3 Federated identity with a third-party service: FIM, credential management systems (password vault), SSO, just-in-time.
- 5.4 Implement and manage authorization mechanisms: RBAC, rule-based, MAC, DAC, ABAC, risk-based access control, policy decision point and policy enforcement point.
- 5.5 Manage the identity and access provisioning lifecycle: account access review, provisioning and deprovisioning, service accounts, role definition and transition, privilege escalation, on-premises/cloud/hybrid.
- 5.6 Implement authentication systems: SSO, Kerberos, RADIUS, TACACS+, LDAP, SAML, OAuth/OIDC, FIDO2/WebAuthn, biometrics.

**Domain 6 — Security Assessment and Testing (12%)**
- 6.1 Design and validate assessment, test, and audit strategies: internal, external, third-party, on-premises, cloud, hybrid.
- 6.2 Conduct security control testing: vulnerability assessment, penetration testing (red/blue/purple team), log reviews, synthetic transactions/benchmarks, code review and testing, misuse case testing, coverage analysis, interface testing, breach attack simulations, compliance checks.
- 6.3 Collect security process data (technical and administrative): account management, management review and approval, KPIs and KRIs, backup verification data, training and awareness, DR/BC.
- 6.4 Analyze test output and generate report: remediation, exception handling, ethical disclosure.
- 6.5 Conduct or facilitate security audits: internal, external, third-party, location.

**Domain 7 — Security Operations (13%)**
- 7.1 Understand and comply with investigations: evidence collection and handling, reporting and documentation, investigative techniques, digital forensics tools/tactics/procedures, artifacts (data, computer, network, mobile device).
- 7.2 Conduct logging and monitoring activities: IDPS, SIEM, continuous monitoring and tuning, egress monitoring, log management, threat intelligence, threat hunting, UEBA.
- 7.3 Perform configuration management (CM): provisioning, baselining, automation.
- 7.4 Apply foundational security operations concepts: need-to-know/least privilege, Segregation of Duties, privileged account management, job rotation, SLAs.
- 7.5 Apply resource protection: media management, media protection techniques, data at rest and in transit.
- 7.6 Conduct incident management: detection, response, mitigation, reporting, recovery, remediation, lessons learned.
- 7.7 Operate and maintain detective and preventive measures: firewalls (NGFW, WAF, network), IDS/IPS, whitelisting/blacklisting, third-party security services, sandboxing, honeypots/honeynets, anti-malware, ML/AI tools.
- 7.8 Implement and support patch and vulnerability management.
- 7.9 Understand and participate in change management processes.
- 7.10 Implement recovery strategies: backup storage strategies, recovery site strategies, multiple processing sites, system resilience, HA, QoS, fault tolerance.
- 7.11 Implement disaster recovery (DR) processes: response, personnel, communications, assessment, restoration, training and awareness, lessons learned.
- 7.12 Test disaster recovery plans (DRP): read-through/tabletop, walkthrough, simulation, parallel, full interruption; communications.
- 7.13 Participate in Business Continuity (BC) planning and exercises.
- 7.14 Implement and manage physical security: perimeter and internal controls, travel, security training and awareness (insider threat, social media, 2FA fatigue).
- 7.15 Address personnel safety and security concerns: emergency management, duress.

**Domain 8 — Software Development Security (10%)**
- 8.1 Understand and integrate security in the SDLC: development methodologies (Agile, Waterfall, DevOps, DevSecOps, SAFe), maturity models (CMM, SAMM), operation and maintenance, change management, integrated product teams.
- 8.2 Identify and apply security controls in software development ecosystems: security weaknesses at source-code level, API security, secure coding, software-defined security, programming languages, libraries, tool sets, IDE, runtime, CI/CD, software configuration management, code repositories, application security testing (SAST, DAST, SCA, IAST).
- 8.3 Assess the effectiveness of software security: auditing and logging of changes, risk analysis and mitigation.
- 8.4 Assess security impact of acquired software: COTS, open source, third-party, managed services, cloud services (SaaS, IaaS, PaaS).
- 8.5 Define and apply secure coding guidelines and standards.

---

## 3. Upcoming 2027 CISSP Exam Outline (Effective April 15, 2027)

ISC2 announced on November 24, 2026 that the CISSP exam outline will be updated effective **April 15, 2027**. The update comes from the Job Task Analysis (JTA) process and the regular exam refresh cycle. The exam continues to cover **eight domains**, with revised names, weights, and content.

**Official sources:**
- ISC2 Insights (2026-11-24), "2027 CISSP Exam Outline Update: What Candidates and CISSP Holders Need to Know" — <https://www.isc2.org/Insights/2026/11/cissp-exam-outline-update>
- ISC2 2027 CISSP Exam Outline PDF (Effective Date April 15, 2027) — <https://edge.sitecorecloud.io/internationf173-xmc4e73-prodbc0f-9660/media/Project/ISC2/Main/Media/documents/exam-outlines/2027/EXAMS-CISSP-Exam-Outline-English-RB-Revised-0926-ENU.pdf>
- ISC2 CISSP Exam Outline landing page (includes the notice for the April 15, 2027 outline) — <https://www.isc2.org/certifications/cissp/cissp-certification-exam-outline>

### 3.1 2024 vs. 2027 Domain Weights and Names

| Domain | 2024 Name / Weight | 2027 Name / Weight | Direction |
|---|---|---|---|
| 1 | Security and Risk Management — 16% | Security Governance and Risk Management — **13.6%** | Name updated; weight decreases |
| 2 | Asset Security — 10% | Asset Security — **12%** | Weight increases |
| 3 | Security Architecture and Engineering — 13% | Security Architecture and Engineering — **12.8%** | Slight decrease |
| 4 | Communication and Network Security — 13% | Communication and Network Security — **12.8%** | Slight decrease |
| 5 | Identity and Access Management (IAM) — 13% | Identity and Access Management (IAM) — **13.6%** | Slight increase |
| 6 | Security Assessment and Testing — 12% | Security Assessment and Testing — **11.2%** | Slight decrease |
| 7 | Security Operations — 13% | Security Operations — **12.8%** | Slight decrease |
| 8 | Software Development Security — 10% | Software Development Security — **11.2%** | Weight increases |

### 3.2 Key 2027 Content Changes (from ISC2 Announcement and 2027 Outline)

- **Domain 1 (Security Governance and Risk Management):** continues governance principles, risk management, legal and regulatory considerations, and organizational responsibilities. Reinforces sustaining security governance, managing organizational risk, and measuring the effectiveness of security awareness/education/training including stakeholder engagement. Adds contemporary considerations in **AI ethics, privacy regulations, supply chain reputational risk, and risk mitigation strategies**.
- **Domain 2 (Asset Security):** broader asset management covering policies, retention, and retirement; application of handling and data protection to **cloud environments including Cloud-Native Application Protection Platforms (CNAPP)**; secure media destruction and data encryption.
- **Domain 3 (Security Architecture and Engineering):** applies secure design principles to **Operational Technology (OT), autonomous systems, cloud-based architectures, and post-quantum cryptography**; rotation of duties and two-person integrity; Hardware Security Modules (HSMs); **AI-related threats including adversarial AI and model poisoning**.
- **Domain 4 (Communication and Network Security):** terminology refinements; **software-defined security** placed within network architecture; secure design across evolving technologies and working environments.
- **Domain 5 (IAM):** greater clarity on access management responsibilities across the lifecycle (provisioning, controlling, reviewing, revoking); reinforces the relationship between authentication and authorization and modern identity/access approaches.
- **Domain 6 (Security Assessment and Testing):** primarily terminology refinements for assessment, testing, and reporting.
- **Domain 7 (Security Operations):** adds evolving technologies supporting operations, including **SOAR, EDR, and XDR**; recovery and resilience practices including **immutable backups, warm recovery sites, and recovery performance metrics**.
- **Domain 8 (Software Development Security):** adds **Secure Software Development Framework (SSDF), shift-left security, memory-safe programming languages, and cloud development services including Function as a Service (FaaS)**.

### 3.3 Which Outline Should a Candidate Use?

| Exam Date | Outline to Use |
|---|---|
| On or before **April 14, 2027** | April 15, 2024 outline (the basis of this 12-chapter course). |
| On or after **April 15, 2027** | April 15, 2027 outline. Review the 2027 delta in Section 3.2 and the chapter-level "2027 watch" notes before the exam. |

**Crosswalk note.** This 12-chapter course maps cleanly to both outlines. The 2027 changes are mostly refinements and additions to existing chapters: AI ethics and supply chain reputation (CH01), CNAPP and cloud asset protection (CH03, CH11), OT/autonomous systems/post-quantum/AI threats (CH04–CH06, CH11), software-defined security in networking (CH07), lifecycle clarity (CH08), SOAR/EDR/XDR and immutable backups (CH10), SSDF/shift-left/memory-safe languages/FaaS (CH11). No chapter becomes obsolete.

---

## 4. The CISSP Decision Engine (6-Step Judgment Algorithm)

Every CISSP question is a judgment test. Use this sequence to evaluate each scenario independently rather than applying a universal heuristic.

| Step | Question to Ask | What It Protects Against |
|---|---|---|
| 1 | **Identify the stakeholder and your role.** Are you the security manager, data owner, board member, auditor, law enforcement, or a technician? | Answering as the wrong role; shifting responsibility to someone who does not own it. |
| 2 | **Identify immediate safety requirements.** Is human life, physical safety, or emergency evacuation involved? | Choosing asset protection over people. Life safety always comes first. |
| 3 | **Identify business objectives.** What mission, service, legal obligation, or strategy is at stake? | Technically elegant answers that harm the business or availability. |
| 4 | **Evaluate risk and policy.** What is the likelihood and impact, residual risk, risk appetite, legal exposure, and applicable policy? | Ignoring governance, compliance, or the organization's risk tolerance. |
| 5 | **Determine the appropriate security control.** Is the answer preventive, detective, corrective, administrative, technical, or physical? Is it layered and proportionate? | Single-control thinking and security theater. |
| 6 | **Select a sustainable, risk-based action.** Does the answer escalate appropriately, document decisions, and stay within authority? | Ad hoc heroics, unilateral risk acceptance, and unauthorized actions. |

**Core CISSP principles tested across all domains:** life safety, business continuity, risk management, management's responsibility for risk acceptance, defense in depth, least privilege, and the security lifecycle.

**Warning:** Do not memorize simplistic answer heuristics such as "always choose the most expensive control" or "always report to management first." Evaluate each scenario on its facts, the role described, and the lifecycle phase.

---

## 5. 12-Chapter Curriculum Mapping

| Chapter | File | Domain | Official Weight (2024) | Mapped Outline Topics | Questions |
|---|---|---|---|---|---|
| CH01 | `chapters/CH01_Security_and_Risk_Management_Governance_Ethics_Compliance.md` | Domain 1 | 16% | 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.8, 1.12 | 20 |
| CH02 | `chapters/CH02_Quantitative_Risk_Analysis_BCP_DRP_Threat_Modeling.md` | Domain 1 | 16% | 1.7, 1.9, 1.10, 1.11 | 20 |
| CH03 | `chapters/CH03_Asset_Security_Data_Classification_Lifecycle_Privacy.md` | Domain 2 | 10% | 2.1–2.6 | 20 |
| CH04 | `chapters/CH04_Security_Architecture_Design_Principles_Security_Models.md` | Domain 3 | 13% | 3.1, 3.2, 3.3, 3.4, 3.5, 3.10 | 20 |
| CH05 | `chapters/CH05_Cryptography_Hashing_PKI_HSM_Key_Management.md` | Domain 3 | 13% | 3.5, 3.6, 3.7 | 20 |
| CH06 | `chapters/CH06_Physical_Security_Facility_Controls_Life_Safety.md` | Domain 3 | 13% | 3.8, 3.9 | 20 |
| CH07 | `chapters/CH07_Network_Architecture_OSI_FW_IPS_VPN_Zero_Trust.md` | Domain 4 | 13% | 4.1, 4.2, 4.3 | 20 |
| CH08 | `chapters/CH08_IAM_SSO_MFA_Federation_Access_Control_Models.md` | Domain 5 | 13% | 5.1–5.6 | 20 |
| CH09 | `chapters/CH09_Security_Assessment_Vulnerability_Testing_Penetration_Testing.md` | Domain 6 | 12% | 6.1–6.5 | 20 |
| CH10 | `chapters/CH10_Security_Operations_SIEM_IR_Forensics_Patch_Change.md` | Domain 7 | 13% | 7.1–7.15 | 20 |
| CH11 | `chapters/CH11_Software_Development_Security_DevSecOps_OWASP_AI_Cloud.md` | Domain 8 | 10% | 8.1–8.5 | 20 |
| CH12 | `chapters/CH12_CISSP_Comprehensive_CAT_Style_Mock_Trap_Analysis.md` | All 8 Domains | — | Integrated 1.1–8.5 | 20 |
| | **Total** | | **100%** | | **240** |

### 5.1 Chapter Structure (Consistent Across All 12 Chapters)

Every chapter contains:
1. **Learning Objectives and Outline Mapping** — official outline references.
2. **Core Concepts (20%)** — concept foundation with Financial IT context and the CISSP Risk-Manager Mindset vs. Operational Technician Mindset comparison tables.
3. **Financial IT Context** — generalized examples for financial-sector IT and security professionals (no personal or employer data).
4. **CISSP Risk-Manager Mindset vs. Operational Technician Mindset** — decision contrasts showing why technically correct operational answers are not always the best exam answers.
5. **20 Exam-Style Questions** — with difficulty distribution Basic 20% / Intermediate 40% / Advanced 30% / Expert 10%; varied question types (FIRST, BEST, MOST, PRIMARY, LEAST, EXCEPT, Calculation, Scenario); randomized correct answer positions (5 A, 5 B, 5 C, 5 D in every chapter).
6. **Detailed Explanation for EVERY question:**
   - Correct Answer
   - Logical Rationale (WHY before WHAT)
   - Why Each Distractor Is Wrong (and when it could become correct)
   - When a Distractor Could Become Correct (explicit condition for each wrong option)
   - Examiner Intent
   - Key Trap
   - Financial IT Practical Case
   - Official Reference URL
7. **1-Minute Compressed Cram Notes (10%)**.

### 5.2 Question Source Classification

| Code | Definition | Used In This Course |
|---|---|---|
| C | Original exam-style question based on the official ISC2 outline (written for this course) | 156 questions |
| D | Original scenario question based on verified topic trends and realistic financial-sector situations (written for this course) | 84 questions |

**No question in this course is a live exam item, a recalled question, or an unauthorized dump.** No claim is made about the frequency of specific topics on the live exam beyond the official domain weights.

### 5.3 Quality Assurance Performed

- Structural validation of all 240 questions (4 options, exactly 1 correct answer, no duplicate stems).
- Per-chapter difficulty distribution validated (exactly 4 Basic, 8 Intermediate, 6 Advanced, 2 Expert).
- Per-chapter question-type diversity validated (at least 6 types per chapter).
- Both source types C and D present in every chapter.
- Answer key balanced deterministically (60 A, 60 B, 60 C, 60 D) so no letter-position pattern is learnable.
- English-only scan on every chapter file (0 Korean characters).
- Privacy scan: no learner name, employer, family, location, or contact information in chapter data.
- Official references point to primary ISC2, NIST, ISO, OWASP, IETF, AICPA, TIA/Common Criteria, and CISA sources.
- Every question includes an explicit "When a Distractor Could Become Correct" statement for all wrong options.
- No fabricated statistics, pass rates, or exam-history claims.

---

## 6. Learner Profile Adaptation (Generalized)

**Generalized profile used for the Financial IT context:** 13+ years in Financial IT; approximately 6 years of infrastructure experience; approximately 7 years of information security experience; hands-on exposure to firewalls, IPS, WAF, VPN, DLP, DRM, NAC, EDR, HSM, SIEM, cloud, network, security operations, and change management.

**Adaptation rules applied:**
- Beginner definitions are kept concise and tied to exam distinctions rather than basic tutorials.
- Examples use financial-sector concepts such as core banking, payment switches, cardholder data, trading platforms, regulatory examinations, HSMs, and digital banking.
- Every chapter contrasts **operational judgment** (what a strong practitioner would do in production) with **official certification judgment** (what the exam rewards: risk management, governance, business alignment, life safety, and role-appropriate action).
- No real name, employer, family detail, address, phone number, or account information is included anywhere in the course files.

---

## 7. Recommended Study Plan (60-Day Core Plan, Adaptive)

| Phase | Days | Focus |
|---|---|---|
| Common foundations | 1–8 | CH01–CH03: governance, risk, BCP/DRP, asset security, privacy. |
| Architecture and network | 9–20 | CH04–CH07: design principles, models, cryptography, PKI/HSM, physical security, network and zero trust. |
| Identity and assessment | 21–30 | CH08–CH09: IAM, MFA, SSO, access models, testing and audits. |
| Operations and software | 31–42 | CH10–CH11: incident response, forensics, SIEM, patch/change, secure development, AI/cloud security. |
| Integrated mock and traps | 43–52 | CH12 plus mixed question sets from all chapters; trap analysis and error log review. |
| Weak-domain remediation | 53–57 | Re-teach missed domains; redo missed questions; 1-Minute Cram Notes. |
| Final readiness | 58–60 | `CISSP_Final_Cram_Sheet.md`, formula review, timed mixed sets, rest before exam. |

**Daily output target (weekday 30–45 minutes, weekend 60–90 minutes):** 5 core concepts, 20–30 practice questions with explanations, 10 key English terms, 5 review questions from prior errors, and one 1-Minute Cram Note set.

**Adaptive thresholds (internal study targets, not official scaled scores):**
- Accuracy < 60%: re-teach the chapter concepts and generate 15 targeted questions.
- 60% to < 80%: review explanations and generate 10 advanced variants.
- 80% to < 90%: generate 5 expert-level questions.
- 90% or above: advance with spaced review (1, 3, 7, 14, 30 days).

**Readiness target (internal):** overall practice accuracy ≥ 85%, minimum domain accuracy ≥ 75%, and three consecutive mock sets at or above target.

> **Disclaimer.** Practice accuracy thresholds are internal study targets only. Raw item accuracy is not an official scaled score, and this course does not simulate or predict ISC2 CAT scoring. No pass probability is stated or implied.

---

## 8. Companion Deliverables

| File | Description |
|---|---|
| `00_CISSP_Overview_and_Official_Outline.md` | This document: official outline, 2027 delta, decision engine, curriculum mapping, study plan. |
| `chapters/CH01_*.md` – `chapters/CH12_*.md` | 12 English chapters with core concepts, mindset contrast, 20 questions each with full explanations, and 1-minute cram notes. |
| `CISSP_Question_Bank.xlsx` | 240-question structured question bank with sheets `Summary`, `Questions_All`, `Domain_Breakdown`, `Chapter_Breakdown`. |
| `CISSP_Final_Cram_Sheet.md` | Final pre-exam English cram sheet covering all 8 domains, formulas, distinctions, and traps. |
| `VERIFICATION_REPORT.md` | Automated build and QA verification results. |
| `build/data/CH01.json` – `CH12.json`, `build/build_cissp.py` | Source data and reproducible build script (for audit and regeneration). |

### 8.1 Excel Question Bank Structure

- **Summary:** course metadata, difficulty distribution, question type distribution, source type distribution, answer key distribution, disclaimer.
- **Questions_All:** one row per question (240 rows) with Question_ID, Chapter, Domain, Outline_Ref, Difficulty, Question_Type, Source_Type, Question_Stem, Option_A–D, Correct_Answer, Correct_Option_Text, Logical_Rationale_WHY, Option_A–D_Analysis, When_Distractor_Could_Become_Correct, Examiner_Intent, Key_Trap, Financial_IT_Practical_Case, Official_Reference.
- **Domain_Breakdown:** domain names and weights for 2024 and 2027, chapters, question counts, difficulty counts, share of bank.
- **Chapter_Breakdown:** per-chapter counts, difficulty distribution, types used, source mix.

---

## 9. Official Reference Library

**ISC2 and exam administration**
- CISSP Certification Exam Outline (2024): <https://www.isc2.org/certifications/cissp/cissp-certification-exam-outline>
- CISSP Exam Outline PDF (effective April 15, 2024): <https://www.isc2.org/-/media/Project/ISC2/Main/Media/documents/exam-outlines/CISSP-Exam-Outline-April-2024-English.pdf>
- 2027 CISSP Exam Outline Update (ISC2 Insights, 2026-11-24): <https://www.isc2.org/Insights/2026/11/cissp-exam-outline-update>
- 2027 CISSP Exam Outline PDF (effective April 15, 2027): <https://edge.sitecorecloud.io/internationf173-xmc4e73-prodbc0f-9660/media/Project/ISC2/Main/Media/documents/exam-outlines/2027/EXAMS-CISSP-Exam-Outline-English-RB-Revised-0926-ENU.pdf>
- CISSP CAT: <https://www.isc2.org/certifications/cissp/cissp-cat>
- ISC2 Code of Ethics: <https://www.isc2.org/ethics>

**NIST**
- SP 800-30 Rev. 1 (Risk Assessment): <https://csrc.nist.gov/pubs/sp/800/30/r1/final>
- SP 800-34 Rev. 1 (Contingency Planning): <https://csrc.nist.gov/pubs/sp/800/34/r1/final>
- SP 800-37 Rev. 2 (Risk Management Framework): <https://csrc.nist.gov/pubs/sp/800/37/r2/final>
- SP 800-39 (Risk Management): <https://csrc.nist.gov/pubs/sp/800/39/final>
- SP 800-40 Rev. 4 (Patch Management): <https://csrc.nist.gov/pubs/sp/800/40/r4/final>
- SP 800-41 Rev. 1 (Firewalls): <https://csrc.nist.gov/pubs/sp/800/41/r1/final>
- SP 800-50 Rev. 1 (Building a Cybersecurity and Privacy Learning Program): <https://csrc.nist.gov/pubs/sp/800/50/r1/final>
- SP 800-53 Rev. 5 (Security and Privacy Controls): <https://csrc.nist.gov/pubs/sp/800/53/r5/final>
- SP 800-53A Rev. 5 (Assessing Controls): <https://csrc.nist.gov/pubs/sp/800/53/a/r5/final>
- SP 800-57 Part 1 Rev. 5 (Key Management): <https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final>
- SP 800-61 Rev. 3 (Incident Response): <https://csrc.nist.gov/pubs/sp/800/61/r3/final>
- SP 800-63B (Digital Identity — Authentication): <https://pages.nist.gov/800-63-3/sp800-63b.html>
- SP 800-63C (Federation and Assertions): <https://pages.nist.gov/800-63-3/sp800-63c.html>
- SP 800-77 Rev. 1 (IPsec VPN): <https://csrc.nist.gov/pubs/sp/800/77/r1/final>
- SP 800-82 Rev. 3 (ICS Security): <https://csrc.nist.gov/pubs/sp/800/82/r3/final>
- SP 800-84 (Testing and Exercises): <https://csrc.nist.gov/pubs/sp/800/84/final>
- SP 800-86 (Forensic Techniques): <https://csrc.nist.gov/pubs/sp/800/86/final>
- SP 800-88 Rev. 1 (Media Sanitization): <https://csrc.nist.gov/pubs/sp/800/88/r1/final>
- SP 800-92 (Log Management): <https://csrc.nist.gov/pubs/sp/800/92/final>
- SP 800-94 (IDPS): <https://csrc.nist.gov/pubs/sp/800/94/final>
- SP 800-115 (Security Testing and Assessment): <https://csrc.nist.gov/pubs/sp/800/115/final>
- SP 800-119 (IPv6 Security): <https://csrc.nist.gov/pubs/sp/800/119/final>
- SP 800-128 (Configuration Management): <https://csrc.nist.gov/pubs/sp/800/128/final>
- SP 800-145 (Cloud Computing Definition): <https://csrc.nist.gov/pubs/sp/800/145/final>
- SP 800-153 (WLAN Security): <https://csrc.nist.gov/pubs/sp/800/153/final>
- SP 800-160 Vol. 1 (Systems Security Engineering): <https://csrc.nist.gov/pubs/sp/800/160/v1/final>
- SP 800-161 Rev. 1 (Supply Chain Risk Management): <https://csrc.nist.gov/pubs/sp/800/161/r1/final>
- SP 800-162 (Attribute-Based Access Control): <https://csrc.nist.gov/pubs/sp/800/162/final>
- SP 800-189 (Resilient Interdomain Traffic Exchange / DDoS): <https://csrc.nist.gov/pubs/sp/800/189/final>
- SP 800-190 (Container Security): <https://csrc.nist.gov/pubs/sp/800/190/final>
- SP 800-204 (Microservices Security): <https://csrc.nist.gov/pubs/sp/800/204/final>
- SP 800-207 (Zero Trust Architecture): <https://csrc.nist.gov/pubs/sp/800/207/final>
- SP 800-218 (Secure Software Development Framework, SSDF): <https://csrc.nist.gov/pubs/sp/800/218/final>
- NIST Cybersecurity Framework 2.0: <https://www.nist.gov/cyberframework>
- NIST Privacy Framework: <https://www.nist.gov/privacy-framework>
- NIST AI Risk Management Framework: <https://www.nist.gov/itl/ai-risk-management-framework>
- NIST Post-Quantum Cryptography: <https://csrc.nist.gov/projects/post-quantum-cryptography>
- FIPS 140-3 (Cryptographic Module Validation): <https://csrc.nist.gov/pubs/fips/140-3/final>
- FIPS 180-4 (Secure Hash Standard, 2015 update): <https://csrc.nist.gov/pubs/fips/180-4/upd1/final>
- FIPS 186-5 (Digital Signature Standard): <https://csrc.nist.gov/pubs/fips/186-5/final>
- FIPS 197 (AES): <https://csrc.nist.gov/pubs/fips/197/final>
- FIPS 203 / 204 / 205 (Post-Quantum Algorithms): <https://csrc.nist.gov/pubs/fips/203/final>, <https://csrc.nist.gov/pubs/fips/204/final>, <https://csrc.nist.gov/pubs/fips/205/final>

**ISO and standards bodies**
- ISO/IEC 27001:2022: <https://www.iso.org/standard/27001>
- ISO/IEC 27002:2022: <https://www.iso.org/standard/27002>
- ISO 22301:2019 (Business Continuity): <https://www.iso.org/standard/22301>
- ISACA COBIT: <https://www.isaca.org/resources/cobit>
- PCI Security Standards Council: <https://www.pcisecuritystandards.org/>
- Common Criteria: <https://www.commoncriteriaportal.org/>
- Trusted Computing Group (TPM 2.0): <https://trustedcomputinggroup.org/resource/tpm-library-specification/>
- AICPA SOC Suite of Services: <https://www.aicpa-cima.com/resources/landing/system-and-organization-controls-soc-suite-of-services/>

**Legal, privacy, and other**
- GDPR (EUR-Lex): <https://eur-lex.europa.eu/eli/reg/2016/679/oj>
- NFPA codes and standards (fire): <https://www.nfpa.org/codes-and-standards>
- CISA StopRansomware: <https://www.cisa.gov/stopransomware>
- MITRE ATT&CK: <https://attack.mitre.org/>
- OWASP Top 10: <https://owasp.org/www-project-top-ten/>
- OWASP API Security Top 10: <https://owasp.org/www-project-api-security/>
- OWASP ASVS: <https://owasp.org/www-project-application-security-verification-standard/>
- OWASP SAMM: <https://owasp.org/www-project-software-assurance-maturity-model/>
- OWASP Threat Modeling: <https://owasp.org/www-community/Threat_Modeling>
- OWASP LLM Top 10: <https://genai.owasp.org/llm-top-10/>
- FIRST CVSS: <https://www.first.org/cvss/>
- SLSA supply chain framework: <https://slsa.dev/>
- RFC 3227 (Evidence Collection and Archiving): <https://www.rfc-editor.org/rfc/rfc3227>
- RFC 4120 (Kerberos V5): <https://www.rfc-editor.org/rfc/rfc4120>
- RFC 4251 (SSH Protocol Architecture): <https://www.rfc-editor.org/rfc/rfc4251>
- RFC 4301 (IPsec): <https://www.rfc-editor.org/rfc/rfc4301>
- RFC 5280 (PKI X.509): <https://www.rfc-editor.org/rfc/rfc5280>
- RFC 6960 (OCSP): <https://www.rfc-editor.org/rfc/rfc6960>
- RFC 8446 (TLS 1.3): <https://www.rfc-editor.org/rfc/rfc8446>
- OpenID Connect Core: <https://openid.net/specs/openid-connect-core-1_0.html>
- SAML 2.0 Core: <https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf>

---

## 10. Version Control and Change History

| Version | Date | Change |
|---|---|---|
| 1.0 | 2026-12-20 | Initial build: 12 chapters, 240 original questions, question bank (XLSX), final cram sheet, verification report. Aligned to the CISSP Exam Outline effective April 15, 2024; documents the 2027 outline delta effective April 15, 2027. |

**Maintenance rule:** re-verify the ISC2 exam outline page periodically and before the April 15, 2027 transition. When ISC2 updates the outline, update the weight tables, the 2027 delta, and any chapter content flagged on the chapter "Next Outline Watch" rows.
