# Measuring the impact of agent security

Measure security before and after changes to a deployment. The measurements should help a team decide whether a control works, where to invest next and how much operational effort the protection costs.

## Choose measurements tied to risks

| Metric | Calculation or definition | Evidence |
|---|---|---|
| Verified baseline coverage | Verified Pass items divided by applicable baseline items | Dated evidence record with approved N/A reasons |
| Open gaps | Count by severity, age and owner | Gap register and remediation records |
| Verified local coverage | Verified local Pass items divided by applicable local items | Versioned local checklist |
| Detection coverage | Controlled events detected divided by events presented | Reviewed exercise results and event records |
| Detection time | Time from event to detection, for detected events | Timestamped event and alert records |
| Containment and recovery time | Time from a defined start to verified containment or restoration | Exercise records with completion criteria |
| Legitimate work blocked | Incorrectly blocked legitimate requests divided by reviewed legitimate requests | Reviewed sample with request outcomes |
| Review effort | Median and range of reviewer minutes per change | Review records with consistent timing rules |

Use the applicable BRACE checklist and verification guide to define evidence for controls. Select metrics that address the deployment's risk and responsibilities. Report counts alongside percentages, and mark missing or unavailable evidence explicitly.

## Establish a measurement record

Record the agent and baseline versions, local extension version, workload, capabilities, environment and observation window. Define the population, sampling method, test inputs, expected results and metric calculation before collecting observations.

Use controlled, isolated exercises with synthetic data for risky cases. Record production observations separately. Avoid putting sensitive request contents into measurement reports.

Assign an owner and a review frequency to each metric. Specify what change would justify further investigation or an improvement decision.

## Evaluate adapted review skills

Use a reviewed reference set containing both relevant gaps and acceptable cases. Compare the original and adapted skill on the same cases and evidence, with consistent model and configuration.

| Metric | Definition |
|---|---|
| Gap detection | Reference gaps identified divided by reference gaps |
| Finding accuracy | Supported reported findings divided by all reported findings |
| Missed gaps | Reference gaps absent from the output |
| Reviewer effort | Time spent checking, correcting and acting on findings |
| Repeatability | Variation across repeated reviews under the same conditions |

Retain example judgments and resolve ambiguous reference labels before drawing conclusions. Report the sample size and separate evidence-backed findings from unsupported assertions. Use independent verification for the controls themselves.

## Compare and decide

Keep the baseline and follow-up populations comparable. Document changes in workload, scope or instrumentation, including cases in which detection improves and reported incident counts rise. Compare detection time with coverage, because the detected cases may differ.

Record before and after values, the expected outcome, the cost of the change, limits of the comparison and the decision to retain, refine or retire it. A controlled comparison can strengthen causal evidence. Observational results alone may reflect several concurrent changes.

Repeat this process when the agent, data, environment or local controls change. Review the results with accountable security and business owners.

*Part of BRACE. Apache-2.0.*
