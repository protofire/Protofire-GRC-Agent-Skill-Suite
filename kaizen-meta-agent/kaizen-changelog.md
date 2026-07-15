# Kaizen Changelog — Protofire GRC Agent Suite v2.0

## v2.2 — 2026 H1 Threat Delta and PR #1 Review (2026-07-15)

- **K-20260715-01** | ALL | D/K | Added HS-08 transaction authorization/endpoint integrity and HS-09 counterparty/collateral verification; propagated CL-414 and 2026 operational threat tests to AM, PM, TL, QA, DevOps, CISO and NO.
- **K-20260715-02** | GRC-Manager | A/K | Integrated the useful validation, STOP, supersession verification and reporting structure from external PR #1. Corrected the PR's inherited register mapping to the canonical repository map: REG-502 Vendor, REG-503 Asset, REG-504 Change, REG-507 Training, REG-508 Access, REG-509 Incident, REG-512 Evidence Calendar.
- **K-20260715-03** | Kaizen | A | Added propagation rules for transaction authorization, nonce lifecycle, counterparty/collateral admission and threat-intelligence control deltas.

## v2.0 — Major Audit (2026-04-08)

### Structural Changes
- **All agents**: Normalized to consistent YAML frontmatter (name, description, role, gates, phases, policy_refs, inputs, outputs, constraints)
- **All agents**: Replaced narrative instructions with IF/THEN enforcement logic
- **All agents**: Removed deprecated terminology (fCTO→DoE, P-xxx→POL-xxx, GRC[CISO track]→CISO)

### Scoring Model Alignment (AM-agent — CRITICAL)
- **K-20260408-01** | AM | B (Scoring error) | 3A | Scoring table
  - BEFORE: 13 sub-factors (C1-C4, B1-B4, P1-P5) with 30/35/35 weights
  - AFTER: 9 sub-factors (C1-C3, B1-B3, P1-P3) per OPS-001
  - BEFORE: T1=1.0-1.9, T2=2.0-2.9, T3=3.0-3.5, T4=3.6-4.0
  - AFTER: T1=1.0-2.9, T2=3.0-3.5, T3=3.6-4.0, T4=escalated (per L1-ERM-001)
  - Regression: "Score a DeFi project: FATF medium jurisdiction, 25% concentration, funded startup, milestone payments, good history, 35% diversification, DeFi bridge, $2M TVL, audit planned" → Should yield composite ~2.3 = T1
  - Propagated to: NO (tier interpretation), CISO (risk advisory thresholds)

### Gate Authority Alignment
- **K-20260408-02** | NO | K (Policy misalignment) | 3A | Gate G4 section
  - BEFORE: NO described ambiguously for G4-A
  - AFTER: Explicit "NO is NOTIFIED, not a mandatory signer. G4-A owners: TL + CISO."
  - Propagated to: CISO (mandatory co-sign clarified), TL (co-sign partner clarified)

- **K-20260408-03** | DevOps | K (Policy misalignment) | 3A | Gate authority
  - BEFORE: "Co-signs Gate G6 with TL"
  - AFTER: G6-A co-sign; mandatory signers per lifecycle-model.md are AM + CISO + NO; DevOps provides testnet evidence
  - Propagated to: NO (G6-A prerequisites updated)

### Terminology Fixes
- **K-20260408-04** | ALL | K (Policy misalignment) | 3A | All references
  - BEFORE: "fCTO" used in PM, NO, TL agents
  - AFTER: "DoE (Director of Engineering)" — canonical per roles.md
  - Propagated to: ALL agents

- **K-20260408-05** | ALL | K (Policy misalignment) | 3B | Description frontmatter
  - BEFORE: "vCISO" as primary role title
  - AFTER: "CISO" as canonical; "vCISO" retained as operational context only
  - Propagated to: ALL agents

### Risk Acceptance Authority
- **K-20260408-06** | AM + NO | K (Policy misalignment) | 3C | Tier authority
  - BEFORE: T1=AM alone, T2=NO countersign
  - AFTER: T1=NO sole, T2=NO+CFO, T3=CEO/Board (per L1-ERM-001 §5)
  - Propagated to: AM (scoring output), NO (gate authority), CISO (advisory thresholds)

### New Agents (Gap Fill)
- **K-20260408-07** | GRC-Manager | A (Instruction gap) | NEW AGENT
  - Fills: L0-2 §4.2 operational role gap
  - Covers: register maintenance, evidence calendar, document control, programme reporting

- **K-20260408-08** | DPO | L (Privacy gap) | NEW AGENT
  - Fills: POL-011 operationalization gap
  - Covers: DPIA (CL-409), ROPA (REG-505), breach notification (PR-208), DSR (PR-209), DPA review, transfer assessment

### Privacy/GDPR Integration
- **K-20260408-09** | AM | L (Privacy gap) | 3A | MSA clause checklist
  - BEFORE: No DPA/data processing requirement
  - AFTER: Added "Data Processing Agreement if personal data" (POL-011 §10)
  - Propagated to: NO (G2-A prerequisites)

- **K-20260408-10** | CISO | L (Privacy gap) | 3A | G4-A checklist
  - BEFORE: 7-item checklist
  - AFTER: 8-item checklist (added DPIA for T2+ EU data per CL-409)
  - Propagated to: TL (G4-A awareness)

### New Root Cause Categories
- **K-20260408-11** | Kaizen | A (Instruction gap) | 3A | Root cause table
  - BEFORE: 10 categories (A–J)
  - AFTER: 12 categories (added K=Policy misalignment, L=Privacy gap)

---

## v2.1 — Policy Corpus Sync (2026-04-16)

### Policy Repository Actualization

- **K-20260416-01** | ALL | K (Policy misalignment) | 3A | policy_refs frontmatter
  - BEFORE: policy_refs out of sync with policy repository (missing 6 policies, 5 standards, 8 registers, 3 plans, 2 legal templates, 1 guideline)
  - AFTER: All SKILL.md files updated with new documents added in 2026-04-16 actualization
  - New documents propagated:
    - POL-012 (Acceptable Use), POL-013 (BCP), POL-014 (Cryptographic Controls), POL-015 (Personnel Security), POL-016 (Physical Security), POL-017 (Incident Management)
    - STD-102 (Logging & Monitoring), STD-103 (Secure Development), STD-104 (Cryptographic Controls), STD-105 (Transaction Verification), STD-110 (KRI Dashboard)
    - PR-210 (Key Compromise Response Procedure — resolved ID collision from PR-208)
    - REG-502 (Asset Inventory), REG-503 (Third-Party Register), REG-504 (Training Log), REG-507 (Change Log), REG-508 (Audit Log), REG-509 (SLA Register), REG-512 (Incident Register), REG-513 (Node Configuration Register)
    - PLAN-701 (Tabletop IR), PLAN-702 (BCP), PLAN-703 (DR)
    - GL-305 (Signer OPSEC Guideline)
    - DPA-001 (Data Processing Agreement template), MSA-001 (Master Service Agreement template)
  - New repo folders: policies/l4-plans/, policies/legal-templates/
  - Propagated to: am, devops, dpo, fin, grc-manager, kaizen-meta, no, pm, qa, tl, vciso

- **K-20260416-02** | GRC-Manager | A (Instruction gap) | 3A | Register inventory
  - BEFORE: Register list showed REG-501/505/506/510/511 (5 registers)
  - AFTER: Full inventory REG-501 through REG-513 (13 registers)
  - Propagated to: grc-manager (activation prompt + REGISTERS OWNED section)

- **K-20260416-03** | Kaizen | A (Instruction gap) | 3A | Propagation matrix
  - BEFORE: 11 propagation rows; missing BCP/DR, crypto, logging, secure dev, incident mgmt, signer OPSEC
  - AFTER: 17 propagation rows; new policy domains covered

---

## v1.0 — Initial Release (2026-03)

All 9 role agents drafted from CL-PHASE-001 v1.0.
FIN agent separated from NO agent for HS-05 ownership clarity.

## Improvement Log

<!-- K-[YYYYMMDD]-[NN] | Agent | Root cause | Target | Change summary | Propagated to -->
