# Decision Memo: ChatGPT Enterprise for a Bank

**To:** Chief Risk Officer, hypothetical Indian bank
**From:** Independent desk reviewer
**Date:** 30 Dec 2026
**Basis:** public documents only. Not a certification, not an official audit, not client work.

## Decision: Approve with conditions
Start with a limited pilot, not the full rollout to 2,000 staff. Move to full rollout only when the conditions below are closed.

## Why
- Of 28 controls tested, 11 showed clear public evidence, 16 showed partial evidence, and 1 showed none. Nothing was found that says ChatGPT Enterprise must be rejected.
- Strong points: business data is not used for training by default, customers control retention, encryption and SOC 2 Type 2 are stated, and admin controls exist.
- Gaps are mostly things a bank must confirm in writing, not things that are proven wrong.

## Conditions
1. **Contract first.** Put in writing: no training on bank data, retention and deletion terms, a Data Processing Addendum, and an incident notice timeline.
2. **Get the proof.** Obtain the SOC 2 Type 2 report and ISO certificates. Check the current model's system card.
3. **Data location.** Compliance confirms that storage in India and processing in the U.S. or Europe meet RBI and DPDP expectations. No customer personal data in prompts until this is closed.
4. **Human review.** No automated credit or customer decisions from ChatGPT output. A human reviews and signs off.
5. **Agents off by default.** Turn on for named roles only. Allow read actions first. Human approval for write actions. Ask OpenAI for the audit log events and the stop procedure.
6. **Bank policy and training.** Publish a bank AI use policy and staff rules before the pilot starts.

## Limits of this review
- Public pages only. No system was tested and no attack or jailbreak testing was done.
- Evidence is OpenAI's own statements unless stated.
- Rules checked: ISO/IEC 42001 Annex A, NIST AI RMF, EU AI Act, DPDP Act 2023, RBI FREE-AI, MeitY guidelines. This is not legal advice.

## Next review
Repeat when OpenAI updates its policies or the bank changes how it plans to use the tool.
