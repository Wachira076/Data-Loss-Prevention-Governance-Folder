# 4. Insider risk, privacy and proportionality

*Fictional company. Tags: [MS] documented, [Mine] my design, [Check] verify with Privacy, Legal or in a tenant. This is not legal advice.*

## Why this is the heart of the role
DLP in an insider-trust function is a control applied to **trusted people**. If employees believe the controls are disproportionate or opaque, they route around them or stop trusting the company. If the controls are too weak, the company loses data. The governance analyst helps keep both in balance, and I come to this from privacy work, not security operations. I would expect the team to ask how I would keep monitoring proportionate and explainable.

## 1. DLP and Insider Risk Management are different things
| | Purview DLP | Purview Insider Risk Management (IRM) |
|---|---|---|
| Looks at | Content and activity matching a rule, at the moment it happens | A user's pattern of activity over time |
| Output | Allow, audit, warn, block (with override), alert | Risk alerts and severity levels for review |
| Unit of concern | The item and the action | The person's risk trend |
| **[MS]** | Rules with conditions and actions | "Correlates various signals to identify potential malicious or inadvertent insider risks, such as IP theft, data leakage, and security violations" |

**How they connect [MS]:**
- An IRM *Data leaks* policy can use a high-severity DLP alert as a triggering event, and a specific DLP policy can be assigned to it.
- IRM can share a user's risk severity into DLP alerts (a setting). If it is off, the DLP alert shows "User data isn't available".
- *Adaptive Protection* assigns DLP policies according to a user's insider risk level, so stricter DLP applies only to higher-risk users.
- IRM throttles incoming signals to avoid overload from misconfigured connectors or DLP policies.

**Why that last point matters for governance:** a noisy DLP rule does not only waste analyst time. When DLP alerts feed insider-risk scoring, poor alert quality can distort the risk picture of real people. This is why document 3 treats false positives as a trust issue.

## 2. What Microsoft builds in for privacy
**[MS]** In Insider Risk Management, users are pseudonymized by default, role-based access controls and audit logs are in place, and administrators must explicitly opt investigators in. Forensic evidence capture is off by default, and creating a policy for it requires dual authorization. Anonymisation can be switched off in settings.

**[Check]** I did not find documentation, in the sources I read, that DLP alert views pseudonymize usernames in the same way. Before assuming it, confirm who can see user identities in DLP alerts and activity explorer, and whether that is configurable. This is an open question, not a statement.

## 3. Principles I applied in the pack
**[Mine]** These are privacy principles from my work in privacy, applied to DLP. They are not legal conclusions.

| Principle | What it looks like in the pack |
|---|---|
| **Purpose limitation** | Every rule has a written purpose and a policy reference. A rule that cannot state its purpose is a candidate for retirement. |
| **Data minimisation** | Detect at the least intrusive level that meets the purpose: label or classifier before content capture. DLP-004 has evidence collection off pending a privacy review. |
| **Proportionality** | Start with Audit, then Warn, then Block with override, then Block, only as evidence justifies each step. Block with no override is reserved for the most sensitive data (DLP-003 and DLP-007). |
| **Transparency** | Policy tips tell users what happened and why. Pilot stages use simulation with tips so users see them before enforcement. |
| **A voice for the user** | Override with business justification lets people explain themselves. The text is reviewed for tuning, not for discipline by default. |
| **Restricted access** | Alert content is limited to people who need it. Triage sees what it needs, not everything. **[Check]** against the tool's actual roles. |
| **Retention limits** | Evidence and alert data are kept only as long as needed. **[Check]** retention settings. |
| **Accountability** | Every rule has an owner and an approver, and every change is logged. |

## 4. Where Legal and Privacy must decide, not the analyst
Questions I would route, not answer:
1. Does the monitoring need employee-representative involvement in the countries where it applies? (This varies by country and is for Legal to confirm.)
2. What is the lawful basis and notice for endpoint monitoring, and is a data protection impact assessment required?
3. Who may see identified user data in alerts, and in which circumstances?
4. How long may alert and evidence data be kept?
5. What happens when an alert suggests misconduct rather than an accident? That is a handover to a defined process, not something the DLP analyst decides.

My experience with data protection impact assessments (10+ contributed at Cannon) and record-of-processing reviews at SAP is relevant here: this is the same kind of structured question list, applied to a security tool.

## 5. Tension to be honest about
Insider-risk tooling can detect more than an organisation should look at. The governance answer is not "less monitoring" or "more monitoring". It is: monitor what the stated purpose requires, explain it to people, restrict who sees it, review it regularly and retire what no longer earns its place.

## Questions I would ask SAP
1. How are DLP and insider risk signals separated today, and who sees user-level data?
2. How are employees told what is monitored?
3. Who approves a move to stricter enforcement for a specific group of users?
4. How is proportionality reviewed over time?

## Sources
- Manage username privacy in Insider Risk Management: https://learn.microsoft.com/en-us/purview/insider-risk-management-settings-privacy
- Insider Risk Management and Communication Compliance privacy guide: https://learn.microsoft.com/en-us/purview/insider-risk-solution-privacy
- Get started with Insider Risk Management (DLP prerequisite): https://learn.microsoft.com/en-us/purview/insider-risk-management-configure
- Share Insider Risk Management data with other solutions: https://learn.microsoft.com/en-us/purview/insider-risk-management-settings-share-data
- Help dynamically mitigate risks with Adaptive Protection: https://learn.microsoft.com/en-us/purview/insider-risk-management-adaptive-protection
- Manage Insider Risk Management forensic evidence: https://learn.microsoft.com/en-us/purview/insider-risk-management-forensic-evidence-manage
- Investigate Insider Risk Management activities (throttling): https://learn.microsoft.com/en-us/purview/insider-risk-management-activities
