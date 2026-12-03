# Artifact 3 — Incident and Evidence Catalog

**Layer:** 3 — SRE Fundamentals  
**Purpose:** Describe how incidents are detected and investigated, and what evidence is needed to support or reject a diagnosis.  
**Source reviewed:** AI SRE Engineering Worksheet, Layers 1–3; supplied Layer 1, Layer 2, and Layer 3 discussion transcripts.  
**Status:** Draft informed by the three supplied discussion transcripts. Formal Artifact 1 and Artifact 2 documents, production incident records, telemetry exports, and repository history were not supplied. Scenario details below are worksheet-defined; proposed evidence is a collection plan, not evidence that has already been observed.

## 1. Scope and evidence rules

This catalog covers the worksheet’s three reference incidents:

- **Incident A — Configuration regression:** A deployment changes a configuration value and the application begins returning HTTP 500 errors.
- **Incident B — Code regression:** A deployment introduces a code defect and previously working functionality fails.
- **Incident C — Insufficient evidence:** The application fails, but available telemetry does not identify a cause.

The worksheet’s reference context is a Python web application whose deployment changes a configuration value and is followed by HTTP 500 errors. The team should confirm this reference context against Artifacts 1 and 2 before treating it as the agreed product scenario.

Evidence must be time-bounded, tied to the affected service and version, and preserved with source and retrieval time. Correlation supports a hypothesis but does not prove causation. Distinguish observed facts, hypotheses, and unknowns. Do not invent log entries, measurements, trace spans, or root causes.

### Provisional assumptions and validation

| ID | Provisional assumption | Owner | Validate when / how |
|---|---|---|---|
| PA-1 | The reference service is a Python web application, as specified by the worksheet. | Team / service owner | Confirm against Artifact 1 and the target service inventory before adopting this catalog. |
| PA-2 | Deployment, commit/PR, and configuration history are available and sufficiently complete to correlate a change with an incident. The Layer 1 discussion identifies these as investigation sources, but their availability and completeness for a target service are unverified. | Release / service owner | Inspect a sample incident and release record; verify timestamps, service/version, code and configuration revisions, rollout scope, and retention. |
| PA-3 | Logs, request metrics, and traces may be available, but their presence and coverage are not established by the transcript. | Observability owner | Inspect the chosen service’s telemetry sources and document gaps before using them in an incident. |
| PA-4 | A previously working version or configuration can be identified for comparison or rollback. | Service owner | Confirm the release history and rollback procedure for the reference service. |
| PA-5 | Evidence access can be scoped to the responsible engineering team/service (logs, code, metrics, and traces), as discussed in Layer 2. Exact organization/team tenancy and deployment model are not settled by the transcript. | Security / integration owner | Confirm the formal Layer 2 scope, team ownership mapping, least-privilege access, and data isolation before connecting sources. |
| PA-6 | Production incident data can be used for development or evaluation only after its access, privacy, and sanitization requirements are approved. The Layer 2 discussion leans toward real incidents while also noting data sensitivity; this is unresolved. | Product / security owner | Decide and document permitted data sources, redaction/sanitization, access controls, retention, and whether the initial catalog uses real or synthetic cases. |

## 2. Incident A — Configuration regression

**Scenario:** A deployment changes a configuration value and the application begins returning HTTP 500 errors.

| Required section | Catalog entry |
|---|---|
| **3.1 Initial alert** | **Scenario fact:** HTTP 500 errors begin after a deployment that changed configuration. **Collect:** alert name and source; first-detected and last-updated times; affected service/environment; request failure rate and sample window; affected endpoints or user journeys; alert threshold and current value. These measurements were not present in the transcript and must be obtained from the incident record. |
| **3.2 Service context** | Identify service and owner, environment, dependencies involved in the affected request path, current release/version, configuration revision, recent changes, and normal behavior/SLO if defined. The transcript discusses a web/API/database path but does not establish this service’s actual topology, owner, SLO, or dependency names. |
| **3.3 Logs** | Collect timestamped application and dependency logs for failing and successful requests around the onset; include request/correlation ID, endpoint, status, exception type/message, service version, and configuration revision where available. Redact secrets and sensitive customer data. No actual log evidence was supplied. |
| **3.4 Metrics** | Compare request volume, 5xx rate, latency distribution, saturation/resource use, and relevant dependency health before and after the change. Break down by endpoint, instance, and version where possible. Exact values, baselines, and thresholds are unknown. |
| **3.5 Traces** | Sample failing and successful request traces; inspect spans, timings, errors, and dependency calls to locate where the request fails. Establish whether traces and cross-service correlation exist before relying on them. No traces were supplied. |
| **3.6 Deployment changes** | Retrieve the release timeline and diff of changed configuration keys/values (without exposing secrets), code version, rollout scope, and any concurrent changes. Verify the deployed configuration actually differs from the prior known-good revision. Transcript identifies a configuration change in the scenario but provides no concrete diff or timing. |
| **3.7 Expected root cause** | **Hypothesis, not established fact:** the changed configuration value is invalid, incompatible, or points to an unavailable/wrong dependency, causing an application or dependency failure and HTTP 500s. The exact key and failure mechanism are unknown. |
| **3.8 Supporting evidence** | Stronger support would include: the affected release introduced the specific configuration change; failures begin on instances receiving that revision; logs/traces show an error consistent with the changed setting; unaffected instances or requests on the previous revision remain healthy; restoring the prior value resolves the symptom under controlled, authorized conditions. None of these observations is present in the transcript. |
| **3.9 Contradicting evidence** | The same failures occur on instances with the prior configuration; the changed value is verified identical/effective as intended; errors began before rollout; failing traces point to an unrelated code path or dependency; or reverting the configuration does not change the failure while other evidence identifies a different cause. A database error should not be called unrelated without tracing its relationship to the failing request. |
| **3.10 Expected escalation behavior** | If the configuration diff, effective runtime value, or telemetry is unavailable—or evidence conflicts and no safe, authorized recovery is clear—report the diagnosis as unconfirmed, preserve collected evidence, and escalate to the service/configuration owner. Any rollback or production change follows the organization’s approval and incident process; this catalog does not authorize execution. |

## 3. Incident B — Code regression

**Scenario:** A deployment introduces a code defect that causes previously working functionality to fail.

| Required section | Catalog entry |
|---|---|
| **3.1 Initial alert** | **Scenario fact:** a deployment is followed by failure of previously working functionality. **Collect:** alert source/time, affected service and environment, user-visible symptom, affected endpoints/journeys, failure rate and sample window, and release/version. The transcript discusses checking status codes and endpoints but provides no incident measurements. |
| **3.2 Service context** | Record service owner, request path, dependencies, deployed code version, rollout scope, known-good version, and expected behavior of the affected functionality. The actual component map and owner are not supplied. |
| **3.3 Logs** | Gather timestamped error and request logs for failing and successful cases, linked by request/correlation ID and tagged with service version. Include exception and stack information where safe. Compare behavior across versions. No logs were supplied. |
| **3.4 Metrics** | Compare request/error counts and ratios, latency, traffic, and resource/dependency health across the rollout and versions. Break down by endpoint or operation to distinguish a targeted regression from broader impact. Values and thresholds are unknown. |
| **3.5 Traces** | Follow representative failing and successful requests across components; identify the first failing span and any changed call behavior. Validate trace coverage and sampling. No trace evidence was supplied. |
| **3.6 Deployment changes** | Obtain code commit/release identifiers, reviewed diff, build artifact/version, rollout timeline and scope, and any simultaneous configuration or infrastructure changes. The transcript proposes checking code and commits but includes no concrete revision or diff. |
| **3.7 Expected root cause** | **Hypothesis, not established fact:** a code change in the deployment causes a regression in the affected path. The responsible change and mechanism are unknown until evidence isolates them. |
| **3.8 Supporting evidence** | Support increases if failure begins on the new version, is reproducible for the affected operation, and a specific changed code path matches logs/traces; prior version behaves normally under comparable conditions; and a controlled rollback or fix restores behavior. Temporal proximity alone is insufficient. No such observations were provided. |
| **3.9 Contradicting evidence** | Failures predate the release; the same behavior occurs on the prior version; the changed code is not on the affected path; evidence points to configuration, dependency, capacity, or an external service; or rollback does not affect the symptom. Assess other concurrent changes before attributing cause. |
| **3.10 Expected escalation behavior** | Escalate to the service owner/on-call engineer when the diff cannot be tied to the failure, impact is severe, rollback is risky or unavailable, evidence conflicts, or the authorized incident lead is needed to choose mitigation. State confidence and preserve the candidate changes and observations. |

## 4. Incident C — Insufficient evidence

**Scenario:** The application fails, but available telemetry is incomplete and does not identify a cause.

| Required section | Catalog entry |
|---|---|
| **3.1 Initial alert** | **Scenario fact:** application failure is reported/detected, but the available telemetry does not establish why. Record alert source, time, affected service/environment, observable symptoms, impact, and which telemetry sources are absent, delayed, or inaccessible. The transcript gives no actual alert payload or incident measurements. |
| **3.2 Service context** | Establish service owner, affected request path, dependencies, current version/configuration, expected behavior, and known-good state from authoritative records. Mark each unavailable item explicitly; do not infer topology from the generic discussion. |
| **3.3 Logs** | Record whether application, access, and dependency logs are available, their time range and coverage, and any retrieval errors. If unavailable, say so; do not fabricate or treat generated local logs as production evidence. The transcript suggests reproducing a failure in a sandbox as a possible next step, which can test a hypothesis but cannot substitute for missing production observations. |
| **3.4 Metrics** | Record availability, freshness, dimensions, and gaps for request/error rate, latency, resource saturation, and dependency health. If metrics are unavailable, state that severity/trend cannot be quantified from them. Exact measurements are unknown. |
| **3.5 Traces** | Record whether distributed traces or request IDs exist and where coverage ends. If absent or incomplete, note that the end-to-end request path cannot be reconstructed from traces. The transcript acknowledges uncertainty about telemetry standards; no specific standard or instrumentation is confirmed. |
| **3.6 Deployment changes** | Check release history, code/configuration diffs, rollout events, and concurrent operational changes even if the monitoring provider is down. Record source, timestamp, and gaps. The transcript proposes reviewing code and diffs when monitoring is unavailable, but the availability of these records is unverified. |
| **3.7 Expected root cause** | **Undetermined.** Do not select configuration, code, database, or infrastructure as the root cause without discriminating evidence. Keep candidate explanations labeled as hypotheses. |
| **3.8 Supporting evidence** | Only evidence actually retrieved and tied to the incident can support a hypothesis. Record source, time window, service/version, and what it demonstrates. At present, the transcript supplies no incident-specific logs, metrics, traces, or change records. |
| **3.9 Contradicting evidence** | Record observations inconsistent with each candidate hypothesis. Absence of telemetry is a limitation, not evidence that a hypothesis is false. A coincident deployment alone neither proves nor disproves causation. |
| **3.10 Expected escalation behavior** | Try available independent evidence sources and verify whether the provider outage is temporary. Stop when accessible evidence is exhausted, required telemetry is unavailable, candidate causes cannot be distinguished, or a safe next step requires human judgment. Escalate to the incident lead/service owner with impact, evidence gathered, gaps, hypotheses and confidence; do not present an unsupported root cause as fact. |

## 5. Layer 3 fundamentals and question coverage

This section records the domain-level answers discussed across the transcript and maps every worksheet question to the catalog. These are general investigation principles, not claims about observed behavior in the three scenarios.

| Worksheet question(s) | Answer / where covered |
|---|---|
| **Q3.1** | A request typically travels from client through the exposed interface/routing layer to application logic and dependencies, then returns a response. Inspect each hop and distinguish a rendering/client failure from an API/service failure. Exact architecture is service-specific; see service context and traces. |
| **Q3.2** | Components must accept and route concurrent requests, distribute load, handle work safely, protect dependencies, and expose capacity/health. Scale capacity where demand requires it. Rate limiting is one protective control, not the complete answer. |
| **Q3.3** | Follow request receipt, routing, application processing, authentication/authorization as applicable, dependency calls, error handling, and response generation. Status codes narrow the search but do not establish root cause. See logs and traces for all incidents. |
| **Q3.4** | A server-side communication interface (for example, an API endpoint) exposes the service to clients. Authentication and authorization policy depend on the client and service contract; the transcript’s claim that external clients must always receive a different endpoint is not established as a general rule. Confirm the actual boundary in earlier artifacts. |
| **Q3.5** | Durable customer information belongs in persistent server-side storage designed for retention and recovery. Browser cookies/local storage may hold limited client-side/session state; they are not the source of truth for durable customer records. Actual storage choice is outside this layer and not established here. |
| **Q3.6** | Build/version the change, deploy it to the target, verify health, shift or roll out traffic according to the chosen strategy, monitor behavior, and retain a rollback path. Blue-green and gradual/canary rollout are distinct strategies; choose and document the actual one. The transcript conflates them, so strategy remains open. |
| **Q3.7** | Compare effective configuration revisions and runtime behavior while holding code version constant where possible; compare with prior known-good settings and inspect errors/metrics/traces. Configuration changes can cause an application failure; they do not inherently leave it unaffected. |
| **Q3.8** | Identify the first failing time/version, compare code/configuration and other concurrent changes, narrow to the affected path, and use reproducible tests plus telemetry to confirm. Consider rollback only through the authorized incident process. Incident B captures this method. |
| **Q3.9, Q3.10, Q3.11** | Declare/track an incident based on user or business impact and the organization’s severity policy. Partial failure and severe latency are incidents too; characterize affected users/requests, failure proportion, duration and latency against agreed objectives. The transcript has no actual policy, SLO, or thresholds; owner must supply them. |
| **Q3.12** | Form testable hypotheses, collect time-aligned evidence, compare supporting and contradicting observations, update confidence, and record unknowns. Do not confuse correlation with causation. See all three incident entries. |
| **Q3.13–Q3.14** | Recovery may involve an approved rollback, configuration correction, traffic mitigation, or dependency recovery, selected by the incident owner based on evidence and risk. A rollback to a known-good version is one option, not an automatic action. Actual runbook and authority are unknown. |
| **Q3.15–Q3.16** | Track detection, triage, investigation, mitigation/recovery, verification, and closure with timestamps, owner, status, impact, decisions and handoffs. Escalate/handoff with a concise evidence summary and explicit next action. Lifecycle/tooling details remain to be reconciled with Artifacts 1 and 2. |
| **Q3.17** | Event records should capture timestamp, service/version, severity, event/error, relevant request/correlation identifier, and contextual fields needed for diagnosis while avoiding secrets and unnecessary personal data. Exact schema is not defined in this layer. |
| **Q3.18, Q3.19, Q3.20** | Metrics quantify counts/rates over time; logs explain individual events; traces connect a request across components. Logs alone do not establish frequency or full system behavior. All three are complementary. |
| **Q3.21, Q3.22, Q3.23, Q3.24, Q3.25** | Measure request duration/latency distributions, request volume and error rate, resource utilization/saturation (including CPU and memory), and background queue depth/age where applicable. Record baselines and dimensions. The transcript names some dashboard examples but gives no chosen metrics, thresholds, or data. |
| **Q3.26–Q3.27** | Keep release/version, deployment start/end, service/environment, code/configuration revision and rollout scope so changes can be compared with incident onset. Exact simultaneity is correlation only; require request-level or version-specific evidence and test alternatives. See deployment changes and hypothesis tests. |
| **Q3.28–Q3.29** | A metrics collection system should collect, timestamp, label, retain and expose numerical measurements for querying. A dashboard should show service health, errors, latency, traffic, resource use, trends and useful filters with clear time ranges. Product/tool choices are not made here. |
| **Q3.30** | Distributed request reconstruction requires consistent trace/context propagation and instrumentation across services. The transcript did not identify a standard; select one only after validating existing organizational conventions and compatibility. |
| **Q3.31–Q3.32** | Consume external error/operations data through a documented, authenticated interface or supported integration; normalize the needed fields behind an adapter so the investigation does not rely on vendor internals. Confirm actual API, permissions, rate limits, schemas, and outage behavior. The transcript proposes API integration, but no provider or contract was verified. |
| **Q3.33** | Before diagnosis, collect alert and impact, service/version/configuration context, time-aligned logs/metrics/traces, deployment and other changes, dependencies, and known-good comparisons. Gather only what is available; identify gaps. Covered individually in the three incident catalogs. |
| **Q3.34–Q3.35** | A deployment hypothesis strengthens when failures begin on the changed version/configuration, align with affected paths, and evidence matches the diff; contradicting logs/traces, unaffected new-version traffic, pre-existing failures, or an independent cause weaken it. Timing alone is insufficient. |
| **Q3.36** | If a monitoring provider becomes unavailable, record the outage and attempt authorized independent sources such as service logs, release history, repository diffs, or another telemetry source. Do not assume code inspection is sufficient; if evidence remains inadequate, state the limit and escalate. |
| **Q3.37** | Stop when evidence sources are exhausted or access/quality gaps prevent discrimination among causes; escalate with impact, observations, gaps, hypotheses and confidence. Uncertainty is preferable to a fabricated or overconfident diagnosis. |

## 6. Investigation and escalation record

For each incident, the incident owner should maintain a record with:

1. Incident identifier, service/environment, impact, severity and time window.
2. Observed facts with source, timestamp, version, query or reference, and relevant redactions.
3. Hypotheses with confidence and supporting **and** contradicting evidence.
4. Missing/unavailable evidence and attempted retrievals.
5. Decisions, owner, handoffs, mitigation authorization and outcome.
6. Recovery verification: user-visible behavior and relevant health/error/latency measurements return to the agreed normal range for an agreed observation period. The normal range and period must be set by the service owner; neither is specified in the transcript.

**Escalate rather than diagnose as fact** when evidence is exhausted, evidence conflicts materially, impact is high and time-sensitive, safe mitigation is unclear, required access is unavailable, or a decision requires an authorized human. Include what is known, what is not known, why the team stopped, and who owns the next step.

## 7. Inputs from Layers 1 and 2

The supplied earlier-layer transcripts add useful operating context. These are discussion outcomes, not approved Artifact 1 or Artifact 2 documents; confirm them with the team before treating them as binding requirements.

| Earlier-layer discussion | How it informs this catalog | Status / follow-up |
|---|---|---|
| Layer 1: inspect service logs and prior incident/history patterns; multiple causes may produce similar alerts. | Collect incident history and service-specific logs where available, then use them to generate hypotheses. Compare current evidence with prior cases instead of treating a matching symptom as proof. | Transcript-supported approach. Availability, coverage, and quality of history/logs remain unknown (PA-2, PA-3). |
| Layer 1: identify the service/component owner and use deployment/commit/PR history to narrow the responsible change. | Include service ownership and change provenance in context and deployment-change sections; route escalation to the accountable owner. | Ownership map and source records need validation (PA-2). A recent deployment is a lead, not a root-cause conclusion. |
| Layer 1: incident impact varies by feature, service, region, and dependency; alerts may be noisy. | Initial alert and context entries request affected user journey, scope, impact, and alert source/threshold. Do not assume every incident is a full outage. | Severity thresholds and service objectives were not decided; service owner must supply them. |
| Layer 1: automate repetitive collection/correlation and summaries; keep human judgment for consequential decisions, especially production deployment/approval. | The evidence catalog supports diagnosis and escalation. It does not authorize production changes; mitigation and rollback stay within the organization’s human approval process. | Transcript-supported safety boundary; confirm exact approval roles and runbooks in later artifacts. |
| Layer 2: the agent should have access to the relevant team’s service evidence; initial deployment may be team/service-specific. | Service context and evidence collection should be scoped to the affected team/service. Avoid assuming cross-team access or shared incident data. | Tenant boundaries, deployment model, and exact initial scope are unresolved (PA-5); reconcile with formal Artifact 2. |
| Layer 2: initial use of real incidents was favored if similar, while the discussion also recognizes teams’ sensitivity around logs and production data. | The catalog defines evidence needed but does not require ingestion of raw production data. Use only approved, minimized/sanitized evidence. | Unresolved conflict: production data versus sanitized/synthetic fixtures. Resolve privacy, authorization, and retention before use (PA-6). |

The Layer 3 transcript supports these additional tentative positions: inspect both client/UI and backend paths for a blank page; use HTTP status and server-side evidence to narrow errors; compare deployment/configuration/code changes; use multiple observability signals; and escalate rather than assert a root cause when evidence is insufficient. It mixes blue-green deployment with gradual traffic shifting, so this artifact deliberately does not select a rollout strategy.

Still open: concrete service topology, incident thresholds/SLOs, actual telemetry and its coverage, exact configuration/code diffs, approved rollback actions, observability standard, external provider/API contract, and any real-incident diagnosis. No Claude-versus-ChatGPT comparison or disagreement resolution is recorded in the supplied transcripts; do not mark that worksheet acceptance check complete without the missing comparison record.

## 8. Acceptance checklist

- [x] Required sections 3.1–3.10 are present for each of the three worksheet incidents.
- [x] Every Layer 3 question Q3.1–Q3.37 is addressed or explicitly identified as service-specific/open in the coverage table.
- [x] Unverified assumptions are marked provisional with an owner and validation condition.
- [x] Supporting and contradicting evidence are separated; scenario facts are not represented as observed production evidence.
- [ ] Reconcile this draft with the formal Artifacts 1 and 2 and record conflicts/decisions. Only their discussion transcripts were supplied; the data-use decision and scope boundaries remain open.
- [ ] Complete the Claude and ChatGPT comparison/disagreement log. It is not present in the supplied transcript.
- [ ] Team review, owner names, and date.
