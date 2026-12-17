# DLP Governance Pack (fictional company, learning project)

> **Personal learning project.** Mizani Freight Group is invented. Every rule, owner, number, date and alert in this repository is illustrative dummy data. No employer material or real data is used. It is built from public Microsoft documentation and the Microsoft Learn path "Implement and manage Microsoft Purview Data Loss Prevention". I built it without a live tenant, so it shows governance method, not hands-on operation of the tools.

## The question this pack answers
*At any date, can I show which DLP rules exist, who owns them, what changed, whether changes were retested, and what has gone stale?*

A DLP programme usually fails quietly: rules pile up, owners leave, exceptions never expire, and the documentation stops matching what is running. This pack is about preventing that. It is deliberately narrow and deep on five things:

| # | Concept | Where |
|---|---|---|
| 1 | How rules really behave and how to change them safely | `docs/01_Rule_Behaviour_and_Lifecycle.md` |
| 2 | Decision rights: governance vs operations, and the seams between tools | `docs/02_Decision_Rights.md` |
| 3 | Alert quality as evidence for tuning decisions | `docs/03_Alert_Quality_and_Tuning.md` |
| 4 | Insider risk, privacy and proportionality | `docs/04_Insider_Risk_and_Proportionality.md` |
| 5 | Gaps, residual risk and who accepted it | `docs/05_Gap_Register.md` |

All five are tied together by one workbook, `Mizani_DLP_Governance_Workbook.xlsx`. Start on its **Governance Health** tab.

## Read it in five minutes
1. Open the workbook, tab **Governance Health**. Six of seven active rules carry a flag at the as-of date (17 Dec 2026): a vacant owner, an overdue review, an expired exception, two changes not retested, a pilot that never ended.
2. Read `docs/01` section 6, one rule followed through its whole life.
3. Skim `docs/05` for the gaps and the decisions taken on each.

## What is documented and what is my own choice
Each document marks its claims:
- **[MS]** stated in Microsoft documentation (the page is listed under Sources, accessed December 2026).
- **[Mine]** a governance design choice I made, with the reason.
- **[Check]** something I could not verify without a tenant. Confirm before relying on it.

## Questions this pack cannot answer (and I would want to)
- How many rules does a real environment run, and how many have a named owner today?
- Where do operations (the team that runs the platforms) and governance split the decision to move a rule to Block?
- Which alerts are actually reviewed, and by whom?
- How are employee-facing alerts restricted, and what do Privacy and Legal require per country?

## Limits
No tenant, no live alerts, no Orca access. Thresholds (10 percent false-positive ceiling, 30-day pilot limit, 90-day review cycle) are examples. Classifier names, supported actions per location and alert routing must be confirmed in a real environment. Microsoft documentation changes, so re-check the Sources.

Author: Timothy Githendu Wachira, December 2026.
