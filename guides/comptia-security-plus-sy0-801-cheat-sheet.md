# CompTIA Security+ SY0-801 (V8) Acronyms, Confusion Clusters & Ports

> Free interactive drills & PBQs: [Security+ SY0-801 60-Q Desk](https://mockexamkit.com/security-plus) · [5 Free Multi-Step PBQ Labs](https://mockexamkit.com/security-plus-pbq-practice) · [Acronym & Port Combat Lab](https://mockexamkit.com/security-plus-acronym-port-drill) · [PrepVale Security+ iOS App](https://prepvale.com/apps/security-plus)

## 1. SY0-801 (V8) Official Domain Weights

| Domain | Focus Area | Weight |
| --- | --- | ---: |
| D1 | General Security Concepts | 16% |
| D2 | Threats, Vulnerabilities & Mitigations (incl. Obj 2.6 AI Threats) | 24% |
| D3 | Security Architecture | 19% |
| D4 | Security Operations (incl. Obj 4.6 AI in SOC) | 27% |
| D5 | Security Program Management & Oversight | 14% |

Passing Standard: **750** on a 100–900 scaled score (up to 90 questions in 90 minutes, combining MCQs and Performance-Based Questions / PBQs).

## 2. 10 High-Frequency SY0-801 Confusion Clusters

### D4 · SecOps — SIEM / SOAR / EDR / XDR / NDR

- **SIEM** (*Security Information & Event Management*): Centralized log aggregation, correlation rules, dashboards & compliance retention.
- **SOAR** (*Security Orchestration, Automation & Response*): Automated playbooks/runbooks that isolate hosts, block IPs, or enrich tickets.
- **EDR** (*Endpoint Detection & Response*): Host-agent behavioral telemetry, process tree hunting & endpoint quarantine.
- **XDR** (*Extended Detection & Response*): Unified telemetry correlating endpoints + network + cloud + email + identity.
- **NDR** (*Network Detection & Response*): East-west/north-south traffic & packet behavioral anomaly detection.
- **Exam Trap:** SIEM aggregates & alerts; SOAR executes automated response playbooks; EDR stays on endpoints while XDR spans endpoints + cloud + identity.

### D3 · Arch — IDS / IPS / WAF / NAC / Proxy

- **IDS** (*Intrusion Detection System*): Passive out-of-band (SPAN/TAP) monitoring—alerts only, never drops packets.
- **IPS** (*Intrusion Prevention System*): Inline active sensor that blocks malicious traffic in real time.
- **WAF** (*Web Application Firewall*): Layer-7 HTTP/HTTPS inspection blocking SQLi, XSS, CSRF & API abuse.
- **NAC** (*Network Access Control (802.1X)*): Posture health check & port-level VLAN quarantine before granting LAN access.
- **Proxy** (*Forward vs Reverse Proxy*): Forward hides internal users & filters outbound URLs; Reverse protects backend servers.
- **Exam Trap:** SQL injection on a web app = WAF (not generic IPS); quarantining an unpatched laptop on a switch port = NAC (802.1X).

### D3/D5 · Risk — RTO / RPO / MTTR / MTBF / ALE

- **RTO** (*Recovery Time Objective*): Max acceptable DOWNTIME before system must be back online.
- **RPO** (*Recovery Point Objective*): Max acceptable DATA LOSS window (sets backup/replication frequency).
- **MTTR** (*Mean Time to Repair*): Average time taken to restore a failed component.
- **MTBF** (*Mean Time Between Failures*): Average operational uptime between hardware/system failures.
- **ALE** (*Annualized Loss Expectancy*): Quantitative risk: SLE = AV × EF; ALE = SLE × ARO.
- **Exam Trap:** RPO = how old your last backup can be (data loss) · RTO = how fast you must restore service (downtime).

### D4 · IAM — SAML / OAuth 2.0 / OIDC / Kerberos / RADIUS / TACACS+

- **SAML** (*Security Assertion Markup Language*): XML-based enterprise SSO federation between IdP and Service Provider.
- **OAuth 2.0** (*Open Authorization*): Delegated AUTHORIZATION (access tokens/scopes) without sharing passwords.
- **OIDC** (*OpenID Connect*): JSON/JWT AUTHENTICATION identity layer built on top of OAuth 2.0.
- **Kerberos** (*Ticket-Based Auth (TCP/UDP 88)*): Active Directory KDC + TGT + service tickets; relies on synchronized clocks (NTP).
- **RADIUS** (*UDP 1812/1813 AAA*): Encrypts PASSWORD only; standard for Wi-Fi 802.1X & VPN access.
- **TACACS+** (*TCP 49 AAA*): Encrypts ENTIRE payload + separates AAA; Cisco/network device CLI admin.
- **Exam Trap:** OAuth = authorization ONLY · OIDC = authentication on OAuth (JSON/mobile) · SAML = XML enterprise SSO · TACACS+ encrypts full packet on TCP 49.

### D1/D4 · Access — DAC / MAC / RBAC / ABAC / PAM

- **DAC** (*Discretionary Access Control*): Resource OWNER sets file permissions (NTFS / chmod).
- **MAC** (*Mandatory Access Control*): System-enforced classification labels + user clearance.
- **RBAC** (*Role-Based Access Control*): Permissions bound to job titles/roles.
- **ABAC** (*Attribute-Based Access Control*): Dynamic policies using context attributes (time, geo, device compliance).
- **PAM / JIT** (*Privileged Access Mgmt / Just-in-Time*): Password vaulting, session recording & time-bound ephemeral admin elevation.
- **Exam Trap:** Conditional Access ('managed iOS from US during business hours') = ABAC; temporary 1-hour admin elevation = JIT / PAM.

### D1 · Crypto — PKI / CA / CSR / CRL / OCSP / HSM / TPM

- **CA / CSR** (*Certificate Authority / Signing Request*): Subject submits CSR (public key + identity); CA signs & issues X.509 cert.
- **CRL** (*Certificate Revocation List*): Periodically downloaded batch list of revoked cert serial numbers.
- **OCSP Stapling** (*Online Certificate Status Protocol*): Web server attaches a fresh CA-signed revocation status directly in TLS handshake.
- **HSM** (*Hardware Security Module*): Tamper-resistant network/PCIe appliance safeguarding enterprise/CA root keys.
- **TPM** (*Trusted Platform Module*): Motherboard crypto chip sealing BitLocker disk keys & measured boot hashes.
- **Exam Trap:** Server/CA key vault = HSM · Laptop full-disk encryption chip = TPM · Real-time revocation without browser hitting CA = OCSP Stapling.

### D3 · Zero Trust — PDP / PEP / ZTNA / SASE / CASB

- **PDP** (*Policy Decision Point (PE + PA)*): Control plane brain deciding grant/deny for each request.
- **PEP** (*Policy Enforcement Point*): Data plane gatekeeper establishing, monitoring, and terminating sessions.
- **ZTNA** (*Zero Trust Network Access*): Per-app identity + device posture access replacing flat corporate VPNs.
- **SASE** (*Secure Access Service Edge*): Cloud-delivered convergence of SD-WAN + SWG + CASB + FWaaS + ZTNA.
- **CASB** (*Cloud Access Security Broker*): Discovers Shadow IT SaaS apps and enforces cloud DLP/governance.
- **Exam Trap:** Decision brain = PDP (Control Plane) · Inline gatekeeper = PEP (Data Plane) · Shadow IT SaaS visibility = CASB.

### D4 · Vuln Mgmt — CVE / CVSS / EPSS / CISA KEV / SCAP

- **CVE** (*Common Vulnerabilities & Exposures*): Unique public identifier for a specific flaw.
- **CVSS** (*Common Vulnerability Scoring System*): 0.0–10.0 technical severity score.
- **EPSS** (*Exploit Prediction Scoring System*): Probability (0–100%) a CVE is exploited in the wild within 30 days.
- **CISA KEV** (*Known Exploited Vulnerabilities*): Confirmed active real-world exploitation—outranks higher theoretical CVSS!
- **SCAP** (*Security Content Automation Protocol*): Standardized framework automating config compliance & vulnerability checks.
- **Exam Trap:** SY0-801 priority rule: Internet-facing CISA KEV + high EPSS beats an isolated internal CVSS 9.8 with no public exploit.

### D3/D4 · Email & DNS — SPF / DKIM / DMARC / DNSSEC / DoH

- **SPF** (*Sender Policy Framework*): DNS TXT list of IPs authorized to send mail for a domain.
- **DKIM** (*DomainKeys Identified Mail*): Cryptographic private-key signature in email header verifying integrity.
- **DMARC** (*Domain-based Message Auth & Reporting*): Enforces none/quarantine/reject on SPF/DKIM alignment failures + reports.
- **DNSSEC** (*DNS Security Extensions*): Cryptographically signs DNS records (integrity ONLY, NOT encryption!).
- **DoH / DoT** (*DNS over HTTPS (443) / TLS (853)*): Encrypts DNS queries in transit for privacy.
- **Exam Trap:** DNSSEC signs records for integrity but does NOT encrypt queries; DoH (443) and DoT (853) encrypt DNS traffic.

### D2/D4 · SY0-801 AI — Prompt Injection / RAG Poisoning / Shadow AI / Guardrails

- **Indirect Prompt Injection** (*Untrusted Doc Hijacking Agent*): Hidden instructions inside a PDF/web page hijack an LLM's tool calls.
- **RAG Poisoning** (*Vector Knowledge Base Tampering*): Corrupting indexed retrieval documents so the LLM outputs malicious guidance.
- **Shadow AI** (*Unsanctioned External LLMs*): Staff pasting confidential code or PII into public AI chats (mitigate with CASB + DLP).
- **AI Guardrails** (*Input/Output Filters & Least-Privilege Tools*): Enforce PII redaction, output validation, and strict RBAC on AI tools.
- **Exam Trap:** SY0-801 V8 Obj 2.6 & 4.6: Pasting PII into public AI = Shadow AI (CASB/DLP); hidden prompt inside a vendor PDF = Indirect Prompt Injection.

## 3. 15 Must-Know SY0-801 Ports & Protocols

| Port | Protocol | SY0-801 Exam Cue |
| --- | --- | --- |
| **22** | SSH / SFTP / SCP (TCP) | Encrypted remote shell & secure file transfer |
| **25 / 587** | SMTP / Submission (TCP) | Mail relay (25) and authenticated TLS mail submission (587) |
| **49** | TACACS+ (TCP) | Full-payload encrypted network-device AAA |
| **53** | DNS (UDP/TCP) | Domain name resolution (TCP for zone transfers/DNSSEC) |
| **88** | Kerberos (TCP/UDP) | Active Directory ticket-based authentication |
| **123** | NTP (UDP) | Clock synchronization required by Kerberos & SIEM logs |
| **161 / 162** | SNMP / Trap (UDP) | Network monitoring (use SNMPv3 authPriv for encryption) |
| **389 / 636** | LDAP / LDAPS (TCP) | Directory queries (636 wraps LDAP in TLS) |
| **443** | HTTPS / DoH (TCP) | TLS-encrypted web traffic and DNS over HTTPS |
| **445** | SMB (TCP) | Windows file sharing—block at internet perimeter! |
| **514 / 6514** | Syslog / Syslog-TLS | Log forwarding to SIEM (6514 adds TLS encryption) |
| **853** | DoT (TCP) | DNS over TLS dedicated encrypted DNS port |
| **1433** | MS-SQL (TCP) | Microsoft SQL Server database traffic (keep internal) |
| **1812 / 1813** | RADIUS Auth / Acct (UDP) | 802.1X Wi-Fi and VPN centralized AAA |
| **3389** | RDP (TCP/UDP) | Remote Desktop—gate behind VPN/PAM bastion, never direct internet |

---
Practice hands-on firewall ACLs, AI Gateway SIEM prompt-injection triage, RBAC SoD, and CVSS vs. EPSS/KEV PBQs free in your browser: [MockExamKit Security+ PBQ Practice](https://mockexamkit.com/security-plus-pbq-practice).
