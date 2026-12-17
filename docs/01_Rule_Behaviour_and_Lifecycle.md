# 1. How rules behave and how to change them safely

*Fictional company, illustrative numbers. Tags: [MS] documented by Microsoft, [Mine] my governance choice, [Check] verify in a tenant.*

## Why a governance analyst needs this
You cannot govern a rule you cannot predict. Almost every governance failure traces to a misunderstanding of how rules evaluate, what simulation really does, or what a change affects. This document covers the behaviours I would want to be able to explain at a whiteboard.

## 1. Policy states and the documented deployment order
**[MS]** A policy has four states: *Keep it off*, *Run the policy in simulation mode*, *Run the policy in simulation mode with policy tips*, and *Turn it on*. Microsoft's recommended order is: create it off and hold a final stakeholder review, run it in simulation, tune on the behaviour data, move to simulation with policy tips for a pilot group, gather user feedback and alert data, then turn it on. It says to take an incremental approach "starting from the least impactful DLP simulation mode through full enforcement".

**[MS]** In simulation, any action can be configured with no user impact, and the admin still sees alerts. With policy tips shown, users can receive tips and alerts, still without impact from the configured actions.

**[MS]** You can change a policy's state and its actions at any time, not only at creation.

**Why this matters:** a rule can go from off to enforced in one click. The deployment order is therefore a governance control, not a technical limit. My gates in section 4 exist to make that one click a decision with an approver.

## 2. Evaluation: priority, "most restrictive", and stop-processing
**[MS]** For Exchange, SharePoint and OneDrive, each rule gets a priority in the order it was created: the first created has first priority. Rules are processed in priority order. "If content matches multiple rules, the first rule evaluated that has the *most* restrictive action is enforced." Matches for the other rules are still recorded in audit logs and DLP reports, even though only the most restrictive rule is applied.

**[MS]** Rules have additional options that define evaluation priority and can stop further rule and policy processing.

**[MS]** For endpoint DLP, when an item matches several policies with identical actions, the highest-priority policy's actions apply, and enforce-mode policies are applied in preference to simulation-mode policies. Endpoint DLP applies the aggregate of the most restrictive actions.

**[MS]** Simulation changes the applied action in the endpoint reference: with policy tips off, Block and Block with override become Audit. With policy tips on, Block and Block with override both become Block with override.

**What I take from this**
- *Order is not the same as strictness.* Because the most restrictive action wins, a Warn rule above a Block rule does not neutralise the Block rule. Priority decides which rule's other settings apply when actions tie, and it matters when processing can stop.
- *Stop-processing is the dangerous setting.* **[Check]** If a rule stops further processing on match, a broad rule at high priority can prevent stricter rules below it from being evaluated at all. I treat every use of it as an exception to be recorded and checked. In the workbook, DLP-003 has it on, with a dated "masking check" in its notes, and the Governance Health tab counts active rules that use it.
- *Simulation numbers are not enforcement numbers.* Alerts in simulation show what would match, not what users would have experienced after an override. Do not promise a block rate from a simulation.

## 3. Edit or clone
**[Mine, consistent with Learn path guidance]**

| Situation | Action | Why |
|---|---|---|
| Tuning within the same intent (threshold, confidence, notification wording) | Edit in place | Intent unchanged, history stays in one rule |
| Intent or enforcement tier changes materially | Clone, run the clone in simulation, keep the original live, retire the original afterwards | Never gamble the live control while testing a stricter one |
| Exception needed | Edit with an expiry date | Exceptions are scoped holes, and holes need an owner and an end date |

Example in the workbook: DLP-002 is live at Warn. A clone (v2, Block with override) has been created and is waiting for revalidation. Version 1 keeps running.

## 4. Governance gates on top of Microsoft's order
**[Mine]** The Microsoft sequence says what is technically safe. These gates say who must agree.

| Stage | Exit gate | Approver |
|---|---|---|
| Request | Business owner named, data and risk stated | DLP Governance Analyst accepts |
| Design | Purpose, detection, scope, action, exceptions and priority written in the Baseline | Head of Privacy |
| Simulation | Matches reviewed and sampled; false-positive rate understood | Rule owner and analyst |
| Pilot (simulation with tips) | Pilot feedback reviewed; supporting text ready | Approver in the Baseline |
| Turn it on | Change Log entry with approval reference | Approver |
| Review (every 90 or 180 days) | Owner still exists, exceptions valid, alert quality acceptable | Rule owner, analyst |
| Retire | No matches for an agreed period (60 days in my example), owners confirmed, replacement noted | Head of Privacy |

A pilot that never ends is its own failure. The workbook flags any rule in simulation longer than a set limit (30 days is my example, since Microsoft gives no fixed length). DLP-005 has been in simulation with tips since 5 Oct 2026 and shows as flagged.

## 5. Revalidation: what must be retested
**[Mine, based on the Learn path]** Revalidate after changes to detection, scope, action or priority, because these change what is caught, where, or what happens. Threshold wording, notification recipients and descriptions do not need revalidation. I also require revalidation for clone and exception, because both change coverage. The Change Log decides this by formula from the Lists tab, and shows "Pending" until a date is entered. At the as-of date two changes are pending: the reconciliation-site exception on DLP-001, and the v2 clone of DLP-002.

## 6. One rule through its life: DLP-001 (payment cards)
| Date | Event | What it teaches |
|---|---|---|
| 4 May 2026 | Created in simulation across four locations | Scope broad to gather data |
| 18 May 2026 | Simulation with policy tips, Finance pilot group | Pilot before everyone |
| 15 Jun 2026 | Turned on, Block with override | Override gives a business exit and creates evidence |
| Sep 2026 | 5 of 9 reviewed alerts are supplier price lists (56 percent false positives) | Quarterly review found a detection problem |
| 6 Oct 2026 | Confidence raised, unique-match threshold of 5 added; retested 9 Oct | A detection change, so revalidate |
| Oct 2026 | False positives 25 percent (all in the first five days, before the fix took effect on 6 Oct) | Measure after the change |
| 10 Nov 2026 | Exception for the reconciliation site | The remaining false positives came from one site: use an exception, not a weaker detection |
| Nov 2026 | 1 false positive in 7 (14 percent), before the exception | Small sample, so too few reviewed to judge |
| Now | The exception is not yet revalidated | Governance Health flags it |

The lesson: fix detection first, then scope the residual, document both, and retest each. Do not widen an exception to hide a detection problem.

## 7. Exceptions
**[Mine]** Every exception has an approver and an end or review date. The Exceptions tab turns that into Expired, Expiring soon or Active by formula. At the as-of date, EXC-003 (payroll provider guest accounts) expired on 30 Nov and EXC-004 (vendor handover share) expires on 31 Dec. An expired exception is either renewed with an approval or removed, and either way it is a visible decision.

## Questions I would ask SAP
1. How are rule priorities and stop-processing settings reviewed today?
2. Is there a standard length for simulation and pilot stages?
3. Who approves a move to Block, and where is that approval recorded?

## Sources
- Create and deploy a data loss prevention policy: https://learn.microsoft.com/en-us/purview/dlp-create-deploy-policy
- Data Loss Prevention policy reference: https://learn.microsoft.com/en-us/purview/dlp-policy-reference
- Get started with data loss prevention simulation mode: https://learn.microsoft.com/en-us/purview/dlp-simulation-mode-get-started
