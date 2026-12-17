# 2. Decision rights: governance vs operations, and where tools meet

*Fictional company. Tags: [MS] documented, [Mine] my design, [Check] verify in a tenant or with SAP.*

## Why decision rights come first
The role sits between teams that each own a piece: the people who run the platforms, the people who triage alerts, the business that owns the data, and Privacy and Legal who set limits. A rule can be technically perfect and still fail because nobody was entitled to say "yes, make it block" or "no, remove that exception". My view of the role: it owns the **record of decisions** and makes sure each decision was made by the right person with the right evidence. It does not own the platform configuration.

## 1. Who decides what
**D** decides, **R** does the work, **C** consulted, **I** informed. [Mine]

| Decision | Business rule owner | DLP Governance Analyst | Platform operations (CPIT) | SOC / triage | Privacy | Legal | Head of Insider Trust |
|---|---|---|---|---|---|---|---|
| A new rule is worth having | C | R (assesses, drafts) | C | I | C | C | D |
| Detection logic and thresholds | C | R | R (builds) | C | I | I | D (approves intent) |
| Move a rule from pilot to Turn it on | C | R (checks gates) | R (deploys) | I | D (default approver) | C | I |
| Move a rule to Block | D (accepts business impact) | R | R | I | D | C | D |
| Grant an exception | R (requests) | R (assesses, records) | R (configures) | I | D | C if legal data | I |
| Renew an expired exception | R | R | R | I | D | I | I |
| Close an alert as false positive | I | I | I | D | I | I | I |
| Escalate an alert to an incident | I | C | I | D | C | C | I |
| Tune a rule after review | C | R | R | C | I | I | D |
| Retire a rule | C | R | R | I | D | I | I |
| Accept a gap as residual risk | C | R (documents) | C | I | C | C | D |

Two things this table encodes: first-line triage is the SOC's call, not the analyst's, and the analyst is rarely the decider. The analyst makes sure the right decider has the evidence and the record is kept.

## 2. The tools and the seams between them
The posting names Purview, a CASB, Orca and Defender. I describe each by what question it answers.

| Tool | Question it answers | Notes |
|---|---|---|
| **Purview DLP** | What sensitive content or activity matched which rule, and what action was taken? | **[MS]** Policies across Microsoft 365, endpoint devices and non-Microsoft connected apps (the last is listed as preview). |
| **Purview Insider Risk Management** | Is a person's pattern of behaviour over time risky? | **[MS]** A different solution that correlates signals. See document 4. |
| **Defender XDR** | Is this alert part of something bigger, and who owns the incident? | **[Check]** Taken from the Learn path summary. Confirm how DLP alerts reach incidents in your licence. |
| **CASB (Microsoft Defender for Cloud Apps)** | Which cloud apps are in use and what can be controlled in them? | **[MS]** Its DLP file policies are being retired: 6 Jan 2027 (SharePoint, OneDrive) and 30 Apr 2027 (non-Microsoft workloads), with advice to migrate to Purview. |
| **Orca** | Where is the cloud posture weak (misconfiguration, exposed workloads)? | **[Check]** My understanding of a cloud security platform. The Learn path does not cover it. I have not used it. |
| **Power Platform DLP** | Which connectors can be combined in apps and flows? | **[MS via Learn path]** Governs connectors, not file content. |

### Boundary rules I would defend
1. **File-content DLP lives in Purview.** The retirement of Defender file policies makes this a dated decision, not a preference. A rule that used one needs a migration plan before the date. In the workbook: DLP-006 is the Purview replacement for a retiring file policy.
2. **Behaviour over time is Insider Risk Management, not a DLP rule.** Do not try to detect "a pattern" with a single rule.
3. **Orca findings are posture, not content matches.** An exposed storage bucket becomes a request to the cloud team. It becomes a DLP rule only if the same data also lives in Microsoft 365 or a connected app. **[Check]**
4. **Power Platform classification is not DLP for files.** Record it in the register because it is a control the same owners care about, but do not compare its numbers with Purview's.
5. **The tool that raised the alert is not the tool that owns the incident.** The analyst reads outcomes to tune rules and does not close incidents.

## 3. Governance and operations: where they split
**[Mine, to be confirmed with SAP]** The posting describes governance coordinating with the platform team, so I would expect:

| Governance (Insider Trust / analyst) | Operations (platform team) |
|---|---|
| Purpose, scope and risk of each rule | Configuration in the tool |
| Approvals, exceptions, lifecycle record | Deploying and rolling back |
| Review cadence, ownership, retirement | Platform health, onboarding of devices |
| Reporting, audit evidence | Alert pipeline, integrations |
| Gap and residual-risk register | Technical fixes for gaps |

The most useful question I can ask SAP is where exactly this line sits today, because the answer determines how much of the workbook is mine to maintain and how much I would read from their systems.

## 4. Audit evidence follows from decision rights
If every decision has a named decider, a date and an approval reference, an audit question such as "who approved enabling blocking on this rule and when?" is a lookup, not an investigation. The Change Log holds that evidence, with the approval reference on every row. Rejected changes are recorded too (DLP-007: marketing asked to loosen the connector policy and was refused, with the reason).

## Questions I would ask SAP
1. Which decisions in this table are already formalised, and which are habit?
2. Who has authority to approve an exception to a Block rule, and who reviews expired ones?
3. How are alerts handed between triage and the governance function?
4. How do you keep the rule baseline aligned with what the platform team actually has configured?

## Sources
- Learn about data loss prevention: https://learn.microsoft.com/en-us/purview/dlp-learn-about-dlp
- File policies in Microsoft Defender for Cloud Apps (retirement notice): https://learn.microsoft.com/en-us/defender-cloud-apps/data-protection-policies
- Share Insider Risk Management data with other solutions: https://learn.microsoft.com/en-us/purview/insider-risk-management-settings-share-data
