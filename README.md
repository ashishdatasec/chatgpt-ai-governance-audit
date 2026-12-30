# ChatGPT AI Governance Audit (Desk Review)

**Status: work in progress. Started 14 Dec 2026.**

## What this is
A self-started, independent desk review of **ChatGPT Enterprise**. The question: "Should a bank in India with 2,000 staff use ChatGPT Enterprise?"

## Honest label
- Public information only. Evidence is a dated snapshot.
- Hypothetical (pretend) client.
- **Not** a certification, **not** an official audit, **not** client work.
- No system testing was done. No attack, jailbreak or safety testing.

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

## Progress
| Step | Status |
|---|---|
| Scope and method | Done |
| Control tests (26 Annex A controls plus 2 extra checks) | Done (28 rows) |
| Crosswalk (ISO 42001 to other frameworks) | Done |
| Agentic AI control table | Done |
| Findings and decision memo | Draft done, under review |

## Controls tested so far (snapshot checked 14 Dec 2026)
See [controls/control-register.md](controls/control-register.md).

## Folders
- `docs/`: scope and method notes
- `controls/`: control register with grades, and the test plan
- `crosswalk/`: India AI Governance Crosswalk
- `agentic/`: agentic AI control matrix (8 controls)
- `findings/`: audit findings
- `decision/`: decision memo (approve with conditions)
- `evidence/`: notes and links only. Source PDFs stay on the author's computer and are not uploaded (ISO 42001 is a paid standard).

## Author
Ashish Kumar Jha
