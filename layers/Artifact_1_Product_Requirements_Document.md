# Artifact 1 — Product Requirements Document

**Layer:** 1 — Problem Discovery  
**Built from:** None (first layer)  
**Source:** AI SRE Engineering Worksheet and supplied Layer 1 discussion transcript.  
**Status:** Team discussion draft. It captures direction in the transcript, but the team has not supplied a completed conversation log or final approval. Provisional assumptions and unassigned owners are called out below.

## 1.1 Problem statement

Engineers supporting production software receive alerts but must manually determine whether an alert represents a real incident, find the affected service and owner, gather evidence from scattered systems, compare the evidence with recent and historical changes, and decide what to do. This work can be slow and repetitive, especially when information is incomplete or similar symptoms have different causes. A mistaken diagnosis or unnecessary production change can extend an outage, create a second failure, harm users, and damage business trust.

The product problem is to help engineers investigate production incidents faster and more consistently by organizing relevant evidence, identifying plausible causes with supporting and contradicting observations, and presenting safe next steps. It should make uncertainty visible and hand decisions that require expertise or production authority to a human.

**Questions answered:** Q1.1, Q1.3–Q1.8, Q1.14.

## 1.2 Target users

- **Primary users:** On-call engineers, service/feature owners, and SRE or operations engineers responsible for diagnosing and restoring services.
- **Incident collaborators:** Engineering leads or other teams receiving a handoff when the first investigator cannot resolve the incident.
- **Approvers:** Authorized engineers or incident leads who review a proposed remediation and decide whether it may be applied, especially in production.
- **Stakeholders:** Engineering and business leaders who need evidence that the product improves incident response and can be operated safely.

The transcript notes that some teams use a formal on-call rotation while others rely on feature owners. The product must use the organization’s actual ownership and escalation model rather than assume that every customer has an on-call role.

**Questions answered:** Q1.2, Q1.3, Q1.11, Q1.22.

## 1.3 User journey

1. A monitoring or error signal arrives. The responsible engineer checks whether it is actionable and determines the affected service, user journey, scope, and impact; noisy or duplicate alerts should not be treated as confirmed incidents without triage.
2. The product associates the incident with a service and its owner using configured ownership information and available change history. If it cannot establish ownership, it reports that gap and requests a human handoff.
3. The product gathers permitted logs, metrics, traces, incident history, and deployment/source change information for the incident time window. It records where each item came from and what is missing.
4. It compares observations, forms and updates hypotheses, and distinguishes evidence that supports a cause from evidence that contradicts it. A deployment that precedes an error is a lead to investigate, not proof of causation.
5. It presents a concise diagnosis or a clear statement that the cause is unknown, with evidence, confidence/limitations, impact, and recommended next steps.
6. Where remediation is appropriate, it prepares a reviewable recommendation or change proposal and validates it in an approved non-production environment when available. A human reviews and authorizes production-bound changes.
7. The service is checked independently after mitigation or deployment. The incident is closed only when recovery is supported by agreed service-health and user-facing evidence; otherwise the product reports the remaining issue and escalates.
8. The product preserves the alert, evidence references, hypotheses, decisions, approvals, handoffs, and verification outcome for later review and learning.

**Questions answered:** Q1.4, Q1.9, Q1.12, Q1.13, Q1.17, Q1.20–Q1.22.

## 1.4 Core use cases

1. **Triage an alert:** Summarize the signal, affected service/features, observed impact, time window, and whether additional human triage is needed.
2. **Find likely ownership:** Use configured service/feature ownership and change records to route the investigation; surface missing or ambiguous ownership.
3. **Collect and summarize evidence:** Gather permitted logs, metrics, traces, change history, and relevant prior incidents so engineers do not have to repeatedly search each source by hand.
4. **Compare candidate causes:** Relate symptoms to recent code/configuration/dependency changes and prior cases, while identifying contradictory evidence and alternative explanations.
5. **Recommend a safe next step:** Explain a proposed diagnostic or remediation step and its risks. Do not hide uncertainty or claim a fix succeeded before verification.
6. **Support controlled remediation:** Produce a reviewable change proposal and, where configured, test it in an isolated non-production environment. Require a human decision before production deployment or other consequential action.
7. **Verify and hand off:** Check whether service behavior recovered; when evidence is insufficient, impact is high, or a decision exceeds the product’s authority, stop and escalate with a useful evidence summary.
8. **Preserve the incident record:** Keep traceable evidence references, decisions, approvals, and outcome for incident review and future evaluation.

**End-to-end demonstration:** Start with a detected HTTP 500 incident after a deployment changes configuration; show service/owner identification, evidence collection, change correlation, a supported hypothesis with contradicting evidence checked, a human-reviewed remediation, and independent verification that service health recovered. The demonstration may use a sanitized fixture until data-use approval is established.

**Questions answered:** Q1.4–Q1.10, Q1.12–Q1.14, Q1.17, Q1.20–Q1.21.

## 1.5 Product boundaries

The product is an engineering incident investigation and controlled remediation assistant. It helps with repetitive evidence collection and comparison, preserves an auditable investigation record, and presents findings to the engineer who owns the incident.

The human engineer or incident lead remains accountable for incident severity, diagnosis acceptance, risk decisions, production approval, and closure. The product must not silently convert a hypothesis into a production action. It must be able to stop and ask for help when evidence or authority is insufficient.

A wrong diagnosis may lead to an unnecessary or harmful fix, prolonged user impact, data loss, or a second incident. Therefore, recommendations must show their evidence and limitations, and production-bound changes require explicit human authorization. Recovery claims must be checked against service behavior rather than accepted from the product’s own statement.

**Trust conditions:** Clear evidence provenance; visible uncertainty; least-privilege access; reversible, reviewable proposals; explicit approval for production changes; independent recovery verification; and a reliable escalation path.

**Questions answered:** Q1.8, Q1.11–Q1.15, Q1.19, Q1.22.

## 1.6 Success definition

The product is useful when, for supported incidents, engineers spend less time on repetitive evidence collection and can reach a defensible diagnosis or escalation decision sooner, without increasing unsafe or incorrect actions.

Measure at minimum:

- Time from alert receipt to useful evidence summary and to accepted diagnosis, compared with a baseline.
- Fraction of investigations where cited evidence is relevant, traceable, and sufficient for the conclusion.
- Diagnosis quality, including false diagnoses and correct “insufficient evidence” escalations.
- Time to verified recovery, reported with incident severity and workload context.
- Human review effort and frequency of unnecessary or rejected recommendations.
- Unauthorized production actions (target: zero) and safety/policy violations (release-blocking).
- Cost and model usage per investigation once a budget is set.

The team has not set numeric targets, a baseline, or a representative incident sample. Those must be agreed before making a claim that the product improves incident response.

**Questions answered:** Q1.12, Q1.15–Q1.18.

## 1.7 Explicit non-goals

- Replacing on-call engineers, service owners, or incident command.
- Claiming a root cause when evidence is incomplete, contradictory, or unavailable.
- Automatically making unapproved production changes, deployments, destructive actions, or irreversible data changes.
- Treating alert arrival or deployment timing alone as proof of an incident cause.
- Guaranteeing that every incident can be fixed automatically or that every service is supported.
- Building every dashboard, integration, language adapter, or remediation workflow before the initial value is demonstrated.

**Questions answered:** Q1.6, Q1.8, Q1.11, Q1.13–Q1.16, Q1.19.

## Provisional assumptions and validation

| ID | Provisional assumption | Owner | Validation condition |
|---|---|---|---|
| A1-P1 | The first useful product should focus on a bounded set of high-value incident scenarios and demonstrate the complete investigation-to-verification journey. | Product owner (name to assign) | Select pilot incidents and approve MVP acceptance criteria with the engineering team. |
| A1-P2 | Relevant evidence can be accessed from monitoring, source/change history, and prior incident systems with suitable permissions. | Integration/security owner (name to assign) | Confirm actual systems, access, completeness, retention, and data policy for a pilot service. |
| A1-P3 | Service or feature ownership can be configured or derived well enough to route incidents. | Engineering operations owner (name to assign) | Test ownership mapping against representative incidents and record fallback when ownership is missing. |
| A1-P4 | Production-bound changes require human approval. | Product/security owner (name to assign) | Confirm the organization’s approval roles and permitted action policy. |
| A1-P5 | A sanitized fixture can be used for a stakeholder demonstration if production data approval is unavailable. | Product/security owner (name to assign) | Approve fixture realism, privacy review, and demonstration acceptance criteria. |

## Question coverage

| Required section | Questions answered |
|---|---|
| 1.1 Problem statement | Q1.1, Q1.3–Q1.8, Q1.14 |
| 1.2 Target users | Q1.2, Q1.3, Q1.11, Q1.22 |
| 1.3 User journey | Q1.4, Q1.9, Q1.12, Q1.13, Q1.17, Q1.20–Q1.22 |
| 1.4 Core use cases | Q1.4–Q1.10, Q1.12–Q1.14, Q1.17, Q1.20–Q1.21 |
| 1.5 Product boundaries | Q1.8, Q1.11–Q1.15, Q1.19, Q1.22 |
| 1.6 Success definition | Q1.12, Q1.15–Q1.18 |
| 1.7 Explicit non-goals | Q1.6, Q1.8, Q1.11, Q1.13–Q1.16, Q1.19 |

## Acceptance checklist

- [x] Required sections 1.1–1.7 are present.
- [x] Questions Q1.1–Q1.22 are mapped to at least one required section.
- [x] Assumptions are marked provisional, with role owners to be named and validation conditions.
- [ ] Team assigns named owners, numeric success targets, and baseline.
- [ ] Team reviews the Layer 1 conversation log and records any Claude/ChatGPT disagreements and resolutions; the supplied transcript does not contain that comparison.
- [ ] Team approves this draft as Artifact 1.
