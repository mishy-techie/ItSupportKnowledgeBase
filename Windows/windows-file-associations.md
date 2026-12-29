# Windows File Associations

**Summary:** A file association tells Windows which program opens which type of file, for example, which app opens `.pdf` files or which browser opens web links. This guide explains how associations work, how to view and change them safely, how to set defaults across a managed fleet, how to fix the common problems, and why associations matter for security.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops, managed or unmanaged)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-registry-basics.md`](windows-registry-basics.md), [`windows-local-security-policy.md`](windows-local-security-policy.md), [`windows-system-restore.md`](windows-system-restore.md), [`windows-safe-mode.md`](windows-safe-mode.md), [`laptop-setup-checklist.md`](../Runbooks/laptop-setup-checklist.md), [`new-employee-onboarding.md`](../Runbooks/new-employee-onboarding.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** a file association is a "this kind of file opens with that program" rule. Wrong associations cause the wrong app to open, or a "How do you want to open this file?" prompt. Changing the wrong ones, such as program or shortcut files, can break Windows.

---

## How Associations Work

- A file type is identified by its **extension**, the letters after the dot (`.pdf`, `.docx`, `.txt`).
- Windows maps an extension to a **ProgID** (a program-type identifier), which holds the command used to open it.
- There are two levels of settings:
  - **Machine-level defaults,** set by Windows, installed programs, or an administrator
  - **The user's own choice,** which takes priority for that user
- **Protocols** work similarly: `http` and `https` (web links), `mailto` (email links), and others.
- Windows protects some user choices (especially browser, PDF, and other key defaults) from being changed silently by programs or scripts. Don't try to edit these by hand in the registry.

Where the information lives (read-only reference):

| Location | Holds |
|---|---|
| `HKCR\.<ext>` | The ProgID registered for an extension |
| `HKCR\<ProgID>\shell\open\command` | The command that opens the file |
| `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.<ext>\UserChoice` | The user's chosen app (protected) |

See [`windows-registry-basics.md`](windows-registry-basics.md) for safe registry practice.

---

## Prerequisites

Before starting, make sure you have:

- **Authorization:** permission to change defaults, and approval for changes on managed devices
- **Knowledge of the user's needs:** which file types, and which approved app should open them
- **The approved application installed** and licensed
- **Awareness of management:** defaults may be set by policy, and will be reapplied or restricted
- **A backup or restore point** before anything involving the registry (see [`windows-system-restore.md`](windows-system-restore.md))

---

## Implementation

### 1. See what opens a file type
**In the interface:** right-click a file, choose **Properties**, and look at **Opens with** on the **General** tab.

**Command line:**
```cmd
cmd /c assoc .txt
cmd /c ftype txtfile
```

- `assoc` shows the file type for an extension
- `ftype` shows the command registered for that file type

**PowerShell (read-only):**
```powershell
Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\FileExts\.pdf\UserChoice' |
  Select-Object ProgId
```

The `UserChoice` key also holds a protected hash. **Do not edit it.**

### 2. Change the default app for a user (the supported way)
**Windows 11:**
1. Open **Settings > Apps > Default apps**.
2. Select the app, or search for a file type (such as `.pdf`) or link type.
3. Choose the new default, and confirm.

**Windows 10:**
1. Open **Settings > Apps > Default apps**.
2. Choose **Choose default apps by file type** or select the app category.
3. Choose the new default.

**Quick method for one file:**
1. Right-click the file and choose **Open with > Choose another app**.
2. Pick the app and tick **Always use this app**.

Menu names vary between Windows versions, so check what you see on screen.

### 3. Reset to Windows defaults
If associations are badly wrong:

1. Open **Settings > Apps > Default apps**.
2. Choose **Reset all default apps** (or the equivalent reset option on your version).
3. Reassign the ones the user needs.

This resets the user's choices to Microsoft's recommended defaults. It does not remove installed programs.

### 4. Set defaults across managed devices (administrators)
For a standard set of defaults, export and import an association file with DISM.

**Export from a reference computer:**
```cmd
Dism /Online /Export-DefaultAppAssociations:C:\Temp\DefaultAssociations.xml
```

Edit the XML to keep only the associations you want to set.

**Import onto a computer:**
```cmd
Dism /Online /Import-DefaultAppAssociations:C:\Temp\DefaultAssociations.xml
```

You can also deploy the file with **Group Policy** (*Set a default associations configuration file*) or **Intune**. Defaults set this way typically apply to **new user profiles** at first sign-in. Existing users' own choices may remain, so test the behavior in your environment. See [`laptop-setup-checklist.md`](../Runbooks/laptop-setup-checklist.md).

### 5. Fix an association after uninstalling or changing a program
- If the file prompts "How do you want to open this file?", choose the right app and tick **Always use this app**
- If the old app's entries remain, repair or reinstall the approved app, then reset the default
- If the right app isn't listed, check that it is installed and supports that file type

### 6. Show file extensions (good practice)
In **File Explorer**, choose **View > Show > File name extensions** (the exact menu varies). Seeing the real extension helps users spot disguised files (see **Security Considerations**).

---

## Troubleshooting

| Problem | Possible cause | What to do |
|---|---|---|
| Wrong app opens a file | User choice or a recently installed app changed the default | Set the default again in Default apps |
| "How do you want to open this file?" appears | No association, or the app was removed | Choose the correct app and tick **Always use this app** |
| Default reverts after a while | Policy, management tool, or app resetting it | Check policy and management, and avoid apps that fight for defaults |
| Cannot change a default | Controlled by policy, or a protected setting | Check Group Policy or Intune, and escalate |
| The right app is missing from the list | Not installed, or doesn't support the type | Install the approved app, or choose **Look for another app** |
| Links open in the wrong browser | Default browser setting | Set the browser as the default for web link types |
| Shortcuts or programs stop opening (`.lnk`, `.exe` broken) | Corrupted associations, often from a registry tweak or malware | **Stop.** Don't try quick fixes. Use Safe Mode or System Restore, and escalate if security is a concern (see below) |
| Files open in Notepad instead of their program | Script or unknown types default to a text editor, possibly by policy | Check whether policy sets this intentionally |
| Association works for one user only | Per-user choices differ | Check each user's settings |

> **Warning:** Broken associations for `.exe`, `.lnk`, `.bat`, `.cmd`, or `.reg` files can make Windows very hard to use. Restoring them safely may need System Restore, Safe Mode, or specialist help. Do not delete registry keys at random.

---

## Security Considerations

- **Attackers use file types and associations.** Disguised files (for example, `invoice.pdf.exe`, or a shortcut file made to look like a document) rely on extensions being hidden. Showing extensions helps.
- **Risky file types** include scripts (`.js`, `.vbs`, `.ps1`, `.bat`, `.cmd`), shortcuts (`.lnk`), disk images (`.iso`), and macro-enabled Office files. Many organizations restrict or block these, or associate scripts with a text editor so they don't run by accident.
- **Don't change the association** of program, shortcut, or script file types unless you fully understand and are authorized.
- **Unexpected association changes,** especially for browsers or executable types, can be a sign of unwanted software. Report them.
- **Do not edit protected `UserChoice` data by hand** or use tools that bypass Windows' protection.
- Use **only approved applications** as defaults.
- Never record passwords or secrets in tickets.

---

## When to Escalate

Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- Associations for programs, shortcuts, or scripts are broken
- Associations change unexpectedly, or on many devices
- A default is controlled by policy and needs a central change
- A browser or PDF default keeps being hijacked
- Malware or unwanted software is suspected
- Repair requires registry or recovery steps beyond your authority

**Include in the escalation:** device and Windows version, the file types or protocols affected, what opens now and what should, policy or management in use, what you tried, and the impact.

---

## Resolution

The task is complete when the right app opens the right files, the setting persists, and any change is documented.

| Finding | Typical resolution |
|---|---|
| Wrong default | Set it in Default apps |
| Association missing after uninstall | Reinstall or repair the approved app, then set the default |
| Many users need the same defaults | Deploy a default associations file |
| Policy controls the default | Change it centrally |
| Corrupted program or shortcut associations | System Restore or recovery steps, and escalate |
| Suspicious changes | Escalate to security |

### Document the change
Record:

- Date, user, device, and Windows version
- File types or protocols, the old default, and the new default
- Method used (interface, default associations file, policy)
- Approval, and any backup or restore point
- Result and verification

---

## Verification

- [ ] The file types or protocols are identified
- [ ] The approved app is installed and licensed
- [ ] The default is set through a supported method
- [ ] A test file opens in the right app
- [ ] The setting persists after sign-out and restart
- [ ] No other file types or programs are affected
- [ ] File extensions are shown for the user, where appropriate
- [ ] The change is documented
- [ ] The ticket is updated, and escalation completed if required

> **In plain English:** the right program opens the right files, and it keeps doing so after a restart.

---

## Prevention

- **Deploy standard defaults** with a default associations file as part of the build
- **Standardize on approved applications**
- **Show file extensions** by default where policy allows
- **Restrict or monitor risky file types**
- **Test new software installs** for association changes
- **Train users** to check file extensions and to report unexpected "Open with" prompts
- **Avoid registry tweaks and "tweak" tools** for associations

---

## Lessons Learned

- **Use Settings, not the registry.** Windows protects key defaults for good reasons.
- **"Always use this app"** fixes most prompts.
- **Policy can override your change.** Check management first.
- **Defaults imported by DISM apply to new profiles,** so test with an existing user.
- **Hidden extensions help attackers.** Show them.
- **Never touch program or shortcut associations casually.**
- **A new default after a software install** is often the cause of "it used to open in..." complaints.

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Learn: Export or import default application associations (DISM)
- Microsoft Support: Change default programs in Windows
- Microsoft Learn: Set a default associations configuration file (Group Policy)
- Microsoft Learn: Microsoft Intune default apps and file association policies
- Your organization's approved software, security, and change management policies
