# Adapting BRACE for your organization

BRACE is a starting point, not a finished security program. Adopt the common baseline first, learn how it works in your environment, and then extend it where your own risks and evidence justify more protection.

The goal is not to build the longest checklist. It is to make your agents measurably safer, while keeping the security process usable. BRACE's code, checklist, skills and framework content are Apache-2.0, so your organization can adapt them for its own needs.

## 1. Adopt the baseline and deploy

Start with one representative, bounded agent deployment rather than a company-wide policy redesign.

- Use BRACE Starter to put the basic protections in place, run the automated scanner, and apply the [sign-off checklist](CHECKLIST.md) to the deployment.
- Use the existing BRACE skills to support threat modeling, review, and evidence collection. Assign owners for the checks and retain a dated record of findings, gaps, and verification.
- Resolve the applicable prerequisites before exposing the agent to real data or systems. Start with limited access, monitored operation, tested stop and recovery procedures, and a person accountable for expansion.

Do not wait to develop a perfect organization-specific framework before adopting basic protections. Equally, do not treat a clean scanner result or starter check as authorization to deploy an agent. Follow the applicable BRACE release conditions and your organization's risk approval process; high-risk deployments need accountable human decisions.

**Output:** a tested, bounded baseline deployment, a versioned checklist record, and a named owner.

## 2. Measure the baseline

Make the current state observable before changing it. Choose a small set of metrics that matter to security, operations and business owners.

| Measure | Example baseline |
|---|---|
| Coverage | Applicable controls with verified evidence, out of all applicable controls |
| Gaps | Open gaps by severity, age and accountable owner |
| Detection | Proportion of controlled security test events detected |
| Response | Time to detect, contain and recover in controlled exercises |
| Operational cost | Review time, false positives, blocked legitimate work and maintenance effort |

Record which agent version, workload, environment, observation window and test cases each measure describes. Separate verified controls from controls that are merely documented or assumed. A lack of observed incidents is not evidence that risk has been eliminated.

**Output:** a dated baseline with metric definitions, comparable test cases and known limitations.

## 3. Survey your organization's security posture and risks

Talk to the people who own your agents, infrastructure, data, security operations, risk and business processes. Review existing security policies, risk registers, incident records, audit findings and deployment inventories.

For each agent or meaningful class of agents, capture:

- Its intended actions, autonomy, external dependencies and who can change its configuration.
- The data, identities, systems and business processes it can access or affect.
- The likely sources of failure or misuse, credible impact, existing protections, and gaps in those protections.
- Organization-specific obligations, approval boundaries, recovery objectives and residual risk owners.

Map these findings back to the five BRACE aspects: Build-time, Run-time, Agent, Configuration and Ecosystem. Distinguish shared organizational risks from ones needing a deployment-specific control. Prioritize by potential impact, likelihood and uncertainty, not by checklist length.

**Output:** a prioritized risk register, with each risk mapped to existing protections, missing evidence and a responsible owner.

## 4. Adapt BRACE and add defense in depth

Use the baseline as the common layer. Add or strengthen controls where the risk survey reveals a need, rather than rewriting every item for every team.

- Keep the original BRACE item IDs and upstream version traceable. Give local requirements their own stable IDs and identify which risks and BRACE controls they extend.
- Create focused checklists for relevant deployment classes, such as agents handling financial approvals, sensitive records or operational changes.
- Adapt review and verification skills to use local policies and evidence formats. Treat skill output as assistance, not as proof a control is enforced.
- Where risk calls for it, add independent layers of prevention, detection and recovery. Enforce important boundaries outside the model, assign clear ownership, and verify the layers independently.
- Version the local extensions and document their acceptance criteria, evidence, impact on existing gates and exceptions. Review upstream changes before merging them into the local baseline.

For example, an organization with sensitive customer records might add a local requirement for documented, role-specific data access approvals, independent audit review, and a tested revocation procedure. Its adapted review skill can check for the required evidence; the access control itself must remain an independently enforced protection.

**Output:** a risk-linked local checklist and skill set, verified layered controls, and a maintained record of deviations from upstream BRACE.

## 5. Measure the impact and iterate

Repeat the baseline measurements on comparable workloads, using the same metric definitions and controlled test cases. Compare each change to its intended risk reduction and its operational cost.

For added checklist items, ask whether they identify meaningful gaps earlier, lead to verified remediation, or duplicate existing checks. For adapted skills, measure actionable findings, missed findings against a reviewed reference set, unsupported findings, consistency and reviewer effort. For new protection layers, verify that they work independently and that response and recovery are effective.

Distinguish stronger detection from a worsening security posture: initially finding more gaps may be evidence that measurement improved. Record changes in agent capabilities or workload that make a before-and-after comparison incomplete. Do not attribute changes to a custom control without supporting evidence.

Keep, refine or retire each local extension based on its measured contribution and the residual risk it addresses. Revisit the risk survey whenever the agent's capabilities, environment, data or business impact materially change.

**Output:** a dated before-and-after record, decisions about which extensions to retain, and the next review date.

## Making the cycle repeatable

Use the [worked adoption example](ADOPTION-EXAMPLE.md) to see the five stages in practice. The [security measurement guide](SECURITY-MEASUREMENT.md) defines comparable metrics, the [local checklist template](LOCAL-CHECKLIST-TEMPLATE.md) provides a format for extensions, and the [source review](SOURCE-REVIEW.md) shows the guidance and incident evidence associated with each baseline item.

Use the five stages as a continuous improvement loop: deploy a verified baseline, measure, understand your own risks, harden selectively, and measure again. Start with one agent and a small number of useful extensions; scale the practices that demonstrate value.

The [verification guide](CHECKLIST-VERIFICATION.md) and [self-assessment](SELF-ASSESSMENT.md) provide starting points for collecting consistent evidence. Maintain your local version alongside upstream BRACE so that your organization benefits from improvements without losing its own risk context.

*Part of [BRACE](README.md), a security framework for autonomous AI agents. Apache-2.0.*
