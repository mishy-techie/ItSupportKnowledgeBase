# Windows System Information

**Summary:** Before you can fix or manage a Windows computer, you need to know what it is: which Windows version and build, what hardware, how it is set up, and what is installed. This guide explains the built-in tools for collecting that information, what each one is best for, and how to share it safely.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops, PowerShell)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-update-administration.md`](windows-update-administration.md), [`windows-services-management.md`](windows-services-management.md), [`laptop-setup-checklist.md`](../Runbooks/laptop-setup-checklist.md), [`slow-computer-troubleshooting.md`](../Runbooks/slow-computer-troubleshooting.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** this is the "spec sheet" for a computer. Good support starts with knowing exactly what you are looking at, and good escalation notes include it.

---

## Why It Matters

- **Troubleshooting:** many problems depend on the Windows version, hardware, or firmware.
- **Compatibility:** you can check whether a device can run a newer Windows version or an application.
- **Asset records:** accurate details for the asset inventory.
- **Escalation:** the next team needs device details to continue (see [`incident-escalation.md`](../Runbooks/incident-escalation.md)).
- **Security and compliance:** confirm encryption, Secure Boot, TPM, and update status.

---

## What to Collect

| Category | Typical details |
|---|---|
| **Identity** | Computer name, domain or workgroup, current user |
| **Operating system** | Edition, version (for example, 23H2), build number, system type (64-bit) |
| **Hardware** | Manufacturer, model, serial number, processor, memory, storage, graphics |
| **Firmware** | BIOS or UEFI version, boot mode, Secure Boot state |
| **Security** | TPM status, BitLocker status, antivirus and firewall status |
| **Network** | Adapters, IP configuration, connection type |
| **Software and updates** | Installed programs, recent updates |
| **State** | Last boot time (uptime), free disk space |

---

## Prerequisites

Before starting, make sure you have:

- **Authorization:** permission to inspect the device, and special permission for remote collection
- **Access:** a standard user account is enough for most checks. Some need administrator rights
- **A safe place to store the results,** such as the ticket or asset system
- **Awareness:** system reports contain identifying information (see **Sharing Information Safely**)

---

## Implementation

### 1. Quick check: Windows version and build
Press **Win + R**, type `winver`, and press Enter. Or open **Settings > System > About**, which also shows device specifications and the device name.

```powershell
Get-ComputerInfo | Select-Object CsName, OsName, OsVersion, OsBuildNumber, OsArchitecture
```

### 2. Full overview: System Information (msinfo32)
```cmd
msinfo32
```

The **System Summary** page shows the OS, BIOS version and mode, Secure Boot state, memory, and more. Expand the categories on the left for hardware resources, components, and software environment.

Useful extras:

```cmd
msinfo32 /report C:\Temp\sysinfo.txt
msinfo32 /nfo C:\Temp\sysinfo.nfo
```

The first saves a text report and the second saves a file that opens in System Information.

### 3. Command-line summary: systeminfo
```cmd
systeminfo
```

This lists the OS, hotfixes, boot time, hardware summary, and network adapters. It works on older and newer Windows versions.

### 4. PowerShell (best for scripting and detail)
```powershell
# Overall summary
Get-ComputerInfo

# Manufacturer, model, memory
Get-CimInstance Win32_ComputerSystem | Select-Object Manufacturer, Model, TotalPhysicalMemory

# Serial number and BIOS version
Get-CimInstance Win32_BIOS | Select-Object SerialNumber, SMBIOSBIOSVersion, ReleaseDate

# Processor
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors

# Disks
Get-PhysicalDisk | Select-Object FriendlyName, MediaType, Size, HealthStatus
Get-PSDrive C | Select-Object @{n='UsedGB';e={[math]::Round($_.Used/1GB,1)}}, @{n='FreeGB';e={[math]::Round($_.Free/1GB,1)}}

# Uptime
(Get-Date) - (Get-CimInstance Win32_OperatingSystem).LastBootUpTime
```

> **Note:** The older `wmic` command is deprecated and is not available by default on newer Windows versions. Use the PowerShell commands above instead.

### 5. Security and firmware checks
```powershell
Confirm-SecureBootUEFI        # True if Secure Boot is on (fails on non-UEFI systems)
Get-Tpm                       # TPM present, ready, enabled
Get-BitLockerVolume           # Encryption status (administrator rights needed)
Get-NetFirewallProfile | Select-Object Name, Enabled
Get-MpComputerStatus | Select-Object AntivirusEnabled, RealTimeProtectionEnabled
```

> **Note:** `Get-MpComputerStatus` reports Microsoft Defender only. If another security product is used, check its console.

### 6. Network details
```cmd
ipconfig /all
```

```powershell
Get-NetAdapter | Select-Object Name, InterfaceDescription, Status, LinkSpeed
```

### 7. Installed software and updates
```powershell
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 10
winget list
```

`winget list` shows installed applications where the Windows Package Manager is available. **Settings > Apps > Installed apps** shows the same in the interface.

### 8. Hardware devices and drivers
- **Device Manager** (`devmgmt.msc`): look for warning icons and unknown devices
- **DirectX Diagnostic Tool** (`dxdiag`): display, sound, and graphics details

```powershell
Get-CimInstance Win32_PnPSignedDriver | Where-Object { $_.DeviceName } | Select-Object DeviceName, DriverVersion, DriverDate -First 20
```

### 9. Check Windows 11 readiness
Windows 11 has minimum requirements, including a compatible 64-bit processor, 4 GB of memory, 64 GB of storage, UEFI firmware with Secure Boot, and TPM 2.0. Collect these details:

```powershell
Get-CimInstance Win32_Processor | Select-Object Name
(Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory / 1GB
Confirm-SecureBootUEFI
Get-Tpm | Select-Object TmPresent, TmpReady
```

Check Microsoft's current requirements and its compatibility tools before making upgrade decisions.

### 10. Collect from a remote computer (if authorized)
```powershell
Get-CimInstance -ClassName Win32_OperatingSystem -ComputerName <computer-name>
```

Remote collection needs permissions and network access, and should follow your organization's policy. Never use credentials you are not authorized to use.

### 11. Record the results
Add the relevant details to the ticket or asset record: device name, model, serial number, Windows version and build, key hardware, security state, and the date collected.

---

## Sharing Information Safely

System reports can contain:

- Computer and domain names
- Usernames
- Serial numbers and hardware IDs
- IP and MAC addresses
- Installed software lists

Before sharing outside your organization (for example, on a forum or with a vendor):

- Share only what is needed
- Remove or replace names, addresses, and serial numbers
- Use approved channels for support vendors
- Use fictional values in documentation and screenshots

> **Never** include passwords, BitLocker recovery keys, or tokens in system information shared in tickets.

---

## When to Escalate

Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- Hardware looks unhealthy (disk health warnings, memory errors)
- Security features (TPM, Secure Boot, encryption) are missing or misconfigured
- The device is out of support or cannot meet requirements
- Information indicates tampering or unauthorized software
- You need access beyond your role to collect or change something

---

## Common Scenarios

| Scenario | What to collect |
|---|---|
| Escalating a performance problem | OS build, RAM, disk type and free space, uptime |
| Checking Windows 11 readiness | CPU, RAM, storage, Secure Boot, TPM, UEFI |
| Updating the asset record | Model, serial number, device name, OS version |
| Investigating update failures | Build number, hotfix list, free space |
| Checking a laptop is compliant | Encryption, firewall, antivirus, Secure Boot |
| Starting a driver investigation | Device name, driver version and date |

---

## Resolution

The task is complete when the needed details are collected accurately, recorded in the right place, and shared only through approved channels.

### Document the findings
Record:

- Date collected and who collected it
- Device name, model, and serial number
- Windows edition, version, and build
- Hardware and security status relevant to the task
- Commands or tools used

---

## Verification

- [ ] Correct device identified (name and serial number match the record)
- [ ] Windows version and build recorded
- [ ] Hardware details recorded
- [ ] Security state recorded where relevant
- [ ] Results saved in the ticket or asset system
- [ ] Sensitive information removed before external sharing
- [ ] No passwords or recovery keys recorded

> **In plain English:** you know exactly what computer you are dealing with, and the details are written down safely.

---

## Prevention

- **Keep asset records accurate** and updated after hardware or OS changes
- **Collect details during setup** (see [`laptop-setup-checklist.md`](../Runbooks/laptop-setup-checklist.md))
- **Standardize what you record** with a simple template
- **Use central inventory tools** where available instead of collecting by hand
- **Review inventory regularly** for unsupported or non-compliant devices

---

## Lessons Learned

- **Version and build matter.** "Windows 11" is not enough. The exact build decides which fixes apply.
- **Prefer PowerShell to old tools.** `wmic` is deprecated.
- **Check the serial number against the record.** It catches wrong-device mistakes early.
- **System reports are sensitive.** Treat them like any identifying information.
- **Collect details before you start changing things.** It helps if you need to undo or escalate.

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Learn: System Information (`msinfo32`) and `systeminfo`
- Microsoft Learn: `Get-ComputerInfo` and CIM cmdlets (`Get-CimInstance`)
- Microsoft Learn: `Get-Tpm`, `Confirm-SecureBootUEFI`, `Get-BitLockerVolume`
- Microsoft: Windows 11 system requirements and compatibility guidance
- Your organization's asset management and data handling policies
