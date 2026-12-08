# Windows System Restore Troubleshooting

**Summary:** Troubleshooting guide for when System Restore itself does not work: no restore points exist, restore points cannot be created, a restore fails or hangs, or it completes but does not fix the problem. For an explanation of what System Restore is and how to use it normally, see the main guide.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops, managed or unmanaged)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-system-restore.md`](windows-system-restore.md), [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md), [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md), [`slow-computer-troubleshooting.md`](../Runbooks/slow-computer-troubleshooting.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** System Restore relies on a few parts working together: it must be turned on, have disk space, and use Windows' shadow copy service to save and restore snapshots. When it fails, one of those parts is usually switched off, full, or damaged. This guide checks them one by one.

---

## Symptoms

A user may report:

- "No restore points" available
- System Restore is greyed out, or "System Restore is turned off"
- Restore points are not created automatically
- Creating a restore point fails with an error
- System Restore starts but fails ("System Restore did not complete successfully")
- System Restore hangs or the computer restarts but nothing changes
- Restore succeeds, but the original problem is still there
- Restore points disappear after a few days or after an update

---

## Prerequisites

Before starting, make sure you have:

- **Information from the user:** exact error message and code, what they were trying to do, when it last worked, and what changed recently
- **Access:** local administrator rights
- **Tools:** System Properties, Event Viewer, Services, and an elevated Command Prompt or PowerShell
- **Backup status:** confirm important data is backed up before any repair
- **Policy awareness:** on managed computers, System Restore may be disabled or controlled by policy. Do not override this without authorization

---

## Troubleshooting / Implementation

Work through these in order. Record what you try and the result.

### 1. Record the error
Note the full message and error code. Common codes (verify against Microsoft documentation for your Windows version):

| Error code | Typical meaning | Where to start |
|---|---|---|
| `0x80070005` | Access denied, often caused by security software or permissions | Security software, permissions, Safe Mode |
| `0x80070091` | A folder could not be handled during restore | Safe Mode or Windows Recovery, then escalate |
| `0x80042302` | Unexpected error in the shadow copy service | Services and VSS checks (step 5) |
| `0x81000203` | Restore point could not be created, often protection or service issues | Check System Protection and services |
| "No restore points found" | Protection was off, restore points were deleted, or space limit reached | Steps 2 to 4 |

### 2. Check whether System Protection is on
1. Run `SystemPropertiesProtection`.
2. Check the system drive shows **On**.
3. If it is off, turn it on (see [`windows-system-restore.md`](windows-system-restore.md)). Existing restore points were probably deleted when it was turned off.

Also check whether the setting is greyed out. A greyed-out setting usually means policy controls it. Check with the endpoint management team:

```cmd
gpresult /r
```

### 3. Check disk space and the space limit
```powershell
Get-PSDrive C | Select-Object @{n='FreeGB';e={[math]::Round($_.Free/1GB,1)}}
```

```cmd
vssadmin list shadowstorage
```

- Very low free disk space can prevent restore points being created.
- A very small **Max Usage** setting causes restore points to be deleted quickly. Increase it (if permitted) and free disk space.

### 4. List existing restore points
```powershell
Get-ComputerRestorePoint | Select-Object SequenceNumber, CreationTime, Description
```

If the list is empty, the cause is normally one of these:

- Protection was off, or turned off at some stage
- Restore points were deleted manually, by cleanup tools, or by a feature update
- The space limit was reached
- Malware or disk cleanup tools removed them (consider a security check)

### 5. Check the required services
System Restore depends on the Volume Shadow Copy Service (VSS).

```powershell
Get-Service -Name VSS, swprv | Select-Object Name, Status, StartType
```

- **VSS** (Volume Shadow Copy) and **swprv** (Microsoft Software Shadow Copy Provider) are normally set to start on demand (manual).
- Services should **not be disabled**. If one is disabled and policy allows, restore the normal start type and start it.
- Check VSS for problems:

```cmd
vssadmin list writers
```

Writers showing a failed state point to a VSS problem. Restarting the computer often clears them. If it does not, escalate.

### 6. Check that a restore point can be created
In an elevated PowerShell window:

```powershell
Checkpoint-Computer -Description "Test restore point" -RestorePointType MODIFY_SETTINGS
```

- If this works, creation is fine, and the earlier problem may be the **once-per-24-hours limit** on automatic creation.
- If it fails, note the error and continue.

### 7. Check Event Viewer
Look in **Windows Logs > Application** and **System** around the time of the failure for VSS, VolSnap, disk, or System Restore related errors.

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='volsnap'} -MaxEvents 10 -ErrorAction SilentlyContinue |
  Select-Object TimeCreated, Id, Message
```

### 8. Check security software and other tools
- Antivirus or endpoint software can block System Restore, especially when it protects system folders
- Disk cleanup, "system optimizer", or backup tools can delete restore points
- Do **not** turn off security protection as a permanent fix. If a temporary test is needed, follow policy and reverse it afterward

### 9. Check disk and system file health
Disk errors and damaged system files can make restores fail.

```cmd
chkdsk C: /scan
DISM /Online /Cleanup-Image /RestoreHealth
sfc /scannow
```

Run these only with authorization. If disk errors are found, **protect the data first** and escalate (see [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md)).

### 10. If the restore fails or hangs
1. **Wait first.** A restore can take a long time. Do not power off while it shows progress.
2. If it fails, try the restore again from **Safe Mode** or the **Windows Recovery Environment**, where fewer programs interfere.
3. Try a different, older restore point.
4. If Windows will not start at all, follow the recovery options in [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md) and protect the data first.

### 11. If the restore completes but nothing improves
- The problem may not be one that System Restore fixes (a hardware fault, a user-profile problem, or malware).
- The restore point may be from after the problem started. Try an older one.
- Review whether the cause was an update, and follow [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md).
- Check for problems in the slow computer runbook if the symptom is performance.
- Consider alternative recovery options: uninstalling the update or driver, an in-place repair, or reset or reimage, with a data backup and approval.

### 12. If restore points keep disappearing
- Check the space limit and free space
- Check for cleanup or optimizer tools
- Check whether a feature update recently ran (these can remove restore points)
- Check the system protection setting hasn't been switched off by policy or scripts
- Consider a security check

### When to escalate
Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- VSS errors persist after a restart
- System Restore fails repeatedly, including in Safe Mode or recovery
- Disk or file system errors are found
- Windows cannot start normally
- Policy blocks System Restore on a device that needs it
- Several devices are affected
- Malware or a security incident is suspected
- Data loss is possible

**Include in the escalation:** device and Windows version, error code and message, restore point list, space limit and free space, service status, what you tried and the results, and the user impact.

### Common scenarios

| Symptom | Possible cause | What to check |
|---|---|---|
| "System Restore is turned off" | Protection disabled | System Protection settings, policy |
| No restore points | Off, deleted, or full | Protection, space limit, cleanup tools |
| Cannot create a restore point | Space, VSS, or policy | Disk space, services, 24-hour limit |
| Restore fails with access denied | Security software or permissions | Security software, Safe Mode |
| Restore hangs | Disk, system files, or interference | Wait, then Safe Mode or recovery |
| Restore succeeds but problem remains | Cause not covered by restore | Try older point, other fixes |
| Restore points disappear | Space limit, update, cleanup tools | Limit, update history, tools |
| Option greyed out | Group Policy or management | `gpresult /r`, endpoint team |

---

## Resolution

Apply the fix that matches the finding:

| Finding | Typical resolution |
|---|---|
| Protection off | Turn it on and set a sensible space limit |
| Low space or small limit | Free disk space and increase the limit (if permitted) |
| VSS services disabled or failing | Restore normal service state; restart; escalate if writers fail |
| Security software interference | Use an approved exception or alternative method |
| Disk or system file errors | Repair (DISM, SFC, chkdsk) after protecting data, or escalate |
| Restore failed in normal mode | Retry from Safe Mode or Windows Recovery |
| Restore point unsuitable | Try a different restore point |
| Policy-disabled | Get authorization or use another recovery method |
| System Restore cannot fix the issue | Use another approved recovery option |

### Document the ticket
Record:

- Date, user, device, and Windows version
- Error codes and messages
- Troubleshooting performed and changes made
- Restore point list, space limit, and service status
- Result and verification
- Escalation details, if any

> **Never** record passwords, BitLocker recovery keys, or other secrets in the ticket.

---

## Verification

- [ ] Error code and symptoms recorded
- [ ] System Protection is on for the system drive
- [ ] Space limit and free disk space adequate
- [ ] VSS and swprv services are not disabled
- [ ] VSS writers healthy (or escalated)
- [ ] A test restore point can be created
- [ ] Existing restore points listed
- [ ] Restore completed, where one was required
- [ ] Windows starts and signs in normally
- [ ] Original problem resolved
- [ ] New restore point created once stable
- [ ] User confirms normal operation
- [ ] Ticket updated

```powershell
Get-ComputerRestorePoint | Select-Object SequenceNumber, CreationTime, Description
Get-Service -Name VSS, swprv | Select-Object Name, Status, StartType
```

> **In plain English:** System Restore is turned on, can save snapshots, and can restore them when needed.

---

## Prevention

- **Keep System Protection on** with a suitable space limit, and check it during device setup
- **Create manual restore points** before risky changes
- **Keep enough free disk space** and monitor for low space
- **Avoid cleanup or optimizer tools** that delete restore points
- **Document policies** that control System Restore, so support staff know what to expect
- **Keep real backups**, because System Restore is not a backup
- **Monitor disk and system health** so problems are found early
- **Keep recovery information ready** (recovery media and BitLocker keys, through approved processes)

---

## Lessons Learned

- **"No restore points" usually means protection was off or the limit was reached.** Check this before anything complicated.
- **Services matter.** System Restore depends on VSS. A disabled service breaks it.
- **Test creation.** Creating a test restore point quickly shows whether the feature works.
- **Remember the 24-hour limit.** A missing automatic restore point is often not a fault.
- **Safe Mode helps.** A restore that fails normally may work with fewer programs running.
- **System Restore can't fix everything.** Hardware, user profile, and malware problems need other approaches.
- **Don't disable security tools permanently** to make a feature work.
- **Be patient and protect the data.** Don't interrupt a restore, and back up before repairs.

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Support: System Restore and recovery options in Windows
- Microsoft Learn: Volume Shadow Copy Service (VSS) and `vssadmin`
- Microsoft Learn: `Checkpoint-Computer` and `Get-ComputerRestorePoint`
- Microsoft Learn: Windows Recovery Environment (Windows RE), DISM, and System File Checker
- Your organization's endpoint management, backup, and incident response procedures
