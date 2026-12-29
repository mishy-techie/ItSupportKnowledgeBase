# Windows 10 and Windows 11 Administration

**Summary:** Windows 10 and Windows 11 are administered in largely the same way, so most guides in this Knowledge Base apply to both. This guide covers **what differs**: hardware requirements, lifecycle and support status, where tools and settings live, security features, and how to plan and run a move from Windows 10 to Windows 11.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops, managed through Group Policy, Intune, or similar)

**Tested on:** _Add the Windows 10 and Windows 11 versions and builds you tested on, and the date._

**Related documents:** [`windows-update-administration.md`](windows-update-administration.md), [`windows-system-information.md`](windows-system-information.md), [`windows-administrative-tools.md`](windows-administrative-tools.md), [`windows-device-manager.md`](windows-device-manager.md), [`windows-group-policy-basics.md`](windows-group-policy-basics.md), [`windows-reset-and-reinstallation.md`](windows-reset-and-reinstallation.md), [`windows-recovery-options.md`](windows-recovery-options.md), [`laptop-setup-checklist.md`](../Runbooks/laptop-setup-checklist.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** day to day, Windows 10 and 11 work the same behind the scenes, so the same fixes usually work for both. The differences that matter to an administrator are *can this computer run Windows 11*, *is this version still supported*, and *where did Microsoft move the menu*.

---

## Why One Guide

Windows 10 and Windows 11 share the same core, tools, commands, and management methods. Separate "Windows 10 administration" and "Windows 11 administration" guides would repeat the rest of this Knowledge Base. So this guide records only the **differences**, and the rest of the Windows guides apply to both. Where a menu name or location differs, the other guides tell you to check what you see on screen.

---

## Support Status and Lifecycle

| Topic | Windows 10 | Windows 11 |
|---|---|---|
| **Current status** | **Standard support ended on 14 October 2025.** The last feature version is **22H2** | Supported. Receives regular feature and quality updates |
| **Security updates** | Regular free security updates have ended. Extended Security Updates (ESU) programs have limited terms and conditions | Monthly quality and security updates |
| **Feature updates** | None planned beyond 22H2 | Yearly feature update cadence |
| **Lifecycle per version** | Fixed (ended) | Each feature version has its own support period, which differs by edition (generally longer for Enterprise and Education) |

> **Note:** Support dates, ESU terms, and servicing periods change. Check Microsoft's current lifecycle and release health pages before making decisions. Some special editions (such as long-term servicing channel versions) follow separate lifecycles.

**Why this matters:** a computer that no longer receives security updates is a growing risk. Plan to **upgrade eligible devices** to Windows 11, and **replace or isolate** devices that cannot be upgraded, according to your organization's risk decisions.

---

## Hardware Requirements for Windows 11

Windows 11 has stricter minimum requirements than Windows 10. In summary (verify against Microsoft's current documentation):

| Requirement | Minimum |
|---|---|
| **Processor** | 1 GHz or faster, 2 or more cores, on a **compatible 64-bit processor** (the list of supported processors is limited) |
| **Memory** | 4 GB |
| **Storage** | 64 GB or more |
| **Firmware** | **UEFI** with **Secure Boot** capability |
| **TPM** | **Trusted Platform Module (TPM) 2.0** |
| **Graphics** | DirectX 12 compatible, with a WDDM 2.0 driver |
| **Display** | Larger than 9 inches, HD (720p) |
| **Internet and account** | Some editions need internet and a Microsoft account at first set-up. Check current requirements |

### How to check a device
```powershell
Get-ComputerInfo | Select-Object CsName, OsName, OsVersion, OsBuildNumber
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores
(Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory / 1GB
Get-PhysicalDisk | Select-Object FriendlyName, MediaType, Size
Confirm-SecureBootUEFI
Get-Tpm | Select-Object TpmPresent, TpmReady
```

Microsoft also provides the **PC Health Check** app and Intune and Configuration Manager readiness reports for checking many devices. See [`windows-system-information.md`](windows-system-information.md).

> **Warning:** Unsupported workarounds that install Windows 11 on ineligible hardware can leave devices without updates or support. Don't use them on managed devices.

---

## Where Things Differ for Administrators

| Area | Windows 10 | Windows 11 |
|---|---|---|
| **Start menu and taskbar** | Classic Start with live tiles. Taskbar can be moved and customized | Centered Start with pinned apps and recommendations. Taskbar is more limited |
| **Settings and Control Panel** | Settings app plus Control Panel | Settings app takes over more areas. Many Control Panel pages are still there |
| **Admin tools folder** | **Windows Administrative Tools** | **Windows Tools** (see [`windows-administrative-tools.md`](windows-administrative-tools.md)) |
| **Right-click Start (Win + X)** | Shows common tools and a PowerShell option | Shows common tools and **Terminal (Admin)** |
| **Terminal** | Windows PowerShell and Command Prompt in separate windows | **Windows Terminal** is the default host for Command Prompt and PowerShell |
| **Task Manager** | Classic layout | Redesigned, with **Efficiency mode** (see [`windows-process-management.md`](windows-process-management.md)) |
| **File Explorer** | Classic ribbon | Simplified command bar, new right-click menu with a **Show more options** entry, and tabs in later versions |
| **Default apps** | Default apps by file type and app | Default apps settings reorganized (see [`windows-file-associations.md`](windows-file-associations.md)) |
| **Widgets, Chat, and other consumer features** | Limited | Present in some builds, and often controlled or removed by policy in organizations |

Most commands, administrative consoles (`services.msc`, `eventvwr.msc`, `devmgmt.msc`, and so on), PowerShell, and registry locations work in **both**.

---

## Security Differences

| Feature | Notes |
|---|---|
| **TPM 2.0 and Secure Boot** | Required for Windows 11. Optional (but recommended) on Windows 10 |
| **Virtualization-based security** | Features such as **memory integrity** (HVCI) are more commonly enabled by default on new Windows 11 devices |
| **Device encryption and BitLocker** | Available on both. New Windows 11 devices commonly turn encryption on automatically where requirements are met. Keep recovery keys in your approved location |
| **Windows Hello** | Available on both. More commonly set up on Windows 11 devices |
| **Smart App Control** | A Windows 11 feature on some clean installs that blocks untrusted apps. Check how it interacts with your approved software |
| **Security baselines and policies** | Microsoft publishes baselines per Windows version. Use the one that matches each device (see [`windows-local-security-policy.md`](windows-local-security-policy.md) and [`windows-group-policy-basics.md`](windows-group-policy-basics.md)) |

Don't switch these features off to make an installation or app work. Use the approved exception process.

---

## Prerequisites (for an upgrade project)

Before moving devices from Windows 10 to Windows 11, make sure you have:

- **Authorization and a plan:** an approved project with owners, a schedule, and a rollback approach
- **A device inventory:** model, age, Windows version, and readiness results (see [`windows-system-information.md`](windows-system-information.md))
- **Application inventory and compatibility testing**
- **Driver and firmware plans** for each hardware model
- **Backups and restore points** for user data
- **A pilot group** of representative users
- **Support readiness:** the Service Desk knows what is changing and when
- **A communication plan** for users

---

## Implementation

### 1. Take stock
- [ ] List Windows 10 devices, their versions, and who uses them
- [ ] Check each against the Windows 11 requirements
- [ ] Record which devices **can** be upgraded in place, which need replacing, and which are unsupported for other reasons

### 2. Check applications and drivers
- [ ] Test business-critical applications on Windows 11
- [ ] Identify drivers and firmware that need updates (see [`windows-device-manager.md`](windows-device-manager.md))
- [ ] Check security and management agents are supported

### 3. Choose the approach
| Approach | When to use it |
|---|---|
| **In-place upgrade** (through Windows Update, Intune, or media) | Eligible devices where files, apps, and settings should be kept |
| **Reimage or reset** | When a clean build is wanted, or the device has problems (see [`windows-reset-and-reinstallation.md`](windows-reset-and-reinstallation.md)) |
| **Replace the device** | When the hardware can't run Windows 11, or is due for refresh |

### 4. Pilot first
1. Upgrade a small, representative group.
2. Watch for problems with applications, drivers, printing, VPN, and sign-in.
3. Fix issues and update your build and documentation.
4. Roll out in rings (see [`windows-update-administration.md`](windows-update-administration.md)).

### 5. Control the rollout
- Use a **feature update policy** in Intune or Windows Update for Business to choose the target version, and to hold devices that aren't ready
- Use Group Policy where devices are managed that way
- Keep one main management method per device

### 6. Prepare users and support
- Tell users what will change (Start menu, taskbar, right-click menu), and when
- Give the Service Desk short guides for the common "where did it go?" questions
- Remind users to save work before the restart

### 7. Back out safely
After an in-place upgrade, Windows usually keeps the previous version for a limited time (by default, about ten days), so **Go back** may be possible. See [`windows-recovery-options.md`](windows-recovery-options.md). After that, the options are System Restore (if it exists), a reset, or a reimage.

### 8. Update your standards
- Update images, Autopilot profiles, and checklists (see [`laptop-setup-checklist.md`](../Runbooks/laptop-setup-checklist.md))
- Update Group Policy and Intune settings for Windows 11
- Review security baselines and policies
- Update documentation, and record the Windows version in the asset record

### 9. Manage Windows 10 devices that remain
For devices that cannot move yet:

- Record them and their risk
- Consider ESU enrolment where appropriate and approved (check Microsoft's current terms)
- Limit their exposure: segment the network, restrict sensitive work, and apply extra monitoring
- Set a firm replacement or retirement date

---

## Troubleshooting

| Problem | Possible cause | What to do |
|---|---|---|
| Windows 11 upgrade is not offered | Hardware or policy doesn't meet requirements, or a feature update policy holds it | Check readiness, TPM, Secure Boot, processor, and update policy |
| "This PC can't run Windows 11" | TPM, processor, Secure Boot, or memory | Check each requirement. See the device's firmware settings with care |
| TPM or Secure Boot appears disabled | Disabled in firmware | Enable it only through the approved process, and note BitLocker recovery may be needed |
| Upgrade fails or rolls back | Drivers, disk space, security software, or damaged files | See [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md) and [`sfc-and-dism-system-file-repair.md`](sfc-and-dism-system-file-repair.md) |
| An application stops working after the upgrade | Compatibility | Test, update, or use compatibility options. Escalate to the application owner |
| Users can't find a setting or tool | Menus moved | Use the quick guides and [`windows-administrative-tools.md`](windows-administrative-tools.md) |
| Policies behave differently | Different policy versions or defaults | Check that Group Policy templates and Intune policies cover Windows 11 |
| Device doesn't meet requirements and can't be replaced yet | Budget or lifecycle | Treat as a risk, with ESU or isolation, and a retirement date |

---

## Security Considerations

- **Unsupported operating systems are a security risk.** Without security updates, new vulnerabilities remain open. Track and limit exposure.
- **Don't use unofficial methods** to bypass Windows 11 requirements on managed devices, or unofficial media.
- **Keep BitLocker recovery keys available** before firmware changes (such as enabling TPM or Secure Boot).
- **Upgrade media must be official.**
- **Keep security tools supported and running** through the upgrade.
- **Review local administrators, services, and policies** after large changes.
- Never record passwords or recovery keys in tickets.

---

## When to Escalate

Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- A critical application fails on Windows 11, and there is no workaround
- Many devices fail the same upgrade
- Devices that handle sensitive data can't be upgraded and remain on an unsupported version
- Firmware changes are needed on many devices
- Policy or management conflicts appear during rollout
- A security incident is suspected
- Decisions need authority beyond your role (budget, risk acceptance, ESU)

**Include in the escalation:** device counts and models, Windows versions, requirement failures, error codes, application impacts, what you tried, and the business risk.

---

## Resolution

The task is complete when devices are on a supported Windows version (or are documented exceptions with a plan), key applications work, standards are updated, and the project is documented.

| Finding | Typical resolution |
|---|---|
| Eligible device on Windows 10 | Upgrade in place, or reimage |
| Ineligible hardware | Replace, or manage as an exception with limited exposure |
| Application incompatibility | Update, fix, or replace the application |
| Driver or firmware issue | Update through the approved process |
| Policy gap | Update Group Policy or Intune for Windows 11 |
| User confusion | Provide quick guides and support |

### Document the work
Record:

- Device inventory and readiness results
- Upgrade approach, ring or pilot results, and dates
- Exceptions: devices staying on Windows 10, the risk decision, and review date
- Policy and image changes
- Problems found and how they were fixed

---

## Verification

- [ ] Devices are inventoried, with readiness recorded
- [ ] Pilot results reviewed before wider rollout
- [ ] Applications, printing, VPN, and sign-in tested on Windows 11
- [ ] Devices upgraded show the expected Windows version and build
- [ ] Security features (TPM, Secure Boot, encryption, endpoint protection) are working
- [ ] Management and compliance reporting show the devices as healthy
- [ ] Windows 10 exceptions are documented with a plan and date
- [ ] Standards, images, and documentation are updated
- [ ] Users and the Service Desk were informed
- [ ] The ticket or project record is updated

> **In plain English:** every device is on a supported version, or is a known, recorded exception with a plan, and everything still works.

---

## Prevention

- **Track support dates** for every Windows version in use, and plan upgrades early
- **Buy hardware that meets current requirements** with some headroom
- **Keep a rolling device refresh plan**
- **Keep an application compatibility process** ready for each new version
- **Keep images, policies, and documentation current**
- **Use managed, staged update rings** so each feature update is tested first
- **Monitor compliance** and report on versions in use

---

## Lessons Learned

- **Same tools, different menus.** Most skills carry over from Windows 10 to 11.
- **Hardware decides the timeline.** Find out which devices can't upgrade early.
- **Support dates are real deadlines.** Unsupported systems accumulate risk.
- **Pilot first.** Application and driver surprises show up in small groups.
- **Back out is time-limited.** Know the window before you start.
- **Don't bypass requirements on managed devices.**
- **Document exceptions.** An undocumented old device is a hidden risk.
- **Check the current lifecycle information** before big decisions.

### My notes
_Add your own lessons here from lab exercises or real projects:_

- 

---

## References

- Microsoft Learn: Windows 11 requirements and specifications, and the PC Health Check app
- Microsoft Lifecycle: Windows 10 and Windows 11 support dates
- Microsoft Learn: Windows release health and known issues
- Microsoft Learn: Plan for Windows 11, and Windows feature update management in Intune and Windows Update for Business
- Microsoft Learn: Windows 10 Extended Security Updates (ESU) program
- Your organization's hardware, lifecycle, risk, and change management policies
