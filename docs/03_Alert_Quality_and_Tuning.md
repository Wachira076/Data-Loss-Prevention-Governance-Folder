# 3. Alert quality as evidence for tuning decisions

*Fictional company, dummy data. Tags: [MS] documented, [Mine] my design, [Check] verify.*

## Why this matters to Insider Trust
Every DLP alert is about a colleague. A noisy rule teaches people to click through warnings and teaches analysts to ignore alerts, which is how real incidents are missed. Alert quality is therefore both a security measure and a trust measure. The governance question is never "how many alerts?" It is "is this rule still worth the attention it creates, and what should change?"

## 1. Four outcomes, not two
| Outcome | Meaning | What it should lead to |
|---|---|---|
| True positive | Real sensitive data, real breach of policy | Remediate, escalate if criteria are met |
| Benign true positive | Real sensitive data, legitimate activity | Consider an exception, a different tier, or user guidance. The detection is right. |
| False positive | The content is not sensitive or not in scope | Fix detection or scope |
| Not reviewed | No one looked | Keep it in the numbers so backlog is visible |

**[Mine]** Benign true positives are the most useful category. Treating them as false positives leads to weakening a correct detection. Treating them as true positives hides the fact that the rule is annoying people who did nothing wrong. The tools carry a True or False Positive classification at incident level **[Check]**, so the finer outcome is recorded by the analyst.

## 2. Metrics and the decision each one triggers
| Metric | Definition | Triggers |
|---|---|---|
| False-positive rate | False positives divided by **reviewed** alerts | Above the ceiling (10 percent, my example) with enough reviewed alerts: open a tuning review |
| Reviewed | Alerts minus Not reviewed | Low review coverage means the rate is unreliable: fix triage capacity first |
| Override rate | Overrides divided by events where an override was possible | Above 50 percent (my example): the tier or the detection is wrong, or there is an approved process missing an exception. Read the justification text. |
| Most common false-positive cause | The cause value that appears most often | Points to the fix: detection, exception, labelling, test data |
| Minimum reviewed | Reviewed alerts needed to judge (8 in my example) | Below it, say "too few to judge" instead of acting on noise |

Why divide by reviewed: if only half of alerts are reviewed, counting unreviewed ones as true positives or false positives biases the rate in an unknown direction.

## 3. Reading the workbook (Alert Quality tab)
The table judges each rule on one assessment window (November 2026) so a rule that was fixed is not blamed for older alerts. The trend table shows history.

| Rule | Nov result | Reading |
|---|---|---|
| DLP-002 (customer PII email, Warn) | 18 percent false positives, 58 percent override rate | Both ceilings exceeded. Its review is also overdue. Warn users are mostly proceeding, which may mean the warning does not stop real risk or the recipients are legitimate. The clone (Block with override) must be retested before anyone trusts it. |
| DLP-005 (AI uploads, pilot) | 46 percent false positives, mostly test data | Not ready to enforce. Exclude known test sources or refine detection before leaving the pilot. |
| DLP-001 (payment cards) | 7 reviewed: too few to judge | Sep 56 percent, Oct 25 percent, Nov 14 percent: the improvement follows the 6 Oct detection change. |
| DLP-004, DLP-003, DLP-006, DLP-007 | Too few reviewed | Say so. Do not make decisions on 3 alerts. |

## 4. What I would not report
- **Raw alert volume as a success measure.** More alerts can mean a worse rule.
- **"Coverage" as a percentage of data protected** without a data inventory. My monthly view counts rules, not data.
- **Simulation results as if they were enforcement results.** **[MS]** Simulation changes the action that is applied, so users never experienced the block.
- **Activity explorer as complete.** **[Check]** Microsoft's own description lists limitations on data completeness. Do not quote precise totals from it without checking.

## 5. Override justifications are data
**[MS]** Rules can allow users to override with a business justification. I treat the justification text as the best qualitative source about a rule: 7 of 10 alerts overridden, with justifications describing approved vendor handovers, means an exception is missing (DLP-004, Sep 2026). A blank or nonsensical justification is an escalation criterion.

## 6. How a number becomes a decision
1. Metric crosses a ceiling with enough reviewed alerts.
2. Analyst finds the common cause and proposes the change type (detection, scope, exception, tier).
3. The decider from the decision-rights table approves.
4. Change Log entry, revalidation, then re-measure next month.

## Questions I would ask SAP
1. What share of DLP alerts is actually reviewed, and by whom?
2. Is there a benign-true-positive concept in your triage, or is everything true or false?
3. Which metric does leadership ask for today, and is it the one that drives decisions?
4. Are override justifications reviewed, and by whom?

## Sources
- Data Loss Prevention policy reference (simulation and applied actions): https://learn.microsoft.com/en-us/purview/dlp-policy-reference
- Application card, Microsoft Purview Data Security Posture Management (activity explorer limitations): https://learn.microsoft.com/en-us/purview/data-security-posture-management-application-card
