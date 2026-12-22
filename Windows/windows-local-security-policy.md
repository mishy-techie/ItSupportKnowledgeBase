# Windows Local Security Policy

**Summary:** Local Security Policy is the Windows tool for viewing and setting security rules on a single computer: how strong passwords must be, when accounts lock, who may sign in and how, and what gets recorded in the security log. This guide explains what it controls, how it relates to Group Policy and other management tools, how to review and change settings safely, and what to do when a setting is greyed out or keeps reverting.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 Pro, Enterprise, and Education editions, standalone or domain-joined, with or without Microsoft Intune)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-registry-basics.md`](windows-registry-basics.md), [`windows-services-management.md`](windows-services-management.md), [`windows-task-scheduler.md`](windows-task-scheduler.md), [`windows-update-administration.md`](windows-update-administration.md), [`windows-system-information.md`](windows-system-information.md), [`account-lockout.md`](../Runbooks/account-lockout.md), [`password-reset.md`](../Runbooks/password-reset.md), [`laptop-setup-checklist.md`](../Runbooks/laptop-setup-checklist.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** Local Security Policy is the computer's rulebook for security. Changing a rule can make the computer safer, or lock everyone out of it. So you read the rulebook first, write down the original rule, and change one rule at a time.

---

## Important: Local Policy Is Often Overridden

Before changing anything, understand who is really in charge of the setting.

| Management source | What happens |
|---|---|
| **Standalone computer** | Local Security Policy is the main control |
| **Domain-joined computer** | Domain Group Policy is applied **after** local policy and usually **wins**. Local changes may be overwritten at the next policy refresh |
| **Intune or other device management** | Management policies can override or conflict with local settings |
| **Windows Home edition** | `secpol.msc` and `gpedit.msc` are **not available**. Settings are changed through other tools |

If a setting is **greyed out** or **keeps reverting**, it is almost certainly controlled elsewhere. Change it at its source, not locally (see [`windows-update-administration.md`](windows-update-administration.md) for the same principle with update policies).

---

## What Local Security Policy Controls

Open it with `secpol.msc`. The main areas are:

| Area | What it covers | Examples |
|---|---|---|
| **Account Policies > Password Policy** | Rules for passwords on local accounts | Minimum length, complexity, maximum age, history |
| **Account Policies > Account Lockout Policy** | When local accounts are locked | Lockout threshold, duration, and reset counter |
| **Local Policies > Audit Policy** | What is recorded in the Security log | Logon events, account management, policy changes |
| **Local Policies > User Rights Assignment** | Who may do powerful things | Sign in locally, sign in through Remote Desktop, back up files, debug programs |
| **Local Policies > Security Options** | Many individual security settings | Guest and Administrator accounts, sign-in screen behavior, network authentication, User Account Control |
| **Windows Defender Firewall with Advanced Security** | Firewall rules and profiles | Inbound and outbound rules |
| **Advanced Audit Policy Configuration** | Detailed auditing categories | Fine-grained logon and object auditing |
| **Application Control Policies** | Which programs may run (where licensed and configured) | AppLocker rules |

Related tool: **Local Group Policy Editor** (`gpedit.msc`) covers a wider set, including Administrative Templates (for example, Windows Update and Remote Desktop settings), for both computer and user.

---

## Prerequisites

Before starting, make sure you have:

- **Authorization:** approval through your change process, and awareness of any security baseline your organization follows
- **Administrator rights** on the computer, and a **second administrator account** or recovery method in case a change blocks sign-in
- **Edition and management check:** is it Windows Pro/Enterprise, is it domain-joined, and is it managed by Intune or similar?
- **A clear reason and source:** exactly which setting, why, and the guidance behind it (an official benchmark or Microsoft document)
- **A backup and rollback plan:** an export of current settings, and ideally a restore point (see [`windows-system-restore.md`](windows-system-restore.md))
- **A lab or test device,** where possible

---

## Implementation

### 1. Check how the computer is managed
Is the setting controlled centrally? Check which policies apply:

```cmd
gpresult /r
```

For a full, readable report:

```cmd
gpresult /h C:\Temp\gpreport.html
```

Open `gpresult` output carefully. It lists applied policy objects and can show which one sets a value. Treat the report as sensitive and sanitize it before sharing.

### 2. Open the policy tools
- **Local Security Policy:** run `secpol.msc`
- **Local Group Policy Editor:** run `gpedit.msc`

Both need administrator rights. Neither exists on Windows Home.

### 3. Review current settings (safe)
You can look without changing anything.

**Interface:** browse to a policy area, and read the **Security Setting** column.

**Command line:**
```cmd
net accounts
auditpol /get /category:*
whoami /priv
```

- `net accounts` shows local password and lockout settings
- `auditpol` shows audit settings
- `whoami /priv` shows the current user's privileges

### 4. Record the current state before you change anything
Export the current security settings to a file:

```cmd
secedit /export /cfg C:\Backup\secpol-before.inf
```

Also record the original value of each setting you intend to change, and create a restore point:

```powershell
Checkpoint-Computer -Description "Before security policy change" -RestorePointType MODIFY_SETTINGS
```

> **Note:** The exported file describes security settings and can include account and group names. Store it securely, and sanitize it before sharing.

### 5. Make the change (only if authorized)
1. In `secpol.msc`, browse to the policy and double-click the setting.
2. Read the **Explain** or description if shown, since it tells you what the setting does and what can go wrong.
3. Change **one setting** at a time.
4. Click **OK**.

### 6. Apply and verify
Most settings apply at the next policy refresh. To apply now:

```cmd
gpupdate /force
```

Some settings need a **sign-out or restart**. Then check:

```cmd
net accounts
auditpol /get /category:*
```

Test the behavior the setting was meant to affect (for example, try a sign-in, a password change, or a lockout in a test account). Check for side effects, such as applications, services, or scheduled tasks that no longer work.

### 7. Undo a change
- **Set the setting back** to the value you recorded in step 4, then apply it again with `gpupdate /force`
- Or use **System Restore** (see [`windows-system-restore.md`](windows-system-restore.md))
- For a bulk restore from the exported file, an authorized specialist can import it using `secedit /configure` after testing in a lab. This overwrites many settings at once, so use it only with care and approval

> **Warning:** Do not import a security template onto a production device that you have not tested. It can change many settings at once and may lock users out.

---

## Settings That Matter Most

These are the settings support teams are most often asked about. Always follow your organization's standard or baseline, and verify guidance in Microsoft's current documentation.

### Password policy
| Setting | Purpose |
|---|---|
| **Minimum password length** | Longer passwords are harder to guess |
| **Password must meet complexity requirements** | Requires a mix of character types |
| **Maximum / minimum password age** | How often passwords change, and how soon they can be changed again |
| **Enforce password history** | Stops reuse of recent passwords |
| **Store passwords using reversible encryption** | Should normally be **disabled** |

> **Note:** Current guidance such as NIST SP 800-63B favors longer passwords, blocking known-weak passwords, and MFA over frequent forced changes. Align with your organization's policy.

### Account lockout policy
| Setting | Purpose |
|---|---|
| **Account lockout threshold** | Number of failed sign-ins before lockout |
| **Account lockout duration** | How long the account stays locked |
| **Reset account lockout counter after** | How long before failed attempts are forgotten |

A very low threshold causes frequent lockouts from simple mistakes and old saved passwords. A very high one weakens protection against guessing. See [`account-lockout.md`](../Runbooks/account-lockout.md). These settings apply to **local accounts** here. Domain accounts are governed by domain policy.

### Audit policy
Auditing decides what appears in the **Security** event log. Useful examples (verify against Microsoft documentation):

| Event ID | Meaning |
|---|---|
| `4624` / `4625` | Successful / failed sign-in |
| `4740` | An account was locked out |
| `4720` | A user account was created |
| `4672` | Special privileges assigned to a new sign-in |
| `4698` | A scheduled task was created (see [`windows-task-scheduler.md`](windows-task-scheduler.md)) |
| `1102` | The audit (security) log was cleared |

Audit only what is needed, and size the log appropriately. Too much auditing fills the log and slows the system. Too little leaves blind spots.

### User rights assignment
| Right | Controls |
|---|---|
| **Allow log on locally** | Who may sign in at the computer |
| **Access this computer from the network** | Who may connect over the network |
| **Allow log on through Remote Desktop Services** | Who may use Remote Desktop |
| **Deny log on...** rights | Explicit blocks that override allows |
| **Log on as a service / batch job** | Accounts that can run services and scheduled tasks (see [`windows-services-management.md`](windows-services-management.md) and [`windows-task-scheduler.md`](windows-task-scheduler.md)) |
| **Debug programs, Take ownership, Back up files** | Very powerful rights. Keep them tightly limited |

> **Warning:** Removing the wrong right can lock all users or administrators out. Always keep a working administrator path, and make one change at a time.

### Security options
Common settings include:

- Status and name of the built-in **Administrator** and **Guest** accounts
- **Interactive logon** settings: showing the last user name, a legal notice message, and a machine inactivity timeout
- **Network access and network security** settings, including the authentication level (for example, restricting older, weaker methods). Tightening these can break older applications and devices, so test first
- **User Account Control (UAC)** settings: how Windows prompts for administrator approval

---

## Troubleshooting

| Problem | Possible cause | What to do |
|---|---|---|
| `secpol.msc` or `gpedit.msc` not found | Windows Home edition | Use another supported method, or consider whether the edition suits the need |
| Setting is greyed out | Controlled by domain, Intune, or another policy | Find the source (`gpresult`), and change it there |
| Setting reverts after a while | Policy refresh from a central source | Change it at the source |
| Change has no effect | Needs `gpupdate`, sign-out, or restart; or a higher-priority policy overrides it | Apply, restart, and check `gpresult` |
| Users cannot sign in after a change | A user right or Security Option was changed | Use another administrator, Safe Mode, or recovery; reverse the change (see [`windows-safe-mode.md`](windows-safe-mode.md)) |
| A service or scheduled task stopped working | "Log on as a service" or "batch job" right missing | Restore the right for the account |
| Older apps or devices cannot connect | Network authentication level was tightened | Test, adjust with approval, or plan an upgrade |
| Accounts lock too often | Lockout threshold too low, or old saved passwords | Review the threshold; find the source of failed sign-ins (see [`account-lockout.md`](../Runbooks/account-lockout.md)) |
| Security log fills quickly | Too much auditing or too small a log | Review audit settings and log size |
| Intune and local policy disagree | Conflicting policies | Escalate to the endpoint management team |

---

## Security Considerations

- **Do not weaken security settings to make a problem go away.** If a policy blocks something, understand why before requesting an exception.
- **Follow a recognized baseline** such as your organization's standard, Microsoft security baselines, or CIS Benchmarks, rather than choosing settings at random.
- **Use change control.** Policy changes are security changes, and should be approved and documented.
- **Prefer central management.** Many hand-edited local policies drift over time and are hard to audit.
- **Protect audit logs.** Event ID `1102` (log cleared) and unexpected changes to audit settings can indicate tampering and deserve attention.
- **Limit powerful rights** (debug, take ownership, backup, remote sign-in) to those who need them.
- **Don't disable or bypass policies on a device involved in a security incident** until the security team agrees.
- Never record passwords or secrets in tickets or exported policy files.

---

## When to Escalate

Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- The setting is controlled by domain or device management, and needs a central change
- A change has locked users or administrators out
- Several devices are affected
- Required settings conflict with a business application
- Audit logs show tampering, or policy settings changed unexpectedly
- A security incident is suspected
- You are unsure of a setting's impact
- The change needs authority beyond your role

**Include in the escalation:** device, Windows edition and version, management source, the setting and its original and new values, `gpresult` findings, symptoms, what you tried, and the business impact.

---

## Resolution

The task is complete when the intended setting is applied and working, nothing else broke, and the change is documented and reversible.

| Finding | Typical resolution |
|---|---|
| Setting is centrally managed | Change at the source (Group Policy or Intune) |
| Setting needs applying | `gpupdate /force`, sign-out, or restart |
| Change caused side effects | Reverse it, then test and adjust |
| Locked out | Use another administrator, Safe Mode, or recovery |
| Setting not available on this edition | Use a supported alternative or escalate |

### Document the change
Record:

- Date, who made the change, device, Windows edition, and version
- Management source and why a local change was appropriate
- Policy path, setting name, original value, and new value
- Approval, and the source of the guidance or baseline
- Backup location (export file or restore point)
- Result and verification
- How to undo it

> **Never** record passwords or other secrets in the ticket.

---

## Verification

- [ ] The change was authorized and the guidance verified
- [ ] The management source was checked (`gpresult`)
- [ ] Original values and an export or restore point were saved
- [ ] One setting was changed at a time
- [ ] The setting reads back correctly and is not overridden
- [ ] The intended behavior was tested
- [ ] No side effects on sign-in, services, scheduled tasks, or applications
- [ ] A working administrator path remains
- [ ] The change survives a policy refresh and a restart
- [ ] The change is documented, and the rollback is known
- [ ] The ticket is updated, and escalation completed if required

```cmd
gpresult /r
net accounts
auditpol /get /category:*
```

> **In plain English:** the security rule you changed is active, it does what it should, nothing else broke, and we can undo it.

---

## Prevention

- **Manage security settings centrally** (Group Policy or Intune) instead of by hand on each device
- **Use a recognized security baseline,** and review it regularly
- **Test policy changes** in a lab or pilot group first
- **Keep a documented list** of the settings that are deliberately set locally, and why
- **Keep a recovery path:** a second administrator account and a tested recovery method
- **Monitor policy compliance and drift,** and alert on unexpected changes
- **Size and protect security logs,** and forward them centrally where possible
- **Review powerful user rights regularly**
- **Standardize new devices** (see [`laptop-setup-checklist.md`](../Runbooks/laptop-setup-checklist.md))

---

## Lessons Learned

- **Find out who is in charge of the setting first.** Local changes on managed devices are often overwritten.
- **Write down the original value.** It's your fastest undo.
- **One change at a time.** Then you know what caused any problem.
- **User rights changes can lock everyone out.** Keep a second administrator path.
- **Greyed out means managed elsewhere.** Don't fight it locally.
- **Tightening settings can break older software.** Test first.
- **Auditing is a balance.** Too much fills the log, too little hides problems.
- **Policy changes are security changes.** Approve and document them like any other.

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Learn: Local Security Policy, security policy settings reference, and Security Options
- Microsoft Learn: Group Policy overview, `gpresult`, and `gpupdate`
- Microsoft Learn: `secedit`, `auditpol`, and advanced security audit policy settings
- Microsoft Learn: Microsoft Security Compliance Toolkit and Windows security baselines
- Center for Internet Security (CIS) Benchmarks for Microsoft Windows
- NIST SP 800-63B, Digital Identity Guidelines (password guidance)
- Your organization's security, change management, and incident response policies
