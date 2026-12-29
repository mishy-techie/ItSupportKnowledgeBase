# Windows Group Policy Basics

**Summary:** Group Policy lets administrators set and enforce configuration and security settings on many Windows computers and users at once, from a central place, instead of configuring each computer by hand. This guide explains how it works, which setting wins when policies conflict, how to check what is applied to a device, and how to troubleshoot a policy that is not applying.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 computers joined to an Active Directory domain, with the Group Policy Management Console available to administrators; also covers how Group Policy interacts with local policy and Intune)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-local-security-policy.md`](windows-local-security-policy.md), [`windows-registry-basics.md`](windows-registry-basics.md), [`windows-update-administration.md`](windows-update-administration.md), [`windows-event-viewer.md`](windows-event-viewer.md), [`windows-system-information.md`](windows-system-information.md), [`account-lockout.md`](../Runbooks/account-lockout.md), [`vpn-troubleshooting.md`](../Runbooks/vpn-troubleshooting.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** Group Policy is a central rulebook for an organization's computers. Support technicians usually *check* what rules apply to a device and *report* problems. Administrators *change* the rules, carefully, because one change can affect thousands of computers.

---

## Group Policy vs Related Tools

| Tool | Scope | Where it applies |
|---|---|---|
| **Local Security Policy / Local Group Policy** | One computer | Settings on that computer. See [`windows-local-security-policy.md`](windows-local-security-policy.md) |
| **Group Policy (domain)** | Many computers and users in Active Directory | Domain-joined computers |
| **Microsoft Intune (MDM)** | Many devices, cloud-managed | Entra-joined, hybrid, or enrolled devices |

A device may be managed by one, or by several at once. Conflicts between them are a common source of confusing behavior.

---

## Key Concepts

### Group Policy Objects (GPOs)
A **GPO** is a named collection of settings. It has two halves:

- **Computer Configuration:** applies to the computer, whoever signs in
- **User Configuration:** applies to the user, on whichever computer they use

### Where GPOs are linked
A GPO takes effect when it is **linked** to a container in Active Directory:

- **Site**
- **Domain**
- **Organizational Unit (OU)**

### Order of processing: "LSDOU"
Policies are applied in this order. **Later ones override earlier ones** where settings conflict:

1. **L**ocal policy
2. **S**ite
3. **D**omain
4. **O**rganizational **U**nit (parent OUs first, then child OUs)

So domain policy normally overrides local policy, and a policy linked closer to the computer (a child OU) overrides one linked higher up.

### Things that change the result
| Feature | Effect |
|---|---|
| **Enforced** (on a link) | Prevents lower-level policies from overriding that GPO's settings |
| **Block Inheritance** (on an OU) | Stops policies from higher levels flowing down (except Enforced ones) |
| **Security filtering** | Limits a GPO to certain users, groups, or computers. They need permission to read and apply it |
| **WMI filtering** | Applies a GPO only if a condition is true (for example, a Windows version) |
| **Loopback processing** | Applies user settings based on the computer instead of the user (used for shared or kiosk computers) |
| **Link enabled / disabled** | A disabled link has no effect |

### When policies refresh
- At **computer start-up** and **user sign-in**
- In the **background**, by default roughly every 90 minutes on workstations and servers (with a random offset), and about every 5 minutes on domain controllers
- On demand, with `gpupdate`

### Requirements for it to work
A computer must be able to reach a **domain controller** and the **SYSVOL** share (where policy files are stored), and its **DNS, time, and domain trust** must be healthy. This is why Group Policy can fail when a device is on VPN or off the network.

---

## Prerequisites

Before starting, make sure you have:

- **Authorization:** permission to view policy information on a device, and for administrators, formal approval to change a GPO
- **Understanding of your environment:** whether devices are domain-joined, Entra-joined, or hybrid, and which tools manage them
- **Tools (technicians):** an elevated Command Prompt or PowerShell on the affected device
- **Tools (administrators):** the **Group Policy Management Console (GPMC)** and the GroupPolicy PowerShell module, from the Remote Server Administration Tools or a management server
- **Network access:** a working connection to the domain (on-premises or through VPN)

---

## Implementation

### 1. Check which policies apply (technicians)
**Summary:**
```cmd
gpresult /r
```

**Separate computer and user results:**
```cmd
gpresult /r /scope computer
gpresult /r /scope user
```

**Full HTML report:**
```cmd
gpresult /h C:\Temp\gpreport.html
```

The report shows the applied GPOs and the ones that were **denied or filtered out**, with reasons. It also lists the domain controller used and the last time policy was applied.

> **Note:** User-level results need an elevated window and the user's session. Treat reports as sensitive: they show account names, groups, and security settings. Sanitize before sharing.

You can also run `rsop.msc` for a graphical view of the resulting settings.

### 2. Refresh policy on demand
```cmd
gpupdate /force
```

Some settings need a **sign-out** or **restart** to take effect. `gpupdate` will tell you if one is needed.

### 3. Check the domain connection
```cmd
nltest /dsgetdc:<domain-name>
```

```powershell
Test-ComputerSecureChannel
```

If the device cannot find a domain controller, or its secure channel is broken, policy will not apply. Check DNS settings, connectivity, and time (see [`vpn-troubleshooting.md`](../Runbooks/vpn-troubleshooting.md) for remote workers).

### 4. Check the logs
In **Event Viewer** (see [`windows-event-viewer.md`](windows-event-viewer.md)):

- **Windows Logs > System**, source **GroupPolicy**: events such as `1058` and `1030`, which commonly point to problems reading policy files or listing GPOs, often because of DNS, network, or SYSVOL access (verify against Microsoft documentation)
- **Applications and Services Logs > Microsoft > Windows > GroupPolicy > Operational**: a detailed record of policy processing

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-GroupPolicy/Operational' -MaxEvents 20 |
  Select-Object TimeCreated, Id, Message
```

### 5. Work out why a policy is not applying
Check, in this order:

1. **Is the device on the network (or VPN) and able to reach a domain controller?**
2. **Is DNS correct?** Domain-joined computers must use DNS servers that can resolve the domain
3. **Is the time correct?** Large time differences break authentication
4. **Is the computer or user in the right OU?** A GPO linked elsewhere won't apply
5. **Is the GPO linked, and is the link enabled?**
6. **Security filtering:** does the computer or user have permission to **read** and **apply** the GPO?
7. **WMI filter:** does the device meet the filter's condition?
8. **Inheritance and Enforced:** is a higher-level or Enforced policy overriding it, or is inheritance blocked?
9. **Loopback processing:** is it changing how user settings apply?
10. **Has policy refreshed?** Run `gpupdate /force`, then sign out and in, or restart
11. **Conflicts with Intune or local policy:** does another source set the same value?
12. **Replication problems:** if the GPO was changed recently, has it replicated to all domain controllers?

For items needing changes in Active Directory or on domain controllers, escalate (see below).

### 6. Administrator tasks (for authorized administrators)
Open **GPMC** (`gpmc.msc`). Typical tasks:

- **View** a GPO's settings, links, scope, and delegation
- **Create** or **edit** a GPO. Test first
- **Link** a GPO to a site, domain, or OU
- **Model** the effect of a change before applying it, using **Group Policy Modeling**
- **Troubleshoot** with **Group Policy Results**

Useful PowerShell commands (with the GroupPolicy module):

```powershell
Get-GPO -All | Select-Object DisplayName, GpoStatus, ModificationTime
Get-GPOReport -Name "Example Policy" -ReportType Html -Path C:\Temp\ExamplePolicy.html
Backup-GPO -Name "Example Policy" -Path C:\GPOBackups
```

### 7. Make a change safely (administrators)
1. Get approval through change control, and understand the scope: how many devices and users will be affected.
2. **Back up** the GPO first (`Backup-GPO`).
3. **Test** in a lab or a test OU with a pilot group.
4. Change **one thing at a time**, and add a clear description or comment to the GPO.
5. Link or change the policy, then use `gpupdate /force` on a test device and verify with `gpresult`.
6. Roll out in stages and monitor.
7. Document the change, and keep the backup in case you need to roll back.

---

## Troubleshooting

| Problem | Possible cause | What to do |
|---|---|---|
| Policy does not apply at all | No domain connection, DNS, time, or secure channel problem | Check `nltest`, DNS, time, and VPN |
| Applies to some computers, not others | OU placement, security filtering, or WMI filter | Compare `gpresult` on both |
| A setting is overridden | A later or Enforced GPO, or an Intune policy | Review GPO precedence and other management sources |
| `gpupdate` reports errors | Cannot reach domain controller or SYSVOL | Check network, DNS, and event logs |
| Setting applies but has no effect | Needs a restart or sign-out, or the application caches it | Restart, and check the setting's requirements |
| User settings missing on a shared computer | Loopback processing or user OU | Check loopback and user OU |
| Policy took a long time to apply | Slow link, many GPOs, or large scripts | Review the number and size of GPOs |
| Changes don't appear on any computer | Replication delay or the link is disabled | Check link status and replication |
| Settings keep changing back | Policy refresh | Change the policy source, not the local setting |
| Device not in the domain | Entra-joined only, or lost trust | Check the join type and secure channel |

---

## Security Considerations

- **Group Policy is powerful.** A wrong or malicious change can affect every computer, so access to edit GPOs must be tightly controlled and audited.
- **Use least privilege** and **delegation**. Few people should be able to edit policies that affect many devices.
- **Back up GPOs** and keep change history, so unauthorized changes are noticed and reversible.
- **Never put passwords or secrets in Group Policy** settings or scripts. The older Group Policy Preferences method for storing passwords is insecure and must not be used.
- **Review who can modify GPOs** and which GPOs are linked where, regularly.
- **Don't weaken policies to troubleshoot.** Use the proper exception process.
- Reports and exports contain sensitive information. Handle and share them accordingly.
- Report unexpected policy changes to the security team.

---

## When to Escalate

Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- Policy fails on many computers or users
- The device cannot find a domain controller, or its trust is broken
- A GPO needs to be created, changed, or linked
- Policies appear to conflict with Intune or other management
- SYSVOL or replication problems are suspected
- A policy change has caused an outage
- Policies changed unexpectedly, or a security incident is suspected
- You need access or authority beyond your role

**Include in the escalation:** device name, user, Windows version, domain, which GPO or setting is involved, `gpresult` findings (sanitized), event log entries, what you tried, and the business impact.

---

## Resolution

The task is complete when the intended policy applies correctly, the setting works, nothing else is affected, and any change is documented and reversible.

| Finding | Typical resolution |
|---|---|
| Device cannot reach the domain | Fix connectivity, DNS, time, or VPN |
| Wrong OU | Move the object (administrator, with approval) |
| Filtering or WMI problem | Adjust the filter (administrator) |
| Policy conflict | Correct precedence, or consolidate sources |
| Needs refresh | `gpupdate /force`, sign out, or restart |
| Broken domain trust | Repair the secure channel (authorized staff) |
| Faulty change | Roll back from the GPO backup |

### Document the change
Record:

- Date, who made the change, and approval
- GPO name, setting, old value, and new value
- Scope: what it is linked to, and any filtering
- Backup location
- Test results and verification
- How to undo it

> **Never** record passwords or other secrets in the ticket.

---

## Verification

- [ ] The device is on the network and can reach a domain controller
- [ ] `gpresult` shows the expected GPO as applied
- [ ] The setting has the expected value
- [ ] `gpupdate /force` completes without errors
- [ ] The behavior works as intended, and no unexpected side effects occur
- [ ] The result holds after a sign-out and a restart
- [ ] Other devices and users are not affected unexpectedly
- [ ] The change is documented, and a backup exists
- [ ] The ticket is updated, and escalation completed if required

```cmd
gpresult /r
gpupdate /force
```

> **In plain English:** the right rules reach the right computers, they do what they should, and nothing else broke.

---

## Prevention

- **Keep GPOs simple and well named,** with a clear purpose and description
- **Use a test OU and pilot group** for changes
- **Back up GPOs** before every change, and keep change history
- **Limit who can edit GPOs,** and audit changes
- **Keep an OU structure** that matches how you manage devices
- **Avoid over-using Enforced and Block Inheritance,** which make behavior hard to follow
- **Don't edit the Default Domain Policy** beyond what is required
- **Keep DNS, time, and domain controllers healthy** and monitored
- **Avoid conflicts with Intune** by deciding which tool owns which setting
- **Use recognized security baselines,** reviewed regularly
- **Document your policies,** what they do, and who owns them

---

## Lessons Learned

- **`gpresult` first.** It shows what applied, what didn't, and why.
- **Precedence matters.** Think "Local, Site, Domain, OU," with later winning.
- **Most "policy not applying" problems are connectivity, DNS, or time.**
- **Test before you roll out.** One change can affect everyone.
- **Back up the GPO.** It is your fastest rollback.
- **Local changes on managed devices get overwritten.** Change the source.
- **Two management tools need clear boundaries.** Conflicts are hard to diagnose.
- **Technicians check, administrators change.** Know which role you're in.

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Learn: Group Policy overview and Group Policy Management Console (GPMC)
- Microsoft Learn: `gpresult`, `gpupdate`, and `rsop.msc`
- Microsoft Learn: GroupPolicy PowerShell module (`Get-GPO`, `Get-GPOReport`, `Backup-GPO`)
- Microsoft Learn: Group Policy processing and precedence, security filtering, and WMI filtering
- Microsoft Learn: Microsoft security baselines and the Security Compliance Toolkit
- Your organization's change management, Active Directory, security, and incident response policies
