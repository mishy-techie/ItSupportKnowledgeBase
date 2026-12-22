# Windows Recovery Environment (WinRE)

**Summary:** The Windows Recovery Environment (WinRE) is the small, separate recovery system that Windows keeps beside itself, so that repair tools are available even when Windows will not start. This guide is about **the recovery environment itself**: what it is, where it lives, how to check that it is healthy, how to turn it on or re-register it, and how to fix it when it is missing or broken. To *use* the recovery tools, see the guides linked below.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops, UEFI/GPT systems, managed or unmanaged)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-recovery-options.md`](windows-recovery-options.md), [`windows-startup-repair.md`](windows-startup-repair.md), [`windows-safe-mode.md`](windows-safe-mode.md), [`windows-system-restore.md`](windows-system-restore.md), [`windows-reset-and-reinstallation.md`](windows-reset-and-reinstallation.md), [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md), [`windows-system-information.md`](windows-system-information.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** WinRE is the "emergency toolbox" stored on the computer. Most guides show how to *use* the tools in it. This guide is about checking that the toolbox is actually there, switched on, and not broken, before you need it.

---

## Which Guide Do I Need?

| Question | Guide |
|---|---|
| Windows will not start. How do I repair it? | [`windows-startup-repair.md`](windows-startup-repair.md) |
| What are all my recovery options, and how do I choose? | [`windows-recovery-options.md`](windows-recovery-options.md) |
| How do I start Safe Mode? | [`windows-safe-mode.md`](windows-safe-mode.md) |
| How do I reset or reinstall Windows? | [`windows-reset-and-reinstallation.md`](windows-reset-and-reinstallation.md) |
| **Is WinRE present and working? How do I enable or repair it?** | **This guide** |

---

## What WinRE Is

- A **minimal version of Windows** with repair tools, stored in a file called `Winre.wim`.
- It normally sits on a hidden **recovery partition** on the system disk, separate from the main Windows drive, so it can still start if Windows is damaged.
- A tool called **`reagentc`** registers and manages it. Windows needs this registration to know where WinRE is and to start it when needed.
- It starts automatically after repeated failed start-ups, or when you ask for it (for example, **Advanced startup** or holding **Shift** while choosing **Restart**).

### Two versions of WinRE
| Version | Where it comes from | Notes |
|---|---|---|
| **Installed WinRE** | The computer's own recovery partition | Matches the installed Windows version and can include the manufacturer's customization |
| **Media WinRE** | Windows installation or recovery USB | Useful when the installed WinRE is missing or broken. Choose **Repair your computer** |

### What WinRE can and cannot do
- It can run Startup Repair, System Restore, uninstall updates, offer a command prompt, open Startup Settings (including Safe Mode), and reset Windows.
- Its **network and driver support is limited**. A device may need extra drivers (for example, storage) for WinRE to see the disk.
- It does not replace backups.

---

## Prerequisites

Before starting, make sure you have:

- **Authorization:** approval to change recovery configuration, especially on managed devices
- **Administrator rights** and an **elevated** Command Prompt or PowerShell window
- **Backup status:** confirm data is backed up before any change involving partitions
- **BitLocker awareness:** recovery tools on an encrypted device may ask for the recovery key. Get it through the approved process, and never record it in a ticket
- **Device information:** model, Windows version, firmware mode and disk layout (see [`windows-system-information.md`](windows-system-information.md))
- **Recovery media (optional but useful):** an official Windows installation or recovery USB

---

## Implementation

### 1. Check the WinRE status
In an **elevated** window:

```cmd
reagentc /info
```

Look at:

| Item | What you want to see |
|---|---|
| **Windows RE status** | `Enabled` |
| **Windows RE location** | A path pointing to a recovery partition (for example, `...\harddisk0\partition4\Recovery\WindowsRE`) |
| **Boot Configuration Data (BCD) identifier** | A valid identifier (not all zeros) |
| **Recovery image location** | May be blank, which is normal |

If the status says **Disabled**, or the location is empty, WinRE is not available. Go to step 3.

### 2. Check the recovery partition
```powershell
Get-Disk | Select-Object Number, FriendlyName, PartitionStyle, Size
Get-Partition | Select-Object DiskNumber, PartitionNumber, Type, Size, DriveLetter
```

- Look for a partition with the type **Recovery**. It normally has no drive letter and sits on the same disk as Windows.
- Note its size. Too small a partition is a known cause of WinRE update failures (see **Troubleshooting**).
- On older **MBR** systems the layout and type names differ.

> **Warning:** Do not delete, resize, or reformat partitions as a casual troubleshooting step. Partition changes can destroy data and make the computer unbootable. Back up first, and escalate if a resize is needed.

### 3. Turn WinRE on, or re-register it
If WinRE is disabled, or the location looks wrong, an authorized technician can try re-registering it:

```cmd
reagentc /disable
reagentc /enable
reagentc /info
```

- `reagentc /disable` unregisters WinRE and moves the image back into the Windows folder.
- `reagentc /enable` registers it again and puts it back in place.
- Check `reagentc /info` afterward to confirm it says **Enabled** and the location is sensible.

If `/enable` fails, note the exact error message. Common causes are listed under **Troubleshooting**.

### 4. Test that WinRE starts
After a successful check, you can restart directly into WinRE (save work first):

```cmd
reagentc /boottore
shutdown /r /t 0
```

Or use **Settings > System > Recovery > Advanced startup > Restart now**. Confirm the blue recovery menu appears with **Troubleshoot**. Then choose **Continue** to return to Windows.

### 5. Check that WinRE is up to date and healthy
- WinRE receives updates alongside Windows, so a failed or skipped update can leave an old or damaged image.
- If recent updates failed with errors mentioning the recovery environment, check the partition size and status (see **Troubleshooting**) and [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md).

### 6. Manage WinRE across a fleet (administrators)
- Include a WinRE health check (`reagentc /info`) in your device compliance or inventory reporting.
- Standardize the recovery partition layout and size in your **image or Autopilot** build so devices start with enough space.
- Record the WinRE status in the asset record for devices that fail the check.

Advanced administrators can add drivers or tools to the WinRE image using Microsoft's documented DISM process. This is a controlled, specialist task, so follow Microsoft's official guidance and your change process, and escalate if unsure.

### 7. Use media WinRE if the installed one is unavailable
1. Boot from official Windows installation or recovery media (use the manufacturer's boot menu method).
2. Choose **Repair your computer** (not **Install now**).
3. Continue to **Troubleshoot > Advanced options**.

This gives you the recovery tools even when the computer's own WinRE is missing. See [`windows-startup-repair.md`](windows-startup-repair.md) for what to do next.

---

## Troubleshooting

| Problem | Possible cause | What to do |
|---|---|---|
| `reagentc /info` shows **Disabled** | WinRE was disabled, or registration was lost | Run `reagentc /disable` then `reagentc /enable` |
| `reagentc /enable` says the WinRE image was not found | `Winre.wim` is missing | Escalate. The image may need to be restored from official Windows media or the manufacturer's recovery image |
| No recovery partition exists | Disk was reimaged, repartitioned, or never had one | Use media WinRE. Rebuilding a partition is a specialist task, so escalate |
| Recovery partition is too small | Layout set by the manufacturer or an old image | Escalate. Check Microsoft's current guidance on resizing and any published scripts |
| A Windows update fails and mentions recovery or the recovery environment | The partition lacks free space | Check partition size and free space, then escalate |
| **Reset this PC** fails with "Could not find the recovery environment" | WinRE disabled or missing | Re-register it (step 3), or use media WinRE |
| Computer boots into WinRE repeatedly | Boot problem or damaged start-up | See [`windows-startup-repair.md`](windows-startup-repair.md) |
| WinRE cannot see the disk | Missing storage driver | Use the approved driver through the proper process, or escalate |
| BitLocker asks for a recovery key in WinRE | The disk is encrypted and the key is needed to access it | Obtain it through the approved process |
| WinRE works but options are missing | Policy, customization, or an incomplete image | Compare with media WinRE and escalate |
| WinRE disappears after reimaging | The image didn't include a recovery partition | Fix the standard image, and re-register WinRE |

---

## Security Considerations

- Disabling WinRE removes an important recovery option, so do not turn it off without a documented reason and approval.
- Anyone with physical access can reach WinRE. This is one reason **BitLocker** and a firmware password matter, since encryption protects data inside the recovery tools.
- Protect **BitLocker recovery keys** and recovery media, and never put keys in tickets.
- Use **official** Windows media only. Unofficial images can contain malware.
- Do not change recovery configuration on a device involved in a **security incident** until the security team agrees.
- Command Prompt access in WinRE is powerful, so use it only as authorized and record what you did.

---

## When to Escalate

Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- The recovery partition is missing, too small, or damaged
- WinRE cannot be enabled, and media WinRE is needed regularly
- `Winre.wim` is missing and needs restoring
- Partition changes are needed
- WinRE-related update failures affect many devices
- WinRE cannot see the disk
- A security incident is suspected
- You need access or authority beyond your role

**Include in the escalation:** device and Windows version, `reagentc /info` output, partition layout (`Get-Partition`), errors seen, what you tried, whether data is backed up, and the business impact.

---

## Resolution

The task is complete when WinRE is **enabled**, registered to a valid location, **starts successfully**, and the status is recorded.

| Finding | Typical resolution |
|---|---|
| WinRE disabled | Disable and re-enable with `reagentc` |
| Image missing | Restore it through the approved process |
| Recovery partition missing | Use media WinRE; rebuild through a controlled process |
| Partition too small | Controlled resize, escalated, after backup |
| Update failures linked to recovery | Fix the space issue, then retry the update |
| Fleet-wide gaps | Add checks to compliance and update the standard image |

### Document the change
Record:

- Date, device, Windows version, and serial number
- `reagentc /info` output before and after
- Partition layout, if relevant
- Actions taken, and the approval
- Result and verification

> **Never** record BitLocker recovery keys or other secrets in the ticket.

---

## Verification

- [ ] `reagentc /info` shows **Enabled**
- [ ] The WinRE location is valid and points to a recovery partition
- [ ] A recovery partition of the right type and a suitable size exists
- [ ] WinRE starts when requested and returns to Windows normally
- [ ] Windows updates complete without recovery-related errors
- [ ] A BitLocker recovery key is available through the approved process
- [ ] Media WinRE is available as a backup option
- [ ] The device's asset record shows the WinRE status
- [ ] No partition or data was changed without a backup
- [ ] The ticket is updated

```cmd
reagentc /info
```

> **In plain English:** the emergency toolbox is on the device, switched on, and we've seen it open.

---

## Prevention

- **Check WinRE health regularly** and report it in compliance or inventory tools
- **Standardize the recovery partition** (layout and size) in your image or Autopilot build
- **Keep Windows updated** through a managed process, and investigate failed updates quickly
- **Avoid disabling WinRE** unless documented and approved
- **Back up** before any disk or partition changes
- **Keep recovery media and BitLocker keys ready** through approved processes
- **Record the WinRE status** when devices are set up (see [`laptop-setup-checklist.md`](../Runbooks/laptop-setup-checklist.md))
- **Test** that WinRE starts on a sample device after changing images or updates

---

## Lessons Learned

- **Check WinRE before you need it.** Finding it disabled during an emergency wastes time.
- **`reagentc /info` is the first command.** It shows the status and location at a glance.
- **Disable then enable fixes many registration problems.** It re-registers the image.
- **Partition size matters.** A recovery partition that is too small can break updates.
- **Don't resize partitions casually.** Back up and escalate.
- **Keep media as a backup plan.** Installation media gives you recovery tools when the installed WinRE is missing.
- **Encryption is part of recovery.** Have the BitLocker key available.
- **Standard images prevent problems.** Fix the build, not every device.

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Learn: Windows Recovery Environment (Windows RE) technical reference
- Microsoft Learn: REAgentC command-line options
- Microsoft Learn: Windows RE updates, recovery partition guidance, and Windows release health notes
- Microsoft Learn: Customize Windows RE (DISM) and UEFI/GPT disk partition layouts
- Microsoft Learn: BitLocker recovery overview
- Your organization's imaging, recovery, change management, and incident response procedures
