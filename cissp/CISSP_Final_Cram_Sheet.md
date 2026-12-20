# CISSP Final Cram Sheet (All 8 Domains, 12 Chapters)

**Exam basis:** ISC2 CISSP Exam Outline effective **April 15, 2024** (current through **April 14, 2027**).
**2027 update:** New outline effective **April 15, 2027** — 8 domains, Domain 1 renamed *Security Governance and Risk Management* (13.6%). See `00_CISSP_Overview_and_Official_Outline.md` Section 3 for the full delta.
**Reminder:** These are original study notes for revision. No live exam items or unauthorized dumps are included.

---

## 1. Exam-Day Facts (2024 Outline)

- **Time:** 3 hours maximum. **Items:** 100–150, Computerized Adaptive Testing (CAT). **Pass:** 700/1000.
- **Languages:** Chinese (Simplified), English, German, Japanese, Spanish. **Item types:** multiple-choice and advanced innovative items.
- **Weights (2024):** D1 Security and Risk Management **16%** · D2 Asset Security **10%** · D3 Security Architecture and Engineering **13%** · D4 Communication and Network Security **13%** · D5 Identity and Access Management **13%** · D6 Security Assessment and Testing **12%** · D7 Security Operations **13%** · D8 Software Development Security **10%**.
- **Weights (2027):** D1 Security Governance and Risk Management 13.6% · D2 12% · D3 12.8% · D4 12.8% · D5 13.6% · D6 11.2% · D7 12.8% · D8 11.2%.
- **Pacing:** About 72–108 seconds per item. If an item takes more than ~2 minutes, flag a guess, move on, and return if time permits.

---

## 2. The CISSP Decision Engine (6 Steps)

1. **Stakeholder and role** — Who are you in the scenario, and who owns the decision?
2. **Immediate safety** — Life safety, evacuation, emergency services first.
3. **Business objectives** — Mission, availability, legal obligations, strategy.
4. **Risk and policy** — Likelihood, impact, residual risk, appetite, legal exposure, policy.
5. **Appropriate control** — Preventive, detective, corrective, administrative, technical, physical; layered and proportionate.
6. **Sustainable risk-based action** — Escalate, document, stay within authority; avoid ad hoc heroics.

### 2.1 Trap Words and Question Types

- **FIRST** = immediate next step in a sequence (evacuate, contain, preserve evidence, escalate).
- **BEST** = superior overall judgment among plausible options.
- **MOST** = most important factor/element.
- **PRIMARY** = core purpose or objective.
- **LEAST / EXCEPT** = read twice; three options are true/appropriate, one is not.
- **Absolute words** (always, never, all, only, completely) usually make an option false.
- **Responsibility trap:** risk acceptance = management/risk owner; classification and access approval = data owner; legal determination and notification = legal counsel; public statements = designated communications; audit opinion = independent auditor; implementation = custodian/IT.
- **Technician trap:** the cleverest technical answer is often wrong if it bypasses policy, business impact, or accountability.

---

## 3. Chapter 1 — Governance, Ethics, Compliance (Domain 1, 16%)

- **Five pillars:** Confidentiality, Integrity, Availability, Authenticity, Non-repudiation.
- **ISC2 Code of Ethics canon order:** (1) Protect society, the common good, necessary public trust and confidence, and the infrastructure; (2) Act honorably, honestly, justly, responsibly, and legally; (3) Provide diligent and competent service to principals; (4) Advance and protect the profession.
- **Due care** = prudent ongoing action; **due diligence** = investigation and verification. Contracts do not transfer accountability.
- **Document hierarchy:** Policy (management intent, WHY/WHAT) → Standard (mandatory specifics) → Baseline → Procedure (HOW step by step) → Guideline (recommended).
- **Frameworks:** ISO/IEC 27001 (certifiable ISMS requirements) · ISO/IEC 27002 (control guidance) · NIST CSF 2.0 and SP 800-53 · COBIT (IT governance) · SABSA (business-driven security architecture) · PCI DSS (cardholder data) · FedRAMP (US federal cloud).
- **Investigations:** administrative, criminal, civil, regulatory, industry standards.
- **IP:** Patent = novel invention, limited term, public disclosure. Copyright = expression. Trademark = brand. Trade secret = confidential advantage, no expiry while secret.
- **Personnel lifecycle:** screen → employment agreement → least-privilege onboarding → re-evaluate on transfer → revoke at termination → preserve evidence if misconduct suspected.
- **Awareness effectiveness:** behavior metrics (phishing report rate up, click rate down), not attendance.
- **Governance:** steering committee sets strategy, policy, risk oversight, performance monitoring; it does NOT approve individual firewall rules. Board/senior management own risk acceptance.

---

## 4. Chapter 2 — Quantitative Risk, BCP/DRP, Threat Modeling (Domain 1, 16%)

### Formulas
- **SLE** = Asset Value (AV) × Exposure Factor (EF)
- **ALE** = SLE × Annualized Rate of Occurrence (ARO)
- **ARO:** once every 4 years = 0.25; twice a year = 2.0
- **Control justification:** annual control cost < ALE reduction (Total annual cost, not just purchase price)
- **Availability** = MTBF / (MTBF + MTTR)

### Risk Treatment
- **Avoid** (stop the activity) · **Mitigate/Reduce** (controls) · **Transfer/Share** (insurance, contracts) · **Accept** (management decision within appetite).
- **Control types:** preventive, detective, corrective, deterrent, compensating, directive.
- **Residual risk > appetite** → document, present options and recommendation to management/risk owner; formal decision required.
- **Risk register:** risk, owner, likelihood, impact, treatment, control refs, status, review date. **KRI** = early warning.

### BCP / DRP
- **BCP** = broad, critical business functions (people, process, facility, technology, suppliers). **DRP** = subset focused on IT recovery.
- **BIA** → identifies critical functions/dependencies/impact → derives **MTD**; **RTO** = time to restore (must be ≤ MTD, leave verification margin); **RPO** = acceptable data loss (backup/replication frequency).
- **Recovery sites:** cold (days–weeks) · warm (days) · hot (hours/zero) · mobile. Reciprocal agreements unreliable.
- **Backups:** full · incremental (since last backup; restore full + every incremental) · differential (since last full; restore full + latest differential). **3-2-1 rule**; offline/immutable against ransomware; test restores.
- **DRP tests (increasing rigor):** read-through → walkthrough → tabletop → simulation → parallel → full interruption (most disruptive; management approval, rollback criteria, communications).

### Threat Modeling
- **STRIDE:** Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege.
- **PASTA** = attacker-centric, risk-focused, 7 stages. **OCTAVE** = asset-based organizational risk. **VAST** = scalable Agile/DevOps. **Attack trees** = goal decomposition.

### SCRM
- Third-party assessment/monitoring, minimum security requirements, SLRs, right to audit, SBOM, provenance, code signing, silicon root of trust, physically unclonable function (PUF), authorized channels.

---

## 5. Chapter 3 — Asset Security, Data Lifecycle, Privacy (Domain 2, 10%)

- **Roles:** Data **owner** = senior manager accountable; classifies, sets protection requirements, approves access. **Custodian** = implements/maintains controls (IT). **Controller** = determines purpose/means of processing. **Processor** = processes on controller's instructions. **User/Subject** = uses data/is the person described.
- **Classification levels (private):** Public, Internal, Confidential, Restricted. Labels communicate handling requirements. Need-to-know + least privilege.
- **Data states:** at rest · in transit · in use.
- **Lifecycle:** collection (lawful basis, notice, minimization) → location (jurisdiction/residency) → maintenance → retention → remanence → destruction/disposition.
- **Legal hold:** suspends normal deletion for relevant records when litigation/investigation is reasonably anticipated.
- **NIST SP 800-88:** **Clear** (logical, casual reconstruction protection) · **Purge** (crypto erase, certain overwrites) · **Destroy** (shred, pulverize, incinerate). Degaussing = magnetic media only (not SSDs). Verify and keep certificates.
- **Remanence:** residual data after deletion/format/overwrite.
- **EOL** = no longer sold/supported for new features; **EOS** = vendor support and patches end. Unsupported system → compensating controls + dated migration + management risk acceptance.
- **Protection tools:** DLP (content/context inspection, blocks exfiltration) · CASB (cloud visibility and policy) · DRM/IRM · tokenization · masking · encryption.
- **Privacy principles:** lawfulness, purpose limitation, data minimization, accuracy, storage limitation, integrity & confidentiality, accountability; data subject rights; PIA/DPIA before new processing.
- **Test/dev environments:** no production personal data; use masked, pseudonymized, or synthetic data.

---

## 6. Chapter 4 — Architecture, Design Principles, Security Models (Domain 3, 13%)

- **Secure design principles:** least privilege · defense in depth · secure defaults/deny by default · fail secure (protect assets) vs fail safe (protect people) · SoD · economy of mechanism · complete mediation · open design · zero trust · privacy by design · shared responsibility · SASE · two-person integrity/rotation of duties.
- **Life safety always outranks asset security:** fire exits fail safe (unlocked); secure equipment rooms fail secure (locked).

### Security Models
- **Bell-LaPadula (confidentiality):** Simple Security = no read up; Star = no write down; Strong Star = same level only.
- **Biba (integrity):** Simple Integrity = no read down; Star Integrity = no write up; Invocation = no invoke higher.
- **Clark-Wilson (integrity):** CDI (constrained data items), UDI, Transformation Procedures, Integrity Verification Procedures; well-formed transactions + separation of duties.
- **Brewer-Nash (Chinese Wall):** conflict of interest, dynamic access walls.
- **Others:** Graham-Denning (access rights/operations), Harrison-Rudd-Ullman (access matrix), Take-Grant (rights propagation), Lattice (information flow), Lipner (BLP + Biba), non-interference.
- **Combined models:** if any enforced model denies the access, deny (e.g., BLP blocks write-down even though Biba permits write-down in integrity).

### Trust, Evaluation, Hardware
- **TCB** = everything that enforces security policy. **Reference monitor** = always invoked, tamper-proof, verifiable; **security kernel** implements it.
- **Common Criteria:** PP (profile), ST (vendor security target), TOE (product), **EAL1–EAL7** = assurance depth, not a vulnerability guarantee. TCSEC Orange Book historical.
- **TPM:** hardware root of trust; stores keys, measured boot, sealing, attestation. **Secure boot** verifies boot signatures. **HSM** = tamper-resistant cryptographic operations.
- **Memory protection:** rings, virtual memory isolation, NX/DEP, ASLR, stack canaries, CFI.
- **Cloud shared responsibility:** provider secures the cloud; customer secures identities, data, configuration, keys, workloads. Greatest customer responsibility in IaaS, least in SaaS.
- **Containers:** share host kernel → kernel vulnerability → escape risk. Controls: minimal images, scanning, signed images, admission control, no privileged pods, seccomp/AppArmor, network policies, VM-level isolation for untrusted workloads.
- **Microservices/APIs:** service-to-service authentication and authorization, least-privilege service identities, input validation, rate limiting, distributed logging.
- **Lifecycle:** needs → requirements → architectural design → development → integration → V&V (verify = built right; validate = right system) → deployment → O&M → retirement (sanitize media, revoke keys/certs, close accounts, archive records, update inventory).

---

## 7. Chapter 5 — Cryptography, PKI, HSM, Key Management (Domain 3, 13%)

### Algorithms and Use
- **Symmetric:** same key; fast; **n(n−1)/2 keys** for n users. AES 128/192/256. DES 56-bit broken; 3DES/RC4 deprecated.
- **Modes:** **ECB leaks patterns (do not use for multi-block data)** · CBC (IV, padding) · CTR (stream) · **GCM = authenticated encryption (confidentiality + integrity)**.
- **Asymmetric:** public key encrypts/verifies; private key decrypts/signs. **RSA** (factoring) · **ECC** (smaller keys, equivalent security; good for mobile/IoT) · DH/ECDH key exchange · DSA/ECDSA signatures.
- **Hybrid (TLS):** asymmetric authentication/key establishment → symmetric session encryption.

### Hashing, Passwords, Signatures
- Hash: one-way; preimage, second-preimage, collision resistance. SHA-2/SHA-3 approved; MD5/SHA-1 broken. **Collision effort ≈ 2^(n/2)** (256-bit → ~2^128).
- **Digital signature = sign hash with sender's private key; verify with sender's public key.** Integrity, authenticity, non-repudiation — NOT confidentiality.
- **Password storage:** unique salt + slow KDF (Argon2id, bcrypt, scrypt, PBKDF2-HMAC). Not fast hashes, not encryption. **HMAC** = keyed hash for message authentication.

### PKI
- **CA** issues/signs certificates; **RA** verifies identity; X.509 binds identity to public key. Validate chain to trusted root, validity dates, hostname/identity, key usage, revocation.
- **CRL** = signed list (can be large/stale). **OCSP** = real-time per-certificate status. **OCSP stapling** = server presents recent response. Certificate Transparency = issuance logs.
- **Pinning:** strong against interception but needs backup pins, rotation plan, staged updates, monitoring (or users lock out).

### Key Management and HSM
- Lifecycle: generate (CSPRNG) → distribute → install → store → use → rotate (cryptoperiod) → archive/escrow/recover → revoke → destroy.
- **Split knowledge + dual control** for key ceremonies/custodians; keys never readable outside the HSM.
- **FIPS 140-3 levels:** L1 basic · L2 tamper-evident seals, role-based auth · L3 identity-based auth, tamper resistance/response · **L4 complete envelope protection, tamper detection & response with zeroization, environmental failure protection**.
- Sizes: AES-256 for long-term; RSA ≥2048 (3072+ preferred); ECC 256 ≈ RSA 3072.
- **Perfect Forward Secrecy:** ephemeral key agreement (ECDHE); long-term key compromise does not expose past sessions.

### Attacks and Quantum
- Brute force · ciphertext-only · known-plaintext · chosen-plaintext/ciphertext · frequency analysis · MITM · side-channel (timing, power, cache) · fault injection · pass-the-hash (NTLM hash reuse) · Kerberos exploitation · ransomware.
- **Quantum:** **Shor** breaks RSA/ECC; **Grover** halves symmetric security (AES-256 ≈ 128-bit remains strong). **PQC:** ML-KEM (FIPS 203), ML-DSA (FIPS 204), SLH-DSA (FIPS 205). Harvest-now-decrypt-later → inventory, crypto agility, hybrid migration.

---

## 8. Chapter 6 — Physical Security, Facility, Life Safety (Domain 3, 13%)

- **First priority in any emergency = life safety.** Evacuate, account for people, call emergency services; never delay for servers or evidence.
- **Fire classes:** A ordinary combustibles · B flammable liquids · **C energized electrical** · D combustible metals · K cooking oils. Never water on energized electrical equipment.
- **Suppression:** wet pipe (accidental discharge risk) · dry pipe · **pre-action** (detection + sprinkler) · deluge (open heads) · **clean agents FM-200 / Novec 1230** (occupied spaces) · **CO2 (unoccupied only, asphyxiation hazard)** · Halon phased out. Cross-zoned detection + pre-discharge alarm + abort station.
- **HVAC:** about **18–27°C (64–81°F)** and **40–60% RH**. Low humidity → ESD; high humidity → condensation/corrosion.
- **Power:** surge suppression → **UPS (ride-through until generators start)** → generators (extended outage) → dual independent utility feeds. Redundancy N+1, 2N; check for common single points of failure (two feeds from same substation!).
- **CPTED:** natural surveillance, natural access control, territorial reinforcement, maintenance.
- **Biometrics:** **FAR** = false acceptance (security), **FRR** = false rejection (usability), **CER/EER** = crossover point.
- **Access control:** mantrap/vestibule = anti-tailgating; anti-passback prevents credential re-use; visitors = authorization, badge, escort, log, time limit; challenge tailgating politely and notify security.
- **Wiring closets/IDF:** locked, access-controlled, monitored, protected from water/heat, no unrelated storage.
- **Media/evidence storage:** locked, restricted, chain of custody, environmental and fire protection.
- **Site selection:** geographic separation from primary, avoid flood plains/hazard zones, independent power and telecom, emergency access.

---

## 9. Chapter 7 — Network Architecture, FW, IPS, VPN, Zero Trust (Domain 4, 13%)

### Models and Protocols
- **OSI:** 7 Application · 6 Presentation · 5 Session · 4 Transport · 3 Network · 2 Data Link · 1 Physical. Router = L3; switch = L2; proxy/WAF = L7. **TCP/IP:** Link, Internet, Transport, Application.
- **TCP** connection-oriented (3-way handshake, reliable); **UDP** connectionless (DNS, VoIP, streaming).
- **IPv4** 32-bit; **IPv6** 128-bit, no broadcast (uses unicast/multicast/anycast). **/28 = 14 usable hosts** (16 − network − broadcast).
- **Secure protocols:** TLS (SSL deprecated), HTTPS, SSH (port 22), IPsec, DNSSEC, SNMPv3, SFTP/SCP, S/MIME/PGP. Insecure: Telnet, FTP, HTTP, SNMPv1/v2c.
- **IPsec:** **AH = integrity/authentication only (no confidentiality)**; **ESP = confidentiality + integrity/authentication**. Transport mode = payload protected; tunnel mode = whole packet encapsulated. IKE negotiates SAs/keys.

### Devices and Segmentation
- **Firewalls:** packet filter (stateless L3/L4) · stateful (tracks connections) · circuit/application proxy (L7) · NGFW (app-aware + IPS + threat intel) · WAF (HTTP apps). Default deny, least privilege, rule owners, review.
- **IDS** = passive, alerts; **IPS** = inline, blocks. NIDS/NIPS, HIDS/HIPS. Signature vs anomaly detection. False positives/negatives require tuning; deploy new IPS rules in monitor mode first.
- **NAC/802.1X:** authenticates device/user and posture; unknown device → quarantine/remediation VLAN.
- **Segmentation:** VLAN, VRF, VPN, physical, air-gap, **micro-segmentation** (workload-level enforcement for east-west traffic). North-south = edge traffic; east-west = server-to-server.
- **DMZ:** buffer network for internet-facing services; strict flows to internal zones.
- **SDN:** control plane separated from data plane; **controller is the critical asset** (MFA, isolation, logging, redundancy). NFV; **SASE** = cloud-delivered network + security.
- **Wireless:** WPA3/WPA2-Enterprise with 802.1X + certificate validation; rogue AP/evil twin → WIDS and client validation. Disable unused radios.

### VPN and DDoS
- **VPN:** site-to-site vs remote access; IPsec vs TLS VPN. **Split tunneling** sends internet traffic outside the tunnel → bypasses corporate inspection and lets a compromised endpoint use the tunnel. Full tunnel routes all traffic through corporate stack. Remote access = MFA + managed device posture + least privilege + logging.
- **DDoS mitigation:** scrubbing service, CDN/anycast, rate limiting, SYN cookies, ISP coordination, redundancy. Manual IP blocking is ineffective against volumetric attacks.

### Zero Trust (NIST SP 800-207)
- No implicit trust from network location; **verify explicitly**, least privilege, assume breach, micro-segmentation, continuous monitoring.
- **PDP** (Policy Decision Point) evaluates identity, device posture, resource, context; **PEP** (Policy Enforcement Point) enforces at the resource.

---

## 10. Chapter 8 — IAM, SSO, MFA, Federation, Access Models (Domain 5, 13%)

- **AAA:** Identification (claim) → Authentication (verify) → Authorization (what you can do) → Accounting (logs).
- **Factors:** know (password/PIN) · have (token/smart card/phone/security key) · are (biometrics) · somewhere you are (location) · something you do (behavior). **MFA needs different categories.** Password + PIN = same category, not MFA.
- **Phishing-resistant:** FIDO2/WebAuthn, passkeys, smart card with certificates. **SMS OTP is weak** (interception, SIM swap, phishing proxies). Watch **MFA fatigue** (push bombing).
- **Password guidance (NIST SP 800-63B):** length/passphrases, breached-password checks, no composition complexity or forced periodic changes, salted slow KDF, rate limiting, MFA. Space = alphabet^length (62^8 ≈ 2.18×10^14).
- **Session management:** new session ID at login (anti-fixation), Secure/HttpOnly/SameSite cookies, idle and absolute timeouts, re-auth for sensitive actions, logout invalidation.

### Protocols and Federation
- **Kerberos:** KDC = AS (issues **TGT**) + TGS (issues **service tickets**); tickets time-limited; SSO in a domain.
- **SAML 2.0:** XML assertions from IdP to SP; validate signature, issuer, audience, recipient, timestamps, replay.
- **OAuth 2.0:** authorization framework (access tokens, scopes) — **not authentication by itself**. **OpenID Connect (OIDC):** authentication layer over OAuth 2.0 (signed ID token/JWT).
- **RADIUS:** AAA for remote access/802.1X. **TACACS+:** AAA for network device administration, separates AAA, encrypts payload. **LDAP:** directory queries; protect with TLS.
- **Federation risk:** IdP compromise affects many apps → phishing-resistant MFA, conditional access, short token lifetimes, session revocation, monitoring. Partner federation → JIT provisioning (SCIM), attribute mapping to least privilege, automated deprovisioning.

### Access Control Models
- **DAC:** owner grants (flexible, hard to audit). **MAC:** labels + clearances, owners cannot override.
- **RBAC:** permissions → roles → users. **Rule-based:** rules tied to resources/conditions.
- **ABAC:** attributes of subject, object, action, environment (department, case, time, location, device). **Risk-based/adaptive:** step-up based on risk signals.
- **PDP/PEP:** decision vs enforcement. Default deny; test for BOLA/IDOR.

### Lifecycle and Threats
- **Joiner-Mover-Leaver:** provision least privilege; on transfer remove old + add new; on termination revoke promptly; **access reviews/attestation**.
- **Service accounts:** owner, purpose, least privilege, vaulted secrets, rotation, monitoring, no embedded credentials.
- **PAM:** vault, rotate, just-in-time elevation, approval workflow, session recording.
- **Threats:** brute force, credential stuffing, password spraying, phishing, session hijacking, privilege escalation, **pass-the-hash**, **Kerberoasting** (crack service ticket hashes), **Golden Ticket** (forged TGT using KRBTGT hash → reset KRBTGT twice, strong service account secrets, remove weak encryption, monitor), MFA fatigue.

---

## 11. Chapter 9 — Security Assessment, Vulnerability & Penetration Testing (Domain 6, 12%)

- **Assessment vs testing vs audit:** assessment = broad risk/control evaluation; testing = execute methods to verify control behavior; audit = independent, evidence-based examination against criteria.
- **Audit independence:** internal audit reports functionally to the audit committee/board, not to management being audited.
- **Scoping:** internal, external, third-party, on-prem, cloud, hybrid. Risk-based.
- **Authorization first:** written **rules of engagement** = scope, timing, prohibited techniques, emergency contacts, stop conditions, evidence handling. Out-of-scope discovery → stop, document, request written expansion.

### Vulnerability Assessment
- **Authenticated scans** = deeper, fewer false positives (read local config/packages). **Unauthenticated** = external view. Agent-based for often-offline endpoints.
- **CVE** = vulnerability identifier; **CVSS** = technical severity (not organizational risk). Add asset criticality, exposure, threat intel/KEV, compensating controls.
- **Lifecycle:** discover → validate → prioritize → remediate → verify → report. False positives must be validated with evidence.
- **Critical internet-facing finding:** validate → rapid emergency patch or compensating control → monitor → verify → management informed.
- **Compliance metric:** patched / total (4,600/5,000 = 92%, below 95% SLA → gap).

### Penetration Testing and App Testing
- **Knowledge:** black box (none), gray box (partial), white box (full source/credentials).
- **Teams:** red (attack), blue (defend), purple (collaborative). **BAS** = automated, continuous safe attack emulation against detection/response.
- **Phases:** recon/OSINT → enumeration/scanning → vulnerability analysis → exploitation → post-exploitation/lateral movement → evidence → cleanup → report.
- **SAST** = source/binary static (white box, early) · **DAST** = running app black box · **IAST** = instrumented runtime · **SCA** = third-party/open-source dependencies · fuzzing · secret scanning · IaC scanning.
- **Reporting:** prioritize by risk and business impact, evidence, remediation, retest. Reports are sensitive → encrypt, need-to-know distribution, tracked remediation.
- **Responsible/coordinated disclosure:** acknowledge, validate, remediation timeline, coordinate publication with researcher, involve legal/comms.

### Audits and Assurance
- **Evidence:** sufficient, reliable, relevant, timely. Sampling: exception rate projected to population; compare with tolerable rate; 5/100 = 5% > 2% tolerance → investigate, expand, or report deficiency.
- **SOC 1** = controls relevant to financial reporting (ICFR). **SOC 2** = Trust Services Criteria: **Security (required), Availability, Processing Integrity, Confidentiality, Privacy**. **SOC 3** = public seal. **Type I** = design at a point in time; **Type II** = design + operating effectiveness over a period. Read exceptions and **CUECs** (complementary user entity controls). *Profitability is NOT a trust services category.*
- **Metrics:** outcome-based (critical/high remediation within SLA, mean time to remediate, repeat findings, audit/pen-test closure), not scan counts or report length.

---

## 12. Chapter 10 — Security Operations, IR, Forensics, Patch/Change (Domain 7, 13%)

### Incident Response (NIST SP 800-61 Rev. 3 aligned to CSF 2.0)
- **Lifecycle:** Prepare → Detect/Analyze → Contain → Eradicate → Recover → Lessons learned. (CSF 2.0 functions: Govern, Identify, Protect, Detect, Respond, Recover.)
- **First actions:** validate/confirm → contain (isolate host, disable account, block traffic) → preserve evidence → escalate → eradicate → recover → learn.
- **Ransomware:** contain/isolate, activate IR plan, notify executive/legal/IR team, assess offline/immutable backups, preserve evidence, engage law enforcement per policy. **Ransom payment is a management/legal decision, not a first technical step.**
- **Communications:** designated spokespeople + legal; security supports but does not give unauthorized statements. Refer media inquiries.
- **Legal/regulatory notification:** legal counsel determines obligations; security preserves evidence and supports the facts.

### Forensics and Evidence
- **Evidence qualities:** relevant, authentic, complete, reliable, legally permissible.
- **Chain of custody:** who collected/handled/transferred/stored, when, why, signatures.
- **Order of volatility (RFC 3227):** CPU registers/cache → RAM, network connections, ARP, running processes → disk → remote logs → archival backups.
- **Imaging:** hardware write blocker, bit-for-bit copy, hash original and copy, analyze the copy, seal the original. Do not power off if volatile evidence is needed (unless safety/containment requires).

### Logging and Monitoring
- **Log management:** collect, normalize, protect integrity, sync time (NTP), retain per policy/legal, review, secure disposal. Centralize to append-only/WORM repository; alert on log gaps.
- **SIEM:** collect + normalize + correlate + alert. **UEBA:** behavior anomaly detection. **SOAR:** automated playbooks/orchestration. **EDR/XDR:** continuous endpoint/cross-layer telemetry, detection, response actions.
- **Threat hunting:** proactive, hypothesis-driven search for undetected threats (MITRE ATT&CK). **Threat intel** feeds hunts and detections. **Egress monitoring** detects data leaving.
- **Detective vs preventive:** SIEM alert, IDS, honeypot = detective. Firewall deny rule = preventive.

### Change, Config, Patch
- **Change management:** request → assess risk → test → approve (CAB) → implement with rollback → document. **Emergency change:** expedited approval + testing as feasible + rollback + verification + retrospective documentation.
- **Configuration management:** secure baselines, automated provisioning, drift detection, CMDB.
- **Patch lifecycle:** inventory → assess → test → approve/schedule → deploy → verify → exceptions with compensating controls and management risk acceptance. Compliance = patched/total; miss SLA → escalate.
- **Unsupported/EOL system:** segment, restrict access, virtual patching/IPS, allowlisting, enhanced monitoring, dated migration plan, documented risk acceptance.

### Recovery and Resilience
- **Backups:** full/incremental/differential; 3-2-1; offline/air-gapped/immutable; separate backup credentials; test restores.
- **Recovery sites:** cold (days–weeks), warm (days), hot (hours/zero), mobile; cloud regions/zones.
- **Resilience:** HA, clustering, load balancing, fault tolerance, QoS, multiple processing sites.
- **DR tests:** read-through, walkthrough, tabletop, simulation, parallel, full interruption. If test misses RTO → **do not change the business-derived RTO to pass the test**; report gap, fix capability, or obtain formal business risk acceptance.

---

## 13. Chapter 11 — Software Development Security, DevSecOps, OWASP, AI/Cloud (Domain 8, 10%)

- **SDLC security:** requirements (security requirements) → design (threat modeling, secure architecture) → development (secure coding, code review) → testing (SAST/DAST/SCA) → deployment (hardening, signing) → operations (monitoring, patch, change) → retirement (sanitize, decommission).
- **Methodologies:** Waterfall · Agile/Scrum · Spiral (risk-driven) · Prototyping · DevOps · **DevSecOps** (shift-left + automation) · SAFe.
- **Maturity models:** CMM/CMMC · **OWASP SAMM** · BSIMM.
- **Shift-left:** integrate security earlier where fixes are cheaper; threat modeling in design; SAST in IDE/CI; DAST in staging; security champions.
- **CI/CD security:** protected repos, code review, signed commits, least-privilege build identities, isolated builds, secret scanning, dependency pinning, **artifact signing + provenance (SLSA)**, restricted production deployment, pipeline logging, IaC scanning.
- **Secrets:** never hardcode; vault/secrets manager; rotate exposed secrets immediately; scan commits/history.

### OWASP Top 10 (2021)
A01 Broken Access Control · A02 Cryptographic Failures · A03 Injection · A04 Insecure Design · A05 Security Misconfiguration · A06 Vulnerable and Outdated Components · A07 Identification and Authentication Failures · A08 Software and Data Integrity Failures · A09 Security Logging and Monitoring Failures · A10 Server-Side Request Forgery (SSRF).
- **SQL injection:** parameterized queries/prepared statements + input validation + least-privilege DB account.
- **XSS:** context-aware output encoding + input validation + Content Security Policy; HttpOnly/Secure cookies.
- **IDOR/BOLA:** server-side object-level authorization on every request; deny by default. CSRF: anti-CSRF tokens + SameSite cookies (CSRF is NOT a standalone 2021 category).
- **API Security Top 10 highlights:** BOLA, broken authentication, excessive data exposure, unrestricted resource consumption, broken function-level authorization, SSRF, improper inventory management.

### Cloud, Containers, AI
- **Shared responsibility:** customer secures identities, data, config, keys, workloads. **CSPM/CWPP/CNAPP** for posture/workload protection. **IaC scanning** before deployment.
- **Containers/K8s:** minimal base images, vulnerability scanning, image signing, admission control, no privileged containers, namespaces, network policies, external secrets, least-privilege service accounts.
- **AI/LLM threats (OWASP LLM Top 10):** prompt injection, insecure output handling, training data poisoning, model DoS, supply chain, sensitive information disclosure, insecure plugin design, **excessive agency**, overreliance, model theft; adversarial AI/model poisoning.
- **AI defenses:** treat model input/output as untrusted; validate/encode output; limit tool permissions; human confirmation for high-impact actions; data provenance and validation; adversarial/bias testing; monitor drift; NIST AI RMF (Govern, Map, Measure, Manage).
- **Acquired software:** assess vendor (SOC 2 Type II, ISO 27001, pen test evidence, SBOM, patch SLAs, incident notification, subprocessors, data terms, exit plan); COTS, open source, third-party, managed/cloud services.

---

## 14. Chapter 12 — CAT Mock & Trap Analysis (All Domains)

- **CAT:** adaptive item selection; 100–150 items in 3 hours; judge each item on its own; expect harder items as you perform well; do not let one hard item derail pacing.
- **Question stem first:** identify the question word (FIRST/BEST/MOST/PRIMARY/LEAST/EXCEPT) and the role.
- **Elimination order:** remove absolute-word options → remove technician/responsibility traps → compare final two against the Decision Engine → choose the sustainable, governance-aligned answer.
- **Cross-domain sequences:**
  - Data breach: contain → preserve evidence → legal/management escalation → notification per law → remediate → lessons learned.
  - Insider theft: revoke access → preserve evidence/chain of custody → HR/legal → assess obligations → remediate controls.
  - Critical vulnerability: validate → emergency change or compensating control → verify → document.
  - Life-safety emergency: evacuate/account for people → emergency services → re-enter only when cleared.
- **Quick distinction drills:**
  - BLP confidentiality vs Biba integrity vs Clark-Wilson transactions vs Brewer-Nash conflict of interest.
  - IDS alert vs IPS block · SAST static vs DAST dynamic vs SCA dependencies · RTO restore vs RPO data loss vs MTD max downtime · AH integrity vs ESP confidentiality + integrity.
  - OAuth authorization vs OIDC authentication · SAML XML assertion vs Kerberos ticket · DAC owner vs MAC labels vs RBAC roles vs ABAC attributes.
  - SOC 1 financial reporting vs SOC 2 trust services vs SOC 3 public seal · Type I point-in-time vs Type II period.
  - Fail safe (people) vs fail secure (assets) · Cold/warm/hot site · Full/incremental/differential backup.
- **Readiness targets (internal only):** overall ≥ 85%, each domain ≥ 75%, 3 consecutive mock sets above target. These are not official scaled scores and do not predict CAT results.

---

## 15. Last-24-Hours Checklist

1. Review this sheet Sections 2, 5–13 (formulas and distinctions).
2. Re-read `00_CISSP_Overview_and_Official_Outline.md` Section 3 (2027 delta) if your exam is near April 15, 2027.
3. Skim your error log: focus on repeated causes (knowledge gap, prioritization, perspective confusion, terminology, calculation).
4. Recite the ISC2 Code of Ethics canons in order.
5. Recite the incident response lifecycle, order of volatility, and DR test types.
6. Recite the fire classes and suppression rules; life safety first.
7. Recite formulas: SLE, ALE, availability, n(n−1)/2, /28 = 14 hosts, 2^(n/2) collision.
8. Plan exam-day logistics: ID, arrival 30 minutes early, rest, water, and a paced time check at the 90-minute mark.
9. If a question is ambiguous, re-read the last sentence, check the role, and apply the Decision Engine.
10. You do not need 100% — pass is 700/1000. Answer every item; there is no penalty for guessing.

**Disclaimer:** This cram sheet is an original study aid. Practice accuracy and readiness targets are internal study targets only and are not official ISC2 scores. No live exam items, unauthorized dumps, or fabricated pass probabilities are included.
