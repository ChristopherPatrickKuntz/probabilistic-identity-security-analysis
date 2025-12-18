# Appendices

## Appendix A — Quantitative Anchors

### Browser Fingerprinting

| Study | Year | Sample Size | Key Finding |
|-------|------|-------------|-------------|
| Panopticlick (EFF) | 2010 | 470,161 | 83.6% unique; 94.2% with Flash/Java |
| AmIUnique | 2014-2016 | 118,934 | 89.4% desktop unique; 81% mobile |
| Hiding in the Crowd | 2018 | 2,067,942 | 33.6% unique (general population) |
| FP-STALKER | 2018 | 98,598 | 54.48 days avg tracking; 98.5% ML linking |

### Blockchain Analytics Error Rates

| Heuristic Type | Error Rate | Source |
|----------------|------------|--------|
| Multi-input clustering | 63.46% | Gong et al. 2022 |
| One-time-change heuristic | 92.66% | Gong et al. 2022 |
| Combined heuristics | 57.47% | Gong et al. 2022 |
| Behavioral clustering (CipherTrace) | 64% discrepancy | US v. Sterlingov testimony |

### AML System Performance

| Metric | Value | Source |
|--------|-------|--------|
| False positive rate (industry) | 90-95% | PwC, GIR, Alessa (corroborated) |
| ML-based AML in production | 18% | SAS/ACAMS Survey Feb 2025 |
| No plans to adopt ML | 40% | SAS/ACAMS Survey Feb 2025 |
| TD Bank penalty (record) | $1.3 billion | FinCEN 2024 |

### Machine Identity Scale

| Source | Machine:Human Ratio | Date |
|--------|---------------------|------|
| CyberArk 2025 Report | 80:1 | April 2025 |
| Entro Labs H1 2025 | 144:1 (up from 92:1) | H1 2025 |
| Sysdig (cloud-native) | 40,000:1 | March 2025 |
| Gartner (via Saviynt) | 45:1 | 2024-2025 |

### Phone-Based Attack Statistics

| Metric | Value | Source |
|--------|-------|--------|
| SIM swap losses 2021 | $68 million | FBI IC3 |
| SIM swap losses 2024 | $26 million | FBI IC3 |
| Carrier SIM swap vulnerability | 100% (AT&T, T-Mobile, Verizon) | Princeton USENIX 2020 |
| Recycled numbers linked to accounts | 66% | Princeton 2021 |
| Account takeover losses 2024 | $15.6 billion | Javelin Strategy 2025 |

---

## Appendix B — Standards and Regulatory Framework

### AI Governance Standards

- **ISO/IEC 42001:2023:** First certifiable AI management system standard. 38 specific controls across four annexes. Requires risk identification covering bias, accountability, and data protection.
- **NIST AI RMF 1.0 (January 2023):** Federal framework with four core functions: Govern, Map, Measure, Manage. Addresses autonomy levels and human oversight requirements.
- **OWASP Top 10 for Agentic Applications (December 2025):** First comprehensive security taxonomy for autonomous AI. Ten risk categories including goal hijacking, tool misuse, memory poisoning, cascading failures.

### Privacy Regulations on Inferred Data

- **GDPR Article 4(1):** Personal data includes information enabling indirect identification. Article 29 Working Party: inferred data (e.g., credit scores, health assessments) constitutes personal data.
- **GDPR Article 22:** Right not to be subject to decisions based solely on automated processing with legal or significant effects. EDPB guidelines clarify this as a general prohibition, not merely a right to invoke.
- **CCPA/CPRA:** Explicitly categorizes inferences as personal information (Cal. Civ. Code § 1798.140(o)). California AG Opinion 20-303 (March 2022): businesses must disclose internally generated inferences upon verified request.

### Authentication Standards

- **NIST SP 800-63B:** Classifies SMS as "RESTRICTED authenticator"—only authentication method with this designation. Section 5.2.10 mandates risk assessment, non-restricted alternatives, and migration planning.
- **FIDO2/WebAuthn:** CISA designates as "gold standard" for phishing-resistant authentication. Google internal deployment: zero confirmed account takeovers among 85,000+ employees.

### Financial Compliance

- **FinCEN Proposed Rule (July 2024):** Would establish "effective, risk-based" as AML standard and mandate risk assessment as fifth AML program pillar. Signals expectation of ML adoption.
- **FATF Digital Identity Guidance (March 2020):** Establishes three assurance levels for digital ID in CDD. Risk-based approach determines appropriate level. Updated February 2025 for financial inclusion.
- **FCC Report and Order 23-95 (July 2024):** Mandates secure authentication before SIM changes, immediate customer notification, and carrier recordkeeping.

---

## Appendix C — Glossary

**Address poisoning:** Attack technique exploiting transaction history trust by sending small transactions from addresses with matching prefix/suffix to legitimate contacts, inducing victims to copy fraudulent addresses.

**Anchoring event:** An authenticated interaction (login, purchase, verified transaction) that collapses probabilistic identity hypotheses into confirmed linkage with declared identity.

**Confidence laundering:** The transformation of probabilistic scores into binary enforcement decisions through threshold selection without standardization, transparency, or independent oversight.

**Continuity inference:** The process of correlating behavioral signals across sessions to determine whether disparate observations represent the same underlying entity.

**De-risking:** Practice of terminating or restricting business relationships with customers or categories of customers perceived as high-risk, often as a response to AML compliance pressure.

**Facilitator (x402):** Third-party service that verifies payment authorizations in the x402 protocol flow, enabling trust-minimizing machine-to-machine transactions.

**Fingerprint drift:** Gradual change in browser or device fingerprint attributes over time due to updates, configuration changes, or user behavior—which ML systems can tolerate while maintaining identity linkage.

**Graph inference:** Analytical technique that infers relationships or entity properties from network structure, used in both blockchain analytics (wallet clustering) and social network analysis.

**Non-human identity (NHI):** Digital identity representing machine or automated processes rather than human users—including service accounts, API keys, tokens, and autonomous agents.

**Probabilistic identity infrastructure:** The convergent system formed by advertising attribution, fraud prevention, AML compliance, blockchain analytics, and AI-assisted inference that infers behavioral continuity and treats it as operational identity.

**SIM swap:** Social engineering attack that transfers control of a phone number to an attacker-controlled SIM card, enabling interception of SMS-based authentication and account recovery.

**SS7 (Signaling System 7):** Telecommunications protocol standard from the 1970s-1980s that lacks authentication or encryption, enabling SMS interception through network-level attacks.

**Wallet clustering:** Blockchain analytics technique that groups cryptocurrency addresses inferred to belong to the same entity based on transaction patterns, co-spending, and other heuristics.

**x402/L402:** Payment protocols that operationalize HTTP 402 "Payment Required" for machine-to-machine transactions, enabling autonomous AI agents to pay for API access and digital services.
