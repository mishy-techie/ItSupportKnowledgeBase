# Windows Startup Repair

**Summary:** What to do when a Windows computer will not start properly: boot errors, restart loops, "Preparing Automatic Repair", or "Operating system not found". This guide explains how Windows starts, how to reach the recovery tools, which repair options to try in order, and how to protect the user's data while you do it.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops, UEFI firmware, Windows Recovery Environment)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-safe-mode.md`](windows-safe-mode.md), [`windows-system-restore.md`](windows-system-restore.md), [`windows-system-restore-troubleshooting.md`](windows-system-restore-troubleshooting.md), [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md), [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** starting Windows is a chain: the firmware finds the drive, a small boot program loads Windows, and Windows loads its drivers and services. Startup Repair works out which link is broken and tries to fix it. If it can't, other tools in the same recovery menu can try.

---

## How Windows Starts (Quick Overview)

1. **Firmware (UEFI/BIOS)** checks the hardware and finds a boot device.
2. **Boot manager** reads the **Boot Configuration Data (BCD)**, which tells it where Windows is.
3. **Windows loader** starts the kernel and loads core drivers.
4. **Services and sign-in** start, and the desktop appears.

A failure at each stage looks different:

| Stage that fails | What the user sees |
|---|---|
| Firmware cannot find a drive | "No boot device found", "Operating system not found" |
| Boot configuration damaged | "Boot configuration data is missing", boot manager errors, Automatic Repair loop |
| Windows loader or drivers fail | Blue screen, `INACCESSIBLE_BOOT_DEVICE`, restart loop |
| Services or sign-in fail | Black screen, endless spinner, crash after the logo |

---

## Symptoms

A user may report:

- Computer shows "Preparing Automatic Repair" or "Diagnosing your PC" repeatedly
- "Your PC did not start correctly"
- "Operating system not found" or "No bootable device"
- "BOOTMGR is missing" or boot configuration errors
- Blue screen at start-up (see [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md))
- Stuck on the manufacturer logo or the Windows logo
- Starts, then restarts in a loop
- Black screen after the logo
- Problem began after an update, driver install, or power loss

---

## Prerequisites

Before starting, make sure you have:

- **Authorization:** approval to run recovery tools on the device
- **Data protection plan:** confirm backup status, and decide how data will be preserved before repairs that change the disk
- **BitLocker awareness:** encrypted devices ask for a recovery key in recovery tools. Obtain it through your approved process, and never record it in a ticket
- **Recovery media (if needed):** a Windows installation or recovery USB that matches the device, from an approved source
- **Information:** what happened before it began (update, new hardware, power loss, crash) and exact error messages
- **Awareness:** do not reset or reinstall Windows yet. Treat that as a last resort

---

## Implementation

Work through these in order. Stop and escalate if you suspect disk failure.

### 1. Record the symptoms
Note the exact message, error code, what you see, and what happened beforehand. Photograph the screen where it helps, making sure no sensitive information is visible.

### 2. Do the basic checks
- [ ] Disconnect USB drives, docks, and non-essential devices, then try again
- [ ] Confirm the power supply and battery are OK
- [ ] Check whether the firmware (BIOS/UEFI) sees the drive
- [ ] Check the **boot order**, and that the Windows boot entry is first
- [ ] Confirm the firmware settings have not changed (for example, boot mode or Secure Boot)

If the drive is **not detected in firmware**, treat it as a possible hardware failure and go to **When to Escalate**. Do not keep repeating repairs.

### 3. Reach the Windows Recovery Environment (WinRE)
- Windows normally enters WinRE automatically after repeated failed start-ups.
- If you can reach the sign-in screen, hold **Shift** and select **Restart**.
- Otherwise, boot from Windows installation or recovery media and choose **Repair your computer**.

In WinRE, go to **Troubleshoot > Advanced options**. You will see tools such as:

- **Startup Repair**
- **System Restore**
- **Uninstall Updates**
- **Command Prompt**
- **Startup Settings** (Safe Mode)
- **UEFI Firmware Settings**
- **Go back to the previous version** (after a feature update)

### 4. Protect the data first
If the data matters and is not backed up:

1. Consider copying key files before any repair, using an approved method (for example, from the WinRE command prompt to external storage).
2. If the disk looks unhealthy (strange noises, very slow, errors), stop and escalate for data recovery.

> **Note:** Drive letters in WinRE are often different from normal Windows. Check them before running any command.

### 5. Run Startup Repair
Choose **Startup Repair** and let it finish. It checks for common boot problems and tries to fix them.

- It may restart the computer several times.
- Do not power off while it runs.
- If it reports it could not repair the PC, check the log (step 6).

### 6. Read the Startup Repair log
In the WinRE **Command Prompt**, find the Windows drive letter (see step 7), then view:

```cmd
type D:\Windows\System32\Logfiles\Srt\SrtTrail.txt
```

Replace `D:` with the drive letter that holds Windows. The log names the root cause it found, such as a bad driver, a damaged file, or a disk problem.

### 7. Check the drive and find Windows
In the WinRE **Command Prompt**:

```cmd
diskpart
list volume
exit
```

Identify the volume that contains the `Windows` folder, and note its drive letter (it may not be `C:`).

Check the disk for errors (only with authorization, after considering data safety):

```cmd
chkdsk D: /scan
```

If disk errors appear, escalate before running repairs that write to the disk.

### 8. Repair the boot configuration
If the boot configuration is damaged (typical messages: BCD missing, "BOOTMGR is missing", Automatic Repair loops), an authorized technician can try the standard boot repair commands from WinRE:

```cmd
bootrec /scanos
bootrec /rebuildbcd
bcdboot D:\Windows
```

- `bootrec /scanos` looks for Windows installations.
- `bootrec /rebuildbcd` rebuilds the boot configuration.
- `bcdboot D:\Windows` recreates the boot files from the Windows folder (replace `D:` with the right letter).

Other options such as `bootrec /fixboot` can return "Access is denied" on UEFI systems. Follow Microsoft's current guidance, or escalate rather than guessing.

> **Warning:** Boot repair commands change the start-up configuration. Use them only when authorized, record each command and result, and make sure you've targeted the right disk.

### 9. Repair system files offline
If Windows files are damaged, run these from WinRE (adjust drive letters):

```cmd
sfc /scannow /offbootdir=D:\ /offwindir=D:\Windows
DISM /Image:D:\ /Cleanup-Image /RestoreHealth
```

Offline repair can need a repair source, and results vary. If it cannot complete, escalate.

### 10. Undo the recent change
If the problem began after a change:

- **Uninstall Updates:** removes the latest quality or feature update (with approval, and only if it matches the timing)
- **System Restore:** returns to an earlier restore point (see [`windows-system-restore.md`](windows-system-restore.md))
- **Safe Mode:** lets you remove a driver or program (see [`windows-safe-mode.md`](windows-safe-mode.md))

For a failed update, also see [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md).

### 11. Check the firmware and hardware
- Check the **boot mode** (UEFI vs legacy) and **Secure Boot** haven't been changed
- Reset firmware settings only if approved, and note the original values first
- Test memory and the drive with the manufacturer's diagnostics (if available)
- Consider firmware updates only through the manufacturer's approved process

### 12. Repair or reset as a last resort
If nothing worked:

1. **In-place repair upgrade** (keeps files and apps) using approved Windows media, after backing up data
2. **Reset this PC** or **reimage**, which may remove programs and, depending on the option, data
3. Follow your organization's change process, and get user approval before anything that could delete data

> **Warning:** Do not choose "Reset this PC" or reimage until data safety is settled.

### When to Escalate
Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- The drive is not detected, or it makes unusual noises
- Disk errors or signs of failure appear
- A BitLocker recovery key is not available
- Startup Repair and boot repair both fail
- WinRE is missing or damaged
- Several devices fail to start after the same update or change
- Data recovery is needed
- Malware or a security incident is suspected
- The fix requires authority beyond your role

**Include in the escalation:** device and Windows version, exact error and symptoms, what happened before, steps tried and the results, Startup Repair log findings, drive status, encryption status, and data importance.

---

## Common Scenarios

| Symptom | Possible cause | What to try |
|---|---|---|
| "Operating system not found" | Drive not detected, wrong boot order, or damaged boot data | Check firmware, boot order, drive health, then boot repair |
| Automatic Repair loop | Damaged system files, drivers, or boot data | Startup Repair log, offline repair, undo recent change |
| `INACCESSIBLE_BOOT_DEVICE` | Storage driver, disk, or boot configuration | Recent changes, drive health, Safe Mode |
| Starts after logo then restarts | Faulty driver or update | Uninstall update, Safe Mode, System Restore |
| Black screen after the logo | Display driver or profile problem | Safe Mode, driver rollback |
| Failure after a Windows update | Update problem | Uninstall update; see update troubleshooting |
| Failure after power loss | File system or boot data corruption | Startup Repair, `chkdsk`, boot repair |
| Drive missing from firmware | Hardware or connection fault | Escalate immediately |
| Asked for a BitLocker key | Boot change or tampering | Use the approved process; do not guess |

---

## Resolution

The task is complete when Windows starts normally, the user can sign in, and the original problem no longer occurs.

| Finding | Typical resolution |
|---|---|
| Boot order or firmware setting changed | Restore the correct setting |
| Boot configuration damaged | Boot repair (authorized) |
| Corrupted system files | Offline SFC and DISM |
| Bad update or driver | Uninstall update or driver |
| Problem began after a change | System Restore or rollback |
| Disk errors | Protect data, then repair or replace |
| Drive not detected | Hardware repair or replacement |
| Beyond repair | In-place repair or reimage (with data safe and approval) |

### Document the change
Record:

- Date, user, device, and Windows version
- Symptoms and what happened beforehand
- Tools and commands used, in order, with results
- Data protection actions
- Final resolution and verification
- Escalation details, if any

> **Never** record passwords or BitLocker recovery keys in the ticket.

---

## Verification

- [ ] Symptoms and error messages recorded
- [ ] Data backup status confirmed before repairs
- [ ] Firmware and boot order checked
- [ ] Repair steps recorded with results
- [ ] Windows starts and signs in normally
- [ ] Computer restarts cleanly more than once
- [ ] Event Viewer shows no new critical boot errors
- [ ] User files and applications confirmed
- [ ] Security tools and management agents running
- [ ] User confirms normal operation
- [ ] Ticket updated, and escalation completed if required

> **In plain English:** the computer starts reliably, the user's files are safe, and we know what was wrong.

---

## Prevention

- **Keep reliable backups** so a failed start never means lost data
- **Use managed, tested updates and drivers** (see [`windows-update-administration.md`](windows-update-administration.md))
- **Keep System Protection on** and create restore points before risky changes
- **Keep Windows Recovery Environment healthy.** Check its status with `reagentc /info` (elevated)
- **Use UPS or reliable power** for critical desktops, and avoid forced shutdowns
- **Monitor disk health and free space**
- **Keep recovery media and BitLocker information ready** through approved processes
- **Document firmware settings** for standard devices
- **Record recurring boot failures** by model and update

---

## Lessons Learned

- **Protect data before repairing.** Repairs can make recovery harder.
- **Read the Startup Repair log.** It often names the cause.
- **Check the drive and the firmware first.** A missing drive isn't a software problem.
- **Verify drive letters in WinRE.** They are often different from normal Windows.
- **Record every command.** It helps you reverse things and helps the next technician.
- **Don't jump to reset or reimage.** Try the least destructive steps first.
- **Have the BitLocker key available.** Recovery tools often ask for it.
- **Many devices failing means a bigger problem**, such as a bad update or policy.

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Learn: Windows Recovery Environment (Windows RE) technical reference
- Microsoft Support: Advanced startup options and Startup Repair
- Microsoft Learn: `bootrec`, `bcdboot`, `diskpart`, and `reagentc`
- Microsoft Learn: BitLocker recovery overview
- Microsoft Learn: DISM and System File Checker (offline use)
- Your organization's recovery, backup, and incident response procedures
