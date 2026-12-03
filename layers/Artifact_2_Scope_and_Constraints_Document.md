# Artifact 2 — Scope and Constraints Document

**Layer:** 2 — Scope and Constraints  
**Built from:** Artifact 1 — Product Requirements Document (draft in this project).  
**Sources:** AI SRE Engineering Worksheet and supplied Layer 2 discussion transcript.  
**Status:** Team discussion draft. The transcript includes tentative positions and open questions; it is not a final signed scope decision. Treat the choices below as provisional until named owners validate them.

## 2.1 Supported environments

**MVP direction from discussion:** Run the AI SRE platform in a cloud environment to limit the operational burden of maintaining private infrastructure. Private/on-premises deployment was discussed as a possible later option for organizations that cannot send data to external cloud/model services, but it is not established as an MVP capability.

**Monitored systems:** The initial pilot environment and the environments of monitored services are not fully specified. The worksheet reference scenario is a Python web application. The team discussed Kubernetes/EKS and resource scaling, but the transcript does not validate that Kubernetes is necessary for the small initial workload. Keep Kubernetes as an option to decide after the workload and operational need are known.

**Questions answered:** Q2.3, Q2.9.

## 2.2 Supported application types

The transcript proposes Python and TypeScript for the platform’s MVP implementation. That does not yet settle which application languages the incident investigation product will support. The worksheet’s reference service is a Python web application; therefore, a Python service is the provisional pilot target. TypeScript may be used for the product interface or backend, but this is an implementation choice rather than a confirmed monitored-application support commitment.

Initial application scope is provisionally one bounded service or microservice per pilot team, with expansion only after evidence access and investigation quality are demonstrated. The actual application type, request path, dependencies, and owner must be selected with the pilot team.

**Questions answered:** Q2.2, Q2.10.

## 2.3 Deployment boundaries

- **Organization/team scope:** The discussion favors an agent scoped to a team’s own service evidence (logs, code, metrics, and related records). Whether the initial system serves one team, several teams in one organization, or multiple independent organizations remains unresolved. Do not assume cross-team or cross-customer access.
- **Evidence access:** The intended boundary is read access to relevant logs, metrics, traces, incident history, source repositories, and build/deployment history. The transcript explicitly rejects direct write permission to monitored microservices and does not require direct database access.
- **Changes and execution:** Any generated change should be reviewable and tested in an isolated, disposable environment where available. Production-bound changes remain subject to explicit human review and approval. The agent must not receive unrestricted production write credentials as part of this scope.
- **Hosting:** Cloud-hosted MVP is the current discussion direction. Private/on-premises hosting is a future possibility pending customer and data-residency requirements.

**Questions answered:** Q2.1, Q2.3, Q2.5–Q2.7, Q2.13–Q2.14.

## 2.4 Budget constraints

The initial implementation has a limited infrastructure budget. The discussion favors managed/cloud services and hosted model APIs, and defers self-hosted GPU infrastructure because model training data, workload, operating capability, and cost have not been established.

No monetary infrastructure ceiling, model spend per incident, concurrency target, or maximum investigation duration was agreed. These are blockers to a fully bounded production deployment. Instrument actual usage during the pilot, set a per-investigation budget and stop condition, and define concurrency/time limits before broad rollout. Do not infer budget from the transcript’s general preference for lower operational cost.

**Questions answered:** Q2.15–Q2.18.

## 2.5 Provider assumptions

- **Model providers:** The team discussed using hosted model APIs (including OpenAI and Anthropic) for the initial implementation and considering fine-tuning or a smaller self-managed model later if data, quality, cost, and operational evidence justify it. Exact provider, model, API contract, availability commitment, data handling terms, and fallback order are not selected.
- **Fallback behavior:** A fallback provider was suggested. If every configured provider is unavailable, preserve already collected evidence, report degraded investigation capability, and escalate rather than fabricate a diagnosis. Provider failover and data-sharing rules require validation.
- **Monitoring and operational tools:** The discussion names Grafana, Kibana, Kubernetes/EKS, and cloud services as possible existing environments/tools. No actual monitoring, tracing, error-tracking, source-control, or pipeline provider is confirmed. Integration should use supported interfaces and least-privilege read access.
- **Data and memory:** Prior incidents and investigation decisions may be useful context, but retention, privacy, access isolation, and whether raw data may be stored are unresolved. Do not retain sensitive incident data without an approved policy.

**Questions answered:** Q2.4–Q2.6, Q2.11–Q2.12, Q2.19–Q2.22.

## 2.6 Explicit non-goals for the initial scope

- Training a foundation model from scratch or operating GPU infrastructure.
- Supporting every programming language, cloud, private environment, monitoring product, or deployment topology on day one.
- Splitting the initial platform into many independently operated microservices without a demonstrated need.
- Giving the agent direct write access to monitored production services or allowing it to bypass human approval.
- Assuming full multi-tenant operation is safe before tenant identity, data isolation, memory isolation, access controls, and deployment boundaries are designed and reviewed.
- Building a sophisticated production dashboard as a prerequisite for the first investigation workflow. A CLI/API may be adequate for engineering use; a simple stakeholder demonstration interface may be used if needed, but the transcript does not settle this choice.
- Using raw production incidents for development or evaluation before security, privacy, authorization, redaction, and retention are approved.

**Questions answered:** Q2.7–Q2.14.

## 2.7 Unresolved dependencies and decisions

| ID | Open item | Why it matters | Owner to assign | Validation / decision needed |
|---|---|---|---|---|
| A2-U1 | Initial customer boundary: one organization/team, multiple teams, or multiple independent organizations. | Determines tenant isolation, deployment, ownership mapping, and security requirements. | Product/security owner | Approve a written MVP boundary; test data isolation and access mapping against it. |
| A2-U2 | Pilot service and supported monitored application languages. | Determines evidence connectors, code context, and evaluation fixtures. | Engineering/service owner | Name the pilot service and confirm language, framework, dependencies, and request path. |
| A2-U3 | Cloud provider, hosting model, and whether Kubernetes is needed for the MVP. | Impacts cost, operations, security, and deployment complexity. | Platform owner | Compare workload/operating requirements with a simpler deployment and record the decision. |
| A2-U4 | Monitoring, logging, tracing, error-tracking, source-control, and build/deploy systems to integrate. | Access method and evidence quality depend on actual providers and schemas. | Integration owner | Confirm provider inventory, API support, credentials, read permissions, limits, and retention. |
| A2-U5 | Real production incidents versus sanitized/synthetic fixtures. | Production data may contain sensitive information; evaluation needs safe, reproducible examples. | Security/product owner | Approve data handling and sanitization; choose permitted initial dataset. |
| A2-U6 | Model provider, model version, fallback provider, and outage behavior. | Availability, cost, privacy, and response compatibility affect the investigation workflow. | AI/platform owner | Validate provider terms and failover behavior with approved test data. |
| A2-U7 | Infrastructure budget, per-incident model budget, maximum concurrent investigations, and timeout. | Needed to prevent uncontrolled spend and establish load behavior. | Product/finance/platform owners | Set numeric limits from pilot measurements and business requirements. |
| A2-U8 | Model customization threshold and training/evaluation data requirements. | Avoids premature fine-tuning or GPU investment. | AI/evaluation owner | Define quality/cost criteria and collect approved, representative evaluation data before reconsidering. |
| A2-U9 | Data retention, tenant isolation, memory separation, and audit requirements. | Incident data and code can be sensitive; leakage or excess retention is unacceptable. | Security/data owner | Approve retention and access policy; verify isolation across teams/organizations. |
| A2-U10 | CLI/API versus dashboard for MVP and stakeholder demo. | Affects scope and delivery effort. | Product owner | Agree the minimum usable engineering interface and the demo presentation requirement. |
| A2-U11 | Disposable sandbox design and restrictions. | Generated changes must be tested without reaching production. | Security/platform owner | Define isolation, credentials, network access, cleanup, and human approval gates. |
| A2-U12 | Investigation retry/stop policy when evidence or model providers are unavailable. | Prevents wasted time/cost and unsupported conclusions. | SRE/product owner | Set attempt/time budgets and escalation conditions using pilot incidents. |

**Questions answered:** Q2.1–Q2.7, Q2.9–Q2.23.

## Provisional decisions and assumptions

| ID | Provisional position | Owner | Validate when / how |
|---|---|---|---|
| A2-P1 | Cloud hosting is the MVP direction; private hosting can be considered later. | Platform owner (name to assign) | Confirm customer data-residency needs and cloud provider before deployment. |
| A2-P2 | Pilot with one bounded service/team and least-privilege, read-only evidence access. | Product/security owner (name to assign) | Select the pilot and verify access boundaries with the service owner. |
| A2-P3 | Python is the provisional reference application; Python/TypeScript are possible platform implementation languages. | Engineering owner (name to assign) | Distinguish product implementation stack from monitored-service support in a written decision. |
| A2-P4 | Use hosted model APIs initially; do not provision GPUs or train a custom model for the MVP. | AI/platform owner (name to assign) | Revisit only after measured quality, cost, data availability, and operational need justify it. |
| A2-P5 | Production modifications require human review/approval; agent access to monitored production is read-only. | Security owner (name to assign) | Validate identity, credential, and approval design before any execution capability is built. |
| A2-P6 | Use sanitized or synthetic incident fixtures until production-data use is explicitly approved. | Security/data owner (name to assign) | Approve data source, sanitization, retention, and access controls. |

## Question coverage

| Required section | Questions answered |
|---|---|
| 2.1 Supported environments | Q2.3, Q2.9 |
| 2.2 Supported application types | Q2.2, Q2.10 |
| 2.3 Deployment boundaries | Q2.1, Q2.3, Q2.5–Q2.7, Q2.13–Q2.14 |
| 2.4 Budget constraints | Q2.15–Q2.18 |
| 2.5 Provider assumptions | Q2.4–Q2.6, Q2.11–Q2.12, Q2.19–Q2.22 |
| 2.6 Explicit non-goals | Q2.7–Q2.14 |
| 2.7 Unresolved dependencies | Q2.1–Q2.7, Q2.9–Q2.23 |

## Acceptance checklist

- [x] Required sections 2.1–2.7 are present.
- [x] Questions Q2.1–Q2.23 are mapped to at least one required section.
- [x] Assumptions and provisional positions have owners by role and validation conditions.
- [ ] Team names the owners and resolves the open numeric constraints and deployment/customer boundaries.
- [ ] Team reviews the Layer 2 conversation log and records any Claude/ChatGPT disagreements and resolutions; the supplied transcript does not contain that comparison.
- [ ] Reconcile with and obtain approval of Artifact 1; the Artifact 1 document in this directory is a draft based on its transcript.
- [ ] Team approves this draft as Artifact 2.
