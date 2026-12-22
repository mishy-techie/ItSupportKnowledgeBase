# Windows Reset and Reinstallation

**Summary:** Resetting or reinstalling Windows is the last resort for fixing a badly damaged system, and the standard way to prepare a computer for a new user. This guide explains the options from least to most destructive, how to decide between them, how to protect data first, how to carry out each option, and what to do afterward.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops, managed or unmanaged, with or without Microsoft Intune or Windows Autopilot)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-startup-repair.md`](windows-startup-repair.md), [`windows-safe-mode.md`](windows-safe-mode.md), [`windows-system-restore.md`](windows-system-restore.md), [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md), [`windows-system-information.md`](windows-system-information.md), [`laptop-setup-checklist.md`](../Runbooks/laptop-setup-checklist.md), [`employee-offboarding.md`](../Runbooks/employee-offboarding.md), [`new-employee-onboarding.md`](../Runbooks/new-employee-onboarding.md), [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** a reset or reinstall is like replacing a damaged engine instead of repairing it. It often works, but it takes time and can destroy data and settings, so you try the gentler repairs first and always protect the user's files before you start.

---

## Choosing the Right Option

Always use the **least destructive option that will fix the problem**.

| Order | Option | What it does | Data and apps |
|---|---|---|---|
| 1 | Restart, Safe Mode, uninstall a bad update or driver | Removes one cause | Kept |
| 2 | **System Restore** | Rewinds Windows settings and programs to an earlier point | Personal files kept; later programs and drivers removed |
| 3 | **SFC and DISM** | Repairs damaged Windows files | Kept |
| 4 | **In-place repair upgrade** | Reinstalls Windows over itself | Files, apps, and settings can be kept |
| 5 | **Reset this PC: Keep my files** | Reinstalls Windows | Personal files kept; **apps and settings removed** |
| 6 | **Reset this PC: Remove everything** | Reinstalls Windows and wipes user data | **Everything removed** |
| 7 | **Clean install or reimage** | Wipes the drive and installs Windows (or the company image) from media | **Everything removed** |

Related repair steps: [`windows-safe-mode.md`](windows-safe-mode.md), [`windows-system-restore.md`](windows-system-restore.md), [`windows-startup-repair.md`](windows-startup-repair.md).

### When a reset or reinstall is appropriate
- Windows is damaged and repairs have failed
- The problem is deep and recurring, with no clear cause
- The computer is being **reassigned**, **returned**, **sold**, or **retired**
- Malware has been dealt with and the security team approves a rebuild
- A standard image is being applied to bring a device into line with the organization's build

### When it is not appropriate
- A single application problem, which can be fixed more simply
- Hardware faults (a failing drive or bad memory will cause the same problems after a reinstall)
- Before data is backed up and the user has approved
- While a **security investigation or legal hold** is open (see **Security Considerations**)

---

## Prerequisites

Before starting, make sure you have:

- **Authorization:** approval from the owner, and from your organization's change process where required. Do not wipe a device without clear approval
- **Confirmed ownership:** it is a company device, or you have the owner's consent
- **Data protection plan:** a verified backup (see step 1)
- **Recovery information:** the **BitLocker recovery key**, through your approved process. Never record it in a ticket
- **Account and licence details:** what accounts, licences, and applications the user needs afterward
- **Management details:** whether the device is enrolled in Intune, Autopilot, or similar. A reset may need to be done through that system
- **Media (if needed):** official Windows installation media, built from an approved source
- **Power and time:** laptops plugged in, and enough time. A reset can take a long time
- **Device information:** model, Windows version, and serial number (see [`windows-system-information.md`](windows-system-information.md))

---

## Implementation

### 1. Back up the data first
Resetting or reinstalling can delete everything. **Verify the backup works** before proceeding.

Check for:

- [ ] Documents, desktop, downloads, and other user folders
- [ ] Files stored locally in cloud-synced folders (confirm they have finished syncing)
- [ ] Browser bookmarks, saved settings, and email archives
- [ ] Application data, licences, and any product keys held by the user
- [ ] Wi-Fi and VPN profiles, certificates, and mapped drive details
- [ ] A list of installed applications (`winget list` or Settings > Apps)
- [ ] Data in other local drives or partitions

Use an approved backup method. Don't copy business data to personal or unapproved storage.

### 2. Record what is on the device
For later restoration and asset records:

```powershell
Get-ComputerInfo | Select-Object CsName, OsName, OsVersion, OsBuildNumber
Get-CimInstance Win32_BIOS | Select-Object SerialNumber
winget list
```

### 3. Prepare accounts and management
- **BitLocker:** make sure the recovery key is available through the approved process
- **Managed devices:** check how the device should be reset. Use the management platform's reset action (for example, Intune **Wipe** or **Autopilot Reset**) where your organization requires it
- **Accounts:** make sure the user can sign in again to the accounts they need afterward, and that multifactor authentication methods are not tied only to this device
- **Reassigned or returning devices:** follow [`employee-offboarding.md`](../Runbooks/employee-offboarding.md) so access is removed and records are updated

### 4. Reset this PC (Windows starts)
1. Open **Settings > System > Recovery** (in Windows 10, **Settings > Update & Security > Recovery**).
2. Next to **Reset this PC**, select **Reset PC** (or **Get started**).
3. Choose:
   - **Keep my files:** reinstalls Windows and keeps personal files, but removes apps and settings
   - **Remove everything:** removes personal files, apps, and settings
4. Choose how Windows is reinstalled:
   - **Cloud download:** downloads a fresh copy of Windows (needs a good connection, and can fix damaged local files)
   - **Local reinstall:** rebuilds from the files on the device (faster, but depends on those files being healthy)
5. Review the options. On some computers, you can also choose whether to **restore preinstalled apps** that came with the device.
6. For **Remove everything**, check the additional settings. **Clean data** takes longer but is more thorough, and is advised when the device is leaving your control.
7. Confirm and start. Keep the computer plugged in and **do not turn it off**.

Menu names change between Windows versions, so check what you see on screen.

### 5. Reset this PC (Windows will not start)
1. Enter the Windows Recovery Environment (see [`windows-startup-repair.md`](windows-startup-repair.md)).
2. Choose **Troubleshoot > Reset this PC**.
3. Follow the same options as above.
4. BitLocker-encrypted devices may ask for the recovery key.

### 6. In-place repair upgrade
This reinstalls Windows files while keeping personal files, apps, and most settings. It is often the best option for a damaged but working system.

1. Back up the data first.
2. Get an official Windows installation image that matches the installed edition, language, and architecture. Use an approved source.
3. Mount the image (double-click an ISO file, or use the installation media).
4. Run `setup.exe` from the media **inside Windows**.
5. When asked what to keep, choose **Keep personal files and apps**.
6. Let it finish and restart as needed.
7. Run Windows Update afterward.

Choose the media carefully. Installing an older version than the one on the device can cause failures.

### 7. Clean install or reimage
Use this when you must start from a completely clean state, or apply the organization's standard image.

**Using Windows installation media:**
1. Create bootable media from an official source (such as Microsoft's installation media creation tool).
2. Disconnect external drives, so the wrong drive isn't selected.
3. Start the computer from the media (follow the manufacturer's boot menu method) and select the language and options.
4. Choose **Custom: Install Windows only**.
5. Select the **correct** disk and partitions carefully. Deleting partitions erases their data permanently.
6. Let Windows install, and complete the setup.

**Using the organization's image or provisioning:** follow your standard process (for example, Windows Autopilot or an approved image) so the device is built the same way every time. See [`laptop-setup-checklist.md`](../Runbooks/laptop-setup-checklist.md).

> **Warning:** Storage controller drivers may be needed during install if the drive is not shown. Get them from the manufacturer through an approved source.

### 8. After the reset or reinstall
Work through [`laptop-setup-checklist.md`](../Runbooks/laptop-setup-checklist.md). In outline:

- [ ] Complete Windows setup and confirm **activation**
- [ ] Install Windows updates and approved drivers (see [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md) if updates fail)
- [ ] Enroll in device management and apply policies
- [ ] Turn on **encryption** and store recovery information per policy
- [ ] Confirm the security baseline: antivirus, firewall, Secure Boot, and TPM
- [ ] Install approved applications and licences
- [ ] Restore the user's data from the backup
- [ ] Reconnect Wi-Fi, VPN, mapped drives, printers, and MFA
- [ ] Update the asset record
- [ ] Test everything with the user

### 9. Dispose, reassign, or return devices
When a device leaves the user or the organization:

- Use **Remove everything** with the thorough **Clean data** option, or your organization's approved sanitization method
- For disposal, follow your organization's media sanitization policy (for example, guidance aligned to NIST SP 800-88)
- Confirm that the device is removed from management systems and that records and licences are updated
- Record the date, method, and who carried it out

---

## Troubleshooting

| Problem | Possible cause | What to do |
|---|---|---|
| "There was a problem resetting your PC" | Windows Recovery Environment damaged or disabled | Check `reagentc /info` and enable it with `reagentc /enable` (elevated); repair with SFC and DISM; or use installation media |
| "Could not find the recovery environment" | WinRE missing or disabled | As above, or use installation media |
| Reset is stuck at a percentage | Slow disk, update, or hardware issue | Wait a long time first, keep plugged in; if clearly stuck, escalate before forcing a restart |
| Reset fails and rolls back | Damaged system files, disk errors, or third-party software | Try **Cloud download**, repair first, or use installation media |
| Drive not shown during install | Missing storage driver | Load the approved manufacturer storage driver |
| Windows is not activated afterward | Licence or edition mismatch | Check the edition, connectivity, and the licensing method used |
| BitLocker asks for a recovery key | Boot or firmware change | Obtain it through the approved process |
| Device does not re-enroll in management | Enrollment or Autopilot issue | Check connectivity, registration, and the management console |
| Problems continue after a reset | Hardware fault or wrong diagnosis | Test memory and drive; escalate |
| Missing network or other drivers | Windows doesn't have the driver | Use an approved driver source on another device |
| User data missing afterward | Backup incomplete or not restored | Check the backup and restore process |

If a reset or reinstall fails repeatedly, or the drive shows errors, **stop and protect the data** before trying anything else.

---

## Security Considerations

- **Do not wipe a device involved in a security incident** until the security team agrees. Resetting destroys evidence. Preserve first, as directed.
- **Check for legal holds or retention rules** before wiping data.
- **Handle backups as sensitive data.** Store them in approved locations, and delete temporary copies when they are no longer needed.
- **Use trusted installation media only.** Unofficial Windows images can contain malware.
- **Protect recovery keys.** Never put BitLocker keys or passwords in tickets.
- **Remote resets are powerful.** Confirm you have the right device and approval before using remote wipe options.
- **A reset is not a malware cure-all.** Some threats can persist in firmware or through other devices. Follow the security procedure.

---

## When to Escalate

Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- Data is valuable and not backed up, or a backup cannot be verified
- The drive shows errors, is not detected, or the reset fails repeatedly
- A security incident or malware is suspected
- A legal hold or retention requirement may apply
- A BitLocker recovery key is not available
- The device is managed and a reset cannot be done through the proper channel
- Many devices need the same rebuild (for example, after a bad update)
- The fix needs approval or access beyond your role

**Include in the escalation:** device, user, and Windows version; the problem and what you tried; backup status; encryption status; the option considered and why; and the business impact.

---

## Resolution

The task is complete when Windows is installed and healthy, the device is set up and managed, the user's data and applications are restored, and the original problem is gone.

### Document the change
Record:

- Date, user, device, and serial number
- Reason for the reset or reinstall, and approval
- Option chosen, and why gentler options were not used
- Backup location and verification (without secrets)
- Steps taken and the outcome
- Post-reset configuration and testing
- Asset record updates

> **Never** record passwords, BitLocker recovery keys, or other secrets in the ticket.

---

## Verification

- [ ] Approval recorded and ownership confirmed
- [ ] Gentler options considered and recorded
- [ ] Backup verified before the reset
- [ ] Recovery key available through the approved process
- [ ] Reset or reinstall completed without errors
- [ ] Windows activated
- [ ] Updates and drivers installed
- [ ] Device enrolled and compliant in management
- [ ] Encryption turned on and recovery information stored per policy
- [ ] Security tools running
- [ ] Applications installed and licensed
- [ ] User data restored and checked
- [ ] Network, VPN, printers, and sign-in tested
- [ ] Original problem resolved
- [ ] Asset records updated
- [ ] User confirms normal operation
- [ ] Ticket updated

> **In plain English:** the computer is rebuilt, protected, and set up again, the user's files are back, and the original problem is gone.

---

## Prevention

- **Keep reliable, tested backups** so a rebuild never means lost data
- **Use cloud sync or redirected folders** so user data is not tied to one device
- **Use a standard image or Autopilot** so a rebuild is quick and consistent
- **Document application lists and licences** for each role
- **Keep System Protection on** and use restore points before risky changes
- **Keep Windows Recovery Environment healthy** (`reagentc /info`)
- **Keep Windows, drivers, and applications updated** through managed processes
- **Monitor disk and system health** so failures are caught early
- **Keep recovery media and BitLocker recovery information ready** through approved processes
- **Record recurring rebuilds** to find the root cause (a model, driver, or update)

---

## Lessons Learned

- **Back up first, then check the backup.** An unverified backup is not a backup.
- **Use the gentlest option that works.** An in-place repair often saves hours.
- **"Keep my files" still removes apps and settings.** Tell the user.
- **A rebuild won't fix hardware faults.** Test the drive and memory if problems return.
- **Cloud download is more reliable** when local files are damaged.
- **Check licences, accounts, and MFA** before wiping, not after.
- **Don't wipe evidence.** Security incidents need the security team's say first.
- **Record the reason and approval.** It shows the rebuild was justified.
- **Use the checklist afterward.** Skipping encryption and security steps is a common mistake.

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Support: Reset your PC, Recovery options in Windows
- Microsoft: Windows installation media creation tool and Windows installation guidance
- Microsoft Learn: Windows Autopilot, Autopilot Reset, and Microsoft Intune device wipe
- Microsoft Learn: `reagentc` (Windows Recovery Environment configuration) and BitLocker recovery overview
- NIST SP 800-88, Guidelines for Media Sanitization
- Your organization's backup, change management, data retention, device disposal, and incident response policies
