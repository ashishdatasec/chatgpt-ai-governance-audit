# Agentic AI Control Matrix

**What it covers:** 8 controls for AI agents in ChatGPT Enterprise (agent mode, workspace agents, apps and connectors). An AI agent is a tool-using unit that can take actions, not only answer questions.

**Method:** same as the main control register. Public documents only, grades are Evidence found, Partly found, No public evidence. Checked 30 Dec 2026. No agent was run or tested.

| # | Control | What the public documents show | Grade | Closest ISO 42001 / other mapping |
|---|---|---|---|---|
| 1 | Admins control who can use, build and publish agents | Workspace roles (RBAC) can control who can use agents, build agents and publish agents. | Evidence found | A.9.2, A.3.2. NIST GOVERN 2.1 |
| 2 | Agents get limited permissions | Admins choose which apps are on and which read or write actions are allowed. They can enable all new actions, only new read actions, or disable new actions. | Evidence found | A.9.4. NIST MAP 3.5 |
| 3 | Human approval before risky actions | Agent products pause and ask for confirmation before critical steps. App permissions control when ChatGPT asks before using an app. | Evidence found | A.9.4. EU AI Act Art. 14. NIST MAP 3.5. RBI Rec 17 |
| 4 | Agent actions are logged and traceable | A security overview mentions admin visibility into usage, actions, failures and risk. The exact events logged were not seen. | Partly found | A.6.2.8. NIST MANAGE 4.1 |
| 5 | Defence against prompt injection | OpenAI publishes its approach, including limiting the impact of manipulation. OpenAI's CISO is quoted saying prompt injection is an unsolved problem. Residual risk remains. | Partly found | A.6.2.4. NIST MEASURE 2.7 |
| 6 | Data boundary for agents | OpenAI states the practical data boundary depends on source-system permissions, app scopes, enabled connectors and actions, and sign-in mode. | Evidence found | A.7.2, A.4.3. DPDP s.8(5) |
| 7 | Stop switch and limits | Admins can disable apps and plugins and set usage and spend limits. A per-agent emergency stop is not described in the documents seen. | Partly found | A.6.2.6. NIST MANAGE 4.1 |
| 8 | Agents are tested and red teamed | OpenAI published system cards for its agent products with safety evaluations. A news report describes an external red team. | Evidence found | A.6.2.4. RBI Rec 20 |

**Result:** 5 Evidence found, 3 Partly found.

## Points for the bank
- Keep agents off by default. Turn them on for named roles only.
- Allow read actions first. Allow write actions only where a human approves each one.
- Ask OpenAI for the list of events in the agent audit log.
- Ask how an admin stops a running agent immediately.
- Prompt injection cannot be fully removed, so never let an agent act on money or customer records without human approval.

## Sources (OpenAI unless marked)
- Operator system card: https://openai.com/index/operator-system-card
- ChatGPT agent system card: https://deploymentsafety.openai.com/chatgpt-agent
- Prompt injections: https://openai.com/index/prompt-injections/
- Designing agents to resist prompt injection: https://openai.com/index/designing-agents-to-resist-prompt-injection/
- Workspace agents security overview: https://cdn.openai.com/business-guides-and-resources/workspace-agents-security-overview.pdf
- Admin controls for plugins and apps: https://help.openai.com/en/articles/11509118
- Feature controls (OpenAI Academy): https://academy.openai.com/public/resources/feature-controls-and-integrations-with-your-tools
- Secondary source, quotes OpenAI's CISO: https://simonwillison.net/2025/Oct/22/openai-ciso-on-atlas/
- Secondary source, news report on red team: https://venturebeat.com/security/openais-red-team-plan-make-chatgpt-agent-an-ai-fortress/
