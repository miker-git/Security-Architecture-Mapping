# Security Architecture Control Mapping Framework

A single-page interactive reference that maps security architecture controls across three major frameworks — **CIS Controls v8**, **NIST SP 800-53 Rev 5**, and **NIST CSF 2.0** — categorised by risk tier and presented as a filterable, colour-coded HTML document.

---

## Purpose

Security teams, auditors, and architects frequently need to navigate across multiple compliance frameworks simultaneously. A control that addresses firewall policy, for example, has a home in CIS 18, a corresponding family in NIST 800-53, and a function in the CSF — but the relationships are rarely documented in one place at the architecture level.

This framework solves that by anchoring controls to **security architecture domains** (the things you actually build and operate) rather than to any single framework's taxonomy. Each architecture control is then cross-walked to its equivalent references in all three frameworks, giving you a single document that works whether you are preparing for a SOC 2 audit, an ISO 27001 gap assessment, a PCI-DSS review, or an internal red team exercise.

---

## Intended Audience

| Role | How to use this document |
|---|---|
| Security Architect | Validate that each architecture domain has adequate control coverage across frameworks |
| GRC Analyst | Use as a pre-audit evidence mapping tool — identify which controls satisfy which framework requirements |
| Auditor / Assessor | Cross-reference client controls against CIS, NIST 800-53, and CSF simultaneously |
| CISO | Risk-tier view for prioritising remediation spend and board reporting |
| Security Engineer | Understand which technical controls roll up to which compliance obligations |

---

## Framework Reference Summary

### CIS Controls v8 (CIS 18)

Published by the Center for Internet Security. Eighteen prioritised controls organised into three Implementation Groups (IG1/IG2/IG3) reflecting organisational maturity and risk profile. Controls are numbered (e.g. CIS 6.3) with sub-controls describing specific safeguards. IG1 represents essential hygiene; IG2 addresses organisations with sensitive data or elevated risk; IG3 covers enterprises facing sophisticated adversaries.

Reference: [https://www.cisecurity.org/controls/v8](https://www.cisecurity.org/controls/v8)

### NIST SP 800-53 Rev 5

Published by the National Institute of Standards and Technology. A catalogue of security and privacy controls for federal information systems, widely adopted beyond the US federal sector. Controls are organised into 20 families (e.g. AC — Access Control, SI — System and Information Integrity) with a base control plus enhancements denoted in parentheses (e.g. AC-2(1)). Rev 5 introduced privacy controls and outcome-based language.

Reference: [https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final)

### NIST Cybersecurity Framework 2.0 (CSF)

A voluntary framework providing a common language for managing cybersecurity risk. Organised into six Functions — **Govern (GV)**, **Identify (ID)**, **Protect (PR)**, **Detect (DE)**, **Respond (RS)**, **Recover (RC)** — each subdivided into Categories and Subcategories (e.g. PR.AA-01). CSF 2.0 added the Govern function and strengthened supply chain risk guidance.

Reference: [https://www.nist.gov/cyberframework](https://www.nist.gov/cyberframework)

---

## Architecture Domains

The framework organises controls into eight security architecture domains. Each domain is assigned a risk tier reflecting the potential impact of control failure.

```
┌─────────────────────────────────────────────────┬──────────┬──────────────┐
│ Domain                                          │ Risk     │ Control IDs  │
├─────────────────────────────────────────────────┼──────────┼──────────────┤
│ Identity & Access Management                    │ Critical │ IAM-01–03    │
│ Network Security Architecture                   │ Critical │ NET-01–03    │
│ Endpoint Security                               │ High     │ EP-01–04     │
│ Data Protection & Cryptography                  │ High     │ DAT-01–03    │
│ Security Monitoring & SIEM                      │ High     │ MON-01–03    │
│ Incident Response & Recovery                    │ High     │ IR-01–02     │
│ Cloud & Application Security                    │ Medium   │ APP-01–04    │
│ Governance, Risk & Compliance                   │ Medium   │ GRC-01–04    │
└─────────────────────────────────────────────────┴──────────┴──────────────┘
```

### Risk Tier Definitions

| Tier | Colour | Meaning |
|---|---|---|
| **Critical** | Red | Control failure directly enables breach, privilege escalation, or complete loss of confidentiality/integrity. Remediation is non-negotiable. |
| **High** | Orange | Control failure significantly increases attack surface or dwell time. Remediation should be prioritised within the current cycle. |
| **Medium** | Amber | Control failure increases risk but is mitigated by compensating controls elsewhere. Remediation scheduled. |
| **Low** | Green | Control failure has limited direct impact. Best practice; address in normal BAU. |

---

## Control Index

### Identity & Access Management — Critical

| ID | Control | Key Frameworks |
|---|---|---|
| IAM-01 | Multi-Factor Authentication | CIS 6.3–6.5 · IA-2(1)(2)(6) · PR.AA-01/02 |
| IAM-02 | Privileged Access Management | CIS 5.4–5.5 · AC-2/6/17 · PR.AA-05/06 |
| IAM-03 | Directory Services Hardening | CIS 5.1/5.3 · AC-2/IA-5/CM-6 · PR.AA-01/PR.IR-01 |

### Network Security Architecture — Critical

| ID | Control | Key Frameworks |
|---|---|---|
| NET-01 | Firewall & Perimeter Defence | CIS 12.1/12.2/13.1 · SC-7/SC-7(5)/CA-9 · PR.IR-01/DE.CM-01 |
| NET-02 | Network Segmentation & Zoning | CIS 12.2/12.7 · SC-7(13)/AC-4 · PR.IR-01/02 |
| NET-03 | Intrusion Detection & Prevention | CIS 13.3/13.7 · SI-3/SI-4 · DE.CM-01/03 |

### Endpoint Security — High

| ID | Control | Key Frameworks |
|---|---|---|
| EP-01 | Endpoint Detection & Response | CIS 10.1/10.7 · SI-3/IR-4 · DE.CM-09/RS.MI-02 |
| EP-02 | Patch & Vulnerability Management | CIS 7.2–7.4 · SI-2/RA-5 · ID.RA-01/PR.MA-01 |
| EP-03 | OS Hardening & Secure Baseline | CIS 4.1/4.2 · CM-2/6/7 · PR.PS-01/02 |
| EP-04 | Application Allow-listing | CIS 2.5/2.6 · CM-7(4)(5)/SI-7 · PR.PS-01/DE.CM-09 |

### Data Protection & Cryptography — High

| ID | Control | Key Frameworks |
|---|---|---|
| DAT-01 | Encryption at Rest | CIS 3.9/3.11 · SC-28/SC-12/SC-13 · PR.DS-01/02 |
| DAT-02 | Encryption in Transit | CIS 3.10 · SC-8/SC-8(1)/SC-23 · PR.DS-02/10 |
| DAT-03 | Data Loss Prevention | CIS 3.1/3.7 · MP-2/4/SI-12 · PR.DS-01/05 |

### Security Monitoring & SIEM — High

| ID | Control | Key Frameworks |
|---|---|---|
| MON-01 | Centralised Log Management | CIS 8.1/8.2/8.9 · AU-2/3/9 · DE.AE-03/DE.CM-03 |
| MON-02 | SIEM Detection Rules & Alerting | CIS 8.11/13.6 · AU-6/SI-4(2)/IR-6 · DE.AE-02/06 |
| MON-03 | Threat Intelligence Integration | CIS 17.6 · RA-3/PM-16 · ID.RA-02/DE.AE-02 |

### Incident Response & Recovery — High

| ID | Control | Key Frameworks |
|---|---|---|
| IR-01 | Incident Response Plan | CIS 17.1/17.2 · IR-1/IR-8 · RS.MA-01/RS.CO-01 |
| IR-02 | Backup & Recovery Controls | CIS 11.1/11.2/11.4 · CP-9/CP-10 · RC.RP-01/04 |

### Cloud & Application Security — Medium

| ID | Control | Key Frameworks |
|---|---|---|
| APP-01 | Cloud Security Posture Management | CIS 4.1/16.1 · CM-8/RA-5 · ID.AM-08/PR.PS-04 |
| APP-02 | Secure Software Development Lifecycle | CIS 16.2/16.4 · SA-11/15/17 · PR.PS-04/ID.RA-01 |
| APP-03 | Secrets & Certificate Management | CIS 3.11/4.9 · IA-5/SC-12 · PR.AA-03/PR.DS-01 |
| APP-04 | API Security Controls | CIS 16.3 · SC-7/SA-11(1)/SI-10 · PR.PS-06/DE.CM-09 |

### Governance, Risk & Compliance — Medium / Low

| ID | Control | Key Frameworks |
|---|---|---|
| GRC-01 | Information Security Policy Framework | CIS 1.1/18.1 · PL-1/PM-1/PM-9 · GV.OC-01/GV.RM-01 |
| GRC-02 | Third-Party Risk Management | CIS 15.1/15.2 · SR-1/3/SA-9 · GV.SC-01/ID.AM-08 |
| GRC-03 | Security Awareness Training | CIS 14.1/14.2/14.6 · AT-2/3 · PR.AT-01/02 |
| GRC-04 | Audit & Compliance Readiness | CIS 18.5 · CA-2/7/PM-14 · GV.RM-04/ID.IM-02 |

---

## Framework Cross-Walk Logic

Each control card maps to framework references using the following approach.

**CIS Controls v8** references identify the specific safeguard number and short title. Where a control spans multiple CIS safeguards (e.g. MFA covers CIS 6.3, 6.4, and 6.5 for admin, remote, and cloud access respectively), all relevant safeguards are listed. Implementation Group applicability is implied by the risk tier — Critical/High controls generally map to IG2 minimum; some Critical controls require IG3 safeguards.

**NIST SP 800-53** references cite the control family abbreviation, control number, and enhancement number where applicable. The format `SC-7(5)` means Security and Communications Protection family, control 7 (Boundary Protection), enhancement 5 (Deny by Default / Allow by Exception). Base controls without enhancements (e.g. `AU-2`) are cited where the enhancement level is left to implementation.

**NIST CSF 2.0** references use the subcategory identifier format `Function.Category-NN`. For example, `PR.AA-01` is the Protect function, Identity Management, Authentication, and Access Control category, subcategory 01. CSF subcategories are intentionally outcome-oriented rather than prescriptive, so a single architecture control often satisfies multiple subcategories.

### NIST CSF 2.0 Function Coverage

| Function | Prefix | Architecture domains primarily addressed |
|---|---|---|
| Govern | GV | GRC |
| Identify | ID | GRC, APP, MON |
| Protect | PR | IAM, NET, EP, DAT, APP |
| Detect | DE | NET, MON |
| Respond | RS | IR, MON |
| Recover | RC | IR |

---

## Using the Interactive HTML Document

The framework is delivered as a self-contained HTML file (`security-control-mapping.html`) with no external runtime dependencies beyond two Google Fonts loaded at render time.

### Filter Controls

Two independent filter dimensions are available via the filter bar at the top of the page.

**Risk filter** (mutually exclusive buttons): Selecting a risk tier hides all domain sections that do not match that tier. The `All` button restores the full view. Only one risk tier can be active at a time.

**Framework filter** (toggle buttons): Selecting CIS 18, NIST 800-53, or NIST CSF dims the two non-selected framework mapping rows on every visible card to 20% opacity, and brightens the selected framework row with highlighted tags and a badge outline ring. Clicking the active framework button again clears the filter and restores full opacity. This lets you focus on a single framework's references across all controls without losing the surrounding context.

The two filter dimensions are independent and compose — you can filter to Critical risk controls and highlight only the NIST 800-53 references simultaneously.

### Reading a Control Card

```
┌─────────────────────────────────────────────┐  ← Coloured top bar = risk tier
│ Multi-Factor Authentication        IAM-01   │  ← Control name + unique ID
│                                             │
│ Enforce MFA for all privileged accounts...  │  ← Implementation description
│                                             │
│ [CIS 18]  CIS 6.3 – MFA for Admin          │  ← CIS mapping row (blue badge)
│           CIS 6.4 – MFA for Remote         │
│           CIS 6.5 – MFA for Cloud          │
│                                             │
│ [NIST]    IA-2(1) Network Access Priv       │  ← NIST 800-53 row (purple badge)
│           IA-2(2) Network Access Non-Priv  │
│           IA-2(6) Remote Access            │
│                                             │
│ [CSF]     PR.AA-01  PR.AA-02               │  ← CSF row (teal badge)
└─────────────────────────────────────────────┘
```

The top-bar colour matches the domain's risk tier (red = critical, orange = high, amber = medium, green = low). The three framework badge colours are consistent throughout the document: blue for CIS 18, purple for NIST 800-53, teal for NIST CSF.

---

## Extending the Framework

### Adding a New Control

Each control is an HTML `div.control-card` block inside its parent `section.domain`. To add a control, copy an existing card block and update the following fields:

- `control-name` — descriptive name
- `control-id` — unique identifier following the domain prefix convention (e.g. `EP-05`)
- `control-desc` — one to two sentences describing what the control requires
- Three `mapping-row` blocks — one each for `fw-cis`, `fw-nist`, and `fw-csf` with the relevant `map-tag` spans

```html
<div class="control-card">
  <div class="card-top">
    <div class="control-name">Your Control Name</div>
    <div class="control-id">XX-NN</div>
  </div>
  <div class="control-desc">Description of what this control requires.</div>
  <div class="mappings">
    <div class="mapping-row">
      <span class="fw-badge fw-cis">CIS 18</span>
      <div class="mapping-tags">
        <span class="map-tag">CIS X.Y – Short Title</span>
      </div>
    </div>
    <div class="mapping-row">
      <span class="fw-badge fw-nist">NIST</span>
      <div class="mapping-tags">
        <span class="map-tag">XX-N Control Name</span>
      </div>
    </div>
    <div class="mapping-row">
      <span class="fw-badge fw-csf">CSF</span>
      <div class="mapping-tags">
        <span class="map-tag">PR.XX-NN</span>
      </div>
    </div>
  </div>
</div>
```

### Adding a New Domain

Add a new `section.domain` block with the appropriate `data-risk` attribute and `risk-*` class. Valid values for `data-risk` are `critical`, `high`, `medium`, and `low`.

```html
<section class="domain risk-medium" data-risk="medium">
  <div class="domain-header">
    <div class="domain-risk-bar"></div>
    <div class="domain-info">
      <div class="domain-name">Your Domain Name</div>
      <div class="domain-desc">Short description of this domain's scope.</div>
    </div>
    <span class="domain-risk-badge">Medium</span>
  </div>
  <div class="controls-grid">
    <!-- control cards go here -->
  </div>
</section>
```

Update the stats bar control counts at the top of the `<main>` block to reflect the new totals.

### Adding a Fourth Framework

To add an additional framework (e.g. ISO 27001):

1. Add a CSS variable and badge style in the `<style>` block following the pattern of `--cis`, `--nist`, and `--csf`.
2. Add a filter button in the filter bar with `data-group="fw"` and `onclick="filterFramework('iso', this)"`.
3. Add a `fw-iso` badge class in the CSS.
4. Add a fourth `mapping-row` with `<span class="fw-badge fw-iso">ISO 27001</span>` to each control card.
5. The existing `applyFilters()` JavaScript function requires no changes — it reads the framework key from the button's onclick attribute dynamically.

---

## Relationship to Audit Frameworks

### SOC 2 (Trust Services Criteria)

The SOC 2 Trust Services Criteria map closely to NIST CSF and NIST 800-53. The CC6 series (Logical and Physical Access) aligns strongly with the IAM and Network domains. CC7 (System Operations) aligns with Monitoring and Incident Response. Using this framework as a pre-audit evidence organiser, a SOC 2 readiness team can trace CC criteria → CSF subcategory → architecture control → implementation evidence.

### ISO 27001:2022

ISO 27001 Annex A controls map to NIST 800-53 families with reasonable fidelity. The IAM domain controls here correspond to ISO 27001:2022 Annex A 5.15–5.18 (Access Control) and 8.2–8.5 (Access rights and authentication). The Network domain maps to Annex A 8.20–8.23. A gap assessment against this framework can be conducted by taking the NIST 800-53 references in each card and cross-referencing them against the NIST SP 800-53 to ISO 27001 mapping published by NIST.

### PCI DSS v4.0

PCI DSS Requirement 1 (Network Security Controls) maps directly to the NET domain. Requirement 7 (Restrict Access) maps to IAM. Requirement 10 (Log and Monitor) maps to MON. Requirement 12 (Organisational Policies) maps to GRC. The CIS 18 references in each card are particularly useful for PCI DSS evidence, as the CIS Controls are explicitly referenced in the PCI DSS v4.0 guidance as a valid baseline framework.

---

## NIST AI RMF Overlay

### Why AI Risk Management Sits on Top of This Framework

This control mapping framework covers the security architecture of a system — the firewall, the identity layer, the monitoring stack, the data controls. That remains the necessary foundation regardless of what is running on top of it. When AI systems are introduced — whether as components within the architecture (an ML-based threat detection engine, an AI-assisted SIEM, an automated response system) or as targets the architecture is protecting — a second risk management layer is needed that the existing CIS/NIST/CSF controls do not fully address.

NIST has published a suite of instruments that form this second layer. They do not replace the architecture controls in this document; they sit above them, adding AI-specific risk categories, governance requirements, and lifecycle management obligations that conventional security controls were not designed to handle.

```
┌──────────────────────────────────────────────────────────────┐
│              NIST AI Governance Layer                        │
│  AI RMF 1.0 (GOVERN · MAP · MEASURE · MANAGE)               │
│  AI 600-1 Generative AI Profile (12 risk categories)        │
│  NIST IR 8596 Cyber AI Profile (Secure · Defend · Thwart)   │
└──────────────────────────┬───────────────────────────────────┘
                           │ informs and extends
┌──────────────────────────▼───────────────────────────────────┐
│        This Framework — Security Architecture Controls       │
│  CIS 18 · NIST SP 800-53 Rev 5 · NIST CSF 2.0               │
│  IAM · NET · EP · DAT · MON · IR · APP · GRC                 │
└──────────────────────────────────────────────────────────────┘
```

### The NIST AI Governance Instruments

#### NIST AI RMF 1.0 (NIST AI 100-1)

Released January 2023. The base framework for managing risk across the full AI system lifecycle from design through deployment and retirement. Organised around four functions:

| Function | Purpose | Relationship to this framework |
|---|---|---|
| **GOVERN** | Establish AI risk culture, accountability, policies, and workforce readiness | Extends the GRC domain — adds AI-specific policy requirements, board-level AI risk accountability, and AI incident response obligations |
| **MAP** | Identify and classify AI risks in context — what could go wrong, to whom, under what conditions | Adds a pre-deployment risk identification step that sits above the architecture-level controls; feeds into risk tier assignments |
| **MEASURE** | Evaluate AI risks using quantitative and qualitative methods — bias testing, robustness evaluation, explainability assessment | Extends MON — traditional SIEM monitoring does not capture model drift, prediction confidence, or adversarial input patterns |
| **MANAGE** | Prioritise and treat AI risks; implement response and recovery plans for AI-specific incidents | Extends IR — incident response plans must account for AI-specific failure modes (poisoning, model corruption, hallucination-driven decisions) |

The AI RMF defines seven trustworthy AI characteristics — valid and reliable, safe, secure and resilient, explainable and interpretable, privacy-enhanced, fair with managed bias, and accountable and transparent — each of which implies specific controls that partially overlap with and partially extend beyond the architecture controls in this document.

#### NIST AI 600-1 — Generative AI Profile

Published 2024. Extends the base AI RMF to address the specific risk surface of large language models, multimodal systems, and generative AI. Defines 12 risk categories and maps over 200 specific actions to the GOVERN/MAP/MEASURE/MANAGE functions.

| AI 600-1 Risk Category | Architecture Domain Most Affected | Gap Not Covered by Existing Controls |
|---|---|---|
| Data poisoning | DAT, MON | Training data integrity — no equivalent in DAT-01/02/03 |
| Model theft via query exploitation | APP, MON | API rate limiting (APP-04) partially addresses this but not model extraction specifically |
| Prompt injection | APP | SI-10 (input validation) is a partial analogue but was not designed for prompt-based attack surfaces |
| Harmful content generation | GRC | No current control — requires AI-specific output filtering and monitoring |
| Hallucination and confabulation | MON, IR | SIEM alerting (MON-02) cannot detect model-level accuracy failures |
| Supply chain compromise of model components | GRC, APP | GRC-02 (third-party risk) covers vendors but not model weights, tokenisers, and fine-tuning data |
| Privacy violations from training data | DAT | DAT-03 (DLP) does not address training data minimisation or membership inference attacks |
| Intellectual property exposure | DAT, GRC | No current control maps to AI output IP risk |
| Overreliance and automation bias | GRC | Awareness training (GRC-03) does not address AI-specific human oversight requirements |
| Transparency and accountability gaps | GRC | GRC-01 policy framework does not mandate AI model documentation or explainability |
| Cybersecurity vulnerabilities specific to AI | APP, NET | Partially covered — adversarial robustness testing is not in APP-02 scope |
| Environmental and resource risks | GRC | Out of scope for this framework |

#### NIST IR 8596 — Cyber AI Profile (Preliminary Draft, December 2025)

The most directly relevant document for organisations combining AI deployment with a NIST CSF 2.0 control framework. NIST IR 8596 maps NIST CSF 2.0 onto three AI-specific domains: securing AI systems, using AI to enhance cyber defence, and defending against AI-enabled cyberattacks. It is structured around the same six CSF 2.0 Functions used in this mapping framework (Govern, Identify, Protect, Detect, Respond, Recover), which means its requirements slot directly into the CSF column of every control card here.

The Cyber AI Profile applies CSF 2.0 outcomes to AI-related cybersecurity scenarios, helping organisations integrate AI-specific cybersecurity considerations into existing cyber risk management programmes. NIST envisions CSF 2.0, the AI RMF, and the Cyber AI Profile being used together rather than as alternatives.

The profile organises guidance around three Focus Areas:

**Secure** — protecting AI systems from attacks. This covers data poisoning against training datasets, model theft via repeated query exploitation, adversarial machine learning inputs, and supply chain compromises propagating through external model components. Maps primarily onto the DAT, APP, and NET architecture domains.

**Defend** — using AI capabilities to enhance cybersecurity detection and response. This is where AI-assisted SIEM, ML-based anomaly detection, and automated threat hunting sit. Maps onto MON and IR. It also creates new governance requirements — an AI-assisted detection system introduces its own failure modes (false positive storms, model drift under adversarial conditions) that must be monitored and managed.

**Thwart** — defending against AI-enabled attacks targeting the organisation. AI-generated phishing, deepfake-based social engineering, AI-assisted reconnaissance, and automated vulnerability exploitation all require updated controls in the IAM, EP, and MON domains that the existing CIS/NIST/CSF references do not fully address.

#### COSAiS — Control Overlays for Securing AI Systems

A companion project to NIST IR 8596 that is producing formal SP 800-53 control overlays specifically for AI systems. SP 800-53 controls are being addressed separately through the COSAiS overlays project, with an initial public draft of the Cyber AI Profile planned for release in 2026. When published, COSAiS overlays will add AI-specific enhancements and additional controls to the NIST 800-53 column of this framework — most significantly in the SA (System and Services Acquisition), SR (Supply Chain Risk Management), SI (System and Information Integrity), and AC (Access Control) families.

---

### How the AI RMF Functions Map to Architecture Domains

The table below shows how AI RMF functions (rows) interact with the architecture domains in this framework (columns). A filled cell indicates the AI RMF function places material new obligations on that domain beyond what the existing CIS/NIST/CSF controls cover. A partial cell indicates the existing controls provide a foundation but require AI-specific extension.

```
                    IAM  NET  EP   DAT  MON  IR   APP  GRC
                    ─── ─── ─── ─── ─── ─── ─── ───
GOVERN               ·    ·    ·    ·    ·    ·    ·   ███
MAP                  ▪    ▪    ▪    ▪    ▪    ▪   ▪   ███
MEASURE              ·    ·    ·    ▪   ███   ▪   ▪    ▪
MANAGE               ▪    ▪    ▪    ▪   ▪   ███   ▪    ▪

Secure (IR 8596)     ·   ███   ▪   ███   ▪    ·  ███   ▪
Defend (IR 8596)     ·    ▪    ▪    ·   ███  ███  ▪    ▪
Thwart (IR 8596)    ███  ███  ███   ·   ███   ▪   ▪    ▪

███ Primary obligation    ▪ Extension required    · Existing controls sufficient
```

---

### Practical Overlay — Control-Level Gaps

The following highlights where specific architecture controls in this framework require extension when AI systems are in scope.

**IAM domain** — IAM-02 (Privileged Access Management) does not address access controls for AI model training infrastructure, inference endpoints, or model registries. AI RMF GOVERN and the Thwart Focus Area both require these to be classified and access-controlled equivalent to Tier-1 assets. IAM-03 (Directory Services Hardening) should extend to cover service accounts used by AI pipelines and automated inference systems.

**NET domain** — NET-03 (IDS/IPS) requires extension under the Thwart Focus Area. AI-generated attack traffic may evade signature-based detection and requires behavioural baseline monitoring trained on normal network patterns. The Defend Focus Area also requires that any AI-assisted detection system running in-line with network traffic is itself subject to adversarial robustness testing — a new obligation not present in the existing NET controls.

**DAT domain** — DAT-01 and DAT-02 cover encryption of data at rest and in transit but do not address training data integrity, lineage tracking, or data minimisation requirements specific to AI. AI RMF MAP requires an organisation to document the provenance and quality of training data as a risk management input. COSAiS overlays are expected to add formal requirements in the MP (Media Protection) and SI families that extend DAT-03.

**MON domain** — The most significant gap. MON-01/02/03 cover log management, SIEM alerting, and threat intelligence for conventional system behaviour. The AI RMF MEASURE function adds a parallel monitoring obligation for AI-specific signals: model confidence distributions, prediction drift, input anomaly patterns, and output quality metrics. These cannot be captured by conventional SIEM rules and require dedicated ML observability tooling. Under IR 8596's Defend Focus Area, if AI is used to power the SIEM itself, the detection system must be monitored for model-level failures in addition to the infrastructure-level failures MON covers today.

**APP domain** — APP-02 (SSDLC) covers SAST, DAST, and SCA for conventional software. AI 600-1 and IR 8596 both require that AI model components — weights, tokenisers, embeddings, fine-tuning datasets — are subject to equivalent supply chain scrutiny. APP-03 (Secrets Management) should extend to cover API keys for third-party model providers. APP-04 (API Security) requires additional controls for inference endpoints including prompt injection protection, output filtering, and rate limiting calibrated to model extraction risk rather than just conventional abuse thresholds.

**GRC domain** — The most structurally impacted domain. AI RMF GOVERN adds obligations that have no current home in GRC-01/02/03/04: board-level AI risk accountability, an AI system inventory, AI-specific incident response procedures, AI use policy, human oversight requirements for high-stakes AI decisions, and model documentation standards. GRC-02 (Third-Party Risk Management) must extend to cover third-party AI model providers, foundation model vendors, and AI-as-a-service APIs — these introduce model-level supply chain risks that the current vendor questionnaire approach does not assess.

---

### Current State of the Ecosystem (June 2026)

The AI RMF governance layer is still maturing. Organisations implementing this framework should be aware of the following timeline:

| Document | Status | Implication |
|---|---|---|
| NIST AI RMF 1.0 (AI 100-1) | Published January 2023. March 2025 update addressed GenAI, supply chain, and third-party model assessment | Stable — implement now |
| NIST AI 600-1 Generative AI Profile | Published 2024 | Stable — apply when LLMs or generative AI are in scope |
| NIST IR 8596 Cyber AI Profile | Preliminary draft December 2025; public comment closed January 2026; initial public draft expected mid-2026 | Draft — monitor for final publication; implement Secure/Defend/Thwart structure now as it is unlikely to change materially |
| COSAiS — SP 800-53 AI Overlays | Discussion draft released alongside IR 8596; initial public draft expected 2026 | Pre-release — the control families affected (SA, SR, SI, AC, MP) are known; begin gap analysis against those families now |
| AI RMF Critical Infrastructure Profile | Concept note released April 7, 2026 | Early stage — relevant for OT/ICS environments and critical national infrastructure operators |
| AI Agent Interoperability Profile | Announced February 2026 via CAISI; planned Q4 2026 | Not yet available — relevant for agentic AI deployments where autonomous systems take consequential actions |

NIST's AI governance ecosystem is expanding on multiple fronts — RMF guidance addenda, expanded profiles for specific use cases, the Cyber AI Profile finalisation, and the SP 800-53 Control Overlays for AI are all expected through 2026. Organisations should treat the AI RMF layer as a living overlay that will require annual review against new NIST publications rather than a one-time implementation.

---

### Adding AI RMF References to the HTML Framework

When the COSAiS overlays and final IR 8596 are published, the HTML document can be extended to include a fourth framework column. In the interim, AI RMF references can be added as a fourth `mapping-row` using the extension approach described in the Extending the Framework section. The suggested badge identifier is `ai-rmf` with a distinct colour (amber is recommended as it is not currently used for any framework badge).

The AI RMF subcategory notation follows the pattern `FUNCTION-CATEGORY-NN` — for example, `GOVERN-6.2` (AI risk management policy) or `MANAGE-4.1` (AI incident response). IR 8596 uses the CSF 2.0 notation with an AI qualifier — for example, `PR.AA-01 [AI: model access control]`.

---

## Known Limitations

**Coverage is representative, not exhaustive.** The 32 controls documented here represent the primary architecture-level controls. Framework catalogues contain hundreds of individual control references; this document surfaces the most directly relevant mappings rather than attempting complete coverage. Organisations with specific compliance obligations should validate mappings against the authoritative framework publications.

**Framework versions are fixed at publication date.** The document is based on CIS Controls v8, NIST SP 800-53 Rev 5, and NIST CSF 2.0. Future framework revisions may introduce new controls, renumber existing ones, or deprecate references. Review mappings against current framework versions annually or when a framework is revised.

**Risk tiers reflect generic architecture-level impact, not organisation-specific risk.** The Critical/High/Medium/Low assignments are based on the potential impact of control failure in a typical enterprise environment. Organisations with specific threat models (OT/ICS environments, high-value financial data, regulated health information) should review and adjust risk tiers to reflect their own context.

**No implementation evidence is included.** This framework documents what controls should exist and how they map to compliance frameworks. It does not substitute for an evidence collection process, a configuration management database, or a formal risk register.

---

## File Structure

```
security-control-mapping.html    # Single self-contained deliverable
README.md                        # This document
```

The HTML file embeds all styles and JavaScript inline. It requires no build step, no server, no dependencies beyond a modern browser. Open it directly from the filesystem or serve it from any static web host.

---

## Version History

| Version | Date | Changes |
|---|---|---|
| 1.0 | June 2026 | Initial release — 8 domains, 32 controls, CIS v8 / NIST 800-53 r5 / CSF 2.0 |

---

## References

**Core frameworks**
- CIS Controls v8: https://www.cisecurity.org/controls/v8
- NIST SP 800-53 Rev 5: https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final
- NIST Cybersecurity Framework 2.0: https://www.nist.gov/cyberframework
- NIST SP 800-53 to CSF mapping: https://csrc.nist.gov/projects/cprt/catalog
- CIS Controls to NIST CSF mapping: https://www.cisecurity.org/insights/white-papers/cis-controls-and-nist-csf-mapping

**AI risk management**
- NIST AI RMF 1.0 (AI 100-1): https://nvlpubs.nist.gov/nistpubs/ai/nist.ai.100-1.pdf
- NIST AI RMF Playbook: https://airc.nist.gov/Docs/1
- NIST AI 600-1 Generative AI Profile: https://airc.nist.gov/Docs/2
- NIST IR 8596 Cyber AI Profile (preliminary draft): https://csrc.nist.gov/pubs/ir/8596/iprd
- NIST AI Resource Center: https://airc.nist.gov
- COSAiS project page (NCCoE): https://www.nccoe.nist.gov/projects/cyber-ai-profile
- AI RMF Critical Infrastructure Profile concept note (April 2026): https://www.nist.gov/itl/ai-risk-management-framework

**Audit and compliance**
- PCI DSS v4.0: https://www.pcisecuritystandards.org/document_library
- ISO/IEC 27001:2022: https://www.iso.org/standard/27001
- ISO/IEC 42001 AI Management System Standard: https://www.iso.org/standard/81230.html
