# Control Register

Snapshot checked: 14 Dec 2026. All sources are OpenAI's own public pages (company's own statements, not independently checked).

| # | Control (plain words) | ISO 42001 Annex A | Grade | Evidence | Date |
|---|---|---|---|---|---|
| 1 | People can report misuse of the AI system | A.8.3 External reporting | Evidence found | OpenAI Report Content form (https://openai.com/form/report-content/), reached from the Usage Policies page. In-product reporting is also described. | 14 Dec 2026 |
| 2 | Business data is not used to train the model by default | A.7.2 Data for development and enhancement of AI system | Evidence found | OpenAI Enterprise privacy page. Covers business products including Enterprise. | 14 Dec 2026 |
| 3 | The customer can control how long its data is kept | To be mapped | Evidence found | OpenAI Enterprise privacy page. Names ChatGPT Enterprise, Healthcare and Edu. | 14 Dec 2026 |
| 4 | Customer data is protected with encryption | Not an ISO 42001 Annex A control. It is an information security point (ISO 27001 area). Used as supplier assurance under A.10.3. | Evidence found | OpenAI Enterprise privacy page: encryption at rest (AES-256) and in transit (TLS 1.2+). SOC 2 audit is also stated. | 14 Dec 2026 |
| 5 | A written AI policy exists | A.2.2 AI policy | Partly found | OpenAI Usage Policies (effective 20 Nov 2026). A dated written policy exists. Internal approval is not shown. | 30 Dec 2026 |
| 6 | Processes for responsible use are defined | A.9.2 Processes for responsible use | Partly found | Usage Policies say OpenAI monitors and enforces policies, with review processes and appeals. Process steps are not detailed. | 30 Dec 2026 |
| 7 | The AI is used as intended | A.9.4 Intended use | Evidence found | Usage Policies ban automating high-stakes actions without human review. The list includes financial activities and credit. | 30 Dec 2026 |
| 8 | The AI policy is reviewed and updated | A.2.4 Review of the AI policy | Evidence found | Usage Policies show an effective date and a dated changelog. A planned review schedule is not stated. | 30 Dec 2026 |
| 9 | Users get information about the system | A.8.2 Information for users | Partly found | Usage Policies say OpenAI publishes what its systems can and cannot do. The actual documents were not reviewed. | 30 Dec 2026 |
| 10 | Incidents are communicated to users | A.8.4 Communication of incidents | Partly found | Business data page: 24/7 security on-call team with alerts and investigation. How customers are told is not public. | 30 Dec 2026 |
| 11 | Information is available to interested parties | A.8.5 Information for interested parties | Partly found | OpenAI points to a Trust Portal. Its contents were not reviewed. | 30 Dec 2026 |
| 12 | Responsibilities are allocated | A.10.2 Allocating responsibilities | Partly found | Admin controls exist. Usage Policies say rules do not replace legal duties. No clear responsibility table. | 30 Dec 2026 |
| 13 | Supplier use is managed | A.10.3 Suppliers | Partly found | Business data page: encryption to service providers, independent audits. Supplier checks are not described. | 30 Dec 2026 |
| 14 | Customer expectations are considered | A.10.4 Customers | Evidence found | Customers own their data, admin controls, Data Processing Addendum offered, SOC 2 Type 2 stated. | 30 Dec 2026 |
| 15 | Data acquisition is documented | A.7.3 Acquisition of data | Partly found | Business data page names training sources only in general terms: public internet, partnerships, researcher-provided data. | 30 Dec 2026 |
| 16 | Data provenance is recorded | A.7.5 Data provenance | No public evidence | No public description of how training data origins are recorded. | 30 Dec 2026 |
| 17 | Data resources are documented | A.4.3 Data resources | Partly found | Same general source statement as A.7.3. | 30 Dec 2026 |
| 18 | Computing resources are documented | A.4.5 System and computing resources | Evidence found | Business data page lists data residency at rest, including India, for eligible Enterprise customers. In-region GPU processing is offered in the U.S. or Europe only. | 30 Dec 2026 |
| 19 | AI roles and responsibilities are defined | A.3.2 AI roles and responsibilities | Partly found | OpenAI names a Child Safety Team, in-house experts and a security on-call team. No public view of overall accountability. | 30 Dec 2026 |
| 20 | Objectives for responsible development exist | A.6.1.2 Objectives for responsible development | Evidence found | OpenAI publishes its Model Spec, a public framework for model behavior. | 30 Dec 2026 |
| 21 | Responsible development processes exist | A.6.1.3 Processes for responsible development | Partly found | System cards describe a Preparedness Framework with a Safety Advisory Group. They cover specific models, not the whole Enterprise service. | 30 Dec 2026 |
| 22 | An impact assessment process exists | A.5.2 AI system impact assessment process | Partly found | System cards report harm, jailbreak, hallucination and bias tests and external red teaming. No formal impact assessment on individuals is described. | 30 Dec 2026 |
| 23 | Impact on individuals is assessed | A.5.4 Impact on individuals or groups | Partly found | A system card includes a fairness and bias test. Nothing specific to a bank's customers. | 30 Dec 2026 |
| 24 | Societal impact is assessed | A.5.5 Societal impacts | Partly found | OpenAI's Model Spec post mentions AI resilience and societal disruption. No societal impact assessment document found. | 30 Dec 2026 |
| 25 | Responsible AI is verified and validated | A.6.2.4 Verification and validation | Evidence found | System cards describe model evaluations and a Safety Advisory Group review. Business data page states independent audits including red team assessments. Cards seen are for older models. | 30 Dec 2026 |
| 26 | Operation is monitored | A.6.2.6 Operation and monitoring | Evidence found | Business data page: 24/7 security on-call with automated alerts. Child safety post: monitoring with classifiers and expert review. | 30 Dec 2026 |
| 27 | Technical documentation exists | A.6.2.7 Technical documentation | Partly found | System cards cover model data, training and safety evaluations. Nothing seen on the Enterprise service setup. | 30 Dec 2026 |
| 28 | Event logs are recorded | A.6.2.8 Recording of event logs | Partly found | Business data page lists an Audit Logs API for security and compliance visibility. It sits in a list with API-only items. Confirm it covers ChatGPT Enterprise and which events are logged. | 30 Dec 2026 |

## Notes for the bank
- The system cards checked so far are for older models (o3 and GPT-5). The card for the model the bank would actually use still needs to be checked and saved.
- Data residency: storage at rest can be in India for eligible Enterprise customers, but in-region processing is offered only in the U.S. or Europe. The bank's compliance team should check this against RBI and DPDP rules.
- "By default" means the setting can change. Ask for the no-training promise in the contract.
- The live page says workspace admins control retention, and deleted conversations are removed within 30 days unless the law requires otherwise (found in the FAQ, checked 30 Dec 2026). Ask for the full retention options in writing before rollout.
- The SOC 2 report itself is not on the page. The page points to OpenAI's Trust Portal. Ask for the report. The main commitments line says "SOC 2 audit". The FAQ on the live page says Enterprise, Edu and Healthcare completed a SOC 2 Type 2 audit (checked 30 Dec 2026).
- The Business data page says OpenAI "aligns" with CSA STAR, SOC 2 Type 2 and ISO 27001, 27017, 27018 and 27701. "Aligns" is weaker than "certified". Ask for the certificates.
- These checks show that a feature or promise exists. They do not show how well it works in practice.
