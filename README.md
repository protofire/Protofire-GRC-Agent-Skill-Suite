# Protofire GRC Agent Skill Suite

**Source framework:** GRC-PF-001 v1.0 · CL-PHASE-001 v1.0
**Phases covered:** 1–12 · 42 checklist steps · Track A + Track B
**Deployment target:** Claude.ai Projects
**Integrations:** Google Drive · Slack · GitHub/GitLab · ClickUp

---

## Skill index

| Skill | Role | Gate authority | Primary phases |
|---|---|---|---|
| `am-agent/SKILL.md` | Account Manager | Gate G1-A | 1, 2, 3, 12 |
| `no-agent/SKILL.md` | Node Owner | G1-A → G8 (all gates) | All |
| `vciso-agent/SKILL.md` | vCISO | Gate G4 (mandatory) + G7 | 1, 5, 9, 10 |
| `tl-agent/SKILL.md` | Technical Lead | G4, G5, G6, G7 | 5, 6, 8, 9, 11 |
| `pm-agent/SKILL.md` | Project Manager | Gate G3 (co-sign) | 4, 6, 7, 10 |
| `devops-agent/SKILL.md` | DevOps Engineer | Gate G6 (co-sign) | 4, 8, 9, 11 |
| `qa-agent/SKILL.md` | QA Engineer | Signs audit/test reports | 6, 8, 11 |
| `fin-agent/SKILL.md` | Finance / Billing | HS-05 hard stop owner | 3 + ongoing |
| `kaizen-meta-agent/SKILL.md` | Kaizen Meta-Agent | Improves all 8 above | Post-session |

---

## Hard-wired non-negotiables

1. **Gate G4** — invalid without BOTH TL + vCISO signatures
2. **Irreversibility Gate Record** — invalid without ALL THREE: NO + TL + vCISO
3. **Phase 4 blocked** until Gate G2 signed (HS-02 enforcement)
4. **vCISO = Aleksey Lekontsev / Altoros** — never substituted
5. **HS-01 (OFAC)** — non-waivable; immediate stop; no further client contact (POL-009 §3)
6. **HS-05 (arrears >60d)** — FIN agent triggers; NO makes stop-work decision
7. **SoD:** NO = PM → DoE co-sign mandatory at all T2+ gates
8. **Author ≠ reviewer** on all smart contract PRs (POL-004 §2.4)

---

## Kaizen cadence

- Every session → micro-review (10 min)
- Every 5 sessions → full cycle (30 min)
- Monthly → pattern analysis via `kaizen-meta-agent/kaizen-changelog.md`

Four optimization targets: **A** Triggering · **B** Decision logic · **C** Instructions · **D** Artifact templates
