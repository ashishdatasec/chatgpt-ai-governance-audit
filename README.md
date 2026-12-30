# ChatGPT AI Governance Audit (Desk Review)

**Status: version 1 complete, 30 Dec 2026.** Started 14 Dec 2026.

## What this is
A self-started, independent desk review of **ChatGPT Enterprise**. The question: "Should a bank in India with 2,000 staff use ChatGPT Enterprise?"

## Honest label
- Public information only. Evidence is a dated snapshot (checked 14 and 30 Dec 2026).
- Hypothetical (pretend) client.
- **Not** a certification, **not** an official audit, **not** client work.
- No system testing was done. No attack, jailbreak or safety testing.

## Start here
| Read this | What it is |
|---|---|
| [decision/decision-memo.md](decision/decision-memo.md) | One-page decision: approve with conditions |
| [findings/findings.md](findings/findings.md) | 8 findings with ratings and actions |
| [crosswalk/india-ai-governance-crosswalk.md](crosswalk/india-ai-governance-crosswalk.md) | One table linking ISO 42001, NIST AI RMF, EU AI Act, DPDP Act, RBI FREE-AI and MeitY |
| [agentic/agentic-ai-control-matrix.md](agentic/agentic-ai-control-matrix.md) | 8 controls for AI agents |
| [controls/control-register.md](controls/control-register.md) | All 28 control checks with grades and proof |

## Results at a glance
- 28 controls checked: **11** Evidence found, **16** Partly found, **1** No public evidence.
- 8 agentic AI controls: **5** Evidence found, **3** Partly found.
- Decision: **approve with conditions** (limited pilot first).

## Scope
**In scope:** ChatGPT Enterprise, as publicly documented.
**Out of scope:** OpenAI API, OpenAI internal systems, any attack or jailbreak testing.

## How it works
1. Pick controls from ISO/IEC 42001 Annex A.
2. Find public proof for each control.
3. Grade it: **Evidence found**, **Partly found**, **No public evidence**, or **Not applicable**.
4. Map controls to NIST AI RMF, EU AI Act, DPDP Act, RBI FREE-AI and the MeitY India AI Governance Guidelines.
5. Write findings and a decision memo for the bank.

Where proof is missing, the grade is "No public evidence found". It is never "non-compliant", because an outside reviewer cannot see inside the company.

## Open items
- Independent review by a practising auditor: not done yet.
- Save and check the system card for the exact model the bank would use.
- Repeat the review when OpenAI updates its policies.

## Folders
- `docs/`: scope notes
- `controls/`: control register and test plan
- `crosswalk/`: India AI Governance Crosswalk
- `agentic/`: agentic AI control matrix
- `findings/`: audit findings
- `decision/`: decision memo
- `evidence/`: notes and links only. Source PDFs stay on the author's computer and are not uploaded (ISO 42001 is a paid standard).

## Author
Ashish Kumar Jha
