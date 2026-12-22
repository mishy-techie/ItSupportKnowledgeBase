# Windows Process Management

**Summary:** Every program running on a Windows computer is made of one or more **processes**. This guide explains what processes are, how to view and manage them with Task Manager and PowerShell, how to tell a normal process from a suspicious one, how to deal with frozen or misbehaving programs safely, and when to stop and escalate instead.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops, PowerShell)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-resource-monitor.md`](windows-resource-monitor.md), [`windows-services-management.md`](windows-services-management.md), [`windows-task-scheduler.md`](windows-task-scheduler.md), [`windows-registry-basics.md`](windows-registry-basics.md), [`windows-system-information.md`](windows-system-information.md), [`windows-safe-mode.md`](windows-safe-mode.md), [`slow-computer-troubleshooting.md`](../Runbooks/slow-computer-troubleshooting.md), [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** a process is a running program. Managing processes means finding out what is running, deciding whether it should be, and closing or restarting it safely when it isn't behaving. The skill is knowing what is safe to close and what is not.

---

## Where This Guide Fits

| Question | Guide |
|---|---|
| What is running, who owns it, and is it normal? How do I close it safely? | **This guide** |
| Which process is using the most CPU, memory, disk, or network right now? | [`windows-resource-monitor.md`](windows-resource-monitor.md) |
| A Windows service will not start or keeps stopping | [`windows-services-management.md`](windows-services-management.md) |
| Something starts automatically on a schedule | [`windows-task-scheduler.md`](windows-task-scheduler.md) |

---

## Key Concepts

| Term | Meaning |
|---|---|
| **Process** | A running instance of a program, with its own memory and a unique **process ID (PID)** |
| **Thread** | A unit of work inside a process. A busy process may run many threads |
| **Application** | A program a user opens, such as a browser or Word |
| **Background process** | A process running without a visible window |
| **Service** | A special background program managed by Windows. Many services share one process named `svchost.exe` |
| **Parent process** | The process that started another one. The relationship is a useful clue |
| **Handle** | A reference a process holds to a file, folder, or registry key |

Windows also has **critical system processes** that it depends on to run (for example, `csrss.exe`, `wininit.exe`, `winlogon.exe`, `smss.exe`, `services.exe`, and `lsass.exe`). Ending one can crash or restart the computer, or lock users out.

---

## Prerequisites

Before starting, make sure you have:

- **Authorization:** permission to inspect the device, and approval before ending processes on managed or shared systems
- **Administrator rights** to see or end processes belonging to other users or the system
- **A clear question:** what is slow, frozen, or suspicious, and for whom
- **The user's agreement,** where ending a program could lose their unsaved work
- **Awareness of what is critical:** do not end processes you cannot identify

---

## Implementation

### 1. View processes in Task Manager
Open Task Manager with **Ctrl + Shift + Esc**, or right-click the taskbar and choose **Task Manager**.

| Tab | What it shows |
|---|---|
| **Processes** | Apps, background processes, and Windows processes, grouped, with CPU, memory, disk, and network use |
| **Performance** | Overall resource graphs, with a link to Resource Monitor |
| **Startup apps** | Programs that start with Windows, and their impact |
| **Users** | Processes grouped by signed-in user |
| **Details** | Every process with its PID, status, user name, and more. Best for investigation |
| **Services** | Services and their status |

Tips for the **Details** tab:
- Right-click the column headings and choose **Select columns** to add **Command line**, **Image path name**, and **Parent**-related details where available
- Right-click a process and choose **Open file location** to see where it runs from
- Right-click and choose **Properties** to check its signature and details

### 2. View processes with the command line
**Command Prompt:**
```cmd
tasklist
tasklist /svc
tasklist /v
```

`tasklist /svc` shows which services run inside each `svchost.exe`.

**PowerShell:**
```powershell
Get-Process | Sort-Object WorkingSet -Descending | Select-Object -First 10 Name, Id, CPU, WorkingSet

Get-CimInstance Win32_Process |
  Select-Object Name, ProcessId, ParentProcessId, ExecutablePath, CommandLine |
  Sort-Object Name
```

The second command shows where each process runs from, how it was started, and its parent process.

### 3. Work out whether a process is normal
Check these, in order:

1. **Name:** is it a known program? Look for lookalike names (for example `svch0st.exe` instead of `svchost.exe`).
2. **Location:** most Windows system processes run from `C:\Windows\System32`. A process with a system name running from a user or temporary folder is a red flag.
3. **Signature:** check that it is signed by a trusted publisher.

   ```powershell
   Get-AuthenticodeSignature -FilePath "C:\Path\To\program.exe" | Select-Object Status, SignerCertificate
   ```

4. **Parent:** does it make sense for that parent to start it? A document or email application launching a command shell or script engine is unusual.
5. **User account:** is it running as the expected user, or as SYSTEM when it should not be?
6. **Behavior:** unexpected network connections, heavy resource use when idle, or starting right after an unusual event (see [`windows-resource-monitor.md`](windows-resource-monitor.md)).
7. **Approved tools:** use your organization's approved tools for reputation checks. Do not upload company files to unapproved websites.

If anything looks wrong, **stop** and see **Security Considerations**.

### 4. Close a frozen or misbehaving application
Use the gentlest method that works:

1. **Ask the user to save work** and close the program normally.
2. **Wait a short time.** Many "Not responding" programs recover.
3. In Task Manager, right-click the app and choose **End task**.
4. If it still won't close, use the Details tab, right-click the process, and choose **End process** (or **End process tree** to close its child processes too).

Command-line equivalents:

```cmd
taskkill /IM notepad.exe
taskkill /PID 1234
taskkill /PID 1234 /F
taskkill /PID 1234 /T /F
```

| Switch | Meaning |
|---|---|
| (none) | Asks the program to close, which allows it to save and clean up |
| `/F` | **Forces** the process to end immediately |
| `/T` | Also ends processes started by this one |

```powershell
# Ask a program to close politely
(Get-Process -Name notepad).CloseMainWindow()

# End a process immediately
Stop-Process -Id 1234
```

> **Warning:** Forcing a process to end can lose unsaved work and can corrupt data the program was writing. Always try the gentle method first.

### 5. Restart Windows Explorer
If the taskbar, Start menu, or desktop freezes, Windows Explorer (`explorer.exe`) can be restarted without restarting the computer:

1. Open Task Manager.
2. Find **Windows Explorer** in the Processes tab.
3. Right-click it and choose **Restart**.

### 6. Find why a program freezes or keeps crashing
- Use **Analyze Wait Chain** in Resource Monitor (see [`windows-resource-monitor.md`](windows-resource-monitor.md)) to see what a frozen program is waiting for
- Check **Event Viewer > Windows Logs > Application** for **Application Error** (Event ID `1000`) and **Application Hang** (Event ID `1002`) entries (verify against Microsoft documentation):

  ```powershell
  Get-WinEvent -FilterHashtable @{LogName='Application'; Id=1000,1002} -MaxEvents 10 |
    Select-Object TimeCreated, Id, Message
  ```

- Check for recent updates, driver changes, and add-ins (browser extensions and Office add-ins are common causes)
- Check **Reliability Monitor** (`perfmon /rel`) for repeated failures
- Update or repair the application, or escalate to the application owner

### 7. Create a dump file for escalation (if asked)
For a frozen or crashing program that a specialist team wants to investigate:

1. In Task Manager, open the **Details** tab.
2. Right-click the process and choose **Create dump file**.
3. Hand the file to the escalation team through an approved method.

> **Warning:** A dump file is a copy of the process's memory and can contain **passwords, tokens, and personal data**. Store it securely, share it only through approved channels, and delete it when it is no longer needed.

### 8. Manage start-up programs
In **Task Manager > Startup apps**, you can see what starts with Windows and its impact. Disable only items that are not needed and that policy allows you to change. Do **not** disable security, management, or business-critical programs.

Start-up items can also come from the registry and scheduled tasks. See [`windows-registry-basics.md`](windows-registry-basics.md) and [`windows-task-scheduler.md`](windows-task-scheduler.md).

### 9. Process priority (use sparingly)
Windows normally manages priority well. You can see and change a process's priority in Task Manager (**Details** tab > right-click > **Set priority**), but this is rarely the right fix.

- Raising a priority can make other programs and Windows itself unresponsive
- Do not use the highest ("Realtime") setting
- Lowering the priority of a heavy background task can make the computer feel more responsive, but a better fix is rescheduling the task

On Windows 11, **Efficiency mode** (right-click a process in Task Manager) reduces a process's resource use. Use it where policy allows.

### 10. Stuck installers
If an installation reports that another installation is in progress (often error `1618`), a Windows Installer process (`msiexec.exe`) may still be running. Wait for it to finish, check that no update is installing, and restart if needed. Only end it as a last resort, and with authorization.

---

## Common Scenarios

| Scenario | What to check | Safe action |
|---|---|---|
| Application shows "Not responding" | Wait, then Wait Chain | Ask user to save, then End task |
| Taskbar or Start menu frozen | Windows Explorer | Restart Windows Explorer |
| Program keeps crashing | Event IDs `1000` and `1002`, updates, add-ins | Update or repair; escalate |
| Many `svchost.exe` processes | Normal. Use `tasklist /svc` to see which services run inside | Do not end `svchost.exe`. Manage the service instead (see [`windows-services-management.md`](windows-services-management.md)) |
| One process uses all the CPU | Process, parent, location, signature | Identify first. If legitimate, update or restart it |
| A process runs from a temp or user folder with a system-like name | Location and signature | **Do not just end it.** Escalate to security |
| Memory keeps growing in one program | Possible memory leak | Restart it; report to the application owner |
| Program won't start because it is "already running" | Hidden or background instance | Close the existing instance gently |
| Cannot delete a file because it is in use | Handles search in Resource Monitor | Close the program that holds it |

---

## Security Considerations

- **Do not simply end suspicious processes.** Ending a process can destroy evidence, and many threats restart themselves. Note the process name, PID, path, parent, command line, user, and any network connections, then follow your security procedure and escalate.
- **Warning signs:** system-like names in unusual locations, unsigned programs, command shells or script engines launched by Office or email programs, processes using the network while the computer is idle, and unexpected processes running as SYSTEM.
- **Do not end security tools** (antivirus, endpoint protection, logging) or critical system processes.
- **Do not run unapproved "process killer" or "optimizer" tools.**
- **Handle dump files and screenshots as sensitive.** They can include credentials and personal data.
- Do not bypass restrictions on managed devices by killing management agents.

---

## When to Escalate

Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- A process looks suspicious or you cannot identify it
- A critical business application keeps freezing or crashing
- Several devices show the same process problem
- Ending a process would affect a critical service or other users
- A process keeps returning after you close it
- Resource use stays high with no clear cause (see [`slow-computer-troubleshooting.md`](../Runbooks/slow-computer-troubleshooting.md))
- The computer crashes after ending a process (see [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md))
- You need access or authority beyond your role

**Include in the escalation:** device and Windows version, process name, PID, path, parent process, user account, signature status, command line, resource and network behavior, event log entries, what you tried, and the user impact.

---

## Resolution

The task is complete when the problem process is identified, the right action is taken (closed, restarted, fixed, or escalated), and the system is stable.

| Finding | Typical resolution |
|---|---|
| Frozen application | Close it gracefully, restart it, and update or repair it |
| Windows Explorer frozen | Restart Windows Explorer |
| Faulty add-in or extension | Disable or remove it (if permitted) |
| Heavy but legitimate task | Let it finish or reschedule it |
| Memory leak | Restart, update, and report to the owner |
| Unwanted start-up item | Disable it through the right tool (if permitted) |
| Unidentified or suspicious process | Preserve details and escalate to security |

### Document the change
Record:

- Date, user, device, and Windows version
- Process name, PID, and path
- Symptoms and what you checked
- Action taken, including any forced termination, and why
- Result and verification
- Escalation details, if any

> **Never** record passwords or other secrets in the ticket.

---

## Verification

- [ ] The affected process is identified (name, PID, path)
- [ ] It was checked for legitimacy (location, signature, parent)
- [ ] Authorization and the user's agreement were obtained where needed
- [ ] The gentlest suitable method was used first
- [ ] The action taken is documented
- [ ] The problem no longer occurs
- [ ] No critical or security process was ended
- [ ] No new errors appear in Event Viewer
- [ ] The user's data is safe and the application works
- [ ] Dump files and screenshots handled securely
- [ ] The user confirms normal operation
- [ ] Ticket updated, and escalation completed if required

> **In plain English:** you found out what was running, handled it safely, and the computer is back to normal without anything important being closed by mistake.

---

## Prevention

- **Keep applications, add-ins, Windows, and drivers updated** through managed processes
- **Control which software and extensions can be installed**
- **Review start-up items** and keep them to what is needed
- **Monitor endpoint health** (crashes, high resource use) centrally
- **Use endpoint protection** and keep it updated
- **Record baseline behavior** for key applications so unusual behavior stands out
- **Educate users** to save work often, restart regularly, and report freezes and odd behavior early
- **Document known problem applications** and their fixes

---

## Lessons Learned

- **Identify before you end.** Check the name, location, and signature first.
- **Gentle first.** A normal close or End task keeps data safer than a forced stop.
- **Don't end `svchost.exe`.** Manage the service inside it instead.
- **Restarting Windows Explorer** fixes many taskbar and Start menu problems without a restart.
- **Suspicious doesn't mean delete.** Preserve details and escalate.
- **Dump files are sensitive.** They are copies of memory.
- **Many freezes come from add-ins and extensions.** Check them early.
- **Priority tweaking rarely helps.** Fix the cause instead.

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Support: Task Manager in Windows, and Windows processes overview
- Microsoft Learn: `Get-Process`, `Stop-Process`, and `Get-CimInstance Win32_Process`
- Microsoft Learn: `tasklist` and `taskkill` command references
- Microsoft Learn: `Get-AuthenticodeSignature`, Reliability Monitor, and Event Viewer
- Microsoft Sysinternals: Process Explorer and Process Monitor (where permitted)
- Your organization's endpoint security, change management, and incident response policies
