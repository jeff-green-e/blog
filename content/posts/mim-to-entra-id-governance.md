+++
title = 'Migrating from MIM to Microsoft Entra ID Governance: a practical path'
date = 2026-12-20
draft = true
reviewed = 2026-12-20
tags = ['Entra ID', 'Entra ID Governance', 'MIM', 'Identity lifecycle', 'Provisioning']
summary = 'A phased path from Microsoft Identity Manager to Entra ID Governance, what replaces each MIM capability, where the gaps are, and when a cloud-first HR-to-Entra-to-AD model becomes realistic.'
showToc = true
+++

Microsoft Identity Manager has been the identity engine in a lot of environments for more than a decade: HR feeds in, accounts out to AD and a long tail of on-premises apps, groups managed through sets and workflows, and a pile of rules extensions only one person fully understands. Support now ends January 9, 2029, extended from January 2026, and most of what MIM does has a cloud equivalent in Microsoft Entra ID Governance. This post covers what replaces each MIM capability, a migration order that keeps risk low, and whether you should land on today's hybrid model or go straight to a cloud-first one where HR feeds Entra and Entra feeds AD.

**Bottom line:** Migrate scenario by scenario, not as one cutover. Start with low-risk self-service and attestation, then groups, then HR inbound provisioning, then on-premises apps, and decommission MIM last. For most organizations the safe landing zone today is HR to AD to Entra. The cloud-first model (HR to Entra to AD) is now technically possible, including password writeback to AD, but user provisioning to AD is still in preview and needs a deliberate onboarding design. Build toward it rather than starting there.

<!-- TODO: add a field-experience opener: a typical MIM estate you've seen and what made it hard to leave. -->

## Why move now

- **The deadline is closer than it looks.** January 2029 sounds distant, but discovery, rules extension rewrites and app owner testing routinely take 12 to 24 months in a mature MIM estate.
- **Pieces are already gone.** Azure MFA Server stopped serving requests on September 30, 2024, which broke MFA for MIM SSPR and PAM approvals that relied on it. The MIM hybrid reporting endpoints went away in November 2025.
- **New capability is landing on the Entra side only.** Lifecycle workflows, entitlement management, access reviews and source of authority conversion have no MIM equivalent.
- **Support has conditions.** Standard support for Entra ID P1 and P2 customers covers the sync service, PCNS, the MIM Service and Portal, and connectors, on SP3 or a later build.

## What replaces each MIM capability

Microsoft publishes a [scenario-by-scenario mapping](https://learn.microsoft.com/microsoft-identity-manager/migrate-entra-id). This table condenses it and adds the gaps the mapping doesn't call out.

| MIM capability | Entra replacement | Minimum license | Watch for |
| --- | --- | --- | --- |
| HR import (Workday, SuccessFactors, SAP HR, other HR) | Native HR inbound provisioning, or [API-driven inbound provisioning](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/inbound-provisioning-api-concepts) for any other source | P1 | Each provisioning app targets either AD or Entra, so decide the target per population. Governance raises the API bulk upload limit from 2,000 to 6,000 calls a day. |
| Joiner, mover, leaver workflows | [Lifecycle workflows](https://learn.microsoft.com/en-us/entra/id-governance/what-are-lifecycle-workflows), driven by hire and leave dates | Governance | Only *some* MIM workflow activities migrate. Without Governance, see [Log Analytics in place of Governance](#log-analytics-in-place-of-governance). |
| Provisioning to non-AD on-premises apps | Entra provisioning agent with the [ECMA Connector Host](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/on-premises-application-provisioning-architecture) | P1 | Supports the user object type only. The agent doesn't auto-update in this scenario, and the host's self-signed certificate expires after two years. |
| Custom ECMA2 connectors | [Export from MIM and import into the ECMA host](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/on-premises-migrate-microsoft-identity-manager) | P1 | Normalizations, concurrent operations and DeleteAddAsReplace aren't used by the agent. Test each connector, don't assume parity. |
| AD security groups | Entra security groups [provisioned to AD with cloud sync](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/overview-provision-entra-id-to-active-directory) (generally available) | P1 for the first two configurations, Governance for the third through twentieth | Security groups only, created as universal groups. No mail-enabled or distribution groups. |
| Sets and criteria-based groups | Dynamic membership groups | P1 | Dynamic rules can only use attributes that exist in Entra, so get them there first. |
| Self-service group management | Entra self-service groups, or access packages | P1 for self-service groups, P2 for access packages | |
| Self-service password reset | Entra SSPR with password writeback | P1 | |
| Attestation (BHOLD) | Access reviews | P2 | Inactive-only review scope and machine-learning recommendations need Governance. |
| Business role-based access (BHOLD) | Entitlement management access packages | P2, but Governance for auto-assignment | Attribute-based auto-assignment, the closest match to a role model, is Governance only. Expect to simplify the role model, not port it one to one. |
| Privileged access management | Entra PIM and Conditional Access | P2 | See [Securing privileged access](/posts/securing-privileged-access/). MIM PAM was built for isolated forests and isn't recommended for internet-connected AD. |
| Reporting and audit history | Entra logs streamed to Log Analytics or archived in Azure Monitor | P1, plus Azure consumption | |
| Certificate Management | No direct replacement | None | Plan separately. Microsoft doesn't map MIM CM to an Entra feature. |
| Rules extensions and metaverse logic | Attribute mapping expressions, lifecycle workflow or entitlement management custom extensions, Logic Apps | P1 for expressions, Governance for custom extensions | This is usually the hardest part. Microsoft's guidance doesn't cover it. |

## Two target architectures

Before moving provisioning, decide where identities should be born.

### HR to AD to Entra (hybrid, today's default)

HR provisions users into AD, and Entra Connect Sync or cloud sync carries them to Entra. Workday, SuccessFactors and API-driven inbound provisioning all support AD as a target. This matches how most MIM environments already work, so it's the lowest-risk landing zone: AD stays the source of authority, passwords and Kerberos work as they always have, and nothing about on-premises authentication changes.

The trade-off is that AD stays at the center. Every new user still starts in AD, and moving to cloud-first later means changing the flow again.

### HR to Entra to AD (cloud-first)

HR provisions users directly into Entra, and cloud sync provisions them into AD only when they need an AD account for Kerberos, LDAP or file-share access. Entra becomes the source of authority, and AD becomes a downstream system.

This is now technically possible, with caveats:

- **User provisioning to AD is in preview.** Group provisioning to AD is generally available.
- **Passwords aren't provisioned.** Provisioning creates the AD account, but no password. With [SSPR password writeback](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/how-provisioning-to-active-directory-works), an AD password is set when the user resets or changes their password in Entra. Until then, apps that use LDAP bind, or Kerberos and NTLM with a password, won't work for that user.
- **Passwordless avoids the problem for Kerberos.** Windows Hello for Business with cloud Kerberos trust, or FIDO2 keys, gives Kerberos single sign-on to on-premises resources without an AD password. The AD account still has to exist.
- **There are hard blockers for existing users.** [Transferring source of authority](https://learn.microsoft.com/en-us/entra/identity/hybrid/user-source-of-authority-overview) for synced users isn't supported with AD FS federation, and requires no remaining on-premises Exchange workloads.

So the old belief that "Entra to AD can't do passwords" is no longer true. The real question is onboarding: how does a new hire get from their first day to a working AD password, or to passwordless, before they need an on-premises app?

<!-- TODO: describe the onboarding flow you'd recommend, e.g. Temporary Access Pass on day one, then password set in Entra so writeback creates the AD password, or straight to Windows Hello for Business. Verify each step against current docs. -->

**Recommendation:** land on HR to AD to Entra when you replace MIM, but design it so the move is cheap later. Keep HR attributes clean in Entra, put groups in the cloud first, and pilot cloud-first with a population that rarely touches AD, such as frontline workers or new business units.

## A phased migration path

Microsoft recommends a staged, scenario-by-scenario approach. This order front-loads low-risk wins and leaves the hardest work until the team has experience with the Entra provisioning model.

| Phase | Scope | Exit criteria |
| --- | --- | --- |
| 0. Discovery | Inventory every management agent, sync rule, rules extension, workflow, MPR and set. Identify the business process behind each. | Every MIM object is mapped to a replacement, a redesign or retirement. |
| 1. Self-service and attestation | Entra SSPR with writeback, access reviews in place of attestation, logs to Azure Monitor. | MIM SSPR, BHOLD attestation and hybrid reporting are switched off. |
| 2. Groups | Recreate MIM-managed groups as Entra dynamic or self-service groups. Provision security groups to AD with cloud sync where AD apps need them. | No groups are managed in the MIM portal. |
| 3. HR inbound provisioning | Replace the MIM HR management agent with native or API-driven inbound provisioning, targeting AD. Rebuild joiner, mover and leaver logic in lifecycle workflows. | New hires, transfers and leavers flow without MIM. |
| 4. On-premises apps | Move each app's management agent to the ECMA Connector Host, starting with SQL and LDAP. | Each app provisions from Entra, with the agent deployed active-passive. |
| 5. Access governance | Build access packages to replace BHOLD roles and MIM request workflows. | Access requests and approvals run in entitlement management. |
| 6. Decommission | Run MIM read-only for a full business cycle, then retire it. | MIM servers are shut down and the SQL databases archived. |
| 7. Cloud-first (optional) | Pilot HR to Entra to AD for one population, then transfer source of authority group by group. | A defined population is created in Entra, with AD accounts only where needed. |

<!-- TODO: add notes per phase from real projects: typical durations, what went wrong, what to test. -->

## Licensing: P1, P2 and Entra ID Governance

The license question shapes the design as much as the technology does. Three tiers matter:

- **Entra ID P1** covers most of what replaces the MIM sync engine: HR inbound provisioning, API-driven inbound provisioning, provisioning to on-premises apps through the ECMA host, dynamic groups, SSPR with writeback and log export.
- **Entra ID P2**, included in Microsoft 365 E5, EMS E5 and the Defender Suite (formerly Microsoft 365 E5 Security), adds PIM, basic access reviews and core entitlement management: access packages, multi-stage approval and separation of duties. Microsoft has said P2 keeps its current features but won't get new governance capabilities.
- **Entra ID Governance** adds everything else: lifecycle workflows, custom extensions, auto-assignment policies, machine-learning review recommendations, inactive-only reviews and suggested access packages. None of the P2 bundles include it; tenants that already have P2 buy the Governance Step Up for P2. Microsoft 365 E7 and the Entra Suite include it.

| What you're replacing | P1 | P2 | Governance |
| --- | --- | --- | --- |
| HR and API-driven inbound provisioning | Yes | Yes | Yes, with higher API limits |
| Provisioning to on-premises apps (ECMA host) | Yes | Yes | Yes |
| Group provisioning to AD with cloud sync | First two configurations | First two configurations | Up to 20 configurations |
| Dynamic and self-service groups, SSPR with writeback | Yes | Yes | Yes |
| PIM for roles and groups | No | Yes | Yes |
| Access reviews | No | Basic reviews | Adds ML recommendations and inactive-only scope |
| Access packages with approvals and separation of duties | No | Yes | Yes |
| Auto-assignment, custom extensions, Verified ID | No | No | Yes |
| Lifecycle workflows | No | No | Yes |

Guests have their own model: governance features used for guests are billed monthly per active guest through a linked Azure subscription, and basic P2 reviews and entitlement management aren't billed. See [Governance licensing for guest users](https://learn.microsoft.com/en-us/entra/id-governance/microsoft-entra-id-governance-licensing-for-guest-users).

## Log Analytics in place of Governance

The biggest Governance-only gap for a MIM migration is lifecycle workflows. Many organizations that already have P2 through E5 can't justify a second per-user license just for joiner, mover and leaver automation, and they don't have to. HR inbound provisioning already handles the core lifecycle on P1: it creates the account, updates attributes on a transfer and disables the account when HR marks the worker as terminated. What lifecycle workflows add are the tasks around those events.

You can rebuild most of those tasks with P1 and Azure services:

1. **Stream the logs.** Send Entra audit and provisioning logs to a Log Analytics workspace with a diagnostic setting.
2. **Detect the event.** Write KQL alert rules for the lifecycle events you care about, such as a provisioning update that disables an account, a change to department or manager, or a new account created by HR provisioning.
3. **Act on it.** Point the alert's action group at a Logic App or an Azure Automation runbook that calls Microsoft Graph: remove group memberships, revoke sessions, notify the manager, or add a new hire to baseline groups.
4. **Report on it.** Use Azure Monitor workbooks for joiner, mover and leaver volumes, failed provisioning, and inactive accounts based on sign-in activity.

| Lifecycle workflows (Governance) | Log Analytics and automation (P1) |
| --- | --- |
| Built-in tasks configured in the portal | Custom Graph code you write, test and maintain |
| Runs on hire and leave dates, including pre-hire and post-leave offsets | Reacts to log events, or to a scheduled query against HR attributes |
| Per-run history and reprocessing in the portal | Your own logging, typically in the same workspace |
| No Azure consumption cost | Log ingestion and Logic App or runbook costs, usually small |
| Supported by Microsoft as a product | Supported by your team |

Treat this as a deliberate trade-off, not a free equivalent. It works well when the leaver tasks are few and stable, and the team is comfortable owning Graph automation. Once the workflow list grows, or auditors want to see a consistent lifecycle process, the Governance license usually costs less than the engineering time.

<!-- TODO: add a sample KQL alert query for HR-driven disables, and the Graph permissions the automation identity needs. Verify the provisioning log schema first. -->

## References

- [Migrating identity and access management scenarios from MIM to Microsoft Entra](https://learn.microsoft.com/microsoft-identity-manager/migrate-entra-id)
- [MIM 2016 deprecated features](https://learn.microsoft.com/en-us/microsoft-identity-manager/microsoft-identity-manager-2016-deprecated-features)
- [Export a MIM connector for use with the ECMA Connector Host](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/on-premises-migrate-microsoft-identity-manager)
- [On-premises application provisioning architecture](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/on-premises-application-provisioning-architecture)
- [API-driven inbound provisioning concepts](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/inbound-provisioning-api-concepts)
- [Provision Microsoft Entra ID objects to AD](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/overview-provision-entra-id-to-active-directory)
- [Provisioning behavior from Entra to AD](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/how-provisioning-to-active-directory-works)
- [Transfer user source of authority to Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/hybrid/user-source-of-authority-overview)
- [Microsoft Entra ID Governance licensing fundamentals](https://learn.microsoft.com/en-us/entra/id-governance/licensing-fundamentals)
