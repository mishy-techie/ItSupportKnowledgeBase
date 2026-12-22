# Windows Resource Monitor

**Summary:** Resource Monitor is a built-in Windows tool that shows, in real time, what is using the processor (CPU), memory, disk, and network, and which program or service is responsible. This guide explains how to read it, how to use it to find the cause of slowness, freezes, "file in use" errors, and unusual network activity, and what it cannot do.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-services-management.md`](windows-services-management.md), [`windows-task-scheduler.md`](windows-task-scheduler.md), [`windows-system-information.md`](windows-system-information.md), [`slow-computer-troubleshooting.md`](../Runbooks/slow-computer-troubleshooting.md), [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md), [`wi-fi-connectivity.md`](../Runbooks/wi-fi-connectivity.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** if Task Manager tells you *that* the computer is busy, Resource Monitor helps you see *what exactly* it is busy with: which program, which file, which network connection.

---

## What Resource Monitor Is For

| Use it to | Example |
|---|---|
| Find what is slowing the computer | A background process using the disk constantly |
| See which program has a file locked | "The file is open in another program" |
| Understand a frozen application | See what the program is waiting for |
| Check memory pressure | Heavy paging because memory is nearly full |
| See network connections by program | Which application is sending or receiving data |
| Check which ports are listening | Spot unexpected programs accepting connections |

**What it does not do:** it shows the current moment only. It does not keep history. For history and trends, use Performance Monitor or Reliability Monitor (see **Related Tools**).

---

## Prerequisites

Before starting, make sure you have:

- **Authorization:** permission to inspect the device. Some details need administrator rights
- **A clear question:** what is slow, when it happens, and for whom. Resource Monitor is best used to answer a specific question
- **Awareness:** ending or suspending processes can cause data loss or instability. Do this only when authorized and when you understand the process
- **Sanitized screenshots:** screens can show usernames, computer names, and IP addresses

---

## Implementation

### 1. Open Resource Monitor
- Press **Win + R**, type `resmon`, and press Enter, or
- Open **Task Manager > Performance** and select **Open Resource Monitor**

### 2. Understand the layout
Resource Monitor has five tabs:

| Tab | What it shows |
|---|---|
| **Overview** | A summary of CPU, Disk, Network, and Memory with live graphs |
| **CPU** | Processes and services using the processor, plus handles and modules |
| **Memory** | Memory use per process, and how physical memory is being used |
| **Disk** | Which processes and files are reading and writing, and drive activity |
| **Network** | Network use per process, connections, and listening ports |

Each tab has sections you can expand or collapse. Click a column heading to sort by it, for example, sort by **Total (B/sec)** on the Disk tab to find the busiest process.

### 3. Filter to one process
Tick the checkbox next to a process name. All tabs then show information only for that process. This is the fastest way to see everything a single program is doing: CPU, files, memory, and network. Clear the checkbox to remove the filter.

### 4. CPU tab
**Processes** shows CPU use per process.

- **CPU:** the current use
- **Average CPU:** use averaged over a short period, which helps to spot a process that is consistently busy
- **Threads** and **Status** (Running, or Not Responding)

**Services** (below) shows which Windows services are running, and their CPU use. Services run inside shared processes, so this is how you see which service is responsible (see [`windows-services-management.md`](windows-services-management.md)).

**Associated Handles and Associated Modules** show the files, folders, and program components a selected process is using.

**To find what a frozen program is waiting for:**
1. Right-click the process marked **Not Responding**.
2. Choose **Analyze Wait Chain**.
3. Read the result. If it is waiting on another process or a file, that is where to look next.

### 5. Memory tab
Look at two things:

**Hard Faults/sec:** a hard fault means Windows had to fetch something from the disk because it was not in memory. A few are normal. Many, constantly, together with little available memory, suggests memory pressure.

**Physical Memory bar** at the bottom:

| Segment | Meaning |
|---|---|
| **In Use** | Memory actively used by programs and Windows |
| **Modified** | Changed memory that must be written to disk before reuse |
| **Standby** | Cached data that can be reused or freed quickly |
| **Free** | Completely unused memory |
| **Available** | Standby + Free: what programs can get when needed |

> **Note:** Low "Free" memory alone is normal. Windows uses spare memory for caching. Pay more attention to **Available** memory and hard faults.

In the process list, **Working Set** is the memory a process currently uses, and **Commit** is the memory it has asked for. A process whose memory use keeps growing and never falls may have a memory leak.

### 6. Disk tab
**Processes with Disk Activity** shows which programs read and write, and how fast (Read, Write, and **Total B/sec**).

**Disk Activity** (below) lists the actual files being used. Sort by **Total B/sec** to find the busiest files.

**Storage** shows each drive's:

- **Active Time (%):** how busy the drive is. Sustained values near 100% mean the drive is a bottleneck
- **Disk Queue Length:** how many requests are waiting. A queue that stays high means the disk can't keep up
- **Free space**

Common causes of heavy disk activity: Windows Update, antivirus scans, file synchronization, search indexing, backups, and low memory (see [`slow-computer-troubleshooting.md`](../Runbooks/slow-computer-troubleshooting.md)). Also remember that a mechanical hard drive (HDD) saturates much more easily than a solid-state drive (SSD).

### 7. Network tab
**Processes with Network Activity** shows how much each program sends and receives.

**Network Activity** lists the remote addresses a program is talking to.

**TCP Connections** shows each connection, its remote address and port, and figures such as latency and packet loss. Use these to check whether a slow application is struggling with the network.

**Listening Ports** shows which programs are waiting for incoming connections, on which ports, and whether the firewall allows them.

### 8. Find what has a file locked
When you cannot delete, move, or rename a file because it is "in use":

1. Open the **CPU** tab and expand **Associated Handles**.
2. Type part of the file or folder name in the **Search Handles** box and press Enter.
3. The result shows the process that holds it.
4. Close that program normally, if you can. Do not end unknown processes.

### 9. Act on what you find
Possible actions, only when authorized:

| Situation | Action |
|---|---|
| A normal program is stuck or misbehaving | Ask the user to save work, then close it normally |
| It will not close | Right-click the process and choose **End Process**, accepting that unsaved work may be lost |
| A heavy task is slowing the computer temporarily | Let it finish, or reschedule it |
| A process should be paused briefly | Right-click and choose **Suspend Process**, then **Resume Process** |
| A Windows service is responsible | Review it in [`windows-services-management.md`](windows-services-management.md) before changing anything |

> **Warning:** Do not end processes you do not recognize, system processes, or security software. Look up an unfamiliar process through your approved tools first. If it looks suspicious, stop and follow your security procedure.

### 10. Command-line alternatives
For a quick check, or to record numbers in a ticket:

```powershell
# CPU use
Get-Counter '\Processor(_Total)\% Processor Time' -SampleInterval 2 -MaxSamples 5

# Memory paging
Get-Counter '\Memory\Pages/sec' -SampleInterval 2 -MaxSamples 5

# Disk busy time and queue
Get-Counter '\PhysicalDisk(_Total)\% Disk Time','\PhysicalDisk(_Total)\Avg. Disk Queue Length' -SampleInterval 2 -MaxSamples 5

# Top processes by CPU
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10 Name, Id, CPU, WorkingSet

# Listening ports and the processes that own them
Get-NetTCPConnection -State Listen | Select-Object LocalAddress, LocalPort, OwningProcess |
  ForEach-Object { $_ | Add-Member -NotePropertyName Process -NotePropertyValue (Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue).Name -PassThru }
```

---

## Reading the Numbers

These are rules of thumb, not strict limits. What matters is what is **sustained** and whether it matches the user's symptoms.

| Area | Possible concern | What to look at next |
|---|---|---|
| **CPU** | Constantly near full, driven by one process | That process, its updates, and whether it's a known heavy task |
| **Memory** | Low Available memory with many hard faults | Memory-heavy programs; whether the device has enough RAM |
| **Disk** | Active time near 100% with a long queue | Which process or file; drive type and health |
| **Network** | One process with high traffic; high latency or packet loss | The process, the network path, Wi-Fi or VPN |

Always compare Resource Monitor with the symptom. High use during an update or scan is normal. High use when the computer is idle is worth investigating.

---

## Common Scenarios

| Scenario | Where to look | What it may show |
|---|---|---|
| Computer slow after sign-in | CPU and Disk tabs | A start-up program, scan, or update |
| Constant disk noise or 100% disk | Disk tab, sorted by Total B/sec | The process and files responsible |
| Application frozen | CPU tab, **Analyze Wait Chain** | What it is waiting on |
| Cannot delete a file | CPU tab, Associated Handles search | The process holding the file |
| Memory running low | Memory tab | Memory-heavy process, many hard faults |
| Internet or VPN seems slow | Network tab | Which program uses bandwidth; latency |
| Unknown program using the network | Network tab | Process name and remote addresses (investigate carefully) |
| Checking exposure on a device | Listening Ports | Programs accepting connections |

---

## Related Tools

| Tool | Best for |
|---|---|
| **Task Manager** | A quick overview, ending apps, and managing start-up programs |
| **Resource Monitor** | Detailed, real-time view of what and who uses each resource |
| **Performance Monitor** (`perfmon`) | Recording counters over time and looking at trends |
| **Reliability Monitor** (`perfmon /rel`) | A timeline of crashes, failures, and updates |
| **Event Viewer** | Errors and warnings with timestamps |
| **Process Explorer** (Sysinternals) | Deeper process detail, where your organization permits it |

---

## Security Considerations

- Unfamiliar processes with network activity, or unexpected listening ports, can be a sign of compromise. Do not assume harmless, and do not simply delete them. Preserve the details (process name, ID, remote addresses, time) and follow your security procedure.
- Do not end security tools, system processes, or processes you cannot identify.
- Screenshots can reveal usernames, device names, and IP addresses. Remove or blur them before sharing (see [`windows-system-information.md`](windows-system-information.md)).
- Do not install unapproved monitoring tools to "get more detail".

---

## When to Escalate

Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- A process you cannot identify is using resources or the network
- Resource use is high with no clear cause or after normal checks
- Many devices show the same pattern
- Disk, memory, or hardware problems are suspected
- A critical application or service is affected
- The device keeps crashing (see [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md))
- You need access or authority beyond your role

**Include in the escalation:** device and Windows version, the symptom and timing, which resource is high and by what process, sampled values, what you tried, and the user impact.

---

## Resolution

The task is complete when you have identified the cause, applied an approved fix or escalated, and confirmed the resource use is back to normal.

| Finding | Typical resolution |
|---|---|
| Normal heavy task (update, scan, sync) | Wait, or reschedule to quiet hours |
| One misbehaving application | Update, restart, repair, or escalate to the owner |
| A start-up program is heavy | Adjust start-up (if permitted) |
| Not enough memory for the workload | Request a hardware upgrade |
| Disk is the bottleneck (HDD, full, failing) | Free space, upgrade, or protect data and escalate |
| Network-heavy process | Investigate the process and the network path |
| A service is responsible | Review in services management |
| Suspicious process or connection | Escalate to security |

### Document the findings
Record:

- Date, user, device, and Windows version
- Symptoms and when they occur
- Which tab and process showed the problem, with sampled values
- Actions taken and their effect
- Verification results and any escalation

> **Never** record passwords or other secrets in the ticket.

---

## Verification

- [ ] The symptom and timing are recorded
- [ ] CPU, Memory, Disk, and Network tabs reviewed as relevant
- [ ] The responsible process or file is identified
- [ ] Normal behavior (update, scan) distinguished from a problem
- [ ] Actions taken were authorized and documented
- [ ] Resource use returns to normal after the fix
- [ ] The symptom no longer occurs during normal use
- [ ] The user confirms improvement
- [ ] Screenshots sanitized
- [ ] Ticket updated, and escalation completed if required

> **In plain English:** you found what was using the computer's resources, fixed or explained it, and the computer now behaves normally.

---

## Prevention

- **Monitor endpoint health** (disk space, memory, crashes) centrally where possible
- **Set hardware standards** with enough RAM and SSD storage for each role
- **Schedule heavy tasks** (scans, backups, updates) outside working hours (see [`windows-task-scheduler.md`](windows-task-scheduler.md))
- **Review start-up programs and services regularly**
- **Keep Windows, drivers, and applications updated** through managed processes
- **Record baseline figures** for a healthy computer, so unusual values stand out
- **Educate users** on restarting regularly and reporting slowness early

---

## Lessons Learned

- **Start with a question.** "What is using the disk?" gets a better answer than "why is it slow?".
- **Sort by the busiest column.** The cause is often at the top of the list.
- **Filter by process.** One tick shows everything a program is doing.
- **Free memory being low is normal.** Look at Available memory and hard faults.
- **A snapshot is not a trend.** Use Performance Monitor for patterns over time.
- **Handles search solves "file in use".** It is quicker than guessing.
- **Don't end what you don't understand.** Identify it first, and escalate if it looks suspicious.

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Support: Resource Monitor and Task Manager in Windows
- Microsoft Learn: Performance Monitor and `Get-Counter`
- Microsoft Learn: `Get-NetTCPConnection` and `Get-Process`
- Microsoft Learn: Reliability Monitor
- Microsoft Sysinternals: Process Explorer (where permitted)
- Your organization's endpoint monitoring, security, and incident response policies
