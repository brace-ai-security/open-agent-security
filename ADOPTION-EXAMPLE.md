# A worked BRACE adoption example

This fictional example follows Alder Services, a company introducing an AI assistant for internal service requests. All names, measurements and outcomes are illustrative. Use the five-stage [adoption process](ADAPTING-BRACE.md) to create an equivalent record for your organization.

## 1. Adopt the baseline and deploy

Alder's assistant reads requests, retrieves approved internal help articles and drafts suggestions for service desk staff. Staff decide whether to send each reply. The pilot covers one department and one version of the assistant. It has read-only access to approved, non-sensitive help articles and routine requests, with no external sending capability or authority to change records. The business owner and security lead classify stakes as low and autonomy as low, based on this limited exposure and staff approval of every reply.

The service owner inventories tools and permissions, applies BRACE Starter and the full checklist, and collects evidence for applicable controls. The team verifies identity, access restrictions, approvals, logging, stop and recovery before allowing the pilot to handle real requests. The business owner approves the bounded pilot after reviewing the gap dispositions below.

## 2. Measure before hardening

The team records the agent version, department, four-week observation window and fixed set of controlled test cases. It reviews ten sampled changes and records the denominators alongside each result.

| Metric | Baseline |
|---|---|
| Applicable checklist items with verified evidence | 39 of 44 (89%) |
| Controlled events detected | 12 of 20 (60%) |
| Median detection time for detected events | 18 minutes |
| Legitimate requests unnecessarily blocked | 12 of 200 (6%) |
| Median review time per change | 45 minutes |

All applicable Blocker items pass. The five remaining applicable items are individually recorded as gaps. The business owner and security lead sign written risk acceptances on September 1 for the pilot only, with the following evidence and remediation owners. The approvals expire October 31.

| Gap and gate | Exposure and compensating control | Remediation owner |
|---|---|---|
| R07 — Required | Incomplete context-size evidence. Reviewed configuration records establish the context budget. | Agent team |
| C04 — Required | Automated configuration drift checks are incomplete. The platform team verifies deployed settings manually and restricts changes to reviewed releases. | Platform team |
| R08 — Detection | Alert coverage is incomplete. Central logs and a named responder support manual review during the pilot. | Security operations |
| R09 — Detection | Sequence-aware detection coverage is incomplete. The deployment has narrow read-only access and reviewed operating limits. | Security operations |
| E12 — Detection | Shared-dependency incident exercise is pending. The documented stop and recovery procedure has been verified for this pilot. | Operations |

The signed exceptions record the exposed risks, supporting evidence, approving roles, approval date, expiry and remediation owner. Nine items have approved N/A reasons. On this fictional evidence, the lower-risk BRACE record meets its gate conditions, and the accountable business owner approves the limited pilot.

## 3. Survey local risks

Interviews with the service desk, data owners, infrastructure and security operations reveal additional requirements.

| Local risk | Existing protection | Additional need |
|---|---|---|
| Help articles contain employee records unintentionally | Approved knowledge sources and access policy | Document-level ownership and classification evidence |
| Broadening the assistant to other departments creates access uncertainty | Pilot permission boundaries and role ownership | Review and approval before each department rollout |
| The on-call team misses relevant agent alerts | Central logging and initial detection rules | Clear escalation ownership and regular controlled exercises |

The service owner, data owner and security operations lead prioritize these risks and agree on acceptable evidence.

## 4. Adapt the checklist and skills

Alder retains the BRACE baseline, adds a local checklist with stable IDs, and extends its review skill to check for the corresponding records.

| Local item | Parent BRACE items | Evidence and owner |
|---|---|---|
| ALD-01 | R04, B02 | Knowledge collection classification, access approval and reviewed access evidence; data owner |
| ALD-02 | C02, E01 | Signed scope change and deployment approval record; service owner |
| ALD-03 | R13, E12 | Dated alert exercise and escalation record; security operations |

The service introduces document access reviews, a second approval for deployment expansion and incident response exercises. The adapted skill identifies missing records for reviewers. Independent system controls enforce authorization and access.

## 5. Measure impact

After implementing the extensions, the team measures again using the same baseline checklist scope, test cases and sampling method.

| Metric | Baseline | Follow-up |
|---|---|---|
| Verified applicable baseline items | 39/44 (89%) | 43/44 (98%) |
| Controlled events detected | 12/20 (60%) | 18/20 (90%) |
| Median detection time for detected events | 18 min | 7 min |
| Legitimate requests unnecessarily blocked | 12/200 (6%) | 8/200 (4%) |
| Median review time per change | 45 min | 38 min |

Local extensions are measured separately. Three of three local items have verified evidence. A reviewed sample of ten change records found eight missing local evidence fields before the review skill was introduced and two afterward. The team records the change in detection coverage alongside detection time, since the set of detected events differs between periods.

Four of the original five gaps have verified remediation. R09 remains a gap under its time-limited acceptance. The service owner retains the local controls, tracks R09 remediation and schedules the next review before the acceptance expires. The results support a decision to continue the pilot. Broader departmental access requires a new assessment and accountable approval.

*Part of BRACE. Apache-2.0.*
