# Retiring SMS, voice and software OATH MFA, three months early

> Case study of a project I delivered at work: moving 500 staff off weak MFA ahead of a Microsoft deadline, with no one left without a working method.

## TL;DR

- **Why:** in August 2026 I read [Microsoft's notice](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sms-voice-retirement) that it stops delivering SMS and voice MFA codes from 1 February 2027. One in five staff still signed in with SMS, voice or software OATH codes.
- **What I did:** planned the change and took it through security review and CAB. I found every affected user, ran a two-month communication and registration campaign, moved us to the authentication methods policy, switched the legacy methods off and moved MFA enforcement to Conditional Access authentication strengths.
- **Result:** legacy methods off in October 2026, more than three months before the deadline. No staff member was left without a working method at cut-off. Admins now sign in with phishing-resistant methods only.

| | |
|---|---|
| **My role** | Project owner: planning, reporting scripts, configuration, communications, rollout, handover |
| **Scale** | 500 staff and contractors |
| **Tools** | Entra ID authentication methods policy, Conditional Access authentication strengths, Microsoft Graph PowerShell, KQL, SharePoint |

```mermaid
flowchart LR
    subgraph before [Before]
        direction TB
        B1[Legacy per-user MFA] --> B2[SMS, voice and software OATH codes]
    end
    subgraph after [After]
        direction TB
        A1[Authentication methods policy] --> A2[Conditional Access by persona]
        A2 --> A3[Admins: phishing-resistant only]
        A2 --> A4[Staff: push, passkey or security key]
    end
    before --> after
```

## What I learned

| Lesson | What happened | Next time |
|---|---|---|
| Registered is not the same as used | Registration reports showed staff with Authenticator push registered, but not that many still signed in with SMS or voice. | Pull sign-in log usage from day one and use it to decide who to contact. |
| Switching a method off is not proof | After cut-off, sign-in logs still showed SMS and voice. The cause was an on-premises NPS server using RADIUS, which used each user's default method even when policy had disabled it. | Map every sign-in path, including RADIUS, and set every account's default method before cut-off. Run validation queries the same day. Keep checking sign-in logs: they're your evidence. |
| Build Conditional Access early | CA was designed in October and built in November, at the end. | Build the CA policies in report-only at the start, so months of impact data exist before enforcement. Then enforce for a pilot group first: some push registrations only failed once policies were enforcing. |

## Situation

Microsoft announced that from 1 February 2027 it would stop delivering SMS and voice codes for MFA (Global Administrators and external users follow on 1 July 2027). Users with no other method would be forced to register a passkey at sign-in. From 1 September 2026 Microsoft would also start prompting SMS and voice users to register passkeys.

Our tenant still used legacy per-user MFA, with SMS, voice and software OATH codes as common methods. Left alone, the change would have hit staff as an unplanned, blocking prompt at sign-in, with the service desk finding out at the same time.

## Task

Move all staff to a supported method before the deadline, without locking anyone out.

**Definition of done:** every staff member registered for Microsoft Authenticator push, an Authenticator passkey or a FIDO2 security key. Windows Hello for Business and macOS Platform Credential are phishing-resistant, so they count, but only alongside one of those methods.

**Constraints:**

- Moving from legacy MFA to the authentication methods policy is a tenant-wide switch. It can't be piloted on a small group.
- Per-user MFA was the only MFA enforcement, so Conditional Access had to be enforcing before it could be removed. Getting that order wrong would leave the tenant with no MFA at all.

## Action

1. **Plan and agree.** Wrote a six-step plan, took it to the security team and raised the CAB request. Held all user-facing changes until the IT support SharePoint site was live with setup guides.
2. **Check the tenant.** Read-only checks for anything that would make cut-off unsafe or the data unreliable. One finding mattered later: remembered MFA on trusted devices hid real method usage, so usage reports needed a 30-day window.
3. **Baseline.** Wrote read-only Graph PowerShell reports: one for registered methods per user, one for methods actually used in sign-in logs. Split people from non-human accounts so chasing went to people. Re-ran at each milestone.
4. **Communicate and register.** Emailed every affected staff member directly, published company-wide news posts, provided end-user guides and ran an Authenticator registration campaign. Chased non-responders in rounds and briefed the service desk before cut-off.
5. **Migrate the policy.** Moved the legacy MFA settings into the authentication methods policy, the base that authentication strengths build on. Users still relying on a legacy method went into exclusion groups, so nothing changed for them on the day, while no one else could register a legacy method. I removed each person from the groups after their modern-method registration.
6. **Prepare for cut-off.** Re-ran the usage report and wrote a rollback: three toggles to re-enable the old methods.
7. **Cut off.** Switched off voice, SMS, software OATH and Authenticator one-time codes.
8. **Validate.** Checked sign-in logs for an extended period. Push worked for everyone using it. Where SMS or voice still appeared, I traced the cause to an NPS server and moved those staff to push by changing their default sign-in method.
9. **Move enforcement to Conditional Access.** Built persona-based policies (admins, staff, contractors) using dynamic groups based on user attributes and other criteria. Created custom authentication strengths for each, then retired per-user MFA in waves. After each wave I checked for anyone signing in without MFA.

### Communications

Three company-wide news posts went on the IT support SharePoint site:

1. **Early September: passkeys and passwordless.** The announcement, linking to two setup guides: a Microsoft Authenticator passkey and a YubiKey.
2. **Mid-September: SMS and voice are going.** Notice that these methods would be switched off in the coming months, and why.
3. **End of October: cut-off.** The date access through these methods would be removed.

Targeted emails went out periodically to three groups:

- staff with no modern method set up
- staff whose default sign-in method was SMS, voice or software OATH
- staff the sign-in logs showed actually signing in with those methods, not just holding them as a default

### Key decisions

| Decision | Why |
|---|---|
| Custom authentication strength for staff | The built-in phishing-resistant strength excludes push and would have locked out push users. The built-in MFA strength still allows SMS, voice and software OATH. |
| Phishing-resistant strength for admins | Admin accounts are the highest-value target, so they don't accept push. |
| Cut-off brought forward by about three months | Finishing early left months to test the setup and catch anything missed before Microsoft's deadline. |
| Scripts that change users are dry-run by default, log first and verify by read-back | They change individual users' sign-in settings, so every change had to be reversible. |

## Result

| Measure | Before | After |
|---|---|---|
| Staff on SMS, voice or software OATH codes | About one in five | None |
| Staff without a supported method | Dozens at baseline | None |

When Conditional Access started enforcing, under 1% of staff could no longer approve push, even though push was enabled for them. Resetting their Authenticator registration fixed it, and every case was resolved the same day.

Sources: [SMS and voice retirement](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sms-voice-retirement), [retirement FAQ](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sms-voice-retirement-faq).

---

Last updated November 2026.
