# Windows Environment Variables

**Summary:** Environment variables are named values that Windows and programs use to find things and decide how to behave, such as where your user folder is, where temporary files go, and which folders Windows searches when you type a command. This guide explains how they work, how to view and change them safely, how to fix common problems such as "command not recognized" errors, and the security points to watch.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops, Command Prompt and PowerShell)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-registry-basics.md`](windows-registry-basics.md), [`windows-process-management.md`](windows-process-management.md), [`windows-services-management.md`](windows-services-management.md), [`windows-task-scheduler.md`](windows-task-scheduler.md), [`windows-group-policy-basics.md`](windows-group-policy-basics.md), [`windows-system-information.md`](windows-system-information.md), [`laptop-setup-checklist.md`](../Runbooks/laptop-setup-checklist.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** an environment variable is a sticky note that Windows and programs can read. For example, "USERPROFILE" is a note that says where your personal folder is, so a program doesn't have to guess. Fixing a wrong note can fix a program that cannot find what it needs.

---

## Common Variables

| Variable | What it holds | Example (typical) |
|---|---|---|
| `%USERPROFILE%` | The signed-in user's profile folder | `C:\Users\jdoe` |
| `%APPDATA%` | The user's roaming application data | `C:\Users\jdoe\AppData\Roaming` |
| `%LOCALAPPDATA%` | The user's local application data | `C:\Users\jdoe\AppData\Local` |
| `%TEMP%` and `%TMP%` | Where temporary files are stored | `C:\Users\jdoe\AppData\Local\Temp` |
| `%ProgramFiles%` | Where 64-bit programs are installed | `C:\Program Files` |
| `%ProgramFiles(x86)%` | Where 32-bit programs are installed | `C:\Program Files (x86)` |
| `%ProgramData%` | Application data shared by all users | `C:\ProgramData` |
| `%SystemRoot%` or `%windir%` | The Windows folder | `C:\Windows` |
| `%COMPUTERNAME%` | The computer's name | `PC-EXAMPLE01` |
| `%USERNAME%` | The signed-in user's name | `jdoe` |
| `%PATH%` | Folders Windows searches for programs | A list of folders |

Values above are examples. Yours may differ.

---

## How They Work

### Two scopes
| Scope | Applies to | Stored in the registry at |
|---|---|---|
| **User** | Only the signed-in user | `HKCU\Environment` |
| **System** | Every user on the computer | `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Environment` |

For `PATH`, Windows combines the **System** list and the **User** list, and searches them **left to right**. The first match wins.

### When changes take effect
- A change is **not** seen by programs that are **already running**
- New programs, new Command Prompt or PowerShell windows, and new sign-ins see the new value
- Services keep the values they started with. Restart the service (or the computer) to apply a system-level change
- Variables you set **inside a window** (such as `set` or `$env:`) last only for that window

See [`windows-registry-basics.md`](windows-registry-basics.md) for registry safety.

---

## Prerequisites

Before starting, make sure you have:

- **Authorization:** approval for the change, especially on managed devices where Group Policy, Intune, or a script may also set variables
- **Administrator rights** for **System** variables (User variables don't need them)
- **A clear reason:** which variable, what value, and why
- **A record of the original value,** so you can undo it
- **Awareness of who else is affected:** System variables change behavior for **every user and service**

---

## Implementation

### 1. View variables
**Interface:**
1. Search for **Edit the system environment variables**, or run:

   ```cmd
   rundll32 sysdm.cpl,EditEnvironmentVariables
   ```

2. The top box shows **User variables**, and the bottom box shows **System variables**.

**Command Prompt:**
```cmd
set
echo %PATH%
echo %TEMP%
```

**PowerShell:**
```powershell
Get-ChildItem Env:
$env:PATH -split ';'
$env:TEMP
```

To see the **stored** (permanent) values instead of the current session's copy:

```powershell
[Environment]::GetEnvironmentVariable('Path', 'User')
[Environment]::GetEnvironmentVariable('Path', 'Machine')
```

### 2. Record the original values
Before changing anything:

```powershell
[Environment]::GetEnvironmentVariable('Path', 'Machine') | Out-File C:\Backup\path-machine.txt
[Environment]::GetEnvironmentVariable('Path', 'User')    | Out-File C:\Backup\path-user.txt
```

### 3. Change a variable (only if authorized)
**Interface:**
1. Open the Environment Variables window (step 1).
2. For a new variable, choose **New**. For an existing one, select it and choose **Edit**.
3. For `Path`, use **New** to **add** a folder at the end of the list. Don't replace the whole value.
4. Click **OK** on every window.

**PowerShell (permanent):**
```powershell
# Set a User variable (fictional name and value)
[Environment]::SetEnvironmentVariable('EXAMPLE_TOOL_HOME', 'C:\Tools\ExampleTool', 'User')
```

**Current window only (not permanent):**
```powershell
$env:EXAMPLE_TOOL_HOME = 'C:\Tools\ExampleTool'
```

```cmd
set EXAMPLE_TOOL_HOME=C:\Tools\ExampleTool
```

> **Warning:** The `setx` command also sets permanent variables, but it can **cut a long value short** (older limits cut `Path` at 1024 characters) and cannot append safely. Do not use `setx` to change `Path`. Use the interface or PowerShell, and check the result.

Prefer **User** variables over **System** variables when the change is only for one person.

### 4. Test
1. Close and reopen Command Prompt or PowerShell, or sign out and in.
2. Check the new value:

   ```cmd
   echo %EXAMPLE_TOOL_HOME%
   ```

3. For a `Path` change, check that the program is found, and that the **right one** runs:

   ```cmd
   where example-tool
   ```

   `where` shows every matching program in `PATH` order.

4. Restart affected services or applications if needed.

### 5. Undo a change
Set the variable back to the value you recorded in step 2, then test again in a new window. For `Path`, check the list carefully for broken entries.

---

## Troubleshooting

| Problem | Possible cause | What to do |
|---|---|---|
| "'xyz' is not recognized as an internal or external command" | The program's folder isn't in `PATH`, the program isn't installed, or the window was opened before the change | Check the install location, add the folder to `PATH`, and open a new window |
| The wrong version of a program runs | An earlier `PATH` entry contains another copy | Use `where <program>` and check the order |
| A change has no effect | An existing window or service is using the old value, a System value is overridden by a User value, or policy resets it | Open a new window, restart the service, and check management policy |
| A variable keeps reverting | Group Policy, Intune, or a login script sets it | Change it at the source |
| `PATH` is huge, duplicated, or broken | Many installers add entries | Clean it carefully with a backup. Remove only entries you understand |
| An application fails with a "disk full" or temp file error | `%TEMP%` is full, missing, or points somewhere unavailable | Check free space and the `TEMP` and `TMP` values |
| Applications can't find user data | `USERPROFILE` or `APPDATA` has been altered | Don't change them by hand. Investigate the profile (see [`windows-profile-corruption.md`](windows-profile-corruption.md)) |
| A scheduled task or service can't find a program | It runs under a different account, so the User variable isn't visible | Use the **full path**, or set a System variable if appropriate (see [`windows-task-scheduler.md`](windows-task-scheduler.md) and [`windows-services-management.md`](windows-services-management.md)) |
| A value contains `%OTHER%` text that isn't expanded | Stored as the wrong registry type | Check the value type (see [`windows-registry-basics.md`](windows-registry-basics.md)) |
| Changes don't appear in the interface | The window was open while you edited from another tool | Close and reopen the Environment Variables window |

---

## Security Considerations

- **Order in `PATH` matters for security.** If a folder that ordinary users can write to appears **before** system folders, someone can place a malicious program there that runs instead of a trusted one. Keep user-writable folders out of System `PATH`, and don't add `.` (the current folder).
- **Don't store passwords, tokens, or API keys in environment variables.** Programs started by the user can read them, they pass to child processes, and they can appear in screenshots and logs. Use an approved secrets or credential tool.
- **Output of `set` or `Get-ChildItem Env:` can reveal usernames, computer names, and paths.** Sanitize it before sharing.
- **Be careful with System variables.** They affect every user and service.
- **Watch for unexpected changes,** especially to `PATH`, `TEMP`, and variables that point to scripts. These are used to run or hide malicious code.
- Use change control, and record changes.

---

## When to Escalate

Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- A System variable change is needed on many devices
- A variable is set by policy or management and conflicts with what an application needs
- You find unexpected, suspicious, or unwritable folders at the start of `PATH`
- A change has broken services or applications for several users
- An application vendor requires specific variables you cannot set
- You need access or authority beyond your role

**Include in the escalation:** device and Windows version, the variable and its original and new values (no secrets), the error or symptom, how it was set, what you tried, and the impact.

---

## Resolution

The task is complete when the program or setting works as intended, in a new session and after a restart, and the change is documented and reversible.

| Finding | Typical resolution |
|---|---|
| Program folder missing from `PATH` | Add the folder (User if only one person needs it) |
| Wrong program runs first | Reorder or remove the incorrect entry |
| Variable missing | Create it at the right scope |
| `TEMP` full or invalid | Free space or correct the path |
| Policy sets the value | Change it at the source |
| Service doesn't see the change | Restart the service or the computer |

### Document the change
Record:

- Date, who made the change, device, and Windows version
- Variable name and scope (User or System)
- Original value and new value (never secrets)
- Reason, approval, and backup location
- Result and verification
- How to undo it

> **Never** record passwords or other secrets in the ticket.

---

## Verification

- [ ] The change was authorized and the original value recorded
- [ ] The correct scope (User or System) was used
- [ ] `Path` entries were added, not overwritten
- [ ] The new value reads back correctly in a **new** window
- [ ] The intended program or setting works, and `where` shows the right program
- [ ] Services or tasks that need the change were restarted and tested
- [ ] No other programs are affected
- [ ] No user-writable folders sit in front of system folders in `PATH`
- [ ] The change is documented, and the rollback is known
- [ ] The ticket is updated, and escalation completed if required

> **In plain English:** the program finds what it needs, the right version runs, and nothing else broke.

---

## Prevention

- **Use installers that set `PATH` correctly,** and review it after installs
- **Prefer User variables** over System variables when only one person needs the change
- **Set standard variables through management** (Group Policy or Intune) so they are consistent
- **Document required variables** for business applications
- **Keep `PATH` tidy,** and review it periodically
- **Never store secrets in environment variables**
- **Use full paths in scripts, tasks, and services** so they don't depend on `PATH`
- **Back up values** before any change
- **Keep `TEMP` locations healthy** with enough free space

---

## Lessons Learned

- **Open a new window** after any change. Old ones keep the old values.
- **Add to `Path`, don't replace it.** Replacing it can break everything.
- **Avoid `setx` for `Path`.** It can truncate long values.
- **`where` shows which copy runs.** It solves "wrong version" mysteries.
- **User and System variables behave differently.** Services and scheduled tasks may not see User variables.
- **Use full paths in automation.** It removes dependence on `PATH`.
- **Order in `PATH` is a security matter.**
- **Record the original value.** It's the fastest way to undo.

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Learn: Environment variables in Windows (`set`, `setx`) and `about_Environment_Variables` (PowerShell)
- Microsoft Learn: `[Environment]::GetEnvironmentVariable` and `SetEnvironmentVariable`
- Microsoft Learn: `where` command reference
- Microsoft Learn: Windows registry information for advanced users
- Your organization's change management, secrets management, and security policies
