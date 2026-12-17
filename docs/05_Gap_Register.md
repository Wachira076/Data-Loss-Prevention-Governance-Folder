# 5. Gap register: coverage, residual risk and who accepted it

*Fictional company. Tags: [MS] documented, [Mine] my observation, [Check] verify. Decisions, owners and dates are illustrative.*

## Why a register, not a list
A gap analysis that ends at "here are the gaps" is a report. A governance function turns each gap into a decision: **mitigate, accept, or investigate**, with a named owner, a compensating control and a review date. An accepted gap with a name next to it is acceptable risk. An accepted gap with no name is neglect. The register below follows that rule.

## How the gaps were found
Microsoft documentation for endpoint DLP, DLP policy behaviour and Defender for Cloud Apps (December 2026), plus internal findings from the workbook's Governance Health tab. No tenant was tested.

## Register
| ID | Gap | Evidence | Risk if ignored | Compensating control | Decision | Owner (role) | Review |
|---|---|---|---|---|---|---|---|
| G1 | Paste to supported browsers is preview on macOS (Windows: supported) | **[MS]** Endpoint DLP activity table | AI paste rule (DLP-005) weaker on Mac | Upload control still applies; user guidance; recheck at general availability | Accept (temporary) | CISO | 2027-03-31 |
| G2 | Copy or move over RDP is not supported on macOS | **[MS]** | Data leaves through a remote session on a Mac | Restrict RDP use by network or device policy | Accept (temporary) | CISO | 2027-03-31 |
| G3 | Offline enforcement documented for Windows only | **[MS]** Windows keeps enforcing on already-classified files offline; macOS "not supported" | A travelling Mac user may not be enforced | Device encryption, OS-level USB restriction | Mitigate | IT Security Lead | 2027-02-28 |
| G4 | "Access by apps not in a restricted list" and VPN settings are Windows-only | **[MS]** | Cannot express "only approved apps" or VPN conditions on Mac | Use explicit restricted-app lists on Mac | Accept | IT Security Lead | 2027-03-31 |
| G5 | Defender for Cloud Apps DLP file policies retire: 6 Jan 2027 (SharePoint, OneDrive), 30 Apr 2027 (non-Microsoft apps) | **[MS]** | Box protection disappears on the retirement date | DLP-006 (Purview, Instances) as replacement | Mitigate: go/no-go by 28 Feb 2027 | Cloud Applications Lead | 2027-02-28 |
| G6 | The Purview replacement for Box is listed as preview, and an equivalent quarantine action is unconfirmed | **[MS]** preview status; **[Check]** actions | Replacement may be weaker than what it replaces | Keep Audit-only baseline until actions are confirmed | Investigate | DLP Governance Analyst | 2027-01-31 |
| G7 | A device must be onboarded to be a DLP location | **[MS]** | Devices not onboarded are not protected | Onboarding compliance report against the device inventory | Investigate (count unknown) | Platform operations | 2027-01-31 |
| G8 | No data inventory behind "coverage" | **[Mine]** | Rule count is mistaken for data protected | Build a classification baseline with Privacy | Mitigate | Head of Privacy | 2027-06-30 |
| G9 | Orca posture findings have no DLP path | **[Check]** The Learn path does not cover Orca | Exposed data store found but never reviewed for DLP relevance | Hand-off to the cloud team with a ticket | Investigate | Cloud Applications Lead | 2027-01-31 |
| G10 | Activity data completeness is not guaranteed | **[MS]** limitation noted in Purview DSPM documentation | Reports quote totals that undercount | Do not publish precise totals without a check | Investigate | DLP Governance Analyst | 2027-01-31 |
| G11 | DLP-004 evidence collection is off pending privacy review | **[Mine]** | Less evidence for investigations | Accept until the privacy review is complete | Accept | Head of Privacy | 2027-02-28 |
| G12 | Governance hygiene: a vacant owner (DLP-006), an expired exception (EXC-003), an overdue review (DLP-002), two changes not retested, a pilot past its limit (DLP-005) | Workbook, Governance Health tab, 17 Dec 2026 | Controls drift out of governance | Close each flag with the person named on that tab | Mitigate | DLP Governance Analyst | 2026-12-31 |

## How to read the decisions
- **Accept** requires a named owner and a review date, so acceptance expires.
- **Mitigate** says what changes and by when.
- **Investigate** means the size of the gap is not known yet, and the owner's job is to find out.
- G5 and G6 are linked: migrating Box protection is not just a date, it depends on what the replacement can actually do.

## Where the Windows and macOS difference matters most
Source code (DLP-004) and AI upload (DLP-005) are the two endpoint rules. USB, network share, clipboard, print and upload to restricted cloud domains are listed as supported on both. The differences that matter are paste to browsers (preview on Mac), RDP, offline enforcement, and the restricted-apps and VPN conditions. A Windows-first design that is described as "covering endpoints" would overstate coverage on Mac.

## Questions I would ask SAP
1. What is the split of Windows and macOS devices among people with access to the most sensitive data?
2. Which of these differences has SAP already compensated for elsewhere?
3. Is there a migration plan for the Defender file policies?
4. How is an accepted gap recorded and when does it expire?

## Sources
- Learn about Endpoint data loss prevention: https://learn.microsoft.com/en-us/purview/endpoint-dlp-learn-about
- Learn about data loss prevention: https://learn.microsoft.com/en-us/purview/dlp-learn-about-dlp
- File policies in Microsoft Defender for Cloud Apps: https://learn.microsoft.com/en-us/defender-cloud-apps/data-protection-policies
- Application card, Microsoft Purview Data Security Posture Management: https://learn.microsoft.com/en-us/purview/data-security-posture-management-application-card
