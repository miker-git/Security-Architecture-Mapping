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

- CIS Controls v8: https://www.cisecurity.org/controls/v8
- NIST SP 800-53 Rev 5: https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final
- NIST Cybersecurity Framework 2.0: https://www.nist.gov/cyberframework
- NIST SP 800-53 to CSF mapping: https://csrc.nist.gov/projects/cprt/catalog
- CIS Controls to NIST CSF mapping: https://www.cisecurity.org/insights/white-papers/cis-controls-and-nist-csf-mapping
- PCI DSS v4.0: https://www.pcisecuritystandards.org/document_library
- ISO/IEC 27001:2022: https://www.iso.org/standard/27001
