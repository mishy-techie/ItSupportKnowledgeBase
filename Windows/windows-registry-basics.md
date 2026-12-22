# Windows Registry Basics

**Summary:** The Windows Registry is the central database where Windows and many applications store their settings. This guide explains what it is, how it is organized, how to read it safely, and the precautions to take before changing anything, because a wrong change can stop Windows or an application from working.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops, PowerShell, Registry Editor)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-system-restore.md`](windows-system-restore.md), [`windows-safe-mode.md`](windows-safe-mode.md), [`windows-startup-repair.md`](windows-startup-repair.md), [`windows-update-administration.md`](windows-update-administration.md), [`windows-services-management.md`](windows-services-management.md), [`windows-task-scheduler.md`](windows-task-scheduler.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** the registry is Windows' settings filing cabinet. Looking inside is fine. Changing things inside without a backup is like rearranging files in the dark: sometimes harmless, sometimes costly.

---

## Read This First

- **Looking is safe. Changing is not.** Reading values does no harm. Editing, adding, or deleting values can break things.
- **Back up before you change.** Export the key or create a restore point first.
- **Prefer the supported tool.** Use Settings, Group Policy, Intune, or the application's own options where they exist. Edit the registry only when no supported option fits.
- **Change one thing at a time,** and record the original value.
- **Test in a lab first,** not on a production device.
- **Never apply a registry change from an unverified web page** or script you do not understand.
- **Do not use "registry cleaner" tools.** They often cause more problems than they solve.

---

## How the Registry Is Organized

### Keys and values
- **Keys** are like folders. They can contain other keys (subkeys) and values.
- **Values** are the actual settings, each with a **name**, a **type**, and **data**.

### The main root keys (hives)
| Root key | Short name | What it holds |
|---|---|---|
| `HKEY_LOCAL_MACHINE` | `HKLM` | Settings for the whole computer, such as hardware, services, and installed software |
| `HKEY_CURRENT_USER` | `HKCU` | Settings for the user who is currently signed in |
| `HKEY_CLASSES_ROOT` | `HKCR` | File type associations and COM registration (a combined view of machine and user data) |
| `HKEY_USERS` | `HKU` | Settings for all loaded user profiles. `HKCU` points to the current user's section |
| `HKEY_CURRENT_CONFIG` | `HKCC` | Current hardware profile information |

Where it lives on disk: the machine hives are stored in files under `C:\Windows\System32\config`, and each user's settings are in `NTUSER.DAT` inside their profile folder.

### Value types
| Type | Used for | Example |
|---|---|---|
| `REG_SZ` | Text | A path or name |
| `REG_EXPAND_SZ` | Text with variables | `%SystemRoot%\system32` |
| `REG_MULTI_SZ` | A list of text values | Several names |
| `REG_DWORD` | A 32-bit number, often on/off (`0` or `1`) | A feature switch |
| `REG_QWORD` | A 64-bit number | A large counter |
| `REG_BINARY` | Raw binary data | Hardware or encoded settings |

Using the **wrong type** for a value can make the setting fail.

### 32-bit and 64-bit views
On 64-bit Windows, 32-bit applications are redirected to `HKLM\SOFTWARE\WOW6432Node`. If you edit the wrong view, the application will not see your change.

### Policy keys
Settings applied by Group Policy or Intune are stored under keys such as:

- `HKLM\SOFTWARE\Policies`
- `HKCU\SOFTWARE\Policies`

Manual edits there are usually **overwritten at the next policy refresh**. Change the policy, not the registry. See [`windows-update-administration.md`](windows-update-administration.md).

---

## Prerequisites

Before starting, make sure you have:

- **Authorization:** approval through your change process for any change on a managed device. Reading is usually fine, but follow your policy
- **Administrator rights** for changes to `HKLM` (many reads do not need them)
- **A clear reason and source:** exactly which key and value, why, and where the guidance came from (an official vendor or Microsoft document)
- **A backup plan:** a place to save exported keys, and ideally a restore point (see [`windows-system-restore.md`](windows-system-restore.md))
- **A rollback plan:** how to undo the change
- **A lab or test device,** where possible

---

## Implementation

### 1. Open Registry Editor
Press **Win + R**, type `regedit`, and press Enter. The left pane shows the keys, and the right pane shows the values of the selected key. The address bar at the top shows the full path.

### 2. Read values (safe)
**Registry Editor:** browse to a key and view the values.

**Command line (`reg`):**
```cmd
reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion" /v ProductName
```

**PowerShell** (the registry appears as drives such as `HKLM:` and `HKCU:`):
```powershell
Get-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' |
  Select-Object ProductName, DisplayVersion, CurrentBuild

Get-ChildItem -Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run'
```

### 3. Useful locations to know (read-only examples)
| Location | What it shows |
|---|---|
| `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion` | Windows version and build |
| `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run` and `HKCU\...\Run` | Programs that start with Windows |
| `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall` | Installed programs |
| `HKLM\SYSTEM\CurrentControlSet\Services` | Windows services (do not edit by hand; use the proper tools, see [`windows-services-management.md`](windows-services-management.md)) |
| `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate` | Update policy settings |

### 4. Back up before you change
**Export the key you will change:**
```cmd
reg export "HKLM\SOFTWARE\ExampleCompany\ExampleApp" C:\Backup\ExampleApp.reg /y
```

In Registry Editor: right-click the key, choose **Export**, and save the `.reg` file somewhere safe.

**Create a restore point** (elevated PowerShell):
```powershell
Checkpoint-Computer -Description "Before registry change" -RestorePointType MODIFY_SETTINGS
```

> **Note:** Exported files and restore points do not replace proper backups of user data.

### 5. Make the change (only if authorized)
An example with a fictional key and value:

**Registry Editor:** browse to the key, double-click the value (or right-click to create a new one), enter the data, and click OK.

**Command line:**
```cmd
reg add "HKLM\SOFTWARE\ExampleCompany\ExampleApp" /v Setting1 /t REG_DWORD /d 1 /f
```

**PowerShell:**
```powershell
Set-ItemProperty -Path 'HKLM:\SOFTWARE\ExampleCompany\ExampleApp' -Name 'Setting1' -Value 1 -Type DWord
```

Rules:
- Change **one value at a time**
- Make sure the type is correct
- Write down the old value and the new value
- Do not delete keys you do not understand

### 6. Check that it worked
1. Read the value again to confirm it is stored correctly.
2. Restart the application, sign out and in, or restart the computer if the change needs it.
3. Test the function the change was meant to affect.
4. Check for new problems (errors, slowness, crashes).

### 7. Undo a change
**Restore from the exported file:**
```cmd
reg import C:\Backup\ExampleApp.reg
```

Or double-click the `.reg` file, and confirm. Or **restore the value manually** to the old data you recorded. If problems remain, use **System Restore** (see [`windows-system-restore.md`](windows-system-restore.md)).

> **Note:** Importing a `.reg` file adds or overwrites values. It does **not** remove values that were added after the export. Record any new values you created so you can delete them.

### 8. If Windows will not start after a change
1. Start **Safe Mode** (see [`windows-safe-mode.md`](windows-safe-mode.md)) and undo the change.
2. Or use **System Restore** from recovery (see [`windows-startup-repair.md`](windows-startup-repair.md)).
3. For advanced offline fixes, an authorized technician can load another installation's registry file in the recovery command prompt (`reg load` and `reg unload`). This is an advanced technique that needs care, so escalate if unsure.

> **Note:** Windows no longer keeps automatic backup copies of the registry in the `RegBack` folder by default, so don't count on it for recovery.

---

## Troubleshooting

| Problem | Possible cause | What to do |
|---|---|---|
| "Access denied" when changing a key | Not running as administrator, protected key, or policy control | Check rights and policy. Do not take ownership of protected keys without authorization |
| The change has no effect | Wrong hive (`HKCU` vs `HKLM`), wrong 32/64-bit view, wrong value type, or a restart or sign-out is needed | Check location, type, and whether a restart is required |
| The value keeps reverting | Group Policy, Intune, or a management tool overwrites it | Change the policy at its source |
| Import of a `.reg` file fails | Syntax error, permissions, or the key is protected | Check the file, run as administrator, check the path |
| Cannot delete a key | Permissions or the key is in use | Escalate. Don't force it |
| Application broke after a change | Wrong value or key | Undo using the backup |
| Not sure which key an application uses | Unknown | Check the vendor's documentation. Don't guess |

---

## Security Considerations

- The registry is a common place for attackers to **stay on a system**. Locations such as the `Run` and `RunOnce` keys, services, and Winlogon settings can be used to start malicious programs. Review unfamiliar entries, but do not delete them straight away. Preserve details and follow your security procedure.
- Do **not** store passwords or other secrets in registry values.
- **Registry export files can contain sensitive information,** such as usernames, computer names, and paths. Sanitize them before sharing.
- Do not weaken security settings (for example, turning off protections) through registry edits as a troubleshooting shortcut.
- Limit who can edit protected keys, and use management tools to control changes.
- Treat unexpected registry changes on managed devices as something to investigate.

---

## When to Escalate

Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- A change is needed in a protected or policy-controlled key
- Windows will not start after a registry change and Safe Mode does not help
- You find unfamiliar or suspicious entries, especially in start-up locations
- A change affects many devices
- Guidance for a change is unclear, or comes from a source you cannot verify
- You need access or authority beyond your role

**Include in the escalation:** device and Windows version, the key and value involved, the old and new data, why the change was made, what you tried, and the impact.

---

## Resolution

The task is complete when the intended setting is correct, the function works, nothing else is affected, and the change is documented and reversible.

### Document the change
Record:

- Date, who made the change, device, and Windows version
- Reason for the change, approval, and the source of the guidance
- Full key path, value name, type, old data, and new data
- Backup location (the exported `.reg` file or the restore point)
- Result and verification
- How to undo it

> **Never** record passwords or other secrets in the ticket.

---

## Verification

- [ ] The change was authorized and the source verified
- [ ] A backup (export or restore point) was made before the change
- [ ] The correct hive, key, value name, and type were used
- [ ] Only one change was made at a time
- [ ] The new value reads back correctly
- [ ] The function works as intended after a restart or sign-in if required
- [ ] No new errors or problems appeared
- [ ] The change is not overwritten by policy
- [ ] The rollback method was confirmed
- [ ] The change is documented
- [ ] The ticket is updated

> **In plain English:** the change did what it was meant to do, nothing else broke, and we can undo it if we need to.

---

## Prevention

- **Use supported management tools** (Group Policy, Intune, application settings) instead of hand edits
- **Control changes** with approval and documentation
- **Keep System Protection on** and create restore points before risky changes
- **Test in a lab first**
- **Keep trusted sources** for guidance, such as Microsoft and the vendor
- **Avoid registry cleaners** and unapproved tweak tools
- **Restrict who can change protected keys**
- **Monitor start-up and policy locations** for unexpected changes
- **Keep documentation** of settings that are changed by hand

---

## Lessons Learned

- **Looking is free, changing costs.** Read first, change only when needed.
- **Back up the key before you edit it.** An export takes seconds.
- **Check the hive and the 32/64-bit view.** Many "no effect" problems come from the wrong location.
- **Policy beats manual edits.** Managed settings will overwrite your change.
- **One change at a time.** Otherwise you cannot tell what caused a problem.
- **Importing a backup doesn't delete new values.** Note what you added.
- **Unverified tweaks are risky.** Trust official sources.
- **Registry entries are also a security surface.** Unknown start-up entries deserve attention.

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Learn: Windows registry information for advanced users
- Microsoft Learn: `reg` command reference (`reg query`, `reg add`, `reg export`, `reg import`)
- Microsoft Learn: Registry provider in PowerShell (`Get-ItemProperty`, `Set-ItemProperty`)
- Microsoft Learn: Registry Editor, and registry keys and values reference
- Microsoft Learn: Group Policy and Windows Update policy settings
- Your organization's change management, security, and incident response policies
