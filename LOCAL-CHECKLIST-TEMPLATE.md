# Template for organization-specific BRACE checks

Use this template to extend a versioned BRACE baseline with requirements tied to your organization's risk register, policies and deployment classes. Keep upstream item IDs traceable and give local requirements their own stable IDs.

## Local checklist header

| Field | Fill in |
|---|---|
| Organization and deployment class | |
| Baseline BRACE version | |
| Local checklist version and date | |
| Scope and risk register reference | |
| Checklist owner and approver | |
| Next review date | |

Use the same evidence statuses as the baseline: Pass, Gap and N/A with a reviewed rationale. Specify the local decision policy and who can accept residual risk. Follow the applicable baseline requirements and record findings for high-risk deployments for accountable human decisions.

## Repeat for each local requirement

| Field | Fill in |
|---|---|
| Local item ID and title | |
| Scope and applicability | |
| Risk or policy reference | |
| Related BRACE item IDs | |
| Requirement | |
| Expected result and verification method | |
| Evidence to retain | |
| Owner and reviewer | |
| Status and evidence reference | |
| Gap, residual exposure and remediation owner | |
| Review date and exception reference if applicable | |

Write one observable requirement per item. Specify a protective outcome, how it is verified, the evidence that establishes it and who is responsible. Make an explicit decision about applicability and record the rationale for exceptions.

## Example completed item

| Field | Example |
|---|---|
| Local item ID and title | ORG-001 — Knowledge collection ownership |
| Scope and applicability | All agents retrieving internal help articles |
| Risk or policy reference | RISK-12, internal data handling policy |
| Related BRACE item IDs | R04, B02 |
| Requirement | Each approved knowledge collection has an accountable data owner and documented access approval |
| Expected result and verification method | Review the complete collection inventory against the approved owner and access records |
| Evidence to retain | Dated inventory, approval records, reviewer result |
| Owner and reviewer | Data owner, security reviewer |
| Status and evidence reference | Gap, one approval record incomplete |
| Gap and remediation owner | Data owner to complete and re-review approval |
| Review date | Before next scope expansion |

## Maintain the extensions

Review changes to the upstream baseline, update local item mappings and retain their revision history. When adapting review skills, instruct them to report evidence against the local IDs and baseline IDs. Record and verify results in the appropriate checklist.

Track local coverage, gaps found, remediation, reviewer effort and operational cost. Review each item periodically against its risk and observed contribution.

*Part of BRACE. Apache-2.0.*
