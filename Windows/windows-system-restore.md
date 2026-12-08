# Windows System Restore

**Summary:** System Restore lets Windows return its system files, settings, drivers, and installed programs to an earlier working state, called a **restore point**, without reinstalling Windows. It is a quick way to undo a bad driver, update, or software installation. This guide explains what System Restore is, what it does and does not protect, and how to set it up, create restore points, and use it safely. If System Restore itself fails, see the troubleshooting guide.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops, managed or unmanaged)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-system-restore-troubleshooting.md`](windows-system-restore-troubleshooting.md), [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md), [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** System Restore is an "undo" button for Windows itself. It rewinds Windows settings and programs to an earlier moment. It does **not** rewind personal files, so it is not a backup.

---

## What System Restore Does and Does Not Do

| Included in a restore point | Not changed by System Restore |
|---|---|
| Windows system files | Personal files (documents, photos, downloads) |
| The Windows registry | Files saved to cloud storage or network drives |
| Installed drivers | Data inside most user applications |
| Installed programs and their settings (system-level) | Anything not stored on a protected drive |
| Some Windows settings | The Windows installation itself (it is not a reinstall) |

Things to understand:

- **Programs and drivers installed after the restore point are removed.** Programs installed *before* it may be restored.
- **It is not a backup.** Deleted or corrupted personal files are not recovered. Use proper backups for data.
- **It is not malware protection.** Restoring may not remove malware, and malware can delete restore points.
- **Restore points take disk space and are limited.** Older ones are deleted automatically when the space limit is reached.
- **Feature updates and other major changes may remove existing restore points.**
- **On a domain-joined computer**, restoring to a point from long ago can cause problems with the computer's relationship to the domain. Follow your organization's guidance.

---

## When to Use It

**Good uses**
- Windows became unstable after a driver, update, or software installation
- A configuration or registry change caused problems
- The computer crashes or fails to start after a recent change (see [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md))

**Poor uses**
- Recovering deleted personal files
- Cleaning up a malware infection (follow your security procedure)
- Fixing hardware failure
- Undoing problems that began long before the oldest restore point

---

## Prerequisites

Before starting, make sure you have:

- **Authorization:** local administrator rights, and approval where your policy requires it for changes on managed devices
- **Backup status:** important data is backed up, since System Restore does not protect personal files
- **Policy awareness:** System Restore may be turned off or controlled by Group Policy or device management on managed computers. Do not override policy without authorization
- **Enough free disk space** for restore points
- **Information:** when the problem began and what changed beforehand (this helps choose the right restore point)

---

## Implementation

### 1. Check whether System Restore is turned on
System Restore may be off by default on some devices.

1. Search for **Create a restore point** in the Start menu and open **System Properties > System Protection**.
2. Check whether protection shows **On** for the system drive (usually `C:`).

You can also open it directly:

```cmd
SystemPropertiesProtection
```

### 2. Turn it on and set the disk space limit
1. Select the system drive and click **Configure**.
2. Choose **Turn on system protection**.
3. Set **Max Usage** with the slider. A larger limit keeps more restore points, but uses more disk space.
4. Click **OK**.

Check space used by restore points (elevated window):

```cmd
vssadmin list shadowstorage
```

### 3. Create a restore point manually
**Always create one before risky changes**, such as installing drivers, changing the registry, or installing unfamiliar software.

Using the interface: **System Properties > System Protection > Create**, then enter a description (for example, "Before graphics driver update").

Using PowerShell (elevated):

```powershell
Checkpoint-Computer -Description "Before graphics driver update" -RestorePointType MODIFY_SETTINGS
```

> **Note:** By default, Windows limits automatic and scripted restore point creation to roughly one per 24 hours. If creation seems to be skipped, that is a common reason.

### 4. See the available restore points
```powershell
Get-ComputerRestorePoint | Select-Object SequenceNumber, CreationTime, Description, RestorePointType
```

Windows also creates restore points automatically before certain events, such as some update installations.

### 5. Choose the right restore point
- Pick the **most recent point from before the problem started**.
- Matching the date with when the problem began (and what changed) is more important than choosing the newest or oldest.
- Use **Scan for affected programs** in the restore wizard to see which programs and drivers will be removed or restored.

### 6. Run System Restore (Windows starts normally)
1. Search for **Create a restore point**, open **System Protection**, and click **System Restore**.
   You can also run:

   ```cmd
   rstrui.exe
   ```

2. Choose a restore point and review the affected programs.
3. Confirm, then let the computer restart. **Do not turn the computer off** during the process.
4. After the restart, Windows reports whether the restore succeeded.

### 7. Run System Restore (Windows will not start normally)
1. Start the **Windows Recovery Environment** (it normally starts automatically after repeated failed start-ups, or by holding Shift while choosing Restart on the sign-in screen).
2. Select **Troubleshoot > Advanced options > System Restore**.
3. Choose the account, enter credentials if prompted, and select a restore point.
4. BitLocker-encrypted devices may ask for a recovery key. Obtain it through your organization's approved process, and never record it in a ticket.

### 8. Undo a restore
If the restore did not help or made things worse, the restore can be undone:

1. Open **System Restore** again.
2. Choose **Undo System Restore**.
3. Follow the prompts.

### 9. Delete restore points (if needed)
To free space, an authorized technician can remove old restore points through **System Protection > Configure > Delete** (this removes **all** restore points for the drive). Create a new one afterward.

### When to escalate
Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- System Restore keeps failing (see [`windows-system-restore-troubleshooting.md`](windows-system-restore-troubleshooting.md))
- Windows cannot start, and recovery options also fail
- System Restore may risk a managed or domain-joined computer
- Malware or a security incident is suspected
- Data loss is possible
- The fix needs access or authority beyond your role

---

## Resolution

A restore is complete when:

1. Windows starts normally after the restore.
2. The original problem is gone.
3. Programs and drivers affected by the restore have been reviewed, and any needed ones reinstalled with approval.
4. A new restore point has been created, once the system is stable.
5. The change has been documented.

### Document the change
Record:

- Date, user, device, and Windows version
- The problem and when it began
- The restore point used, and its date and description
- Programs or drivers removed or restored
- Result, and any follow-up actions

> **Never** record passwords, BitLocker recovery keys, or other secrets in the ticket.

---

## Verification

- [ ] Backup of important data confirmed before the restore
- [ ] The most suitable restore point selected
- [ ] Affected programs and drivers reviewed
- [ ] Restore completed without errors
- [ ] Windows starts and signs in normally
- [ ] Original problem resolved
- [ ] Key applications, network, and devices tested
- [ ] Programs or drivers removed by the restore reinstalled where needed
- [ ] New restore point created after the system is stable
- [ ] User confirms normal operation
- [ ] Ticket updated

> **In plain English:** Windows is back to a state that worked, the problem is gone, and we saved a new "undo point".

---

## Prevention

- **Keep System Protection turned on** for the system drive, with a sensible space limit
- **Create a restore point before risky changes** such as drivers, registry edits, and software installs
- **Keep real backups** of personal and business data. System Restore is not a substitute
- **Use controlled change management** and record what changed and when
- **Check for restore points** during device setup (see [`laptop-setup-checklist.md`](../Runbooks/laptop-setup-checklist.md))
- **Use approved tools** for recovery, and keep recovery media and BitLocker recovery information available through approved processes
- **Review update and driver rollouts** so problems are tackled at the source (see [`windows-update-administration.md`](windows-update-administration.md))

---

## Lessons Learned

- **System Restore is not a backup.** It fixes Windows, not your files.
- **Create a restore point before you change things.** It takes seconds and can save hours.
- **Check what will be removed.** Programs installed after the restore point disappear.
- **Pick the point before the problem started**, not the newest or the oldest.
- **Check that it's on.** Many "no restore points available" cases are simply protection turned off.
- **It does not fix malware.** Treat suspected infections as security incidents.
- **Don't interrupt a restore.** Powering off partway can leave Windows unable to start.
- **Document what you restored**, so the next person knows what changed.

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Support: Back up and restore, and System Restore in Windows
- Microsoft Learn: `Checkpoint-Computer`, `Get-ComputerRestorePoint`, and `Restore-Computer` (Windows PowerShell)
- Microsoft Learn: Windows Recovery Environment (Windows RE)
- Microsoft Learn: `vssadmin` and Volume Shadow Copy Service
- Your organization's change management, backup, recovery, and incident response procedures
