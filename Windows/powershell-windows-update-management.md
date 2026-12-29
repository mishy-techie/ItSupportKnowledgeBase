# PowerShell Windows Update Management

**Summary:** How to use PowerShell to **check, report on, and diagnose** Windows updates on one computer or many, what is built in, what needs a third-party module, and how to do it safely. PowerShell is excellent for reporting and diagnostics. It should **not** replace a managed update platform (Windows Update for Business, Intune, WSUS, or similar) for deploying updates.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops, Windows PowerShell 5.1 and PowerShell 7, with or without a managed update platform)

**Tested on:** _Add the Windows version, build, and PowerShell version you tested on, and the date._

**Related documents:** [`windows-update-administration.md`](windows-update-administration.md), [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md), [`sfc-and-dism-system-file-repair.md`](sfc-and-dism-system-file-repair.md), [`windows-task-scheduler.md`](windows-task-scheduler.md), [`windows-event-viewer.md`](windows-event-viewer.md), [`windows-services-management.md`](windows-services-management.md), [`windows-group-policy-basics.md`](windows-group-policy-basics.md), [`windows-registry-basics.md`](windows-registry-basics.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** PowerShell lets you ask a computer, or hundreds of computers, "which updates do you have, which are missing, and did the last one fail?" and get a clear answer you can save in a report. Telling computers *what to install and when* is better left to your update management platform.

---

## What PowerShell Is Good At (and Not)

| Task | PowerShell | Better handled by |
|---|---|---|
| See installed updates and Windows build | Excellent | |
| List updates **waiting to install** | Good (with the update COM API or a module) | |
| Read update history and failures | Excellent | |
| Check whether a **restart is pending** | Excellent | |
| Check update policy and services | Excellent | |
| Report across many computers | Good (with remoting) | |
| Diagnose a failing update | Good | [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md) |
| **Deploy updates to many devices, in stages, with approval and reporting** | Possible, but risky and hard to audit | Windows Update for Business, Intune, WSUS, or Configuration Manager (see [`windows-update-administration.md`](windows-update-administration.md)) |

---

## Prerequisites

Before starting, make sure you have:

- **Authorization:** permission to query (and especially to change) update settings on the devices involved
- **Administrator rights** for most update queries and any change
- **PowerShell basics:** you can run commands and read output
- **Knowledge of how updates are managed:** direct from Microsoft, or through WSUS, Intune, or Group Policy. Scripts must **not** fight the managed platform
- **For many computers:** PowerShell remoting enabled, network access, and approval
- **A test device** for any script you write or download
- **Awareness of script policy:** your organization's rules on running scripts and installing modules

> **Note:** Windows PowerShell 5.1 is built into Windows. PowerShell 7 is a separate install. Some update-related commands work only in Windows PowerShell 5.1, so test in the version you plan to use.

---

## Implementation

### 1. Check the Windows version and build
```powershell
Get-ComputerInfo | Select-Object CsName, OsName, OsVersion, OsBuildNumber
```

### 2. See installed updates
```powershell
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 15 HotFixID, Description, InstalledOn, InstalledBy
```

`Get-HotFix` is built in and quick. It does **not** list every kind of update (for example, some feature, .NET, and Defender updates), so treat it as a partial view.

### 3. Read the update history (including failures)
This uses the Windows Update Agent through its COM interface, with no extra module:

```powershell
$session  = New-Object -ComObject Microsoft.Update.Session
$searcher = $session.CreateUpdateSearcher()
$count    = $searcher.GetTotalHistoryCount()
$searcher.QueryHistory(0, [Math]::Min($count, 30)) |
  Select-Object Date, Title,
    @{n='Result';e={ switch ($_.ResultCode) { 1 {'In progress'} 2 {'Succeeded'} 3 {'Succeeded with errors'} 4 {'Failed'} 5 {'Aborted'} default {$_.ResultCode} } }},
    @{n='HResult';e={ '0x{0:X}' -f $_.HResult }}
```

The **HResult** is the error code to look up (see [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md)).

### 4. See updates waiting to install
```powershell
$session  = New-Object -ComObject Microsoft.Update.Session
$searcher = $session.CreateUpdateSearcher()
$result   = $searcher.Search("IsInstalled=0 and Type='Software' and IsHidden=0")
$result.Updates | Select-Object Title,
  @{n='KB';e={ $_.KBArticleIDs -join ',' }},
  IsDownloaded, RebootRequired
```

> **Note:** This searches the update source the device is configured to use (Microsoft, WSUS, or the cloud management service). On a managed device, the answer reflects what **that source** offers. A search can take a while, and needs network access to that source.

### 5. Check whether a restart is pending
A pending restart blocks and confuses many updates. These checks are read-only:

```powershell
$rebootKeys = @(
  'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\WindowsUpdate\Auto Update\RebootRequired',
  'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Component Based Servicing\RebootPending'
)
$rebootKeys | ForEach-Object { [pscustomobject]@{ Key = $_; Present = Test-Path $_ } }

(Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager' -Name PendingFileRenameOperations -ErrorAction SilentlyContinue) -ne $null
```

If a key is present, a restart is waiting. (`PendingFileRenameOperations` can also be set by other software, so treat it as a hint.)

### 6. Check the update services and policy
```powershell
Get-Service -Name wuauserv, bits, cryptsvc, UsoSvc | Select-Object Name, Status, StartType

Get-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate' -ErrorAction SilentlyContinue
```

The second command **reads** the policy keys. Don't edit them by hand (see [`windows-registry-basics.md`](windows-registry-basics.md) and [`windows-group-policy-basics.md`](windows-group-policy-basics.md)).

### 7. Read the Windows Update logs
```powershell
Get-WinEvent -LogName 'Microsoft-Windows-WindowsUpdateClient/Operational' -MaxEvents 30 |
  Select-Object TimeCreated, Id, LevelDisplayName, Message
```

For the detailed log (Windows PowerShell 5.1), which creates a readable file on the desktop:

```powershell
Get-WindowsUpdateLog
```

### 8. Report across many computers (if authorized)
```powershell
$computers = Get-Content C:\Reports\computers.txt   # one name per line

Invoke-Command -ComputerName $computers -ScriptBlock {
  [pscustomobject]@{
    Computer   = $env:COMPUTERNAME
    OsBuild    = (Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion').CurrentBuild
    LastUpdate = (Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 1).InstalledOn
    RebootPending = Test-Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\WindowsUpdate\Auto Update\RebootRequired'
  }
} -ErrorAction SilentlyContinue | Export-Csv C:\Reports\update-status.csv -NoTypeInformation
```

Notes:

- Remoting needs **WinRM** enabled and the right permissions, and only works for devices you are authorized to manage
- Devices that are off, on VPN, or unreachable will be missing. Record them separately
- Treat the report as **sensitive** (it lists device names and patch levels)

### 9. The `PSWindowsUpdate` module (third-party, needs approval)
A widely used community module, **PSWindowsUpdate**, adds commands such as `Get-WindowsUpdate`, `Install-WindowsUpdate`, and `Get-WUHistory`. It is **not made by Microsoft**.

If your organization approves it:

- Use it from an **approved, trusted repository** (some organizations mirror it internally), and **pin a specific reviewed version**
- Review the code and its behavior in a lab first
- Be especially careful with options that **install and restart automatically** (for example, `-AcceptAll` and `-AutoReboot`). An unplanned restart can cause data loss and outages
- Do not install modules from untrusted sources, and don't bypass trust prompts just to make an install succeed

```powershell
# Example (lab only, after approval): list available updates without installing
Get-WindowsUpdate
```

### 10. Things to avoid
- **`wuauclt /detectnow` and similar** older switches are deprecated and unreliable on current Windows versions
- **`UsoClient` commands** are not documented or supported for administrators to depend on
- **Scripts that edit update policy registry keys** to "force" behavior. These conflict with Group Policy and Intune
- **Forced installs and restarts in the working day**
- **Storing credentials in scripts**

### 11. Schedule reports, not changes
A scheduled **report** is a good use of automation: run a read-only script on a schedule and send the results to a secure location.

- Run it from [`windows-task-scheduler.md`](windows-task-scheduler.md) under a **dedicated, least-privilege service account**
- Write a log of each run, and handle errors
- Protect the script folder from user changes
- Test before scheduling

---

## Troubleshooting

| Problem | Possible cause | What to do |
|---|---|---|
| Command not found | Wrong PowerShell version, module not installed, or not elevated | Check the version, the module, and elevation |
| "Running scripts is disabled" | Execution policy | Follow your organization's policy. Don't weaken it to run a script |
| Search for updates is very slow or fails | Update source unreachable, services stopped, or policy | Check connectivity, services, and the configured source |
| `Get-HotFix` shows fewer updates than expected | It only lists some update types | Use the update history for the fuller picture |
| `Invoke-Command` fails | WinRM, firewall, permissions, or the device is off | Check remoting setup and access, and record unreachable devices |
| Results differ from what Settings shows | Different update sources or policy | Check how the device is managed |
| Module install fails | Repository trust, network, or policy | Don't bypass controls. Ask your administrator |
| A device keeps failing the same update | Underlying fault | See [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md) and [`sfc-and-dism-system-file-repair.md`](sfc-and-dism-system-file-repair.md) |

---

## Security Considerations

- **Scripts that change devices are powerful.** Review, test, and approve them like any other change.
- **Third-party modules carry supply-chain risk.** Use only approved ones, from trusted sources, at reviewed versions.
- **Don't download and run scripts from the internet** without reading them.
- **Never put passwords or tokens in scripts.** Use approved secret handling.
- **Keep execution policy and script signing in line with your organization's standard.** Don't switch them off.
- **Limit who can run remote commands,** and log what they run.
- **Reports are sensitive.** Store them securely, and share only through approved channels.
- **Unplanned reboots are an availability risk.** Don't use automatic restart options on production devices without approval.

---

## When to Escalate

Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- Many devices show the same failure or are missing the same update
- Policy and scripts conflict, or devices don't report to the management platform
- A critical security update cannot be deployed in time
- A script or module behaves unexpectedly, or an unapproved module is found
- Remote administration needs access or authority you don't have
- A device fails repeatedly after standard troubleshooting
- A security incident is suspected

**Include in the escalation:** device names or counts, Windows builds, the commands and output (sanitized), error codes, how updates are managed, what you tried, and the impact.

---

## Resolution

The task is complete when you have an accurate picture of update status (or the update problem is fixed), the output is saved securely, and any follow-up is assigned.

| Finding | Typical resolution |
|---|---|
| Updates pending and a restart required | Arrange a restart at an agreed time |
| Device behind on updates | Check its update source, services, and connectivity |
| Repeated failures | Diagnose using the troubleshooting guide |
| Policy or management conflict | Escalate to the endpoint team |
| Widespread gaps | Treat as an incident |

### Document the work
Record:

- Date, who ran the commands, and approval
- Devices covered, and those that couldn't be reached
- Commands or scripts used, and the version
- Findings and report location (securely stored)
- Actions and follow-ups

> **Never** record passwords or other secrets in documentation.

---

## Verification

- [ ] The work was authorized, and the update platform was respected
- [ ] Commands ran as an administrator, in the right PowerShell version
- [ ] Results were checked against Settings or the management console for a sample device
- [ ] Unreachable devices were identified
- [ ] No unapproved modules or scripts were used
- [ ] No unplanned restarts occurred
- [ ] Reports are stored securely
- [ ] The ticket is updated, and escalation completed if required

> **In plain English:** you have an accurate picture of update status, you didn't disrupt anyone getting it, and you know what to follow up.

---

## Prevention

- **Use a managed update platform** for deployment, and PowerShell for reporting
- **Schedule a regular, read-only compliance report**
- **Keep an approved, reviewed script library,** with version control and documentation
- **Pin and review any third-party modules**
- **Maintain remoting and permissions** for those who need them, and no one else
- **Keep devices restarted regularly** so updates can finish
- **Alert on devices that haven't updated** within your target window
- **Train staff** on both the commands and the risks

---

## Lessons Learned

- **PowerShell is for visibility more than deployment.** Let the update platform deploy.
- **`Get-HotFix` is only part of the picture.** Use update history too.
- **Check for a pending restart** before blaming the update.
- **Don't fight Group Policy or Intune** with scripts.
- **A third-party module is a trust decision,** not just a convenience.
- **Never auto-restart production devices** without agreement.
- **Record who was unreachable.** Missing devices are often the real problem.
- **Read-only first.** Reports are safe. Changes need approval.

### My notes
_Add your own lessons here from lab exercises or real deployments:_

- 

---

## References

- Microsoft Learn: Windows Update Agent (WUA) API overview
- Microsoft Learn: `Get-HotFix`, `Get-WinEvent`, `Get-WindowsUpdateLog`, and `Invoke-Command`
- Microsoft Learn: PowerShell remoting, execution policies, and about_Modules
- Microsoft Learn: Windows Update for Business, Intune update policies, and WSUS
- PSWindowsUpdate module documentation (PowerShell Gallery), where approved by your organization
- Your organization's scripting, change management, and incident response policies
