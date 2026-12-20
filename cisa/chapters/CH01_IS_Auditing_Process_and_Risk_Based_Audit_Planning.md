# Chapter 01 — IS Auditing Process & Risk-Based Audit Planning

**CISA Track — Chapter 01 of 12**
**Official Domain:** Domain 1 — Information System Auditing Process (18%)
**Outline Mapping:** 1A1 IS Audit Standards, Guidelines, Functions, and Codes of Ethics · 1A2 Types of Audits, Assessments, and Reviews · 1A3 Risk-Based Audit Planning · 1A4 Types of Controls and Considerations · 1B1 Audit Project Management
**Exam Version:** ISACA CISA Exam Content Outline, effective 1 August 2024
**Questions:** 20 (Basic 4 · Intermediate 8 · Advanced 6 · Expert 2) · **Study time:** 45–60 minutes
**Source Classification:** C = Original exam-style question based on official outline · D = Original scenario question

---

## 1. Learning Objectives

- Apply the ISACA Code of Professional Ethics and ITAF standards to routine audit situations.
- Distinguish IS audits, assessments and reviews, and distinguish management's responsibility from the auditor's.
- Build a risk-based audit plan from an audit universe and score engagement risk.
- Apply the audit risk model (Audit Risk = Inherent Risk × Control Risk × Detection Risk) and materiality.
- Classify controls by type (preventive, detective, corrective, directive, compensating) and by scope (general, application).
- Explain how an engagement is planned, supervised and documented.

---

## 2. Core Concepts (20%)

### 2.1 Who the IS auditor is — and what the auditor is not

An IS audit is an independent, objective assurance activity that evaluates whether information systems and related processes **protect assets, maintain data integrity, operate effectively and efficiently, comply with laws and regulations, and support business objectives**. In ITAF terms, the auditor expresses a conclusion based on **sufficient and appropriate evidence** against defined **criteria**.

- **Management** (including the CIO, CISO, system owners and process owners) designs, implements and operates controls and **owns risk acceptance**.
- **Internal audit** provides independent assurance to the audit committee.
- **External auditors and regulators** rely on, or perform, their own audit procedures.
- **The IS auditor recommends, reports and follows up; the auditor never designs, operates or "fixes" the control being audited.** Designing a control and then auditing it destroys independence (self-review threat).

### 2.2 Standards and the ISACA Code of Professional Ethics

**ITAF (ISACA's IT Audit Framework)** organizes professional guidance into:

| Series | Category | Content |
|---|---|---|
| 1000 series | General standards | Audit charter (1001), organizational independence (1002), auditor objectivity (1003), reasonable expectation (1004), due professional care (1005), proficiency (1006), assertions (1007), criteria (1008) |
| 1200 series | Performance standards | Risk assessment in planning (1201), audit scheduling (1202), engagement planning (1203), performance and supervision (1204), evidence (1205), using the work of other experts (1206), irregularities and illegal acts (1207) |
| 1400 series | Reporting standards | Reporting (1401), follow-up activities (1402) |
| 2000 / 2200 / 2400 series | Guidelines | Practical guidance supporting the matching standards (e.g., 2208 IT audit sampling) |

*Current-edition note:* ISACA released **ITAF 5th Edition** on 26 February 2026 (complimentary). It modernizes terminology for cloud, AI/ML and automation, integrates digital trust across planning, fieldwork and reporting, and expands guidance on data analytics, agile auditing, continuous assurance and AI governance, with an updated Companion Performance Guideline 2208 on IT audit sampling. The 1000/1200/1400 series structure and numbering are retained.

**ISACA Code of Professional Ethics — seven obligations (condensed):**
1. Support implementation of, and compliance with, appropriate standards and procedures for effective governance and management of enterprise information systems and technology.
2. Perform duties with **objectivity, due diligence and professional care**, in accordance with professional standards.
3. Serve stakeholders lawfully, maintain high standards of conduct, and do not discredit the profession or the association.
4. Maintain the **privacy and confidentiality** of information obtained, unless disclosure is required by legal authority; never use it for personal benefit or release it to inappropriate parties.
5. Maintain **competency** and undertake only work that can reasonably be completed with the necessary skills.
6. **Inform appropriate parties** of the results of work performed, including all significant facts that, if not disclosed, could distort reporting.
7. Support the professional education of stakeholders.

Violations can be investigated and result in disciplinary measures; anyone can submit a Report of Alleged Violation to ISACA.

### 2.3 Audit charter, independence and objectivity

- The **audit charter** (ITAF 1001; guideline 2001) is approved by the board/audit committee. It defines the audit function's **purpose, authority, responsibility, scope, access to information, independence and reporting lines**.
- **Organizational independence (1002):** the head of audit reports **functionally to the audit committee** (or equivalent body charged with governance) and administratively to senior management.
- **Objectivity (1003):** an auditor must not perform management functions, must disclose impairments (financial, personal, organizational), and should rotate away from an engagement if a self-review, familiarity or intimidation threat is significant.
- **Due professional care (1005)** and **reasonable expectation (1004):** the auditor provides **reasonable assurance**, not absolute assurance; audits cannot guarantee that all errors or fraud are detected.

### 2.4 Types of audits, assessments and reviews (1A2)

| Engagement | Nature |
|---|---|
| **IS audit** | Independent, evidence-based evaluation against criteria, with an audit conclusion/opinion |
| **Compliance audit** | Tests adherence to laws, regulations, standards, contracts or policies |
| **Operational audit** | Evaluates efficiency and effectiveness of IT processes and support for business objectives |
| **Financial audit** | Evaluates the integrity of financial information and related IT controls (e.g., SOX 404 work) |
| **Integrated audit** | Combines financial and IT audit procedures on the same subject matter |
| **Forensic audit** | Investigates suspected fraud or illegal acts to a legal standard; evidence must be admissible |
| **Performance audit** | Evaluates economy, efficiency and effectiveness of programs/projects |
| **Assessment / review** | Less formal than an audit; may be performed by non-independent or advisory parties; conclusions may be "readiness" or advisory, not an audit opinion |

Third-party assurance: a **SOC 1 Type 2** report covers controls relevant to financial reporting over a period; a **SOC 2** report covers security, availability, processing integrity, confidentiality and/or privacy against the Trust Services Criteria over a period (Type 2) or at a point in time (Type 1). **ISO/IEC 27001 certification** is a management-system certification, not an audit of every control.

### 2.5 Risk-based audit planning (1A3)

1. **Define the audit universe** — every auditable entity, process, application, system, site, third party and project.
2. **Identify and score risk** using a consistent methodology. Typical factors: business criticality/asset value, threats, vulnerabilities, likelihood and impact, control maturity, prior findings, time since last audit, changes (new systems, M&A, outsourcing), regulatory requirements, and management concerns.
3. **Rank and select** items using the risk score, available audit resources, mandatory/regulatory coverage and audit committee input.
4. **Obtain approval** of the annual plan from the audit committee (ITAF 1202: schedules should be agreed with those charged with governance).
5. **Maintain dynamically** — significant environmental changes (new cloud service, cyber incident, merger, new regulation) trigger an out-of-cycle review of the plan.

At the engagement level (ITAF 1201.2–1201.3, 1203): understand the business and IT environment, the subject matter, its objectives, risks and controls; define audit **objectives**, **scope**, **criteria**, **materiality**, approach and resources; and document an **engagement audit programme** with step-by-step procedures.

### 2.6 The audit risk model and materiality

**Audit Risk (AR) = Inherent Risk (IR) × Control Risk (CR) × Detection Risk (DR)**

- **Inherent risk** — susceptibility to error or loss before controls.
- **Control risk** — risk that controls fail to prevent or detect it in time.
- **Detection risk** — risk that audit procedures fail to detect it; **this is the risk the auditor controls**.
- **Inherent risk and control risk are assessed; detection risk is determined by the auditor's approach.**
- **High control risk → the auditor cannot rely on controls → more substantive testing (larger sample / more procedures) → detection risk is reduced.**
- **Audit risk** is the risk that the auditor gives an inappropriate conclusion when the subject matter is materially misstated.
- **Materiality** is the threshold above which a misstatement would influence the decisions of users. The lower the materiality, the more extensive the audit work.

*Example:* IR = 80%, CR = 50%, desired AR = 5% → DR = 0.05 ÷ (0.80 × 0.50) = 0.125, or **12.5%**.

### 2.7 Controls (1A4)

| Classification | Examples |
|---|---|
| **Preventive** | Firewall blocking traffic, access approval before provisioning, input validation, dual authorization |
| **Detective** | Reconciliation, exception report, log review, intrusion detection, audit trail review |
| **Corrective** | Backup restoration, incident response, rollback, error correction |
| **Directive** | Policy, standard, segregation-of-duties assignment, mandatory training |
| **Compensating** | A monitoring control used when a primary control is weak or infeasible (e.g., logging and manager review where full segregation is impossible) |
| **General IT controls (ITGC)** | Access management, change management, IT operations, backup and recovery — span the environment |
| **Application controls** | Input, processing and output controls within a business process/systems (edit checks, batch totals, sequence checks) |
| **Manual vs. automated** | Automated controls are consistent but can fail systemically; manual controls depend on the person |

### 2.8 Audit project management (1B1)

- **Engagement plan / audit programme**: objective, scope, criteria, procedures, sampling approach, resources, timeline, deliverables, escalation protocol.
- **Supervision and review (1204):** experienced auditors direct and review the work; every competent opinion should be traceable to documented evidence.
- **Budget and milestones**: time tracking, progress reporting to the audit committee, escalation of scope limitations.
- **Quality review:** peer review of working papers, standardized templates, documented conclusions.
- **Scope limitations or significant findings** during fieldwork are communicated promptly to management and, if unresolved, to those charged with governance.
- **Using the work of other experts (1206):** the auditor must assess the expert's competence, objectivity and the adequacy of the work before relying on it; the auditor remains responsible for the conclusion.

---

## 3. Financial IT Context

In a bank, insurer or payment company, the IS auditor's work is tightly coupled to prudential and regulatory expectations (for example financial-supervisor IT audit mandates, SOX 404 for listed entities, PCI DSS for cardholder data, and data-protection law for customer information). Practical implications:

- **Core banking, payment switches and clearing interfaces** are almost always in the highest risk tier of the audit universe: transaction integrity, availability and regulatory reporting depend on them.
- **Outsourced and cloud services** (cards, KYC, cloud hosting) create vendor risk and a shared-responsibility boundary; the auditor relies on SOC reports, contractual right-to-audit, and the vendor's own monitoring evidence.
- **IT general controls** at banks are tested once and relied on across many financial audit areas; a change-management failure therefore becomes a financial reporting and regulatory risk.
- **Regulators read audit reports.** Findings on access management, incident reporting, outsourcing or BC readiness may become supervisory issues; the auditor reports facts and risk, and management formalizes its remediation commitment with dates.

---

## 4. CISA Auditor Mindset vs. Operational Mindset

| Situation in the chapter | Operational (technical) instinct | CISA auditor judgment | Why the exam rewards it |
|---|---|---|---|
| Auditor spots an over-permissive firewall rule | Change the rule | Document the condition, evaluate the risk and the control weakness, report; management fixes | Independence — auditor does not operate or redesign the control |
| A manager will not provide access logs | "Skip the log test" | Document the scope limitation; escalate to the audit committee if unresolved; consider the effect on the conclusion | Auditor responsibility is to report limitations, not to hide them |
| New core banking release is about to go live | Help with implementation | Update the risk assessment and audit plan; plan post-implementation audit | The auditor plans, they do not implement |
| Audit committee removes the annual IS audit from the plan | Accept | Escalate the risk and document the rationale; the audit committee's authority is real, but the auditor must communicate the risk of not auditing | Audit charter authority vs. professional responsibility to report |
| Auditor is certified in a firewall product | Accept a role designing the firewall rules | Disclose the self-review threat; do not design what will be audited | Objectivity and independence |

---

## 5. Exam-Style Questions (20)

### Q01-01
- **Domain:** Domain 1 — Information System Auditing Process
- **Sub-domain:** 1A3 — Risk-Based Audit Planning
- **Difficulty:** Advanced
- **Source Type:** C — Original exam-style question based on official outline
- **Question Type:** Calculation
- **Question:** An IS auditor is planning the audit of a wire-transfer application. The auditor assesses inherent risk at 80% and control risk at 50%, and the audit committee requires overall audit risk to be limited to 5%. What is the maximum acceptable detection risk, and how should the auditor respond to it?
- **A.** 12.5% — design more extensive substantive procedures so that detection risk is reduced to that level
- **B.** 25% — increase the reliance on automated controls to lower the sample size
- **C.** 40% — reduce the planned substantive testing because detection risk is high
- **D.** 2.5% — accept the control test results and issue an unqualified conclusion
- **Correct Answer:** A
- **Logical Rationale (WHY before WHAT):** Audit risk equals inherent risk multiplied by control risk multiplied by detection risk, so DR = 0.05 ÷ (0.80 × 0.50) = 0.125 (12.5%). Detection risk is the one component the auditor controls: a low acceptable detection risk means the auditor must obtain more persuasive evidence through more extensive substantive testing, not less.
- **Why A Is the Best Answer:** It applies the model correctly (12.5%) and pairs the number with the auditor-controlled response — more extensive procedures to drive detection risk down.
- **Why B Is Wrong:** 25% is the product of IR and CR (0.80 × 0.50 = 0.40) misapplied, and higher control reliance would *not* lower the required evidence when the acceptable detection risk is 12.5%. *Could become correct if:* the assessed control risk were lower and the auditor designed a compliant control-reliance approach with sufficient tests of controls.
- **Why C Is Wrong:** 40% is simply IR × CR, not detection risk, and "reduce testing because detection risk is high" inverts the relationship — higher acceptable detection risk permits less testing, not more. *Could become correct if:* the model showed a higher acceptable detection risk and the wording matched the risk-reduction direction.
- **Why D Is Wrong:** 2.5% is not derivable from the data and "accept control test results" ignores that control risk was assessed at 50%; it also skips the testing response. *Could become correct if:* the computed detection risk were 2.5% and the option described an appropriately expanded testing response.
- **Examiner Intent:** Test whether the candidate can isolate the auditor-controlled component (detection risk) and translate it into the correct audit response.
- **Key Trap:** Confusing IR × CR (40%) with detection risk and thinking "high risk" means "less testing."
- **Financial IT Practical Case:** On a wire-transfer audit in a bank, the engagement team converting an assessed control risk into a substantive testing plan uses the same calculation to size transaction sampling and cut-off testing.
- **Official Reference:** ISACA ITAF 4th ed. — 1201 Risk Assessment in Planning (via ISACA Journal, 2020) — https://www.isaca.org/resources/isaca-journal/issues/2020/volume-6/standards-guidelines-tools-and-techniques

### Q01-02
- **Domain:** Domain 1 — Information System Auditing Process
- **Sub-domain:** 1A1 — IS Audit Standards, Guidelines, Functions, and Codes of Ethics
- **Difficulty:** Intermediate
- **Source Type:** C — Original exam-style question based on official outline
- **Question Type:** BEST
- **Question:** A newly appointed head of internal IS audit is drafting the department's audit charter. To which of the following should the function report FUNCTIONALLY to preserve organizational independence?
- **A.** The audit committee of the board of directors
- **B.** The chief information officer (CIO)
- **C.** The external audit firm's engagement partner
- **D.** The head of IT operations
- **Correct Answer:** A
- **Logical Rationale (WHY before WHAT):** ITAF 1002 expects the audit function to be organizationally independent so that it can report objectively. Functional reporting to the audit committee — which approves the charter, the plan and the findings — protects the auditor from management pressure, while administrative reporting may sit with senior management.
- **Why A Is the Best Answer:** The audit committee (those charged with governance) is the body that grants authority, approves the audit plan and receives the results; functional reporting to it preserves independence.
- **Why B Is Wrong:** Reporting functionally to the CIO puts the auditor under the executive responsible for the systems being audited, creating a self-review and intimidation threat. *Could become correct if:* the question asked only about administrative reporting, which may appropriately sit with senior management.
- **Why C Is Wrong:** External auditors may rely on internal audit's work but do not govern the internal audit function; reporting to them would compromise the internal function's own charter lines. *Could become correct if:* the question asked about coordination or reliance on the work of external auditors, not functional reporting.
- **Why D Is Wrong:** The head of IT operations is an auditee; reporting to that role removes independence over the largest area of IT audit. *Could become correct if:* the item described an operational escalation path for a specific incident, not the audit function's reporting line.
- **Examiner Intent:** Confirm the candidate knows the independence and reporting-line expectations for the internal audit function.
- **Key Trap:** Confusing "administrative reporting" (senior management is acceptable) with "functional reporting" (must be the audit committee).
- **Financial IT Practical Case:** In a bank, the internal IS audit charter is approved by the board audit committee, and the chief audit executive meets the committee in closed session without management present.
- **Official Reference:** ISACA ITAF 4th ed. — 1001 Audit Charter, 1002 Organizational Independence (ISACA Journal, 2020) — https://www.isaca.org/resources/isaca-journal/issues/2020/volume-6/standards-guidelines-tools-and-techniques

### Q01-03
- **Domain:** Domain 1 — Information System Auditing Process
- **Sub-domain:** 1B1 — Audit Project Management
- **Difficulty:** Advanced
- **Source Type:** D — Original scenario question
- **Question Type:** FIRST
- **Question:** During fieldwork on a bank's online banking platform, the IS auditor requests three months of administrative activity logs. The IT operations manager refuses, stating that the logs "contain vendor information that is confidential." The auditor has no other source for the log evidence. What should the auditor do FIRST?
- **A.** Accept a signed management representation that the logs are clean and close the test
- **B.** Document the scope limitation, communicate it to management and, if unresolved, escalate it to those charged with governance
- **C.** Expand testing of another control so that the missing logs are no longer material
- **D.** Issue an adverse audit opinion immediately because evidence was withheld
- **Correct Answer:** B
- **Logical Rationale (WHY before WHAT):** When evidence is withheld, the auditor cannot substitute management's word for system-generated evidence. The audit standard requires documenting the limitation, discussing the risk with management, and escalating to the audit committee when it remains unresolved; the effect on the audit conclusion is then assessed.
- **Why B Is the Best Answer:** It preserves evidence integrity and independence, follows escalation protocol and leaves the conclusion open until the limitation's impact is evaluated.
- **Why A Is Wrong:** A management representation is not a substitute for sufficient and appropriate evidence about operating effectiveness. *Could become correct if:* the item asked how to document management's acknowledgment of responsibility after appropriate audit evidence has already been obtained.
- **Why C Is Wrong:** The auditor cannot unilaterally decide a missing test is immaterial without evaluating the risk and documenting the scope limitation. *Could become correct if:* the logs were shown to be irrelevant to the audit objective and the auditor documented why.
- **Why D Is Wrong:** An adverse opinion addresses a misstatement in the subject matter, not a scope limitation; the auditor should first escalate and then consider whether a qualification or disclaimer is appropriate. *Could become correct if:* the auditor were reporting on a controlled framework and concluded the control was not effective after all appropriate efforts.
- **Examiner Intent:** Test the auditor's response to a scope limitation — document, communicate, escalate, then evaluate the conclusion.
- **Key Trap:** Accepting verbal or written management assurance as a workaround for missing system evidence.
- **Financial IT Practical Case:** During a core-banking audit in a bank, log access is blocked by a vendor confidentiality clause; the audit team resolves it through the right-to-audit clause and, pending resolution, records a scope limitation in the audit report.
- **Official Reference:** ISACA ITAF 4th ed. — 1203 Engagement Planning (scope limitations and escalation protocols) — https://www.isaca.org/resources/isaca-journal/issues/2020/volume-6/standards-guidelines-tools-and-techniques

### Q01-04
- **Domain:** Domain 1 — Information System Auditing Process
- **Sub-domain:** 1A2 — Types of Audits, Assessments, and Reviews
- **Difficulty:** Intermediate
- **Source Type:** C — Original exam-style question based on official outline
- **Question Type:** BEST
- **Question:** An organization asks its IS audit team to evaluate whether a newly automated claims-processing workflow is operating efficiently and effectively in support of business objectives, rather than to test compliance with a specific regulation. This engagement is BEST described as:
- **A.** A financial audit
- **B.** A compliance audit
- **C.** A forensic audit
- **D.** An operational (performance) audit
- **Correct Answer:** D
- **Logical Rationale (WHY before WHAT):** Operational audits focus on the economy, efficiency and effectiveness of processes and their support for business objectives, whereas compliance audits test adherence to requirements, financial audits address financial information integrity, and forensic audits investigate suspected wrongdoing for legal purposes.
- **Why D Is the Best Answer:** "Efficiently and effectively in support of business objectives" is the classic definition of an operational or performance audit.
- **Why A Is Wrong:** A financial audit examines whether financial statements are materially correct and tests related controls; nothing in the stem mentions financial reporting. *Could become correct if:* the objective were to verify the accuracy of financial data produced by the workflow for the financial statements.
- **Why B Is Wrong:** A compliance audit compares performance against a law, regulation or internal policy; the stem explicitly contrasts the request with testing compliance. *Could become correct if:* the engagement asked whether the workflow met a specific regulatory requirement.
- **Why C Is Wrong:** A forensic audit investigates fraud or other illegal acts with an evidentiary standard suited to legal proceedings. *Could become correct if:* there were an allegation of fraudulent claims inflating financials.
- **Examiner Intent:** Confirm the candidate can classify the audit type from the objective described.
- **Key Trap:** Picking "compliance" because automated workflows sound like a control, when the stated objective is efficiency and effectiveness.
- **Financial IT Practical Case:** An insurer's internal auditor evaluates whether the automated claims workflow reduces turnaround without increasing erroneous payouts — an operational audit of an application whose controls are also relevant to compliance.
- **Official Reference:** ISACA CISA Exam Content Outline — Domain 1, 1A2 Types of Audits, Assessments, and Reviews — https://www.isaca.org/credentialing/cisa/cisa-exam-content-outline

### Q01-05
- **Domain:** Domain 1 — Information System Auditing Process
- **Sub-domain:** 1A3 — Risk-Based Audit Planning
- **Difficulty:** Advanced
- **Source Type:** C — Original exam-style question based on official outline
- **Question Type:** MOST
- **Question:** When developing the annual risk-based IS audit plan, which of the following is the MOST important basis for allocating limited audit resources across the audit universe?
- **A.** The budget history of each IT department
- **B.** The number of open findings raised in the previous year
- **C.** A structured assessment of risk to the organization's objectives across the audit universe
- **D.** The technical complexity of the newest hardware platforms
- **Correct Answer:** C
- **Logical Rationale (WHY before WHAT):** ITAF 1201 says the audit function shall use an appropriate risk assessment approach, with quantitative and qualitative factors, to develop the overall plan and determine priorities for effective resource allocation. The primary driver is assessed risk to enterprise objectives, not past budgets, finding counts or technology novelty on their own.
- **Why C Is the Best Answer:** It matches the standard's requirement for a structured risk-based approach and ties resource allocation to organizational objectives.
- **Why A Is Wrong:** Historical budget allocation is an input to availability and cost, not a measure of risk or audit priority. *Could become correct if:* the question asked about administrative resource planning rather than audit prioritization.
- **Why B Is Wrong:** Prior findings are one risk factor, but they are backward-looking and can miss emerging risks in areas never audited. *Could become correct if:* the stem asked specifically for an early-warning indicator of unresolved control weaknesses.
- **Why D Is Wrong:** New technology can raise risk, but technical complexity alone says nothing about business impact or materiality. *Could become correct if:* the question asked which factor should trigger a technical review of a new platform.
- **Examiner Intent:** Reinforce "risk-based" as risk to business objectives, assessed systematically across the whole universe.
- **Key Trap:** Selecting a single familiar proxy (last year's findings) instead of the structured risk assessment.
- **Financial IT Practical Case:** A bank's annual IS audit plan ranks the payment switch and the cloud migration project highest because of financial impact, regulatory exposure and rapid change — the same logic applies to any auditable unit.
- **Official Reference:** ISACA ITAF 4th ed. — 1201 Risk Assessment in Planning — https://www.isaca.org/resources/isaca-journal/issues/2020/volume-6/standards-guidelines-tools-and-techniques

### Q01-06
- **Domain:** Domain 1 — Information System Auditing Process
- **Sub-domain:** 1A4 — Types of Controls and Considerations
- **Difficulty:** Basic
- **Source Type:** D — Original scenario question
- **Question Type:** Scenario
- **Question:** At a credit card issuer, the finance team compares the daily settlement totals from the payment processor with the amounts posted to the general ledger and investigates any difference. This control is BEST classified as:
- **A.** Preventive
- **B.** Corrective
- **C.** Detective
- **D.** Directive
- **Correct Answer:** C
- **Logical Rationale (WHY before WHAT):** A reconciliation does not stop the transaction from occurring; it identifies differences after the fact so that they can be investigated and corrected. That makes it a detective control.
- **Why C Is the Best Answer:** Reconciliation and exception investigation detect errors or irregularities after processing and trigger follow-up.
- **Why A Is Wrong:** A preventive control blocks or rejects an error before it enters the system (for example a validation edit check). *Could become correct if:* the control automatically blocked settlement files that failed the total comparison before posting.
- **Why B Is Wrong:** A corrective control restores the process after an error (for example the adjusting journal entry itself), not the detection step. *Could become correct if:* the question described the correction of the difference after it was detected.
- **Why D Is Wrong:** A directive control tells people what to do (for example a policy requiring daily reconciliation). *Could become correct if:* the stem described the policy mandating reconciliation rather than the reconciliation activity.
- **Examiner Intent:** Test classification of a common financial reconciliation as detective rather than corrective or preventive.
- **Key Trap:** Choosing "corrective" because the reconciliation leads to a correction; the control being tested is the detection step.
- **Financial IT Practical Case:** Daily settlement-to-ledger reconciliation is a standard detective control in card issuing and payment operations; auditors test its completeness, timeliness and evidence of investigation.
- **Official Reference:** ISACA CISA Exam Content Outline — Domain 1, 1A4 Types of Controls and Considerations — https://www.isaca.org/credentialing/cisa/cisa-exam-content-outline

### Q01-07
- **Domain:** Domain 1 — Information System Auditing Process
- **Sub-domain:** 1A3 — Risk-Based Audit Planning
- **Difficulty:** Intermediate
- **Source Type:** C — Original exam-style question based on official outline
- **Question Type:** BEST
- **Question:** An IS auditor assesses control risk for a loan-origination system as HIGH. What is the MOST appropriate consequence for the audit approach?
- **A.** Reduce the sample size because controls were already reviewed
- **B.** Increase substantive testing and reduce reliance on the controls
- **C.** Lower the assessed inherent risk to compensate
- **D.** Eliminate detection risk by relying on management representations
- **Correct Answer:** B
- **Logical Rationale (WHY before WHAT):** When control risk is assessed as high, the auditor cannot rely on the controls; detection risk must be reduced through more extensive substantive procedures. Inherent risk is a characteristic of the subject matter and cannot be "lowered" to compensate, and detection risk cannot be reduced to zero.
- **Why B Is the Best Answer:** It correctly translates a high control risk assessment into increased substantive testing and reduced control reliance.
- **Why A Is Wrong:** A high control-risk assessment increases, not decreases, the evidence needed. *Could become correct if:* the assessment had concluded the controls were effective and the auditor was testing them to confirm reliance.
- **Why C Is Wrong:** Inherent risk is assessed from the nature of the business and system; it is not an auditor-controlled dial. *Could become correct if:* new information showed the business process had materially less exposure than originally assessed.
- **Why D Is Wrong:** Detection risk can never be eliminated, and management representations are not sufficient audit evidence. *Could become correct if:* the stem described a different, non-assurance context where management sign-off is the control.
- **Examiner Intent:** Confirm the direction of the risk-model relationships.
- **Key Trap:** Forgetting that control risk and substantive testing move in the same direction (high CR → more substantive work).
- **Financial IT Practical Case:** When a bank's access-provisioning controls are found unreliable, the auditors expand transaction-level testing of newly created payment profiles instead of relying on the approval workflow.
- **Official Reference:** ISACA ITAF 4th ed. — 1201.3 (subject matter risk, audit risk and exposure in engagement planning) — https://www.isaca.org/resources/isaca-journal/issues/2020/volume-6/standards-guidelines-tools-and-techniques

### Q01-08
- **Domain:** Domain 1 — Information System Auditing Process
- **Sub-domain:** 1A1 — IS Audit Standards, Guidelines, Functions, and Codes of Ethics
- **Difficulty:** Expert
- **Source Type:** C — Original exam-style question based on official outline
- **Question Type:** BEST
- **Question:** A CISA-certified auditor learns that a former colleague disclosed confidential auditee information to a friend for personal benefit. The colleague has left the company. Which action is MOST consistent with the ISACA Code of Professional Ethics?
- **A.** Ignore the matter because the colleague is no longer employed by the company
- **B.** Report the colleague to the auditee's legal counsel only
- **C.** Post the facts on a professional discussion forum to warn other auditors
- **D.** Submit a Report of Alleged Violation to ISACA through its ethics complaint procedure
- **Correct Answer:** D
- **Logical Rationale (WHY before WHAT):** The Code requires certification holders to maintain the confidentiality of information obtained during their activities and not to use it for personal benefit or release it to inappropriate parties. ISACA's published complaint procedure allows anyone who witnesses a violation to submit a Report of Alleged Violation, with an option to do so anonymously; violations can lead to investigation and disciplinary measures.
- **Why D Is the Best Answer:** It uses the established, confidential channel and respects the Code's confidentiality obligations.
- **Why A Is Wrong:** The Code applies to ISACA members and certification holders regardless of current employment; leaving the company does not erase the obligation. *Could become correct if:* the individual were not an ISACA member or certification holder and no professional body had jurisdiction.
- **Why B Is Wrong:** Informing the auditee's counsel may be an internal escalation, but it is not the professional ethics mechanism for a CISA holder; it also risks further disclosure without process. *Could become correct if:* the question asked who to notify inside the organization about a legal breach while an ethics complaint was also filed.
- **Why C Is Wrong:** Publicly posting details would itself breach the confidentiality obligation and could prejudice any investigation. *Could become correct if:* the disclosed facts were fully anonymized and the question concerned general awareness education, not an allegation.
- **Examiner Intent:** Test knowledge of the ISACA ethics enforcement mechanism and confidentiality duty.
- **Key Trap:** Thinking ethics obligations end with employment, or that public disclosure is a legitimate way to warn the community.
- **Financial IT Practical Case:** A bank's audit team discovers that a former staff auditor kept customer account extracts after leaving; escalation goes to the CISO and human resources, and a CISA-certified individual can also raise an ISACA ethics complaint.
- **Official Reference:** ISACA Code of Professional Ethics (complaint procedure) — https://www.isaca.org/code-of-professional-ethics

### Q01-09
- **Domain:** Domain 1 — Information System Auditing Process
- **Sub-domain:** 1A2 — Types of Audits, Assessments, and Reviews
- **Difficulty:** Intermediate
- **Source Type:** D — Original scenario question
- **Question Type:** Scenario
- **Question:** A bank's auditor receives a SOC 2 Type 2 report from its hosted payments provider, covering a 12-month period. What does this report provide to the auditor?
- **A.** A guarantee that no fraud or data loss occurred during the period
- **B.** Certification that the provider's financial statements are accurate
- **C.** A point-in-time opinion on the design of the provider's controls
- **D.** An independent auditor's opinion on the design and operating effectiveness of controls relevant to the Trust Services Criteria over the period
- **Correct Answer:** D
- **Logical Rationale (WHY before WHAT):** A SOC 2 Type 2 report contains an independent CPA firm's opinion on whether the service organization's controls were suitably designed and operated effectively to meet the selected Trust Services Criteria throughout the period. It is not a guarantee against fraud and is not a financial statement audit.
- **Why D Is the Best Answer:** It accurately states the content, period coverage and nature of a Type 2 report.
- **Why A Is Wrong:** No audit report guarantees the absence of fraud or loss; the report states an opinion on controls with any exceptions noted. *Could become correct if:* the question asked whether a SOC report eliminates the need for the user auditor to consider vendor risk — it does not.
- **Why B Is Wrong:** SOC 2 is not a financial statement audit. *Could become correct if:* the report were a SOC 1 covering controls at a service organization relevant to the user entity's financial reporting — and even then it is not a certification of the provider's financial statements.
- **Why C Is Wrong:** That describes a Type 1 report, which covers design at a specified date, not operating effectiveness over a period. *Could become correct if:* the report were issued as Type 1 and the question asked about design suitability at a point in time.
- **Examiner Intent:** Test the auditor's ability to evaluate the assurance value of third-party reports — a frequent reliance point in vendor audits.
- **Key Trap:** Treating any SOC report as an unconditional clean bill of health; the auditor must also check the scope, the period, complementary user-entity controls and any exceptions.
- **Financial IT Practical Case:** When a bank outsources card processing, its IS auditors review the processor's SOC 2 Type 2 report, note the period and any qualified opinion, and test the bank's own complementary user-entity controls (such as access approval).
- **Official Reference:** ISACA CISA Exam Content Outline — Domain 2, 2B2 IT Vendor Management; Domain 1, 1A2 — https://www.isaca.org/credentialing/cisa/cisa-exam-content-outline

### Q01-10
- **Domain:** Domain 1 — Information System Auditing Process
- **Sub-domain:** 1B1 — Audit Project Management
- **Difficulty:** Advanced
- **Source Type:** C — Original exam-style question based on official outline
- **Question Type:** BEST
- **Question:** An IS audit manager assigns a newly hired auditor, who is technically strong but has no experience in the organization's mainframe environment, to a complex mainframe access-control audit. What is the MOST appropriate action for the audit manager?
- **A.** Let the auditor work independently to build confidence and review the report at the end
- **B.** Provide supervision by experienced staff, close review of working papers and necessary coaching throughout the engagement
- **C.** Reduce the audit scope so that the auditor can complete it unaided
- **D.** Reassign the auditor to non-IT audits until proficiency is certified
- **Correct Answer:** B
- **Logical Rationale (WHY before WHAT):** ITAF 1204 requires performance and supervision, and the 1006 proficiency standard expects the audit function to have the collective knowledge and skills needed. Supervision, review and coaching let the engagement proceed while managing the competence gap — the auditor is not left alone and the scope is not silently reduced.
- **Why B Is the Best Answer:** It applies supervision and review as the control for a competence gap while preserving the audit scope.
- **Why A Is Wrong:** Supervisory review at the end cannot prevent flawed fieldwork and is not adequate supervision. *Could become correct if:* the auditor were experienced in the environment and only needed light oversight.
- **Why C Is Wrong:** Reducing scope for convenience undermines the audit objective and would require approval and reporting. *Could become correct if:* the scope reduction were risk-based, approved and documented as a limitation with its impact assessed.
- **Why D Is Wrong:** A blanket reassignment ignores the team's collective competence and the value of supervised development. *Could become correct if:* the auditor lacked the minimum proficiency even with supervision and the risk were too high.
- **Examiner Intent:** Test supervision as the standard response to a competence gap at engagement level.
- **Key Trap:** Thinking "technical expert" equals "qualified for this audit" while ignoring the direct supervision requirement.
- **Financial IT Practical Case:** A bank's audit team staffing a mainframe audit pairs a new hire with a senior auditor who reviews working papers and approves testing plans before fieldwork continues.
- **Official Reference:** ISACA ITAF 4th ed. — 1204 Performance and Supervision — https://www.isaca.org/resources/isaca-journal/issues/2020/volume-6/standards-guidelines-tools-and-techniques

### Q01-11
- **Domain:** Domain 1 — Information System Auditing Process
- **Sub-domain:** 1A1 — IS Audit Standards, Guidelines, Functions, and Codes of Ethics
- **Difficulty:** Expert
- **Source Type:** D — Original scenario question
- **Question Type:** Scenario
- **Question:** A bank's head of IS audit is asked by the CIO to lead the design of the new identity and access management platform and then to audit it in next year's plan. What is the MOST appropriate response?
- **A.** Accept both roles because the audit team has the deepest technical knowledge
- **B.** Accept the design role and skip the design effectiveness test next year
- **C.** Accept both roles and rely on an external auditor to review the working papers
- **D.** Decline the management design responsibility, disclosing the self-review threat, and keep the audit role independent
- **Correct Answer:** D
- **Logical Rationale (WHY before WHAT):** Designing a control and later auditing it creates a self-review threat that impairs the audit function's objectivity (ITAF 1003). Management owns design; the auditor must remain independent. The appropriate response is to decline the management responsibility, disclose the impairment, and preserve independence for the audit.
- **Why D Is the Best Answer:** It separates the management design role from the independent audit role and documents the threat.
- **Why A Is Wrong:** Deep technical knowledge does not override independence; accepting both roles is the self-review threat itself. *Could become correct if:* the request were limited to advisory input that management decides on, with clear separation from the later audit.
- **Why B Is Wrong:** Skipping the audit of a major new platform because the auditor designed it hides the impairment rather than solving it. *Could become correct if:* an independent party performed the design review and the audit scope was adjusted transparently.
- **Why C Is Wrong:** External review of the working papers does not cure the auditor's own self-review of work they designed. *Could become correct if:* an independent external team performed the assurance audit while the internal auditor's role was clearly disclosed and non-audit.
- **Examiner Intent:** Test the practical application of independence/objectivity rules to a common "consulting request."
- **Key Trap:** Thinking technical expertise justifies designing a control you will audit, as long as someone else reviews the file.
- **Financial IT Practical Case:** When a bank's IAM replacement begins, internal audit provides only audit-related observations (risks and control expectations) and records that it did not design the solution, preserving independence for the later audit.
- **Official Reference:** ISACA ITAF 4th ed. — 1003 Auditor Objectivity; ISACA Code of Professional Ethics — https://www.isaca.org/code-of-professional-ethics

### Q01-12
- **Domain:** Domain 1 — Information System Auditing Process
- **Sub-domain:** 1A1 — IS Audit Standards, Guidelines, Functions, and Codes of Ethics
- **Difficulty:** Basic
- **Source Type:** C — Original exam-style question based on official outline
- **Question Type:** PRIMARY
- **Question:** What is the PRIMARY purpose of an IS audit?
- **A.** To detect every error or fraud in information systems
- **B.** To design and implement controls for management
- **C.** To provide independent assurance that information systems are protected, controlled and provide value to the organization
- **D.** To certify organizations against international standards
- **Correct Answer:** C
- **Logical Rationale (WHY before WHAT):** The CISA outline describes Domain 1 as providing industry-standard audit services that assist organizations in protecting and controlling information systems and in offering conclusions on the state of IS/IT security, risk and control. Independence and assurance are the core — not universal detection, design or certification.
- **Why C Is the Best Answer:** It captures independent assurance over protection, control and value, the purpose stated in the official domain description.
- **Why A Is Wrong:** An audit provides reasonable, not absolute, assurance and cannot guarantee detection of every error or fraud. *Could become correct if:* the stem asked about the limitations of audit (reasonable assurance).
- **Why B Is Wrong:** Designing and implementing controls is management's responsibility; the auditor evaluates and recommends. *Could become correct if:* the question asked who is responsible for control design — management.
- **Why D Is Wrong:** Certification bodies certify against standards; IS audit provides assurance opinions. *Could become correct if:* the question referred specifically to an ISO/IEC 27001 certification audit performed by an accredited certification body.
- **Examiner Intent:** A quick check of the foundational purpose of the profession.
- **Key Trap:** Selecting "detect every error" from a desire for completeness; audits only offer reasonable assurance.
- **Financial IT Practical Case:** A bank's board relies on internal audit's independent assessment that its core banking controls are designed and operating effectively — assurance, not a guarantee.
- **Official Reference:** ISACA CISA Exam Content Outline — Domain 1 overview — https://www.isaca.org/credentialing/cisa/cisa-exam-content-outline

### Q01-13
- **Domain:** Domain 1 — Information System Auditing Process
- **Sub-domain:** 1A3 — Risk-Based Audit Planning
- **Difficulty:** Advanced
- **Source Type:** C — Original exam-style question based on official outline
- **Question Type:** BEST
- **Question:** Which of the following is the BEST reason for an IS audit function to revise its approved annual audit plan during the year?
- **A.** The department's training budget was updated
- **B.** A new spreadsheet macro was deployed on a workstation
- **C.** The number of open findings was reduced
- **D.** A significant change in the business, technology or threat environment materially alters risk
- **Correct Answer:** D
- **Logical Rationale (WHY before WHAT):** ITAF 1202.3 requires the audit function to modify short- and long-term schedules in response to organizational needs such as unexpected events or unplanned initiatives. Reassessment is triggered by changes that materially affect risk — a new cloud platform, an acquisition, a major incident, a new regulation.
- **Why D Is the Best Answer:** It states the actual trigger: a material change in risk that makes the existing plan less effective.
- **Why A Is Wrong:** A training budget change is administrative and does not alter audit risk. *Could become correct if:* it caused a loss of required audit competence for a planned high-risk engagement.
- **Why B Is Wrong:** A single workstation macro is not, by itself, a material change to the audit universe. *Could become correct if:* it were evidence of widespread unmanaged end-user computing that raised a new enterprise-level risk.
- **Why C Is Wrong:** Fewer open findings may actually reduce a risk factor, but it does not by itself justify replanning; risk assessment drives the decision. *Could become correct if:* the reduction was so significant that a planned follow-up audit should be replaced by a higher-risk engagement.
- **Examiner Intent:** Test dynamic, risk-driven plan maintenance rather than a rigid annual calendar.
- **Key Trap:** Assuming the plan is fixed once the audit committee approves it.
- **Financial IT Practical Case:** A bank finalizes an acquisition of a card processor mid-year; internal audit re-prioritizes its plan to cover the integration, and displaced audits move to the next period.
- **Official Reference:** ISACA ITAF 4th ed. — 1202 Audit Scheduling (1202.3) — https://www.isaca.org/resources/isaca-journal/issues/2020/volume-6/standards-guidelines-tools-and-techniques

### Q01-14
- **Domain:** Domain 1 — Information System Auditing Process
- **Sub-domain:** 1A4 — Types of Controls and Considerations
- **Difficulty:** Intermediate
- **Source Type:** D — Original scenario question
- **Question Type:** Scenario
- **Question:** A retail bank's payment gateway rejects any transaction that lacks a valid digital signature, and a separate daily report lists approved transactions above a threshold for analyst review. How are these two controls classified, respectively?
- **A.** Detective; preventive
- **B.** Preventive; detective
- **C.** Corrective; preventive
- **D.** Directive; corrective
- **Correct Answer:** B
- **Logical Rationale (WHY before WHAT):** Rejecting a transaction before it is accepted stops the invalid item from entering the process — preventive. The daily exception report identifies unusual transactions after processing — detective. The order given in the stem is signature rejection first, exception review second.
- **Why B Is the Best Answer:** It matches the two mechanisms in the order presented: preventive, then detective.
- **Why A Is Wrong:** It reverses the order and would mean the gateway detects after approval while the report blocks transactions. *Could become correct if:* the controls in the stem were presented in the opposite order.
- **Why C Is Wrong:** Corrective controls restore a system after a failure, not block a transaction. *Could become correct if:* the question described the reversal of a wrongly posted payment.
- **Why D Is Wrong:** Directive controls are policies or instructions; neither mechanism instructs behavior. *Could become correct if:* the stem described mandatory procedures for processing high-value payments.
- **Examiner Intent:** Test paired classification of preventive vs. detective controls in a payment flow.
- **Key Trap:** Mixing up the order of the two mechanisms; a signature check stops the item (preventive) while the report finds it afterward (detective).
- **Financial IT Practical Case:** In card and payment security, cryptographic message authentication blocks forged requests (preventive) while fraud-monitoring reports review approved transactions (detective), often together with real-time scoring.
- **Official Reference:** ISACA CISA Exam Content Outline — Domain 1, 1A4 Types of Controls and Considerations — https://www.isaca.org/credentialing/cisa/cisa-exam-content-outline

### Q01-15
- **Domain:** Domain 1 — Information System Auditing Process
- **Sub-domain:** 1A1 — IS Audit Standards, Guidelines, Functions, and Codes of Ethics
- **Difficulty:** Basic
- **Source Type:** D — Original scenario question
- **Question Type:** Scenario
- **Question:** An internal audit department drafts its first IS audit charter. What is the PRIMARY reason for the charter to be approved by the audit committee or board?
- **A.** To satisfy the external auditor's file requirements
- **B.** To authorize the annual audit budget only
- **C.** To establish the audit function's mandate, authority, scope, independence and reporting lines
- **D.** To list the IT systems that will be audited this year
- **Correct Answer:** C
- **Logical Rationale (WHY before WHAT):** ITAF 1001 addresses the audit charter: it grants authority and defines purpose, responsibility, scope, access to records and personnel, and independence. Approving it at the governance level makes the mandate authoritative and protects the auditors from management interference.
- **Why C Is the Best Answer:** It is the core purpose of the charter — the audit function's constitutional document.
- **Why A Is Wrong:** The external auditor may read the charter, but it is not created for that purpose. *Could become correct if:* the question asked what evidence an external auditor would inspect when relying on internal audit.
- **Why B Is Wrong:** The charter may reference funding, but budget authorization alone is not its primary purpose. *Could become correct if:* the question asked about the annual budget approval process.
- **Why D Is Wrong:** The annual audit plan lists the engagements; the charter is longer-lived and defines authority. *Could become correct if:* the question asked which document the audit committee approves annually alongside the plan.
- **Examiner Intent:** Test the distinction between the charter (authority) and the audit plan (schedule of work).
- **Key Trap:** Confusing the annual plan with the charter.
- **Financial IT Practical Case:** A bank's audit charter grants the internal audit team unrestricted access to systems, logs and records and requires the head of audit to report to the audit committee.
- **Official Reference:** ISACA ITAF 4th ed. — 1001 Audit Charter; 2001 Audit Charter guideline — https://www.isaca.org/resources/isaca-journal/issues/2020/volume-6/standards-guidelines-tools-and-techniques

### Q01-16
- **Domain:** Domain 1 — Information System Auditing Process
- **Sub-domain:** 1B1 — Audit Project Management
- **Difficulty:** Intermediate
- **Source Type:** C — Original exam-style question based on official outline
- **Question Type:** FIRST
- **Question:** An IS auditor plans to rely on a penetration-testing report produced by an external security specialist. What should the auditor do FIRST?
- **A.** Assess the specialist's competence and objectivity, and determine whether the scope and evidence are sufficient for the audit objective
- **B.** Accept the report because the specialist holds professional certifications
- **C.** Repeat the penetration test in full to verify the results
- **D.** Ask management to confirm that the report is reliable
- **Correct Answer:** A
- **Logical Rationale (WHY before WHAT):** ITAF 1206 (Using the Work of Other Experts) requires the auditor to evaluate the expert's qualifications, objectivity and the adequacy of the work before relying on it. The auditor remains responsible for the conclusion drawn from the evidence.
- **Why A Is the Best Answer:** It applies the standard's evaluation before reliance: competence, objectivity, scope, methodology and evidence.
- **Why B Is Wrong:** Certifications are one indicator of competence but do not establish objectivity or the adequacy of this specific engagement. *Could become correct if:* the auditor had already evaluated the expert's independence, scope and methodology and was documenting the acceptance.
- **Why C Is Wrong:** Full re-performance is generally inefficient and unnecessary if the work is found adequate; it is a fallback, not the first step. *Could become correct if:* the expert's work were found inadequate and the auditor needed direct evidence.
- **Why D Is Wrong:** Management's opinion does not substitute for the auditor's own evaluation of the expert's work. *Could become correct if:* management were confirming factual scope details (for example the test dates and systems covered) that the auditor verified against the report.
- **Examiner Intent:** Test the "reliance on experts" standard, a frequent scenario in security auditing.
- **Key Trap:** Equating a certification with sufficient evidence.
- **Financial IT Practical Case:** A bank's IS auditor reviews a third-party red-team report before relying on it for the annual security assurance: who performed the test, whether they had unrestricted scope, and whether the methodology covered the full external attack surface.
- **Official Reference:** ISACA ITAF 4th ed. — 1206 Using the Work of Other Experts — https://www.isaca.org/resources/isaca-journal/issues/2020/volume-6/standards-guidelines-tools-and-techniques

### Q01-17
- **Domain:** Domain 1 — Information System Auditing Process
- **Sub-domain:** 1A3 — Risk-Based Audit Planning
- **Difficulty:** Intermediate
- **Source Type:** C — Original exam-style question based on official outline
- **Question Type:** MOST
- **Question:** Which statement BEST describes the relationship between materiality and the extent of IS audit work?
- **A.** The higher the materiality threshold, the more extensive the audit procedures required
- **B.** Materiality has no effect on the extent of IS audit work
- **C.** The lower the materiality threshold, the more extensive the audit procedures required
- **D.** Materiality applies only to audits of financial statements
- **Correct Answer:** C
- **Logical Rationale (WHY before WHAT):** Materiality is the threshold above which a misstatement would influence users' decisions. A lower threshold means smaller misstatements matter, so the auditor must obtain more evidence and perform more extensive procedures to reduce the risk of missing them.
- **Why C Is the Best Answer:** It states the inverse relationship correctly: lower materiality → more work.
- **Why A Is Wrong:** It reverses the relationship; a higher threshold tolerates larger misstatements and generally requires less, not more, evidence. *Could become correct if:* the item described a change in the opposite direction (lower threshold).
- **Why B Is Wrong:** Materiality directly shapes scope, sampling and the evaluation of findings in any assurance engagement. *Could become correct if:* the question concerned a purely technical configuration review with no misstatement judgment.
- **Why D Is Wrong:** Materiality applies to IS audits too (for example the significance of an access exception over a financial or customer-impacting system). *Could become correct if:* the question were restricted to statutory financial statement audit rules that define a specific numeric threshold.
- **Examiner Intent:** Confirm the inverse relationship between materiality and audit effort.
- **Key Trap:** Treating "more material" as "more testing."
- **Financial IT Practical Case:** A bank auditor sets a low performance-materiality threshold for controls over customer payments, which increases sample sizes compared with a low-impact internal reporting tool.
- **Official Reference:** ISACA ITAF 4th ed. — 1203 Engagement Planning; ISACA CISA Exam Content Outline 1A3 — https://www.isaca.org/credentialing/cisa/cisa-exam-content-outline

### Q01-18
- **Domain:** Domain 1 — Information System Auditing Process
- **Sub-domain:** 1A3 — Risk-Based Audit Planning
- **Difficulty:** Advanced
- **Source Type:** D — Original scenario question
- **Question Type:** BEST
- **Question:** An IS auditor is planning the audit of a bank's AI-based retail loan-scoring system in its first year of live operation. Which audit objective is MOST appropriate at the planning stage?
- **A.** Evaluate governance over the model — ownership, design and validation evidence, monitoring for drift and bias, and compliance with regulatory expectations
- **B.** Re-train the model on the bank's latest loan data to confirm the algorithm
- **C.** Verify the accuracy of a sample of individual loan decisions against the loan officers' notes
- **D.** Confirm that the third-party AI vendor's marketing claims match its product brochure
- **Correct Answer:** A
- **Logical Rationale (WHY before WHAT):** The August 2024 outline requires testing risk, security and controls related to emerging technologies. In an initial audit of an AI decision system, the auditor's planning objective is to evaluate the governance and control framework — accountability, model lifecycle, data quality, validation, monitoring for performance drift and fairness, and regulatory compliance — before drilling into individual outputs.
- **Why A Is the Best Answer:** It addresses the governance and control objectives that frame assurance over an AI system and aligns with the audit role of evaluating rather than operating.
- **Why B Is Wrong:** Re-training the model is a management/development activity, not an audit procedure, and impairs independence. *Could become correct if:* an auditor were assessing a vendor's model-validation process, not performing it.
- **Why C Is Wrong:** Transaction-level re-performance can be one later procedure, but it is too narrow to be the planning-stage audit objective for a first-year AI system. *Could become correct if:* the engagement were a targeted compliance test of decision accuracy after the governance assessment.
- **Why D Is Wrong:** Reading marketing material is not evidence, and vendor claims must be independently validated. *Could become correct if:* the question asked for a starting point for vendor due diligence before relying on any vendor statements.
- **Examiner Intent:** Test the ability to set an audit objective that fits emerging-technology governance rather than a narrow technical task.
- **Key Trap:** Choosing a hands-on modeling action that the auditor should never perform.
- **Financial IT Practical Case:** A bank deploying an AI scoring engine for credit decisions is expected to evidence model inventory, independent validation, documented limits on automated decisions, monitoring dashboards and human-review escalations — the subjects of the audit.
- **Official Reference:** ISACA CISA Exam Content Outline (effective 1 Aug 2024) — Domain 1 and emerging-technology task statements — https://www.isaca.org/credentialing/cisa/cisa-exam-content-outline

### Q01-19
- **Domain:** Domain 1 — Information System Auditing Process
- **Sub-domain:** 1A2 — Types of Audits, Assessments, and Reviews
- **Difficulty:** Intermediate
- **Source Type:** C — Original exam-style question based on official outline
- **Question Type:** BEST
- **Question:** SmartBanc, a mid-sized bank, hires an advisory firm to perform an ISO/IEC 27001 "readiness assessment" before its certification audit. How does this engagement differ from an IS audit?
- **A.** It results in an ISO/IEC 27001 certificate if no gaps are found
- **B.** It is advisory and less formal than an audit, may be conducted by parties without independent audit responsibility, and concludes on readiness rather than issuing an audit opinion
- **C.** It must be performed by the internal audit department to be valid
- **D.** It is a forensic review of the bank's security incidents
- **Correct Answer:** B
- **Logical Rationale (WHY before WHAT):** The CISA outline distinguishes audits from assessments and reviews. Readiness assessments are advisory, help the organization prepare, and do not provide an independent audit opinion or a certificate. Certification requires an accredited certification body.
- **Why B Is the Best Answer:** It states the essential differences: advisory purpose, lesser formality, and no audit opinion.
- **Why A Is Wrong:** Only an accredited certification body can issue an ISO/IEC 27001 certificate after a certification audit. *Could become correct if:* the engagement were an accredited Stage 2 certification audit.
- **Why C Is Wrong:** Readiness assessments are typically performed by consultants; they are not required to be internal audit. *Could become correct if:* the bank chose internal audit to do a pre-assessment as part of its assurance plan, with independence safeguards.
- **Why D Is Wrong:** A readiness assessment reviews the management system against a standard; it is not a forensic investigation. *Could become correct if:* the question described investigating a specific breach for legal purposes.
- **Examiner Intent:** Ensure the candidate can distinguish audits, assessments and reviews and knows who may perform them.
- **Key Trap:** Treating "readiness assessment" as synonymous with "certification audit."
- **Financial IT Practical Case:** A bank preparing for ISO/IEC 27001 certification engages a consultant to run gap analysis and document drafts, while the certification body later performs the independent audit.
- **Official Reference:** ISACA CISA Exam Content Outline — Domain 1, 1A2 Types of Audits, Assessments, and Reviews; ISO/IEC 27001:2022 — https://www.iso.org/standard/27001

### Q01-20
- **Domain:** Domain 1 — Information System Auditing Process
- **Sub-domain:** 1A3 — Risk-Based Audit Planning
- **Difficulty:** Basic
- **Source Type:** D — Original scenario question
- **Question Type:** Scenario
- **Question:** Which party should approve the annual IS audit plan for a listed financial institution?
- **A.** The audit committee (those charged with governance)
- **B.** The IT operations director
- **C.** The chief information officer
- **D.** The external audit engagement partner
- **Correct Answer:** A
- **Logical Rationale (WHY before WHAT):** ITAF 1202.2 states that short- and long-term audit schedules should be agreed with those charged with governance and oversight (for example the audit committee) and communicated within the enterprise. Approval at that level preserves the audit function's independence and authority.
- **Why A Is the Best Answer:** The audit committee has the governance authority to approve the risk-based plan and hold the audit function accountable for it.
- **Why B Is Wrong:** IT operations is an auditee; approving the plan would let the auditee choose what gets audited. *Could become correct if:* the question asked for input into the risk assessment (management input is valuable there).
- **Why C Is Wrong:** The CIO may provide risk input, but approval belongs to governance. *Could become correct if:* the question asked who should be consulted during planning.
- **Why D Is Wrong:** External auditors coordinate with internal audit but do not approve its plan. *Could become correct if:* the question asked who should receive a copy of the plan for coordination purposes.
- **Examiner Intent:** Confirm the governance approval line for the risk-based audit plan.
- **Key Trap:** Choosing a senior IT executive because IT risk is the subject; approval must sit with independent governance.
- **Financial IT Practical Case:** A bank's audit committee reviews and approves the annual IS audit plan, including any mid-year reprioritization driven by major incidents or acquisitions.
- **Official Reference:** ISACA ITAF 4th ed. — 1202 Audit Scheduling (1202.2) — https://www.isaca.org/resources/isaca-journal/issues/2020/volume-6/standards-guidelines-tools-and-techniques

---

## 6. 1-Minute Compressed Cram Notes (10%)

- **Auditor vs. manager:** auditor = plan → evidence → evaluate → report → follow up. Manager = design → implement → operate → accept risk. Never cross the line.
- **ITAF series:** 1000 general · 1200 performance · 1400 reporting · 2000/2200/2400 guidelines (2208 sampling). ITAF 5th ed. released 26 Feb 2026: digital trust, AI, analytics, continuous assurance.
- **Code of Ethics (7):** standards support · objectivity/due care · lawful high conduct · confidentiality · competency · disclose significant facts · professional education.
- **Charter:** approved by board/audit committee; grants purpose, authority, scope, independence, reporting lines.
- **Reporting lines:** functional → audit committee; administrative → senior management.
- **Audit risk model:** AR = IR × CR × DR. Detection risk is auditor-controlled. High CR → more substantive testing. Lower materiality → more work. Reasonable assurance only.
- **Plan:** audit universe → risk scoring (business impact, threat, vulnerability, control maturity, prior findings, change, regulation) → prioritize → audit committee approves → update for material change.
- **Types:** compliance (against rules) · operational (efficiency/effectiveness) · financial (financial integrity) · integrated · forensic (legal evidence) · readiness assessment (advisory, no opinion) · SOC 1 (financial reporting controls) · SOC 2 (Trust Services Criteria; Type 1 = point in time design; Type 2 = operating effectiveness over a period).
- **Controls:** preventive (block) · detective (find) · corrective (restore) · directive (instruct) · compensating · ITGC (access, change, operations, backup) · application (input, processing, output).
- **Scope limitation:** document → communicate to management → escalate to audit committee → assess effect on conclusion. Management representation is not a substitute for evidence.
- **Other experts (1206):** evaluate competence, objectivity and adequacy of work; the auditor still owns the conclusion.
- **Supervision (1204):** competence gap → close supervision and review, not silent scope reduction.
- **Independence:** no designing/operating controls you audit; disclose self-review threats.

---

*End of Chapter 01. Next: Chapter 02 — Audit Evidence, Sampling, Reporting & Follow-up.*
