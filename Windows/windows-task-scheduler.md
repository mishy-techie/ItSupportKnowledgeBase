# Windows Task Scheduler

**Summary:** Task Scheduler is the built-in Windows tool for running programs, scripts, and maintenance jobs automatically, at a set time, at start-up, at sign-in, or when something happens. Administrators use it for automation, and Windows itself uses it constantly. This guide explains how it works, how to create and manage tasks safely, how to troubleshoot tasks that do not run, and the security points to watch.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops, PowerShell, local and domain accounts)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-update-administration.md`](windows-update-administration.md), [`windows-system-restore.md`](windows-system-restore.md), [`account-lockout.md`](../Runbooks/account-lockout.md), [`slow-computer-troubleshooting.md`](../Runbooks/slow-computer-troubleshooting.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** Task Scheduler is like an alarm clock for the computer. You tell it what to run, when, and as which user. Most problems come from the wrong user, the wrong path, or conditions that stop the task from starting.

---

## Key Concepts

Every task has four main parts:

| Part | What it controls | Examples |
|---|---|---|
| **Trigger** | When the task starts | Daily at 2:00 AM, at start-up, at sign-in, on an event, when idle |
| **Action** | What the task does | Start a program, run a script |
| **Conditions** | Extra requirements before it runs | Only on AC power, only when the network is available, only when idle |
| **Settings** | How it behaves | Run as soon as possible if missed, retry on failure, stop if it runs too long |

Plus the **security options**: which account runs the task, whether it runs only when the user is signed in, and whether it runs with the highest privileges.

Where tasks live:

- **Task Scheduler Library:** user-created and application tasks
- **Microsoft > Windows:** tasks created by Windows itself (update scans, maintenance, diagnostics). Do not delete or change these without understanding the effect

Open Task Scheduler with:

```cmd
taskschd.msc
```

---

## Prerequisites

Before starting, make sure you have:

- **Authorization:** approval for the automation, and permission to create tasks (administrator rights for system-wide tasks)
- **A clear purpose:** what the task does, why it is needed, who owns it, and what happens if it fails
- **A tested script or program:** test it manually first, using a lab or test device
- **A suitable account:** a dedicated service account or the SYSTEM account where appropriate, not a person's personal account
- **A safe location:** scripts stored in a folder that ordinary users cannot modify
- **Documentation:** a place to record the task's name, purpose, owner, schedule, and account

> **Note:** Do not store passwords inside scripts or task arguments.

---

## Implementation

### 1. Plan the task
Decide and record:

- What it runs, and the full path to the script or program
- When and how often it should run
- Which account should run it, and with what level of privilege
- What it needs to access (files, network shares, internet)
- What should happen if the computer is off at the scheduled time
- How you will know it worked or failed

### 2. Choose the right account
| Account | Use for | Notes |
|---|---|---|
| **SYSTEM** | Local maintenance with full local access | Very powerful. Use only when needed |
| **Dedicated service account** | Tasks needing network or domain access | Use least privilege and a managed, protected password |
| **The signed-in user** | Tasks that must interact with the user's session | Only works when that user is signed in |
| **A person's personal account** | **Avoid** | A password change can break the task and cause account lockouts |

> **Why it matters:** if a task runs under a person's account and their password changes, the task keeps trying the old password and can lock the account repeatedly. See [`account-lockout.md`](../Runbooks/account-lockout.md).

### 3. Create a task (graphical)
1. Open **Task Scheduler** and choose **Create Task** (not "Basic Task", which hides many options).
2. **General:** name, description, the account, whether to run when signed in or not, and **Run with highest privileges** only if needed.
3. **Triggers:** add when it should start.
4. **Actions:** choose **Start a program** and enter the program, arguments, and **Start in** folder.
5. **Conditions** and **Settings:** adjust as needed (see step 4).
6. Save, and enter credentials if prompted.

### 4. Set conditions and settings carefully
| Setting | Why it matters |
|---|---|
| **Start only if on AC power** (Conditions) | On laptops, tasks may silently skip on battery |
| **Start only if the computer is idle** | Task may never start if the computer is never idle |
| **Start only if a network connection is available** | Needed for tasks that use the network |
| **Run task as soon as possible after a scheduled start is missed** | Makes sure the task still runs if the computer was off |
| **If the task fails, restart every...** | Retries after temporary failures |
| **Stop the task if it runs longer than...** | Prevents stuck tasks running forever |
| **If the task is already running, then the following rule applies** | Prevents duplicate instances |

### 5. Create a task with PowerShell
An example using a fictional script (test in a lab first):

```powershell
$action    = New-ScheduledTaskAction -Execute 'powershell.exe' -Argument '-NoProfile -File "C:\Scripts\ExampleCleanup.ps1"'
$trigger   = New-ScheduledTaskTrigger -Daily -At 2:00AM
$principal = New-ScheduledTaskPrincipal -UserId 'SYSTEM' -LogonType ServiceAccount -RunLevel Highest
$settings  = New-ScheduledTaskSettingsSet -StartWhenAvailable -ExecutionTimeLimit (New-TimeSpan -Hours 1)

Register-ScheduledTask -TaskName 'Example Cleanup' -Action $action -Trigger $trigger -Principal $principal -Settings $settings
```

> **Note:** Avoid options that weaken PowerShell's security controls (such as bypassing the execution policy) unless your organization specifically approves it.

### 6. Manage existing tasks
```powershell
Get-ScheduledTask | Where-Object { $_.TaskPath -notlike '\Microsoft\*' } | Select-Object TaskName, TaskPath, State
Get-ScheduledTaskInfo -TaskName 'Example Cleanup'
Start-ScheduledTask -TaskName 'Example Cleanup'
Disable-ScheduledTask -TaskName 'Example Cleanup'
Enable-ScheduledTask -TaskName 'Example Cleanup'
Unregister-ScheduledTask -TaskName 'Example Cleanup' -Confirm:$false
```

Command-line alternative:

```cmd
schtasks /query /fo LIST /v
```

`Get-ScheduledTaskInfo` shows the last run time, the next run time, and the **last result code**.

### 7. Check the result
Run the task manually (`Start-ScheduledTask`), then check:

- The task's **Last Run Result** in Task Scheduler or `Get-ScheduledTaskInfo`
- Whether the script actually did its job (output, log file, or change on the system)
- A log file written by the script itself. Good scripts record what they did

Common **Last Run Result** values (verify against Microsoft documentation):

| Result | Typical meaning |
|---|---|
| `0x0` | Completed successfully |
| `0x1` | General error, often from the script or program itself |
| `0x2` | File not found, such as a wrong path |
| `0x41301` | The task is currently running |
| `0x41303` | The task has not run yet |
| `0x80070005` | Access denied |

### 8. Turn on and use the history
Task history may be turned off by default. Enable it from the **Actions** pane in Task Scheduler (**Enable All Tasks History**). Then check **Event Viewer > Applications and Services Logs > Microsoft > Windows > TaskScheduler > Operational**.

Useful event IDs:

| Event ID | Meaning |
|---|---|
| `100` | Task started |
| `102` | Task completed |
| `200` | Action started |
| `201` | Action completed (the result code is recorded) |
| `101` | Task failed to start |

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-TaskScheduler/Operational' -MaxEvents 20 |
  Select-Object TimeCreated, Id, Message
```

---

## Troubleshooting

### A task does not run
Check, in this order:

1. **Is the task enabled** and does it have a valid trigger?
2. **Is the trigger time correct** (time zone, date, repeat settings)?
3. **Conditions:** AC power, idle, or network requirements may be blocking it, especially on laptops.
4. **Account:** does the account exist, is it unlocked, and is the password current?
5. **"Run only when user is logged on"** versus "Run whether user is logged on or not". A task set to run only when signed in will not run otherwise.
6. **"Log on as a batch job" right:** accounts running tasks need permission to do so. Policies can block this.
7. **Is the computer on** at the scheduled time? Without "run as soon as possible after a missed start", the run is skipped.
8. **Is another instance already running** or blocking it?
9. **Group Policy or security software** may be blocking the task or script.

### A task runs but nothing happens
1. Check the **full path** to the program or script and the **Start in** folder. Relative paths often fail in scheduled tasks.
2. Run the same command manually under the **same account**. Differences usually show up quickly.
3. The task's account may lack permission to the files, folders, or network shares it needs.
4. Mapped drive letters usually are not available to scheduled tasks. Use full network paths.
5. Scripts that depend on the user's profile or desktop may fail when run as SYSTEM or without a session.
6. Check the script's own log, and the **Last Run Result**.

### A task suddenly stopped working
- A password changed, or the account was locked, disabled, or removed
- A script or file was moved, renamed, or changed
- A software or Windows update changed behavior
- A policy was applied
- The device moved to battery or lost network, so conditions are no longer met

### A task keeps locking an account
Suspect a task running under an old password (see [`account-lockout.md`](../Runbooks/account-lockout.md)). Check **Task Scheduler** on the computer named in the lockout event, and move the task to a dedicated service account.

### A task runs too often, too long, or slows the computer
1. Check the trigger schedule and repeat settings.
2. Set an execution time limit and "do not start a new instance".
3. Review the task's resource use (see [`slow-computer-troubleshooting.md`](../Runbooks/slow-computer-troubleshooting.md)).

### When to escalate
Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- A critical business task has failed
- Several devices are affected by the same task problem
- A task requires higher privileges or access that you cannot grant
- A task needs changes to policy or security settings
- You find a task you do not recognize (see **Security Considerations**)
- The task is part of a system or application you do not own

**Include in the escalation:** device, task name and path, account used, trigger, action, last run time and result code, relevant event log entries, what you tried, and the business impact.

---

## Security Considerations

Task Scheduler is a normal Windows feature, but attackers commonly abuse it to run malicious code and to **stay on a system** after it is compromised. It is also a place where weak configuration creates privilege problems.

- **Review tasks regularly.** Look for unfamiliar tasks, odd names, tasks in unusual locations, and tasks that run scripts from user-writable folders or temporary folders.
- **Protect script locations.** If a task runs as SYSTEM or an administrator from a folder that ordinary users can modify, a user can replace the script and run their own code with high privileges.
- **Use least privilege.** Avoid SYSTEM or highest privileges unless needed.
- **Never put passwords in scripts or arguments.** Use proper credential protection, such as managed service accounts.
- **Be careful with scripts that download and run code** from the internet or unknown locations.
- **Monitor task changes.** When auditing is enabled, the Security log records task creation (Event ID `4698`), deletion (`4699`), and updates (`4702`).
- **Treat unknown tasks as potential security incidents.** Do not delete them immediately. Preserve the details and follow your security procedure (see [`incident-escalation.md`](../Runbooks/incident-escalation.md)).
- **Leave Windows' own tasks alone** unless you understand their purpose and are authorized.

---

## Resolution

A task issue is resolved when:

1. The task runs on schedule and finishes successfully.
2. The expected result is confirmed (not just a successful code).
3. The account, path, and permissions are correct and documented.
4. Any security concerns have been reviewed or escalated.

### Document the task
Record:

- Task name, purpose, and owner
- Account used, privilege level, and why
- Trigger schedule and conditions
- The script or program and its location
- Where logs are written
- What to do if it fails, and who to contact
- Change date and approval

> **Never** record passwords or other secrets in documentation.

---

## Verification

- [ ] Task purpose, owner, and approval recorded
- [ ] Script or program tested manually before scheduling
- [ ] Appropriate account chosen (no personal accounts)
- [ ] Script stored in a protected location
- [ ] Trigger, conditions, and settings reviewed
- [ ] Task runs successfully when started manually
- [ ] Last Run Result is `0x0` and the real outcome is confirmed
- [ ] Task runs successfully at its scheduled time
- [ ] History or logs enabled and reviewed
- [ ] Task survives a restart and, where relevant, a missed run
- [ ] No unexpected resource use
- [ ] Documentation updated
- [ ] Ticket updated, and escalation completed if required

```powershell
Get-ScheduledTaskInfo -TaskName 'Example Cleanup' | Select-Object LastRunTime, LastTaskResult, NextRunTime
```

> **In plain English:** the task runs when it should, as the right account, does what it is meant to do, and we know how to check it.

---

## Prevention

- **Use dedicated service accounts**, not personal accounts, and review them regularly
- **Test before scheduling**, and run the script as the same account the task will use
- **Use full paths** and avoid mapped drive letters
- **Make scripts write logs** so failures are easy to diagnose
- **Set time limits and retry settings** so stuck or failed tasks don't run forever
- **Protect script folders** with appropriate permissions
- **Audit scheduled tasks** on a schedule, and look for unknown ones
- **Enable auditing** of task creation and changes where appropriate
- **Document every task**, including its owner and purpose
- **Remove tasks that are no longer needed**
- **Prefer centrally managed automation** (such as management platforms) over many hand-made tasks on individual devices

---

## Lessons Learned

- **Test as the account that will run it.** "It works when I run it" often means "it works as me".
- **Use full paths.** Relative paths and mapped drives are the top reasons scheduled tasks fail.
- **Don't use a personal account.** Password changes break tasks and can lock accounts.
- **Check conditions on laptops.** "Only on AC power" quietly skips tasks.
- **A success code is not proof.** Check the actual result.
- **Turn on the history** before you need it.
- **Scheduled tasks are also a security risk.** Review them like you review accounts.
- **Document each task**, so the next person knows what it does and why.

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Learn: Task Scheduler overview and Task Scheduler for developers
- Microsoft Learn: ScheduledTasks PowerShell module (`Register-ScheduledTask`, `Get-ScheduledTaskInfo`, and related cmdlets)
- Microsoft Learn: `schtasks` command reference
- Microsoft Learn: Task Scheduler events and security auditing (Event IDs 4698, 4699, 4702)
- Your organization's automation, service account, scripting, and incident response policies
