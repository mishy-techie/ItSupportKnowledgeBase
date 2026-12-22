# Windows Recovery Options

**Summary:** An overview of every way to recover a Windows computer or its data, and how to choose between them. This guide is a **map and decision aid**. It explains what each option is for and where it fits, then links to the detailed guides for the step-by-step procedures.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops, managed or unmanaged)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-startup-repair.md`](windows-startup-repair.md), [`windows-safe-mode.md`](windows-safe-mode.md), [`windows-system-restore.md`](windows-system-restore.md), [`windows-system-restore-troubleshooting.md`](windows-system-restore-troubleshooting.md), [`windows-reset-and-reinstallation.md`](windows-reset-and-reinstallation.md), [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md), [`windows-registry-basics.md`](windows-registry-basics.md), [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** when something goes wrong with a computer, there are two different jobs: getting **Windows** working again, and getting **files** back. Windows has different tools for each. This guide helps you pick the right one, starting with the gentlest.

---

## Two Kinds of Recovery

| Kind | Goal | Examples |
|---|---|---|
| **System recovery** | Make Windows start and run properly again | Startup Repair, Safe Mode, System Restore, uninstalling an update, reset, reinstall |
| **Data recovery** | Get lost, deleted, or damaged files back | Recycle Bin, cloud version history, File History, backups |

System recovery tools mostly protect Windows, not personal files. A system tool is **not** a backup, so data recovery depends on backups made beforehand.

---

## The Windows Recovery Environment (WinRE)

Many recovery options live in the **Windows Recovery Environment (WinRE)**, a small recovery system that sits beside Windows. It works even when Windows will not start.

### How to reach it
| Situation | Method |
|---|---|
| Windows works | **Settings > System > Recovery > Advanced startup > Restart now** (Windows 10: **Update & Security > Recovery**) |
| Sign-in screen is showing | Hold **Shift** and select **Restart** |
| Windows will not start | WinRE normally appears automatically after repeated failed start-ups |
| WinRE does not appear | Boot from Windows installation or recovery media and choose **Repair your computer** |

Check that WinRE is available (elevated window):

```cmd
reagentc /info
```

The status should say **Enabled**. See [`windows-startup-repair.md`](windows-startup-repair.md) if it is not.

### What you will see
In WinRE, go to **Troubleshoot > Advanced options**:

| Option | What it does | Detailed guide |
|---|---|---|
| **Startup Repair** | Fixes common problems that stop Windows starting | [`windows-startup-repair.md`](windows-startup-repair.md) |
| **System Restore** | Returns Windows to an earlier restore point | [`windows-system-restore.md`](windows-system-restore.md) |
| **Uninstall Updates** | Removes the latest quality or feature update | [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md) |
| **Startup Settings** | Starts Windows in Safe Mode and other special modes | [`windows-safe-mode.md`](windows-safe-mode.md) |
| **Command Prompt** | Advanced repair and data copying | [`windows-startup-repair.md`](windows-startup-repair.md) |
| **UEFI Firmware Settings** | Opens the computer's firmware setup | Check with the manufacturer's guidance |
| **Go back** | Returns to the previous Windows version after a feature update (only for a limited time) | See below |
| **Reset this PC** | Reinstalls Windows | [`windows-reset-and-reinstallation.md`](windows-reset-and-reinstallation.md) |

Menu names change between Windows versions, so check what you see on screen.

---

## Prerequisites

Before choosing an option, make sure you have:

- **Authorization:** approval to run recovery tools, especially on managed devices
- **Backup status:** you know whether the user's data is backed up. If not, protect it **before** any repair that changes the disk
- **BitLocker recovery key:** available through your approved process. Recovery tools often ask for it, and it must never be recorded in a ticket
- **Symptoms and history:** what the problem is, when it began, and what changed beforehand
- **Recovery media (if needed):** an official Windows installation or recovery USB from an approved source

---

## Implementation

### 1. Work out the problem type

| Symptom | Likely area | Start with |
|---|---|---|
| Will not start, "Operating system not found", repair loop | Boot or startup damage | [`windows-startup-repair.md`](windows-startup-repair.md) |
| Starts, then crashes or restarts | Driver, update, or software | [`windows-safe-mode.md`](windows-safe-mode.md), [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md) |
| Problems began after a driver, update, or software install | Recent change | Uninstall the change, then [`windows-system-restore.md`](windows-system-restore.md) |
| Update keeps failing | Windows Update | [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md) |
| Problems began after a registry change | Settings | Undo it; see [`windows-registry-basics.md`](windows-registry-basics.md) |
| Windows is damaged and repairs failed | System files or configuration | Repair upgrade, then [`windows-reset-and-reinstallation.md`](windows-reset-and-reinstallation.md) |
| Files deleted or corrupted | Data | See **Recovering Files** below |
| Disk not detected or making noises | Hardware | Escalate |

### 2. Protect the data first
If the data is not backed up and Windows cannot start, decide how to copy it **before** repairs, using an approved method. If the drive is unhealthy, stop and escalate for data recovery.

### 3. Follow the escalation ladder
Always try the **least destructive** option that could work. Move down the list only if the previous step fails.

| Step | Option | Data and apps |
|---|---|---|
| 1 | Restart, check cables and peripherals | Kept |
| 2 | **Startup Repair** (if Windows will not start) | Kept |
| 3 | **Safe Mode**: remove the problem driver, update, or software | Kept |
| 4 | **Uninstall a recent update** | Kept |
| 5 | **System Restore** | Personal files kept; later programs and drivers removed |
| 6 | **SFC and DISM** repair | Kept |
| 7 | **In-place repair upgrade** | Files and apps can be kept |
| 8 | **Reset this PC: Keep my files** | Files kept; apps and settings removed |
| 9 | **Reset this PC: Remove everything**, or clean install or reimage | Everything removed |

### 4. Other recovery options worth knowing

**Go back to the previous version of Windows.** After a feature update, Windows keeps the previous version for a limited time (by default, around ten days), during which you can go back from **Settings > System > Recovery**. After that period, or after disk cleanup removes the old files, the option disappears.

**Fix problems using Windows Update (Windows 11).** Some versions of Windows 11 include a **Reinstall now** option in **Settings > System > Recovery** that reinstalls the current Windows version while keeping files and apps. Check what your version offers.

**Recovery drive.** A USB recovery drive lets you start recovery tools when WinRE on the computer is missing or damaged. Create one in advance (search for **Create a recovery drive**, or run `RecoveryDrive.exe`) and keep it with the device's records. A recovery drive for one computer model and Windows version may not suit another.

**System image backups.** Older "Backup and Restore (Windows 7)" system images can restore a whole computer, but Microsoft treats this as a legacy feature. Many organizations use central imaging and cloud management instead. Follow your organization's approach.

### 5. Recovering files (data recovery)
Try these before assuming files are lost, and **stop writing to the drive** if the data is critical:

| Source | How |
|---|---|
| **Recycle Bin** | Check for deleted files and restore them |
| **Cloud version history** (such as OneDrive) | Check the Recycle Bin and version history online, and use the "restore" options your service provides |
| **File History or Windows Backup** | Restore from the backup if it was turned on |
| **Previous Versions** | Right-click a file or folder, then **Properties > Previous Versions**, if available |
| **Organization backups** | Request a restore from the backup team through your normal process |
| **Specialist data recovery** | For failed or damaged drives, escalate. Do not keep running repairs |

Continued use of a failing drive can make recovery harder.

### 6. Verify after recovery
Whatever you used, check the computer starts, signs in, runs normally, and the original problem is gone. See **Verification**.

---

## Common Scenarios

| Scenario | Suggested path |
|---|---|
| Computer stuck in an "Automatic Repair" loop | Startup Repair guide, then undo recent changes |
| Blue screen after a driver update | Safe Mode, remove the driver, or System Restore |
| Everything slow and unstable after an update | Uninstall the update (if authorized), then System Restore |
| Windows "damaged" but starts normally | SFC and DISM, then in-place repair upgrade |
| Computer being reassigned | Reset: Remove everything, with data protection first |
| Accidentally deleted a file | Recycle Bin, cloud history, backup |
| Disk not recognised | Escalate: possible hardware failure, data first |
| BitLocker asks for a key | Use the approved process to get it. Do not guess |

---

## Security Considerations

- Recovery tools can bypass normal protections, so use them **only when authorized** and record what you did.
- Do not reset or wipe a device that is part of a **security incident** until the security team agrees. It destroys evidence.
- Keep **BitLocker keys** and recovery media secure, and never put keys in tickets.
- Use only **official, trusted installation media**.
- Treat backups as sensitive data.

---

## When to Escalate

Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- Data is valuable and not backed up
- The drive is not detected, makes noises, or shows errors
- A BitLocker recovery key is not available
- WinRE is missing or damaged, and recovery media doesn't help
- Several devices need recovery after the same change
- A security incident is suspected
- Recovery options keep failing
- The fix needs approval or access beyond your role

**Include in the escalation:** device and Windows version, symptoms and history, what you tried and the results, backup and encryption status, and the business impact.

---

## Resolution

The task is complete when the computer (or the lost data) is recovered, the cause is understood or recorded, and the recovery is documented.

### Document the recovery
Record:

- Date, user, device, and Windows version
- The problem and what happened beforehand
- Options considered and used, in order, with results
- Data protection actions and backup location (no secrets)
- Final outcome and verification
- Any follow-up actions

> **Never** record passwords, BitLocker recovery keys, or other secrets in the ticket.

---

## Verification

- [ ] The problem and its history are recorded
- [ ] Data backup status confirmed before system changes
- [ ] The least destructive suitable option was used first
- [ ] Authorization recorded where needed
- [ ] Windows starts and signs in normally
- [ ] The original problem is gone
- [ ] User files and applications confirmed
- [ ] Security tools and management agents are running
- [ ] Recovered files are checked for completeness (for data recovery)
- [ ] The user confirms normal operation
- [ ] The ticket is updated, and escalation completed if required

> **In plain English:** the computer works again, the user's files are safe, and we know which tool fixed it and why.

---

## Prevention

- **Keep reliable, tested backups** of user and business data
- **Use cloud sync or redirected folders** so data isn't tied to one device
- **Keep System Protection on** and create restore points before risky changes
- **Keep Windows Recovery Environment enabled** and check it with `reagentc /info`
- **Create recovery drives** and keep recovery media ready through approved processes
- **Store BitLocker recovery keys** in your approved, secure location
- **Use managed, staged updates** so one bad update does not hit everyone (see [`windows-update-administration.md`](windows-update-administration.md))
- **Monitor disk health** so failures are caught early
- **Practise recovery in a lab** so the first attempt is not on a real emergency
- **Document your recovery procedures** and who is authorized to use them

---

## Lessons Learned

- **System recovery is not data recovery.** Fixing Windows doesn't bring back lost files.
- **Start gentle.** The earlier options keep your data and take less time.
- **Protect data before repairing.** Repairs can make recovery harder.
- **Have the key and the media ready beforehand.** Emergencies are the wrong time to look for them.
- **Time limits apply.** "Go back" and restore points do not last forever.
- **Practice helps.** Knowing the menus saves time under pressure.
- **Don't wipe evidence.** Security incidents need the security team's say first.

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Support: Recovery options in Windows
- Microsoft Learn: Windows Recovery Environment (Windows RE) technical reference and `reagentc`
- Microsoft Support: Create a recovery drive, and Go back to your previous version of Windows
- Microsoft Support: File History, Windows Backup, and OneDrive version history
- Microsoft Learn: BitLocker recovery overview
- Your organization's backup, recovery, security, and incident response procedures
