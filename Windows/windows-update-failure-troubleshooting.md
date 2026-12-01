# Windows Update Failure Troubleshooting

**Summary:** Windows Update keeps a computer secure and stable, so a failed, stuck, or endlessly repeating update is a real risk, not just an annoyance. This guide explains how Windows Update works, how to find out why an update failed, and how to fix it safely, from simple checks to repairing the update system itself.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops, managed or unmanaged, with or without WSUS, Microsoft Intune, or Group Policy)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`slow-computer-troubleshooting.md`](../Runbooks/slow-computer-troubleshooting.md), [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md), [`laptop-setup-checklist.md`](../Runbooks/laptop-setup-checklist.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** Windows Update downloads fixes and security improvements, then installs them when the computer restarts. When it fails, the usual causes are not enough disk space, a damaged update download, a blocked connection, or a conflict with other software. This guide checks those causes from the easiest to the most involved.

---

## How Windows Update Works (Quick Overview)

Understanding the basic flow makes troubleshooting much easier:

1. **Scan:** Windows checks an update source (Microsoft, WSUS, or a cloud management service) for available updates.
2. **Download:** Update files are saved to a temporary folder (`C:\Windows\SoftwareDistribution`).
3. **Install:** Some changes are applied immediately, others are staged.
4. **Restart:** Windows completes the installation during a restart, which is why users see "Working on updates".
5. **Report:** The result is recorded in update history and logs.

Key components:

| Component | What it does |
|---|---|
| **Windows Update service** (`wuauserv`) | Finds, downloads, and installs updates |
| **Background Intelligent Transfer Service** (`BITS`) | Downloads updates in the background |
| **Cryptographic Services** (`CryptSvc`) | Checks that updates are genuine |
| **Windows Modules Installer** (`TrustedInstaller`) | Installs and changes Windows components |
| **SoftwareDistribution folder** | Temporary storage for downloaded updates |
| **Component store** (`WinSxS`) | The store of Windows system components |

---

## Symptoms

A user may report:

- Update fails with an error code
- Update is stuck at a percentage ("Downloading 0%", "Installing 30%")
- The same update fails and retries repeatedly
- Computer is stuck on "Working on updates" or "Undoing changes made to your computer"
- "We couldn't complete the updates. Undoing changes"
- Updates are "pending restart" for days
- Windows Update is blank, spins forever, or will not open
- The computer is slow or crashes after an update (see [`slow-computer-troubleshooting.md`](../Runbooks/slow-computer-troubleshooting.md) and [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md))

---

## Prerequisites

Before starting, make sure you have:

- **Information from the user:** the exact error code and message, update name or KB number, when it began, and what happened just before (power loss, forced shutdown)
- **Access:** local administrator rights on the computer
- **Tools:** Settings, Event Viewer, Services, and an elevated Command Prompt or PowerShell
- **Management details:** whether updates come directly from Microsoft or from WSUS, Intune, Group Policy, or another managed source
- **Backup status:** confirm the user's important data is backed up before any repair that changes system files
- **Approved sources:** your organization's approved process for manual update downloads

> **Note:** On managed devices, update behavior may be controlled by policy. Do not override it without authorization.

---

## Troubleshooting / Implementation

Work through these in order. Record what you try and the result of each step.

### 1. Record the error
Note the **error code** (for example, `0x80070002`), the update name or KB number, and what the user saw. The code is the best clue to the cause.

Common error codes (verify against Microsoft documentation for your Windows version):

| Error code | Typical meaning | Where to start |
|---|---|---|
| `0x80070070` | Not enough disk space | Free up space (step 3) |
| `0x80070002` / `0x80070003` | A file is missing or the update cache is damaged | Reset update components (step 8) |
| `0x80070005` | Access denied | Permissions, security software, system file repair |
| `0x80073712` | Component store file is missing or damaged | DISM and SFC (step 7) |
| `0x800f081f` | Source files for the repair could not be found | DISM with a repair source, or escalate |
| `0x800f0922` | Update could not be completed, often system partition space, or a VPN or .NET issue | Check disk and system partition, disconnect VPN |
| `0x8024402c` / `0x80244022` | Cannot reach the update server, or the server is busy | Network, proxy, and WSUS checks (step 10) |
| `0x80070bc2` / "pending restart" | A restart is required to finish | Restart (step 2) |

### 2. Check the basics
- [ ] **Restart** the computer, since some updates only finish after a restart
- [ ] Computer is plugged in (laptops need power for large updates)
- [ ] Internet connection works (see [`wi-fi-connectivity.md`](../Runbooks/wi-fi-connectivity.md))
- [ ] Date, time, and time zone are correct (a wrong clock can break the download)
- [ ] VPN is disconnected if the problem began while on VPN (where policy allows)
- [ ] Updates are not paused

### 3. Check free disk space
Low space is one of the most common causes. Feature updates need many gigabytes of free space.

```powershell
Get-PSDrive C | Select-Object @{n='UsedGB';e={[math]::Round($_.Used/1GB,1)}}, @{n='FreeGB';e={[math]::Round($_.Free/1GB,1)}}
```

If space is low, use **Settings > System > Storage** or Disk Cleanup to remove temporary files and previous update leftovers. Do not delete business data or system files without approval.

### 4. Review update history and the error log
Check what Windows recorded.

- **Settings > Windows Update > Update history** shows failed updates and their codes
- **Event Viewer** > Applications and Services Logs > Microsoft > Windows > **WindowsUpdateClient** > Operational

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-WindowsUpdateClient/Operational' -MaxEvents 20 |
  Select-Object TimeCreated, Id, Message
```

List installed updates:

```powershell
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 10
```

For a detailed log (the output file is created on the desktop):

```powershell
Get-WindowsUpdateLog
```

### 5. Run the built-in troubleshooter
Open **Settings > System > Troubleshoot > Other troubleshooters** and run **Windows Update**. It fixes simple problems automatically. Record what it reports, even if it says nothing was found.

### 6. Check the update services
In an elevated window:

```powershell
Get-Service -Name wuauserv, bits, cryptsvc, TrustedInstaller, UsoSvc | Select-Object Name, Status, StartType
```

Services should not be disabled. If one is disabled and policy allows, set it to its normal start type and start it. Do not change service settings you do not understand.

### 7. Repair Windows system files
Damaged system files cause many update failures. In an elevated window:

```cmd
DISM /Online /Cleanup-Image /RestoreHealth
sfc /scannow
```

Run DISM first, let it finish (it can take a while), then run SFC. Restart and try the update again. If DISM reports it cannot find source files, escalate.

### 8. Reset the Windows Update components
Use this when updates are stuck, repeatedly fail, or the update cache looks damaged. It stops the update services and renames the two folders that hold downloaded updates, so Windows rebuilds them.

Run in an **elevated** Command Prompt:

```cmd
net stop wuauserv
net stop cryptSvc
net stop bits
net stop msiserver

ren C:\Windows\SoftwareDistribution SoftwareDistribution.old
ren C:\Windows\System32\catroot2 catroot2.old

net start wuauserv
net start cryptSvc
net start bits
net start msiserver
```

Then restart the computer and check for updates again.

> **Warning:** This clears the update history list in the interface and forces updates to download again, so it can take a while and use bandwidth. Only do this if authorized. The renamed `.old` folders can be deleted later once updates work.

### 9. Check for a pending restart or a stuck installation
If an update is stuck on "Installing" or "Working on updates":

1. **Wait first.** Large updates can take a long time. Do not power the computer off while it shows progress.
2. If there has been no change for a long period (follow your organization's guidance), restart the computer.
3. If Windows is rolling back ("Undoing changes"), let it finish.
4. If Windows cannot start normally, use Windows recovery options (see [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md)) and protect the user's data first.

### 10. Check the update source and network
- **Direct from Microsoft:** check the proxy, firewall, and DNS settings, and test internet access.
- **Managed (WSUS, Intune, Group Policy):** check whether the device can reach the management server, whether it is assigned to the right update group, and whether the update has been approved.

To see which update policies apply to the device:

```cmd
gpresult /r
```

Policies that point the device to the wrong update server, or block updates, are a common cause on managed computers. Fixing these usually needs the endpoint or infrastructure team.

> **Warning:** The Windows Update policy settings are stored in the registry. Do not edit them by hand unless authorized, and back up the registry or create a restore point first.

### 11. Check for software and hardware conflicts
- Check whether **security software** or a firewall blocks the update (do not disable protection permanently)
- For feature updates, disconnect non-essential USB devices, docks, and external drives
- Check **Device Manager** for driver warnings
- Check that the system has an up-to-date BIOS or firmware where the update requires it
- On encrypted devices, firmware or BIOS updates can trigger a BitLocker recovery prompt. Make sure the recovery key is available through your approved process, and never record it in a ticket

### 12. Install the update manually (if approved)
If a single update keeps failing and policy allows, the update can be installed from the **Microsoft Update Catalog** using its KB number.

- Download only from the official Microsoft catalog
- Match the update to the correct Windows version and system type
- Follow your organization's change process

Never download updates from unofficial or third-party websites.

### 13. Roll back a problem update (if authorized)
If a recently installed update caused problems (see [`slow-computer-troubleshooting.md`](../Runbooks/slow-computer-troubleshooting.md) or [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md)):

1. Confirm that the problems began right after the update.
2. Get authorization. Security updates should not be removed without approval.
3. Uninstall through **Settings > Windows Update > Update history > Uninstall updates**, or by command:

```cmd
wusa /uninstall /kb:<KB-number>
```

4. Report the problem to the update management team so the update can be paused or investigated.

### 14. Repair in place (last resort)
If the update system remains broken after the steps above, an **in-place repair upgrade** reinstalls Windows while keeping files and applications. It is a major step.

- Back up the user's data first
- Use official Windows installation media from an approved source
- Follow your organization's change process
- Consider escalation first

### When to escalate
Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- Several computers fail the same update (possible bad update, server, or policy problem)
- WSUS, Intune, or Group Policy settings appear wrong
- DISM cannot repair the component store, or errors persist after repair
- Windows will not start after an update
- The device is out of support or cannot take the update (see **Prevention**)
- A security-related update is overdue on many devices
- Security software or policy blocks updates
- Hardware, storage, or firmware problems are suspected
- The fix needs authority or access you do not have

**Include in the escalation:** device and Windows version and build, the error code, update name or KB number, when it began, the troubleshooting you did and the results, relevant log entries, whether other devices are affected, and the update source (Microsoft, WSUS, Intune, or other).

### Common update scenarios

| Symptom | Possible cause | What to check |
|---|---|---|
| Fails with `0x80070070` | Low disk space | Free space, Storage settings |
| Stuck at the same percentage | Damaged update cache or slow download | Wait, then reset update components |
| Fails repeatedly, same update | Damaged update files or system files | DISM and SFC, reset components |
| "Undoing changes" loop | Failed install or driver conflict | Let rollback finish, check drivers, review logs |
| Cannot check for updates | Network, proxy, or update service problem | Services, connectivity, policy |
| Update page is blank | Damaged components or services stopped | Troubleshooter, services, reset components |
| Fails only on one computer | Local corruption or configuration | Local checks in this guide |
| Fails on many computers | Update source, policy, or the update itself | WSUS, Intune, or Group Policy, and escalate |
| Update causes slowness or crashes | Driver or update incompatibility | Roll back (if authorized) and report |
| Windows 10 device missing updates | Operating system out of support | See Prevention |

---

## Resolution

Apply the fix that matches the finding:

| Finding | Typical resolution |
|---|---|
| Pending restart | Restart and recheck |
| Low disk space | Free space, then retry |
| Damaged system files | DISM and SFC, then retry |
| Damaged update cache | Reset the update components |
| Update service stopped or disabled | Restore the normal service state (if authorized) |
| Wrong or blocked update source | Correct the policy or server settings, or escalate |
| Security software conflict | Follow policy, escalate for an approved exception |
| Single update keeps failing | Install manually from the Microsoft Update Catalog (if approved) |
| Update caused problems | Roll back (if authorized) and report |
| Widespread failure | Treat as an incident and escalate |
| Cannot be repaired | In-place repair or reimage (with backup and approval) |

### Document the ticket
Record:

- Date and time reported, user, device, and Windows version and build
- Error code, update name, and KB number
- Troubleshooting performed, and changes made (including any registry, service, or folder changes)
- Result and verification
- Escalation details, if any

> **Never** record passwords, BitLocker recovery keys, tokens, or other secrets in the ticket.

---

## Verification

- [ ] Error code and update recorded
- [ ] Disk space checked
- [ ] Update history and logs reviewed
- [ ] System files checked (DISM and SFC) where appropriate
- [ ] Update services running normally
- [ ] Update source and policy checked on managed devices
- [ ] Fix applied and any changes documented
- [ ] Windows Update shows the device as up to date, or the specific update as installed
- [ ] Computer restarted and no update is waiting to restart
- [ ] Computer is stable, with no new errors after the update
- [ ] Applications still work as expected
- [ ] User confirms normal operation
- [ ] Ticket updated, and escalation completed if required

Quick checks:

```powershell
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 5
Get-WinEvent -LogName 'Microsoft-Windows-WindowsUpdateClient/Operational' -MaxEvents 5 | Select-Object TimeCreated, Id, Message
```

> **In plain English:** the update installed, the computer restarted normally, and everything still works.

---

## Prevention

- **Keep enough free disk space**, and alert on low space
- **Use a managed, staged rollout** (test group first, then wider deployment) so a bad update is caught early
- **Keep devices restarted regularly** so updates can finish
- **Keep drivers and firmware up to date** through approved sources
- **Maintain reliable backups** so a failed update never means lost data
- **Monitor update compliance** and investigate devices that are repeatedly behind
- **Document update policies**, including who approves updates and how problems are reported
- **Retire or upgrade unsupported devices and operating systems.** Windows 10 reached the end of its standard support on 14 October 2025, and devices that cannot move to a supported version or enrol in an extended security updates programme no longer receive regular security updates. Check Microsoft's current guidance for the latest position.
- **Educate users** to avoid powering off during updates and to restart when asked

---

## Lessons Learned

- **The error code is the best clue.** Record it before trying anything.
- **Check the simple things first.** A restart and free disk space fix many failures.
- **Be patient with large updates.** Interrupting an update can make things worse.
- **Repair before reset.** DISM and SFC are less disruptive than resetting components or reinstalling.
- **Many computers failing means a bigger problem.** Look at the update source, policy, or the update itself.
- **Managed devices follow policy.** Don't override it without authorization.
- **Document every change.** Renamed folders, service changes, and registry edits need to be recorded.
- **Never download updates from unofficial sites.** Use the Microsoft Update Catalog.
- **Don't disable updates as a fix.** It trades one problem for a security risk.

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Learn: Troubleshoot problems updating Windows, and Windows Update error code reference
- Microsoft Learn: Windows Update architecture and components
- Microsoft Learn: DISM, System File Checker (SFC), and `Get-WindowsUpdateLog`
- Microsoft Update Catalog (for manual downloads of official updates)
- Microsoft Learn: Windows Update for Business, WSUS, and Microsoft Intune update management
- Microsoft: Windows 10 end of support and extended security updates guidance
- Your organization's patching, change management, and incident response procedures
