# Windows Administrative Tools

**Summary:** Windows includes a set of built-in tools for managing the computer, such as Computer Management, Services, Event Viewer, Device Manager, and Registry Editor. This guide is a **map of those tools**: what each is for, how to open it quickly, which Windows editions include it, and which detailed guide to read next. It also covers running them safely with administrator rights.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops, PowerShell)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-computer-management.md`](windows-computer-management.md), [`windows-administration-troubleshooting-checklist.md`](windows-administration-troubleshooting-checklist.md), [`windows-local-security-policy.md`](windows-local-security-policy.md), [`windows-group-policy-basics.md`](windows-group-policy-basics.md), [`windows-registry-basics.md`](windows-registry-basics.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** these are the "toolbox drawers" of Windows. This guide tells you what is in each drawer, how to open it fast, and which tool fits which job.

---

## Finding the Tools

You can reach most tools in several ways:

| Method | How |
|---|---|
| **Run dialog** | Press **Win + R**, type the tool's command (such as `services.msc`), and press Enter |
| **Start menu search** | Type the tool's name |
| **Right-click the Start button** | A menu lists common tools (Device Manager, Disk Management, Computer Management, Event Viewer, and others) |
| **Windows Tools folder (Windows 11)** | **Settings > System** or Control Panel > **Windows Tools** lists many of them. In Windows 10 this is **Windows Administrative Tools** |
| **Command line** | Type the command in Command Prompt or PowerShell |

Menu locations change between Windows versions, so check what you see on screen.

---

## Tool Map

| Tool | Command | What it is for | Guide |
|---|---|---|---|
| **Computer Management** | `compmgmt.msc` | One console with many tools, including Disk Management, Local Users and Groups, and Shared Folders | [`windows-computer-management.md`](windows-computer-management.md) |
| **Task Manager** | `taskmgr` | Running programs, resource use, start-up apps | [`windows-process-management.md`](windows-process-management.md) |
| **Resource Monitor** | `resmon` | Detailed live CPU, memory, disk, and network use | [`windows-resource-monitor.md`](windows-resource-monitor.md) |
| **Event Viewer** | `eventvwr.msc` | Logs of errors, warnings, and sign-ins | [`windows-event-viewer.md`](windows-event-viewer.md) |
| **Services** | `services.msc` | Background Windows services | [`windows-services-management.md`](windows-services-management.md) |
| **Task Scheduler** | `taskschd.msc` | Automated tasks | [`windows-task-scheduler.md`](windows-task-scheduler.md) |
| **Device Manager** | `devmgmt.msc` | Hardware and drivers | [`windows-device-manager.md`](windows-device-manager.md) |
| **Disk Management** | `diskmgmt.msc` | Disks, partitions, and volumes | [`windows-computer-management.md`](windows-computer-management.md) |
| **Local Users and Groups** | `lusrmgr.msc` | Local accounts and groups (not on Home) | [`windows-computer-management.md`](windows-computer-management.md) |
| **Local Security Policy** | `secpol.msc` | Local security settings (not on Home) | [`windows-local-security-policy.md`](windows-local-security-policy.md) |
| **Local Group Policy Editor** | `gpedit.msc` | Local policy settings (not on Home) | [`windows-group-policy-basics.md`](windows-group-policy-basics.md) |
| **Registry Editor** | `regedit` | Windows and application settings database | [`windows-registry-basics.md`](windows-registry-basics.md) |
| **System Information** | `msinfo32` | Hardware, software, and firmware summary | [`windows-system-information.md`](windows-system-information.md) |
| **System Configuration** | `msconfig` | Start-up options, including Safe boot | [`windows-safe-mode.md`](windows-safe-mode.md) |
| **System Properties** | `sysdm.cpl` | Computer name, system protection, environment variables | [`windows-system-restore.md`](windows-system-restore.md), [`windows-environment-variables.md`](windows-environment-variables.md) |
| **Performance Monitor** | `perfmon` | Counters and trends over time | [`windows-resource-monitor.md`](windows-resource-monitor.md) |
| **Reliability Monitor** | `perfmon /rel` | Timeline of crashes and failures | [`windows-event-viewer.md`](windows-event-viewer.md) |
| **Windows Memory Diagnostic** | `mdsched.exe` | Memory testing at restart | [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md) |
| **Credential Manager** | `control /name Microsoft.CredentialManager` | Saved sign-ins | [`windows-credential-manager.md`](windows-credential-manager.md) |
| **Remote Desktop Connection** | `mstsc` | Connecting to another computer (where allowed) | See your remote access procedures |
| **Windows Security** | Start menu search | Antivirus, firewall, and device security status | See your endpoint security procedures |
| **Recovery tools** | `reagentc /info`, `rstrui.exe` | Recovery environment and System Restore | [`windows-recovery-options.md`](windows-recovery-options.md), [`windows-recovery-environment.md`](windows-recovery-environment.md) |

> **Edition note:** Windows **Home** lacks several tools, including Local Users and Groups, Local Security Policy, and the Local Group Policy Editor.

---

## Prerequisites

Before using these tools, make sure you have:

- **Authorization:** you are allowed to inspect and change this device
- **The right account:** an administrator account for changes, used only when needed
- **A clear purpose:** know what you are looking for, or changing, and why
- **Awareness of management:** on managed devices, settings may be controlled by Group Policy or Intune
- **A backup and rollback plan** for any change (see [`windows-administration-troubleshooting-checklist.md`](windows-administration-troubleshooting-checklist.md))

---

## Implementation

### 1. Run tools with the right privileges
Many tools show information without administrator rights, but changes need elevation.

- **Right-click** a tool and choose **Run as administrator**, or
- Open **Windows Terminal, PowerShell, or Command Prompt as administrator** and start the tool from there
- Approve the **User Account Control (UAC)** prompt. Never approve a prompt you did not trigger yourself

To run a tool as a different user (where policy allows), hold **Shift**, right-click it, and choose **Run as different user**.

### 2. Use the principle of least privilege
- Use a **standard account** for everyday work, and an **administrator account** only for administrative tasks
- Don't leave elevated windows open
- Close tools when you have finished

### 3. Look first, then change
Most tools let you view information safely. Start by reading, and only change settings when you understand the effect and have approval.

### 4. Pick the right tool for the job

| You want to... | Use |
|---|---|
| See what is slowing the computer | Task Manager, then Resource Monitor |
| See what went wrong and when | Event Viewer, Reliability Monitor |
| Check or restart a background service | Services |
| Fix a hardware or driver problem | Device Manager |
| Check disks and free space, or add a drive | Disk Management |
| Manage local accounts and groups | Local Users and Groups |
| Check device specifications | System Information |
| Change security rules | Local Security Policy, or Group Policy (centrally) |
| Boot into Safe Mode for testing | System Configuration, or Advanced startup |
| Run a job automatically | Task Scheduler |
| Change a low-level setting | Registry Editor, with great care |

### 5. Use PowerShell alongside the graphical tools
PowerShell can do most of the same jobs, and is better for repeating tasks and for recording exactly what you did. Typical commands: `Get-Service`, `Get-Process`, `Get-WinEvent`, `Get-PnpDevice`, `Get-Disk`, `Get-LocalUser`, `Get-ScheduledTask`, and `Get-ComputerInfo`. See the individual guides for examples.

### 6. Administer other computers (if authorized)
Several tools can connect to another computer, for example, **Computer Management > Connect to another computer**, and PowerShell with `-ComputerName`. Remote administration needs permissions, network access, and often firewall rules. Use only approved methods and accounts, and record what you do.

---

## Troubleshooting

| Problem | Possible cause | What to do |
|---|---|---|
| A tool is "not found" or won't open | Windows Home edition, or the tool is removed or blocked by policy | Check the edition and policy. Use another supported method |
| "Access denied" or can't change settings | Not elevated, or controlled by policy | Run as administrator, and check Group Policy or Intune |
| The tool opens but is empty or greyed out | Missing rights, or managed settings | Check permissions and management |
| A setting reverts | Central management | Change it at the source (see [`windows-group-policy-basics.md`](windows-group-policy-basics.md)) |
| Can't connect to a remote computer | Firewall, permissions, or network | Check access rights and connectivity, and use an approved method |
| UAC prompts keep appearing | Normal for administrative tasks | Don't disable UAC. Keep the number of tasks small |

---

## Security Considerations

- Administrative tools are powerful. **Anything you can change, an attacker with your account can change too.** Protect administrator accounts with strong authentication.
- **Use separate admin accounts** where possible, and avoid browsing the web or reading email in an elevated session.
- **Never turn off UAC** as a convenience.
- **Don't run unknown scripts or commands** in an elevated window.
- **Audit administrative activity** where possible, and record your own changes.
- **Treat unexpected administrator accounts, services, tasks, or settings** as something to report.
- Remove administrator rights when a task is complete.

---

## When to Escalate

Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- A change needs authority you don't have
- Tools are blocked or disabled on a device that needs them
- You find unexpected administrator accounts, services, or tasks
- A change may affect many users or critical systems
- A security incident is suspected
- You are unsure of the impact of a change

---

## Resolution

The task is complete when you used the right tool, got the information or made the change you needed, and recorded it.

### Document the work
Record:

- Date, device, and Windows version
- The tool used, and why
- What you looked at or changed
- Original and new values, where changed
- Result and verification

---

## Verification

- [ ] The right tool was used for the job
- [ ] You were authorized, and used the right account
- [ ] Changes were planned, backed up, and recorded
- [ ] Elevated windows were closed afterward
- [ ] The result was checked after a restart where relevant
- [ ] The ticket is updated

> **In plain English:** you picked the right tool, used it carefully, and left a record of what you did.

---

## Prevention

- **Standardize the tools and methods** your team uses
- **Use central management** for settings that affect many devices
- **Limit who has administrator rights**
- **Keep an up-to-date list** of approved tools and their purposes
- **Train staff** on the tools, in a lab, before real incidents
- **Review administrator accounts** regularly

---

## Lessons Learned

- **Knowing which tool to open** saves more time than knowing how to use any single one.
- **`Win + R` and a command** is the fastest way in.
- **Elevate only when needed,** and close the window afterward.
- **Look before you change.**
- **A greyed-out setting usually means management.**
- **PowerShell leaves a record;** clicking does not.
- **Home edition has fewer tools.** Check the edition first.

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Learn: Windows administrative tools and Microsoft Management Console (MMC)
- Microsoft Support: Windows Tools, Task Manager, and System Configuration
- Microsoft Learn: Remote Server Administration Tools (RSAT) and PowerShell remoting
- Microsoft Learn: User Account Control overview
- Your organization's privileged access, change management, and security policies
