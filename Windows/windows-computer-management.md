# Windows Computer Management

**Summary:** Computer Management is a single Windows console that brings together several administrative tools. This guide focuses on the parts that **don't have their own guide**: **Disk Management**, **Local Users and Groups**, and **Shared Folders**, plus how to use the console to manage another computer. For the other tools in the console, it points to the detailed guides.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops, PowerShell). Local Users and Groups is not available on Windows Home.

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-administrative-tools.md`](windows-administrative-tools.md), [`windows-event-viewer.md`](windows-event-viewer.md), [`windows-services-management.md`](windows-services-management.md), [`windows-task-scheduler.md`](windows-task-scheduler.md), [`windows-device-manager.md`](windows-device-manager.md), [`windows-recovery-environment.md`](windows-recovery-environment.md), [`windows-local-security-policy.md`](windows-local-security-policy.md), [`employee-offboarding.md`](../Runbooks/employee-offboarding.md), [`new-employee-onboarding.md`](../Runbooks/new-employee-onboarding.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** Computer Management is a control room with several panels. Some panels, like Services and Event Viewer, are covered in other guides. This guide covers the remaining ones: the **disks**, the **local accounts**, and the **shared folders**.

---

## The Console at a Glance

Open it with `compmgmt.msc`, or right-click the Start button and choose **Computer Management**. Run it **as administrator** for changes.

| Section | Contents | Guide |
|---|---|---|
| **System Tools > Task Scheduler** | Automated tasks | [`windows-task-scheduler.md`](windows-task-scheduler.md) |
| **System Tools > Event Viewer** | Logs | [`windows-event-viewer.md`](windows-event-viewer.md) |
| **System Tools > Shared Folders** | Shares, sessions, and open files | **This guide** |
| **System Tools > Local Users and Groups** | Local accounts and groups | **This guide** |
| **System Tools > Performance** | Performance Monitor | [`windows-resource-monitor.md`](windows-resource-monitor.md) |
| **System Tools > Device Manager** | Hardware and drivers | [`windows-device-manager.md`](windows-device-manager.md) |
| **Storage > Disk Management** | Disks, partitions, and volumes | **This guide** |
| **Services and Applications > Services** | Windows services | [`windows-services-management.md`](windows-services-management.md) |
| **Services and Applications > WMI Control** | Advanced management settings | Specialist use. Escalate if unsure |

---

## Prerequisites

Before starting, make sure you have:

- **Authorization:** permission to inspect and change this device, and approval for changes on managed devices
- **Administrator rights,** used only when needed
- **Backup status:** confirm important data is backed up **before** any disk change
- **The user's agreement,** for changes that affect their files or access
- **A rollback plan,** and awareness that disk changes are often **not reversible**
- **Awareness of management:** account and share settings may be controlled centrally

---

## Implementation

## Part 1: Disk Management

Open it with `diskmgmt.msc`, or from Computer Management under **Storage**.

### 1. Read the layout
The window shows each **disk** (Disk 0, Disk 1, and so on) and its **partitions** or **volumes**.

| Item | Meaning |
|---|---|
| **Healthy** | The volume is working normally |
| **Online / Offline** | Whether Windows is using the disk |
| **Unallocated** | Space not yet part of any volume |
| **RAW** or **Not initialized** | A disk with no recognised file system or partition style |
| **Foreign** | A disk from another computer's dynamic disk setup |
| **Recovery Partition, EFI System Partition** | Windows' own partitions. **Do not delete them** (see [`windows-recovery-environment.md`](windows-recovery-environment.md)) |
| **Boot, System, Page File, Crash Dump** | Labels showing which volume Windows uses for what |

**PowerShell, read-only:**
```powershell
Get-Disk | Select-Object Number, FriendlyName, PartitionStyle, OperationalStatus, HealthStatus, Size
Get-Partition | Select-Object DiskNumber, PartitionNumber, DriveLetter, Type, Size
Get-Volume | Select-Object DriveLetter, FileSystemLabel, FileSystem, HealthStatus, SizeRemaining, Size
```

### 2. Common Disk Management tasks
> **Warning:** Formatting or deleting a volume **erases its data**. Always check the **disk number, size, and label** twice, and confirm that the data is backed up.

| Task | How | Notes |
|---|---|---|
| **A new drive doesn't appear in File Explorer** | Right-click the disk label and choose **Online**, then **Initialize Disk** (choose **GPT** for modern systems), then right-click the unallocated space and choose **New Simple Volume** | Initializing and formatting a disk that already holds data **destroys it** |
| **A drive has no drive letter** | Right-click the volume, choose **Change Drive Letter and Paths**, and assign one | Safe, but apps that used the old letter may need updating |
| **Make more room on C:** | Right-click the volume and choose **Extend Volume** | Needs **unallocated space directly after** it. A recovery partition in between often blocks this |
| **Make space from a large volume** | Right-click and choose **Shrink Volume** | You can only shrink by the amount of free, movable space |
| **Disk shows Offline** | Right-click and choose **Online** | May be set offline by policy or a conflict. Check why before changing it |
| **Disk shows RAW** | Check whether it holds data before formatting | Escalate: data recovery may be needed |

### 3. Check disk health
- Look at the **status** column. Anything other than **Healthy** deserves attention
- Check the drive's health with `Get-PhysicalDisk` (see [`slow-computer-troubleshooting.md`](../Runbooks/slow-computer-troubleshooting.md))
- A disk that drops offline, appears as RAW, or shows errors may be failing: **protect data first**, then escalate

### 4. Cautions
- Don't change the **boot, system, or recovery** partitions
- Don't convert disks or change partition styles on a system disk without a plan and backup
- BitLocker-encrypted volumes need care: don't resize or change them without following your organization's process
- Use `diskpart` only if you know exactly what you are doing. It has no undo

---

## Part 2: Local Users and Groups

Open it with `lusrmgr.msc`. It is **not available on Windows Home**.

### 1. What you will see
- **Users:** local accounts on this computer. The built-in **Administrator** and **Guest** are normally **disabled**. Others (such as `DefaultAccount` or `WDAGUtilityAccount`) are system accounts. Leave them alone
- **Groups:** local groups, such as **Administrators**, **Users**, **Remote Desktop Users**, and **Backup Operators**

Domain and Microsoft Entra accounts are **not** listed as users here, but they can be members of local groups.

### 2. Review who has administrator rights
This is one of the most useful security checks.

```powershell
Get-LocalGroupMember -Group 'Administrators'
Get-LocalUser | Select-Object Name, Enabled, LastLogon, PasswordLastSet
Get-LocalGroup | Select-Object Name, Description
```

Questions to ask:
- Does every member of **Administrators** have a reason to be there?
- Are there accounts you don't recognise, or that were created recently?
- Is the built-in Administrator account **disabled** (or managed by your organization's approach)?

Report anything unexpected (see **Security Considerations**).

### 3. Common tasks (only if authorized)
| Task | Interface | PowerShell |
|---|---|---|
| Disable an account | Select the user, open **Properties**, tick **Account is disabled** | `Disable-LocalUser -Name <name>` |
| Add a user to a group | Select the group, choose **Add** | `Add-LocalGroupMember -Group <group> -Member <name>` |
| Remove a user from a group | Select the group, select the member, choose **Remove** | `Remove-LocalGroupMember -Group <group> -Member <name>` |
| Reset a local password | Right-click the user, choose **Set Password** | Follow your password reset process |

> **Warning:** Resetting a **local** account's password from here can leave data protected by that account (such as saved credentials and encrypted files) unreadable in some cases. Warn the user, and use your approved process (see [`password-reset.md`](../Runbooks/password-reset.md) and [`windows-credential-manager.md`](windows-credential-manager.md)).

Accounts that are **no longer needed**, such as those of departed staff, should be disabled and handled through [`employee-offboarding.md`](../Runbooks/employee-offboarding.md). New accounts should follow [`new-employee-onboarding.md`](../Runbooks/new-employee-onboarding.md).

### 4. Good practice
- Give people **standard** accounts for daily use, and **administrator** access only where needed
- Don't share accounts
- Use a managed solution for **local administrator passwords** where available (for example, Windows LAPS), instead of one shared password across computers
- Never put passwords in tickets or notes

---

## Part 3: Shared Folders

Open it from Computer Management under **System Tools > Shared Folders**.

### 1. The three views
| View | Shows |
|---|---|
| **Shares** | Folders this computer shares on the network |
| **Sessions** | Who is currently connected to this computer's shares |
| **Open Files** | Which files are currently open by remote users |

**PowerShell (administrator):**
```powershell
Get-SmbShare
Get-SmbSession
Get-SmbOpenFile
```

### 2. Default shares
Windows creates **administrative shares** that end in `$` (such as `C$`, `ADMIN$`, and `IPC$`). They are hidden and for administrative use. Don't delete or change them casually.

### 3. Common tasks
| Task | How |
|---|---|
| **Find who has a file open on a share** | **Open Files**, or `Get-SmbOpenFile` |
| **See who is connected** | **Sessions**, or `Get-SmbSession` |
| **Check what is shared** | **Shares**, or `Get-SmbShare` |
| **Stop sharing a folder** | Right-click the share and choose **Stop Sharing** (with approval) |

Closing an open file or ending a session can cause **unsaved work to be lost**. Ask the user first, and use it only as a last resort.

### 4. Cautions
- Only share folders that are needed, with the **minimum permissions** required
- Do not share a whole drive
- Share permissions and NTFS permissions work together. The **stricter** one wins
- Review the list regularly for shares you don't recognise

---

## Part 4: Managing Another Computer

1. In Computer Management, right-click **Computer Management (Local)** and choose **Connect to another computer**.
2. Enter the computer name, and confirm.
3. Use the tools as you would locally.

Requirements and cautions:

- You need **administrator rights** on the remote computer, and a network path to it
- The remote computer's **firewall** must allow remote management
- Some sections (such as Disk Management) may need extra services or rules
- Use only **approved** accounts and methods, and record what you do
- Don't connect to a device you aren't authorized to manage

---

## Troubleshooting

| Problem | Possible cause | What to do |
|---|---|---|
| Local Users and Groups says "not available" | Windows Home, or an account type that doesn't use it | Check the edition. Use another supported method |
| Can't change a setting | Not running as administrator, or controlled by policy | Run as administrator, and check Group Policy or Intune |
| New drive isn't visible | Offline, not initialized, or no volume or letter | Bring it online, initialize it (only if empty), and create a volume |
| **Extend Volume** is greyed out | No unallocated space directly after the volume | Check the layout. A recovery partition in between often blocks it. Escalate |
| Disk shows RAW | Corruption, wrong file system, or encryption | **Do not format.** Protect data and escalate |
| A shared folder isn't reachable | Share or NTFS permissions, firewall, or network | Check permissions and connectivity |
| A file is "in use" on a share | An open session | Use **Open Files**, and ask the user |
| Can't connect to another computer | Firewall, permissions, or network | Check rights and connectivity, and use an approved method |
| A user can't sign in after an admin change | Group membership or account status was changed | Reverse the change and check account status |

---

## Security Considerations

- **Review the Administrators group and local accounts regularly.** Unexpected or new administrator accounts are a classic sign of compromise.
- **Keep the built-in Administrator and Guest accounts disabled** unless your organization manages them deliberately.
- **Use least privilege.** Fewer administrators means less risk.
- **Don't reuse one local administrator password across computers.** Use a managed solution.
- **Review shares.** Unexpected shares can expose data, and attackers use administrative shares to move around a network.
- **Treat disk changes as high-risk:** formatting and deleting are permanent.
- **Don't change or delete recovery and system partitions.**
- **Report unusual accounts, shares, or sessions** to the security team, and don't delete them before preserving the details.
- Never record passwords in tickets.

---

## When to Escalate

Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- A disk is failing, shows RAW, or holds data you can't afford to lose
- A change involves system, boot, recovery, or encrypted volumes
- You find unexpected administrator accounts or shares
- Many computers are affected
- You need to manage devices or accounts beyond your authority
- A security incident is suspected
- You are unsure of the impact of a change

**Include in the escalation:** device and Windows version, which section of the console, what you saw (screens, sanitized), what you tried, whether data is backed up, and the impact.

---

## Resolution

The task is complete when the disk, account, or share is in the intended state, nothing else is affected, and the work is documented.

| Finding | Typical resolution |
|---|---|
| New drive not visible | Online, initialize, create volume (if empty and authorized) |
| No drive letter | Assign one |
| Not enough space on C: | Extend, or free space, or escalate |
| Too many administrators | Remove unneeded members (authorized) |
| Account no longer needed | Disable it through the right process |
| File locked on a share | Ask the user, then close it (last resort) |
| Failing or RAW disk | Protect data and escalate |

### Document the change
Record:

- Date, who made the change, device, and Windows version
- Disk, account, or share involved
- Original and new states
- Backup, approval, and reason
- Result and verification

> **Never** record passwords or other secrets in the ticket.

---

## Verification

- [ ] The change was authorized and data was backed up first
- [ ] The correct disk, account, or share was selected
- [ ] The change had the intended effect
- [ ] Other volumes, accounts, and shares are unaffected
- [ ] The device starts and works normally after a restart
- [ ] Disk health shows **Healthy**
- [ ] The Administrators group contains only authorized accounts
- [ ] The change is documented, and a rollback exists where possible
- [ ] The ticket is updated, and escalation completed if required

> **In plain English:** the right change was made to the right thing, nothing else was damaged, and we have a record of it.

---

## Prevention

- **Back up data** and keep restore points
- **Monitor disk health and free space**
- **Review local administrators and shares regularly**
- **Use central management** (Group Policy or Intune) for accounts and shares where possible
- **Standardize disk layouts** in your image, with a properly sized recovery partition
- **Apply least privilege**
- **Document accounts, shares, and disk layouts**
- **Train staff** to check before formatting or deleting

---

## Lessons Learned

- **Check the disk number twice.** Formatting the wrong disk can't be undone.
- **Back up first.** Disk changes are rarely reversible.
- **RAW doesn't mean empty.** Don't format it.
- **Recovery partitions block extending C:.** Plan the layout.
- **The Administrators group is worth checking regularly.**
- **A local password reset can cost the user their saved data.** Warn them.
- **Ask before closing an open file.**
- **Know which tool belongs in which guide.** Computer Management is a doorway to many.

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Learn: Computer Management, Disk Management, and Local Users and Groups
- Microsoft Learn: `Get-Disk`, `Get-Partition`, `Get-Volume`, and the Storage module
- Microsoft Learn: `Get-LocalUser`, `Get-LocalGroupMember`, and the LocalAccounts module
- Microsoft Learn: SMB shares (`Get-SmbShare`, `Get-SmbSession`, `Get-SmbOpenFile`)
- Microsoft Learn: Windows LAPS overview
- Your organization's account management, storage, change management, and incident response policies
