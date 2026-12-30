# India AI Governance Crosswalk

Status: reviewed theme by theme, 30 Dec 2026.

A desk mapping of the 28 tested controls to NIST AI RMF, EU AI Act, DPDP Act 2023, RBI FREE-AI and the MeitY India AI Governance Guidelines. References were checked against the source documents on 30 Dec 2026.

**How to read it:** each row is a theme. The first column groups the ISO/IEC 42001 Annex A controls tested. The other columns show where the same idea appears in each framework. The last column shows what the public OpenAI evidence showed.

**Limits:** this is a theme-level mapping by a non-lawyer, not legal advice. Public documents only. The EU AI Act text used is the consolidated version dated 27 Jul 2026. DPDP commencement dates should be checked before use. MeitY is mapped at pillar and principle level only.

| # | Theme | ISO 42001 controls tested | NIST AI RMF | EU AI Act | DPDP Act 2023 | RBI FREE-AI | MeitY guidelines | OpenAI result |
|---|---|---|---|---|---|---|---|---|
| 1 | AI policy and review | A.2.2, A.2.4 | GOVERN 1.3, GOVERN 1.5 | No direct article | s.8(1) fiduciary stays responsible | Rec 14 Board-Approved AI Policy | Policy and Accountability pillars | 1 Partly, 1 Evidence |
| 2 | Roles and accountability | A.3.2, A.10.2 | GOVERN 2.1 | Art. 26 deployer obligations (high-risk) | s.8(1), s.8(2) processor only under contract | Sutra 5 Accountability; Rec 16 AI System Governance Framework | Accountability pillar | 2 Partly |
| 3 | Intended use and human oversight | A.9.2, A.9.4 | MAP 1.1, MAP 3.5 | Art. 14 Human oversight; Annex III credit scoring is high-risk | Not specific | Sutra 2 People First; Rec 17 Product Approval Process | People First principle | 1 Partly, 1 Evidence |
| 4 | Data use, training and retention | A.7.2, A.7.3, A.7.5, A.4.3, retention check | MAP 4.1 | Art. 53 (technical documentation, training data summary) | s.8(7) erase data when no longer needed | Rec 15 Data Lifecycle Governance | Risk mitigation pillar | 2 Evidence, 2 Partly, 1 No public evidence |
| 5 | Security and monitoring | Encryption check, A.6.2.6, A.6.2.8 | MEASURE 2.7 | Art. 55 (cybersecurity protection) | s.8(5) reasonable security safeguards | Rec 19 Cybersecurity Measures; Rec 20 Red Teaming | Safety principle | 2 Evidence, 1 Partly |
| 6 | Incidents and reporting | A.8.3, A.8.4 | GOVERN 4.3, MEASURE 3.3, MANAGE 4.3 | Art. 55 (serious incident reporting, systemic-risk models) | s.8(6) breach intimation to Board and affected persons | Rec 22 AI Incident Reporting | AI incident system (medium-term action) | 1 Evidence, 1 Partly |
| 7 | Transparency and information | A.8.2, A.8.5, A.6.2.7 | MEASURE 2.8, MEASURE 2.9 | Art. 50 transparency; Art. 53 documentation | Not specific | Sutra 6 Understandable by Design; Rec 25 Disclosures | Transparency (value chain) | 3 Partly |
| 8 | Testing and impact assessment | A.6.1.2, A.6.1.3, A.6.2.4, A.5.2, A.5.4, A.5.5 | MAP 5.1, MEASURE 2.x | Art. 55 (model evaluation, adversarial testing) | Not specific | Sutra 4 Fairness and Equity; Rec 20 Red Teaming | Risk mitigation pillar | 2 Evidence, 4 Partly |
| 9 | Third parties and data location | A.10.3, A.10.4, A.4.5 | GOVERN 6.1, GOVERN 6.2, MANAGE 3.1 | Not specific | s.16 government may restrict transfer to notified countries | Sutra 5: accountability rests with the entity deploying AI | Accountability pillar | 2 Evidence, 1 Partly |

## Three points that matter most for an Indian bank
1. **Credit decisions:** OpenAI's Usage Policies require human review for high-stakes actions, including financial activities and credit. The EU AI Act lists creditworthiness evaluation as high-risk. A bank should keep a human reviewer in any credit use.
2. **Data location:** data at rest can be stored in India for eligible Enterprise customers, but in-region processing is offered only in the U.S. or Europe. The bank's compliance team should check this against RBI and DPDP expectations.
3. **Accountability:** RBI FREE-AI says accountability rests with the entity deploying AI and cannot be passed to the model. The bank stays responsible even when OpenAI runs the service.
