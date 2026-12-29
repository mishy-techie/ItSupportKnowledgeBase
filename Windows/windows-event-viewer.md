# Windows Event Viewer

**Summary:** Event Viewer is the built-in Windows tool for reading the logs Windows and applications write about what happened on a computer: errors, warnings, sign-ins, crashes, updates, and more. It is usually the first place to look for evidence of *what* went wrong and *when*. This guide explains how the logs are organized, how to filter and read events, how to collect them for escalation, and how to avoid common traps.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops, PowerShell)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-resource-monitor.md`](windows-resource-monitor.md), [`windows-services-management.md`](windows-services-management.md), [`windows-task-scheduler.md`](windows-task-scheduler.md), [`windows-process-management.md`](windows-process-management.md), [`windows-local-security-policy.md`](windows-local-security-policy.md), [`windows-profile-corruption.md`](windows-profile-corruption.md), [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md), [`account-lockout.md`](../Runbooks/account-lockout.md), [`slow-computer-troubleshooting.md`](../Runbooks/slow-computer-troubleshooting.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** Event Viewer is the computer's diary. It will not tell you the answer, but it usually tells you what happened and at what time, which is the best clue you can have.

---

## How the Logs Are Organized

Open Event Viewer with `eventvwr.msc`, or search for it in the Start menu.

### Windows Logs
| Log | What it holds |
|---|---|
| **Application** | Events from programs and some Windows components (crashes, hangs, application errors) |
| **Security** | Sign-ins, account changes, and other audited security events. Needs auditing to be turned on, and administrator rights to read |
| **Setup** | Installation and update setup events |
| **System** | Events from Windows itself: drivers, services, hardware, start-up and shutdown |
| **Forwarded Events** | Events collected from other computers, where forwarding is set up |

### Applications and Services Logs
Hundreds of more specific logs, such as **Microsoft > Windows > WindowsUpdateClient > Operational**, **TaskScheduler > Operational**, and **Diagnostics-Performance > Operational**. These often give the best detail for one feature.

### What an event contains
| Field | Meaning |
|---|---|
| **Level** | Critical, Error, Warning, Information, or Verbose (Audit Success and Failure in the Security log) |
| **Date and Time** | When it happened. This is the key to matching an event with a symptom |
| **Source** (provider) | Which component wrote it |
| **Event ID** | A number identifying the kind of event. Meaning depends on the source |
| **Task Category** | A grouping within the source |
| **User and Computer** | The account and device involved |
| **Details tab** | The full data, including error codes |

---

## Prerequisites

Before starting, make sure you have:

- **Authorization:** permission to read logs on the device. The Security log needs administrator rights, and may contain sensitive information
- **A clear question and time window:** what the symptom is, and roughly when it happened
- **Awareness of privacy:** events can contain usernames, computer names, IP addresses, and file paths
- **Correct clock:** if the device clock is wrong, event times will not match the symptom

---

## Implementation

### 1. Pin down the time
Ask the user when the problem happened, and note the device's current time and time zone. Event Viewer shows times in the **local** time zone of the computer.

### 2. Start with the right log
| Problem | Start with |
|---|---|
| Crash, restart, or blue screen | System |
| Application crash or freeze | Application |
| Sign-in or lockout problem | Security |
| Update problem | System, and **WindowsUpdateClient > Operational** |
| Slow start-up | **Diagnostics-Performance > Operational** |
| Scheduled task problem | **TaskScheduler > Operational** |
| Service problem | System (source **Service Control Manager**) |
| Profile or sign-in profile problem | Application (source **User Profile Service**) |

### 3. Filter the log
A busy log has thousands of events, so filter instead of scrolling.

1. Select the log, then choose **Filter Current Log** in the Actions pane.
2. Set **Logged** (a time range), **Event level**, and, if known, **Event sources** or **Event IDs**.
3. Click **OK**.

To keep a filter for reuse, choose **Create Custom View**.

### 4. Read an event
- Select it, and read the **General** tab for a description
- Check the **Details** tab for error codes and data
- Look at what happened **just before** the first error. The first event in a chain is often the cause, and later ones are results
- Compare the time with the symptom

### 5. Use PowerShell for quick, repeatable checks
```powershell
# Errors and critical events in the System log in the last day
Get-WinEvent -FilterHashtable @{LogName='System'; Level=1,2; StartTime=(Get-Date).AddDays(-1)} |
  Select-Object TimeCreated, Id, ProviderName, Message

# Specific event IDs
Get-WinEvent -FilterHashtable @{LogName='System'; Id=41,6008} -MaxEvents 10

# List all logs and their sizes
Get-WinEvent -ListLog * | Where-Object { $_.RecordCount } | Sort-Object RecordCount -Descending | Select-Object -First 10 LogName, RecordCount
```

Level numbers: **1** Critical, **2** Error, **3** Warning, **4** Information, **5** Verbose.

> **Note:** `Get-WinEvent` is the modern command. The older `Get-EventLog` exists only in Windows PowerShell, and does not read newer logs.

For another computer, with authorization:

```powershell
Get-WinEvent -ComputerName <computer-name> -FilterHashtable @{LogName='System'; Level=2; StartTime=(Get-Date).AddHours(-6)}
```

### 6. Common events across the Knowledge Base
Event IDs depend on the source, so verify against Microsoft documentation for your Windows version.

| Source or log | Event ID | Typical meaning | Guide |
|---|---|---|---|
| System, Kernel-Power | `41` | Restarted without a clean shutdown | [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md) |
| System, BugCheck | `1001` | Records a blue screen stop code | [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md) |
| System, EventLog | `6008` | Previous shutdown was unexpected | [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md) |
| System, Service Control Manager | `7000`, `7001`, `7009`, `7011`, `7023`, `7024`, `7031`, `7034` | A service failed or stopped unexpectedly | [`windows-services-management.md`](windows-services-management.md) |
| System, Service Control Manager | `7045` | A new service was installed | [`windows-services-management.md`](windows-services-management.md) |
| Application, Application Error / Hang | `1000` / `1002` | An application crashed or froze | [`windows-process-management.md`](windows-process-management.md) |
| Security | `4624` / `4625` | Successful / failed sign-in | [`windows-local-security-policy.md`](windows-local-security-policy.md) |
| Security | `4740` | An account was locked out | [`account-lockout.md`](../Runbooks/account-lockout.md) |
| Security | `4698` | A scheduled task was created | [`windows-task-scheduler.md`](windows-task-scheduler.md) |
| Security | `1102` | The Security log was cleared | See **Security Considerations** |
| System | `104` | A log (such as System) was cleared | See **Security Considerations** |
| TaskScheduler, Operational | `100`, `102`, `200`, `201` | Task started, completed, action started, action completed | [`windows-task-scheduler.md`](windows-task-scheduler.md) |
| Application, User Profile Service | `1511`, `1515`, `1530` | Profile loading problems | [`windows-profile-corruption.md`](windows-profile-corruption.md) |
| WindowsUpdateClient, Operational | Various | Update download, install, and failure details | [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md) |
| Diagnostics-Performance, Operational | `100` | Boot performance (start-up time) | [`slow-computer-troubleshooting.md`](../Runbooks/slow-computer-troubleshooting.md) |

### 7. Save or export events for escalation
Always export only what is needed.

- In Event Viewer: select the log, choose **Save Filtered Log File As...** (or **Save All Events As...**), and save as an `.evtx` file
- With PowerShell:

  ```powershell
  Get-WinEvent -FilterHashtable @{LogName='System'; Level=1,2; StartTime=(Get-Date).AddDays(-1)} |
    Select-Object TimeCreated, Id, ProviderName, Message | Export-Csv C:\Temp\system-errors.csv -NoTypeInformation
  ```

- With the command line:

  ```cmd
  wevtutil epl System C:\Temp\System.evtx
  ```

Share exports only through approved channels, and sanitize them first (see **Security Considerations**).

### 8. Check log size and retention
By default, logs overwrite their oldest events when they are full. Very small logs can lose the evidence before you look.

- In Event Viewer: right-click a log, choose **Properties**, and check **Maximum log size** and what happens when it is full
- Changes to retention and size should follow your policy. Larger Security logs may be needed where auditing is heavy

### 9. Act on what you find
- Match events with the symptom's **time**, then look for the **first** error before it
- Search the **Event ID and source** in Microsoft documentation or your knowledge base
- Fix the cause using the right guide, not only the symptom
- If events show a pattern across devices, treat it as a wider issue and escalate

---

## Troubleshooting Event Viewer Itself

| Problem | Possible cause | What to do |
|---|---|---|
| Security log is empty or won't open | Auditing is not enabled, or you lack administrator rights | Check audit policy ([`windows-local-security-policy.md`](windows-local-security-policy.md)), and run as an authorized administrator |
| Log is empty or very short | Small log size, or logs were cleared | Check size and retention. Look for clear events (`1102`, `104`) |
| Event description shows "The description for Event ID cannot be found" | Missing message files for that source | Use the Details tab, and look up the source and ID elsewhere |
| Too many errors to read | Normal noise | Filter by time and level, and focus on events near the symptom |
| Times don't match the symptom | Device clock or time zone is wrong, or you are looking at UTC vs local | Check the date, time, and time zone, and use the Details tab |
| Can't read another computer's logs | Permissions, firewall, or remote access | Use approved methods, or ask the device owner to export |

> **Tip:** Some errors appear constantly and are usually harmless. A well-known example is the **DistributedCOM** event `10016`, which is commonly reported as benign. Don't chase every error. Focus on events that line up with the symptom.

---

## Security Considerations

- Logs can contain **usernames, computer names, IP addresses, file paths, and other sensitive data**. Treat exports as sensitive, share them only through approved channels, and sanitize before sharing outside your organization.
- **Never turn off event logging** or reduce it just to get rid of errors.
- **A cleared log can indicate tampering.** Event ID `1102` (Security log cleared) and `104` (a log cleared) deserve attention. Report them.
- Do not clear logs yourself as a troubleshooting step. Export first if you must change a log, and document why.
- Where possible, **forward logs to a central system** so they survive if a device is compromised.
- If you find evidence of unauthorized activity, **preserve the logs** (export them), don't alter the device, and follow your security procedure.
- Never put passwords or tokens found in log data into tickets.

---

## When to Escalate

Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- Logs suggest a security incident (unexpected sign-ins, new services or tasks, cleared logs)
- The same errors appear on many devices
- Events point to a disk, memory, or other hardware failure
- A critical application or service is failing repeatedly
- Logs are missing, cleared, or too small to investigate
- You need access to logs beyond your authority

**Include in the escalation:** device and Windows version, the symptom and time, the log, source, Event IDs, and times of relevant events, the exported log file (sanitized), what you tried, and the impact.

---

## Resolution

The task is complete when the relevant events are found and understood, the cause is fixed or escalated, and the evidence is recorded.

### Document the findings
Record:

- Date, user, device, and Windows version
- Symptom and time
- Logs checked, filters used, and key events (log, source, ID, time)
- Interpretation and the action taken
- Exported files and where they are stored (securely)
- Result and verification
- Escalation details, if any

> **Never** record passwords, tokens, or other secrets found in log data in the ticket.

---

## Verification

- [ ] The symptom and its time are recorded
- [ ] The right logs were checked, with sensible filters
- [ ] Events were matched with the symptom's time
- [ ] The first error in the chain was identified
- [ ] The cause was fixed or escalated
- [ ] No new related errors appear after the fix
- [ ] Exports are sanitized and stored securely
- [ ] Log size and retention are adequate
- [ ] The ticket is updated

> **In plain English:** you found the events that explain the problem, acted on the cause, and the diary now stays clean.

---

## Prevention

- **Keep logging turned on** and sized appropriately
- **Forward important logs to a central system** for safe keeping and monitoring
- **Turn on the right auditing** for security-relevant events, balanced against log volume
- **Create custom views** for common problems (crashes, sign-in failures, service failures)
- **Monitor and alert** on critical events, such as unexpected shutdowns, service failures, and cleared logs
- **Keep device clocks synchronized** so times match across systems
- **Record normal "noise" events** in your knowledge base so they don't waste time
- **Train support staff** to read events and filter by time

---

## Lessons Learned

- **Start with the time.** Match events to the symptom's time.
- **Filter, don't scroll.** A filter gets you to the answer in seconds.
- **Look for the first error.** Later errors are often side effects.
- **Not every error matters.** Some are constant and harmless.
- **Check the log's size.** A small log can overwrite the evidence.
- **Logs are sensitive.** Sanitize before sharing.
- **Don't clear logs.** It destroys evidence, and cleared logs themselves raise questions.
- **Use the Details tab.** Error codes are often there.

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Learn: Event Viewer, Windows event logs, and `Get-WinEvent`
- Microsoft Learn: `wevtutil` command reference
- Microsoft Learn: Windows Security Audit Events (Event IDs) and Windows Event Forwarding
- Microsoft Learn: Service Control Manager, Task Scheduler, and Windows Update Client events
- Your organization's logging, retention, security, and incident response policies
