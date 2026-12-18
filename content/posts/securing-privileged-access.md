+++
title = 'Securing privileged access: what actually adds value'
date = 2026-12-18
draft = true
reviewed = 2026-12-18
tags = ['Entra ID', 'PIM', 'Conditional Access', 'Privileged access']
summary = 'Limiting where admins can sign in from often protects privileged access more than PIM at its default settings. What to do first, where PIM adds value, and what changes for small IT teams.'
showToc = true
+++

**Bottom line:** Limiting where admins can sign in from often provides more protection than PIM left at its default activation settings. Do that first, then use PIM, approval and alerts on the few roles that control everything else. Where independent approval is impractical, as in many small IT teams, rely more on alerts.

## Position

In most Microsoft Entra tenants, Privileged Identity Management (PIM) is treated as the privileged access control. Admins are eligible for roles, activate them in the morning with the multifactor authentication (MFA) they completed at sign-in, and keep the role until the end of the day. That limits nights and weekends, but it says little about who can use an activated role or from where.

The biggest gain comes from limiting where administrative access can be used. PIM with default settings and all-day activation adds comparatively little, for the reasons below.

- **Just-in-time is not a security boundary by itself.** If activation accepts the MFA already completed at sign-in, whoever holds that session can usually activate too.
- **Phishing-resistant MFA protects the sign-in, not the token issued afterward.** Info-stealers and malware on the admin's device go after the token.
- **PIM matters when activation is harder than sign-in.** That means step-up authentication (a stronger sign-in than the one already in the session), a required device, or a second person's approval.
- **Do not lead with "buy P2 for PIM".** PIM requires Entra ID P2 or Entra ID Governance licensing. Separate admin accounts, phishing-resistant MFA and device restriction come first, and Conditional Access (Entra’s sign-in policy engine) needs only P1.

## What each control stops

Start from how the attack happens, then pick the controls that reduce the risk.

| How the attack happens | Primary control | What only helps | What does not stop it |
| --- | --- | --- | --- |
| The admin is phished for a password or MFA approval | Phishing-resistant MFA | A separate admin account with no mailbox | Push or code-based MFA, PIM |
| A session token is stolen and used from the attacker's machine | Admin access limited to designated devices | Token Protection, step-up at PIM activation | Phishing-resistant MFA, default-style PIM |
| Malware or remote control runs on the admin's own device | Dedicated admin devices reduce the likelihood of compromise | PIM approval and short activation windows | Allow-listing the daily laptop, MFA |
| An attacker fully controls one admin account | PIM approval, for roles not already active | Activation alerts and short windows | Self-service activation |

The table is our assessment for design discussions, not a Microsoft statement. A stolen access token can stay usable until it expires, even with device restriction in place.

PIM also limits how long a role is exposed and records each activation. That helps detection and audit, but it does not stop an attacker who can activate.

[Token Protection](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-token-protection) is generally available for native apps reaching Exchange Online, SharePoint Online and Teams. Browser coverage is in preview. It includes the Azure portal, Microsoft Entra admin center and Intune admin center, but only in Edge or Chrome on supported Windows 11 and managed macOS devices, and it blocks other web apps that use Azure Resource Manager. Treat it as an addition to device restriction, not a replacement.

## Recommended order

The first four steps need no P2 and deliver most of the protection.

| Order | Control | Licensing | Done when |
| --- | --- | --- | --- |
| 1 | Separate cloud-only admin accounts, no mailbox, plus monitored break-glass accounts (emergency access accounts) | None for the accounts themselves | No daily-use account holds an admin role |
| 2 | Phishing-resistant MFA on admin accounts (for example, passkeys or security keys) | P1 to enforce with authentication strength | No weaker method satisfies an admin sign-in |
| 3 | Admin access limited to designated devices | P1, plus Intune or hybrid join for the device signal | A sign-in from any other device is blocked |
| 4 | Least-privilege roles in place of standing Global Administrator | None for built-in roles | Daily tasks are mapped to scoped roles |
| 5 | PIM with step-up and approval, access reviews, risk-based Conditional Access | P2 (Governance, Suite or E7 also include PIM) | Top roles need a second person and a designated device |

[Conditional Access requires P1](https://learn.microsoft.com/entra/identity/conditional-access/overview), and Microsoft 365 Business Premium includes it. Confirm whether separate admin accounts need their own licenses before quoting.

[PIM licensing](https://learn.microsoft.com/en-us/entra/id-governance/licensing-fundamentals) covers eligible and time-bound role holders, approvers and access reviewers. If it lapses, eligible assignments are removed and time-bound active assignments become permanent.

P2 is still easy to justify when many people hold admin roles, when contractors need occasional access, or when auditors and insurers ask for just-in-time access. Risk-based Conditional Access may be a stronger reason to buy it than PIM.

## Configuring PIM so it matters

Set activation requirements by role tier, so friction lands where a compromise would hurt most. Control plane roles are the highest-impact identity roles: Global Administrator, Privileged Role Administrator and Privileged Authentication Administrator. They can directly or indirectly compromise other privileged identities or assignments.

| Setting | Control plane roles (Global, Privileged Role, Privileged Authentication Administrator) | Daily operational roles |
| --- | --- | --- |
| Authentication context | Phishing-resistant strength, designated device, sign-in frequency every time | Phishing-resistant strength, designated device |
| Approval | Required, with at least two named approvers; for teams of one to three admins, see Small IT teams | Not required |
| Maximum duration | 1 to 2 hours | Up to a working day, as a deliberate trade-off |
| Alerts | Every activation reaches a monitored queue | Reviewed periodically |

The tiers and durations are our recommendation. These [PIM behaviors](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-change-default-settings) decide whether the design holds:

- **Scope the activation policy to all or eligible users.** A policy scoped to the directory role does not apply at activation, because the user does not hold the role yet.
- **Add a second policy for role use.** Activation requirements do not follow the session, so target the directory roles too. That covers built-in roles only, not custom or administrative unit-scoped assignments, so target the admin accounts directly as well.
- **Expect a 10-minute window.** After one reauthentication, further activations in that window do not prompt again. Without sign-in frequency set to every time, an existing session can also satisfy the requirement, so test that activation prompts as intended.
- **Turn the policy on and check exclusions.** The fallback to MFA does not apply if the policy is off, report-only or excludes the user.
- **Name approvers.** With none named, active Global and Privileged Role Administrators approve. If none are active, activations can lock out.

## Small IT teams

Where one to three people hold admin access, independent PIM approval is often impractical, and a team of one has no independent approver, so the weight shifts to device restriction, a small set of standing roles and alerts.

Without approval, PIM’s main security value comes from two things: a step-up that a stolen token cannot satisfy, and a rare event to alert on. Without both, it adds little. If the customer will not license P2, skip PIM and get the alert another way. Use a separate control plane account for those rare tasks, restrict it to admin devices, and alert on every sign-in to it.

| Role group | Assignment | Alert on |
| --- | --- | --- |
| Daily operations: User Administrator, Groups Administrator, helpdesk roles | Standing | Periodic review |
| Authentication Administrator | Standing only when scoped to an administrative unit, otherwise eligible | Every Temporary Access Pass (TAP) creation |
| Control plane: Global, Privileged Role and Privileged Authentication Administrator | Eligible, with step-up | Every activation and every direct assignment |

- **Approval for teams of two or three.** Require peer approval for Global and Privileged Role Administrator when an independent approver is reliably available. These activations are rare enough that the delay is acceptable. A team of one cannot meaningfully require approval, so it relies on the alert.
- **Do not approve the admin account from the same person’s daily account.** That is self-approval with an extra step, because whoever compromises the person holds both.
- **Authentication Administrator can take over any non-admin account.** Scope its permissions with an administrative unit, limit TAP in the authentication methods policy to the groups that need it, and keep TAP lifetimes short and single use. Role-targeted Conditional Access policies do not apply to administrative unit-scoped assignments, so target the account directly.
- **Application Administrator and Cloud Application Administrator are not low-risk standing roles.** They can add credentials to privileged service principals.
- **Keep standing roles narrow.** User Administrator and helpdesk roles can reset passwords for users in their scope, so limit that scope with administrative units where you can.
- **Alert on role assignments made outside PIM.** A direct assignment skips the activation alert.

## Admin devices

The minimum is a device used only for admin work that is managed, compliant, patched, encrypted and running endpoint protection. Further hardening raises the bar, but a dedicated device without these basics is not enough.

The lower-cost default is a dedicated, Intune-managed laptop for each control plane admin, reused where possible.

An [Intune device-only license does not support Conditional Access](https://learn.microsoft.com/en-us/intune/fundamentals/licenses), so plan on a user license for each admin account.

A Cloud PC or Azure Virtual Desktop can provide isolation, but its security still depends partly on the device used to reach it, and neither removes the risk of a compromised endpoint. A second Windows profile, a separate browser profile, a local virtual machine or an allow-listed daily laptop does not provide the same isolation as a dedicated admin device, because each depends on the underlying host remaining secure.

Enforce the restriction with Conditional Access, because a device that is only available will be skipped.

1. Tag each admin device with an extension attribute.
2. Block admin accounts on any device that lacks the tag, using a [device filter](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-condition-filters-for-devices).
3. Require a compliant device in a separate policy.
4. Exclude break-glass accounts and alert on their use.
5. Run in report-only first, and confirm that a tagged device is allowed and an untagged one is blocked.

Use Exclude filtered devices with an equals rule on the tag, so unregistered devices and devices without the attribute are still blocked. A not-equals rule in exclude mode would exempt unregistered devices from the block.

## Customer conversations

Say it this way: "PIM limits when a privilege is available. Device restriction limits where it can be used. You want the second one first."

Ask these in every assessment:

- [ ] Do admins use separate cloud-only accounts?
- [ ] Can an admin account sign in from any device on the internet?
- [ ] Is the admin device also used for mail and browsing?
- [ ] What does activation require beyond the existing session?
- [ ] Who approves Global Administrator activation, and do they ever decline?
- [ ] How many people activate Global Administrator daily, and for which tasks?
- [ ] Is there a Conditional Access policy for role use, not only activation?
- [ ] Who is alerted when a break-glass account signs in?
- [ ] Are role assignments made outside PIM alerted on, as well as activations?
- [ ] Who is alerted when a TAP is created, and is Authentication Administrator scoped to an administrative unit?
- [ ] Does any standing role, such as Application Administrator, let its holder escalate to a privileged role?

Avoid claiming that PIM or phishing-resistant MFA stops token theft. Neither protects a session already running on a compromised device.

## References

- [Configure Microsoft Entra role settings in PIM](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-change-default-settings)
- [Conditional Access device filters](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-condition-filters-for-devices)
- [Token Protection](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-token-protection)
- [Token Protection for web applications](https://learn.microsoft.com/en-us/entra/identity/conditional-access/deployment-guide-token-protection-web-apps)
- [Licensing fundamentals for Entra ID Governance and PIM](https://learn.microsoft.com/en-us/entra/id-governance/licensing-fundamentals)
