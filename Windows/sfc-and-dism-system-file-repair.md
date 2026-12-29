# SFC and DISM: System File Repair

**Summary:** System File Checker (**SFC**) and Deployment Image Servicing and Management (**DISM**) are the two built-in tools for checking and repairing damaged Windows system files. Many other guides in this Knowledge Base say "run SFC and DISM". This guide explains what each tool does, the right order to run them, how to read the results, how to fix the common errors, and when these tools are *not* the answer.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops, Command Prompt and PowerShell, with or without Windows Update or WSUS)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md), [`windows-startup-repair.md`](windows-startup-repair.md), [`windows-safe-mode.md`](windows-safe-mode.md), [`windows-recovery-environment.md`](windows-recovery-environment.md), [`windows-event-viewer.md`](windows-event-viewer.md), [`windows-services-management.md`](windows-services-management.md), [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md), [`slow-computer-troubleshooting.md`](../Runbooks/slow-computer-troubleshooting.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** Windows keeps a protected, known-good copy of its own files. **SFC** compares the files in use against that copy and replaces any that are damaged. **DISM** repairs the protected copy itself. So you fix the master copy first (DISM), then use it to fix the working files (SFC).

---

## How They Fit Together

| Tool | What it checks | Where it gets good files from |
|---|---|---|
| **SFC** (`sfc`) | The protected Windows files currently in use | The **component store** (`WinSxS`) |
| **DISM** (`DISM`) | The **component store** and the Windows image itself | Windows Update, or a source you supply (such as Windows installation media) |

**Order:** run **DISM first**, then **SFC**. If SFC is checking against a damaged component store, it can't repair properly.

### When they are the right tool
- Windows features, built-in apps, or system components crash or won't start
- Blue screens that point to system files (see [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md))
- Windows updates fail with errors that point to corruption (see [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md))
- Unexplained instability after a crash, power loss, or failed update

### When they are not
- **Hardware faults:** a failing disk or bad memory will keep corrupting files. Check the hardware
- **Third-party application problems:** repair or reinstall the application
- **A damaged user profile:** see [`windows-profile-corruption.md`](windows-profile-corruption.md)
- **Malware:** repair tools don't remove infections. Follow your security procedure first
- **Data recovery:** these tools do not recover personal files

---

## Prerequisites

Before starting, make sure you have:

- **Authorization:** permission to run repairs on the device
- **Administrator rights,** and an **elevated** Command Prompt or PowerShell (right-click and choose **Run as administrator**). Without elevation you will see "Access denied" (error 5)
- **Time and power:** the tools can run for a long time. Keep laptops plugged in, and don't interrupt a running repair
- **Backup status:** confirm important data is backed up, especially if the disk may be unhealthy
- **Network access,** if DISM will download files from Windows Update (or a source on the network or media, if you use one)
- **Information:** the Windows version and build (see [`windows-system-information.md`](windows-system-information.md)), and what the symptom is

---

## Implementation

### 1. Record the starting point
Note the symptom, the Windows version, and any error codes. If you suspect a failing disk or malware, **stop** and see **Security Considerations** and **When to Escalate** first.

### 2. Run DISM health checks (in order of depth)
In an elevated window:

```cmd
DISM /Online /Cleanup-Image /CheckHealth
```

A **quick** check: it only reports whether corruption was already flagged.

```cmd
DISM /Online /Cleanup-Image /ScanHealth
```

A **deeper** scan that takes longer. It looks for corruption but does **not** repair it.

```cmd
DISM /Online /Cleanup-Image /RestoreHealth
```

Scans **and repairs** the component store. By default it downloads replacement files from **Windows Update**, so it needs network access and a working update path.

Notes:

- The progress bar may sit at the same percentage (often around 20% or 62%) for a long time. This is normal, so wait
- You don't have to run all three. For a known problem, `/RestoreHealth` is the usual choice
- Restart the computer afterwards if DISM asks you to, or if it repaired things

### 3. Run SFC
```cmd
sfc /scannow
```

SFC scans all protected system files and replaces damaged ones. It can take a while.

Variations:

| Command | Use |
|---|---|
| `sfc /verifyonly` | Scan and report only. No repairs |
| `sfc /scanfile=<path-to-file>` | Check and repair one file |
| `sfc /verifyfile=<path-to-file>` | Check one file, without repair |

### 4. Read the SFC result
| Message (approximately) | Meaning | Next step |
|---|---|---|
| Windows Resource Protection **did not find any integrity violations** | Protected files are fine | The cause is elsewhere. Check logs, drivers, and applications |
| Windows Resource Protection **found corrupt files and successfully repaired them** | Repaired | Restart and re-test. Consider running SFC again to confirm it is clean |
| Windows Resource Protection **found corrupt files but was unable to fix some of them** | Some files remain damaged | Run DISM `/RestoreHealth`, then SFC again. If it persists, see step 6 |
| Windows Resource Protection **could not perform the requested operation** | SFC couldn't run properly | Run from **Safe Mode** or recovery (see [`windows-safe-mode.md`](windows-safe-mode.md)), after checking you are elevated |

### 5. Repeat in the right order if needed
If SFC reported problems it couldn't fix:

1. Run `DISM /Online /Cleanup-Image /RestoreHealth`
2. Restart
3. Run `sfc /scannow` again

Repeating the pair once or twice is reasonable. If the same errors come back each time, something deeper is wrong: stop looping and investigate.

### 6. Use a repair source when DISM cannot download files
In managed environments, or without internet, DISM may fail with errors such as `0x800f081f`, `0x800f0906`, or `0x800f0907` (source files could not be found or downloaded; verify against Microsoft documentation). You can supply a **matching Windows image** as the source.

1. Get official Windows installation media for the **same version, language, and edition** as the computer. Use an approved source only.
2. Mount the ISO (double-click it) or insert the media, and note the drive letter (for example, `E:`).
3. Find the image index that matches the installed edition:

   ```cmd
   DISM /Get-WimInfo /WimFile:E:\sources\install.wim
   ```

4. Run the repair, pointing to that source and preventing it from using Windows Update:

   ```cmd
   DISM /Online /Cleanup-Image /RestoreHealth /Source:WIM:E:\sources\install.wim:1 /LimitAccess
   ```

   Replace `1` with the correct index. Some media use `install.esd` instead of `install.wim`. Use `/Source:ESD:...` in that case.

> **Note:** In environments that block Windows Update through Group Policy or WSUS, DISM may need a policy that allows it to reach an alternative source. This is a central change, so escalate (see [`windows-group-policy-basics.md`](windows-group-policy-basics.md)).

### 7. Offline repair from the recovery environment
If Windows won't start, repairs can be run against the offline installation from the Windows Recovery Environment (see [`windows-startup-repair.md`](windows-startup-repair.md) and [`windows-recovery-environment.md`](windows-recovery-environment.md)). **Drive letters differ in recovery**, so confirm which letter holds Windows first.

```cmd
sfc /scannow /offbootdir=D:\ /offwindir=D:\Windows
DISM /Image:D:\ /Cleanup-Image /RestoreHealth /Source:WIM:E:\sources\install.wim:1 /ScratchDir:D:\
```

Replace the letters as needed. Offline repair results vary, so escalate if it cannot complete.

### 8. Read the logs
Both tools log their work.

| Log | Location |
|---|---|
| **SFC and servicing** | `C:\Windows\Logs\CBS\CBS.log` |
| **DISM** | `C:\Windows\Logs\DISM\dism.log` |

To pull out only the SFC lines into a readable file:

```cmd
findstr /c:"[SR]" %windir%\Logs\CBS\CBS.log > "%userprofile%\Desktop\sfclogs.txt"
```

Logs list which files were found damaged, and whether they were repaired. They can be large, and may contain paths and system details, so share them only through approved channels.

### 9. Clean up the component store (optional, with care)
To see how large the component store is, and whether cleanup is recommended:

```cmd
DISM /Online /Cleanup-Image /AnalyzeComponentStore
```

To remove superseded components:

```cmd
DISM /Online /Cleanup-Image /StartComponentCleanup
```

> **Warning:** Do **not** add `/ResetBase` unless you have a reason and approval. It makes installed updates impossible to uninstall.

This is housekeeping, not a repair. It is rarely the fix for a problem.

---

## Troubleshooting

| Problem | Possible cause | What to do |
|---|---|---|
| "You must be an administrator" or error 5 | Not elevated | Open an elevated window |
| DISM stuck at a percentage | Normal for long phases | Wait. Check disk activity before assuming it hung |
| DISM `0x800f081f` / `0x800f0906` / `0x800f0907` | Repair source files missing, or Windows Update blocked | Use a matching `/Source`, or escalate for policy |
| DISM error 87 | A typing mistake in the command, or an unsupported option | Check spacing, spelling, and options |
| SFC says it could not perform the operation | A pending repair, or Windows is in a bad state | Restart, then try again; use Safe Mode or recovery |
| SFC keeps finding the same files | The component store is damaged, or the disk is failing | Run DISM `/RestoreHealth`, then check disk health |
| Repair completes but the problem remains | The cause is not system files | Look at drivers, applications, profile, hardware, and logs |
| Repair is very slow | Slow or unhealthy disk, or low resources | Check disk health and free space (see [`windows-resource-monitor.md`](windows-resource-monitor.md)) |
| Source media doesn't work | Wrong version, language, edition, or index | Use media that matches the installed build exactly |
| The computer restarts during repair | Power loss, crash, or pending updates | Check power and logs; escalate if it repeats |

---

## Security Considerations

- **If you suspect malware or compromise, don't rely on SFC and DISM.** These tools can repair a file without removing the cause. Preserve evidence and follow your security procedure first.
- **Use official Windows media only** as a DISM source. Unofficial images can contain malware.
- **Don't download "system file fixer" tools.** They are a common way to spread malware. SFC and DISM are built in.
- **Don't disable security tools** to make a repair succeed. Use the approved exception process.
- **Treat log files as sensitive.** They list paths and system details.
- Never record passwords or other secrets in tickets.

---

## When to Escalate

Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- SFC and DISM both fail repeatedly, or report damage they can't repair
- DISM cannot reach a repair source, and policy blocks Windows Update
- Disk errors or a failing drive are suspected (protect data first)
- Many devices show the same corruption (for example, after a bad update)
- Windows can't start, and offline repair doesn't work
- Malware or a security incident is suspected
- The fix needs authority or access you don't have

**Include in the escalation:** device and Windows version and build, the symptom, the exact commands and results (including error codes), relevant log excerpts (sanitized), disk health findings, what you tried, and the impact.

---

## Resolution

The task is complete when the repair finishes cleanly, the original symptom is gone, and what you did is recorded.

| Finding | Typical resolution |
|---|---|
| Damaged files repaired by SFC | Restart and re-test |
| Component store damage | DISM `/RestoreHealth`, then SFC |
| DISM can't find source files | Supply matching media as the source, or fix policy |
| Repairs keep failing | Check the disk, then in-place repair (see [`windows-reset-and-reinstallation.md`](windows-reset-and-reinstallation.md)) |
| No corruption found | Look for other causes |
| Hardware or malware suspected | Escalate |

### Document the change
Record:

- Date, user, device, and Windows version and build
- Symptom, and what prompted the repair
- Each command run, in order, with its result
- Source used, if supplied
- Log findings
- Result and verification
- Escalation details, if any

---

## Verification

- [ ] The symptom and Windows build are recorded
- [ ] The window was elevated
- [ ] DISM was run first, then SFC
- [ ] `sfc /scannow` finishes with no integrity violations, or a clean repair
- [ ] The computer restarted and works normally
- [ ] The original symptom is gone
- [ ] No new errors in Event Viewer (see [`windows-event-viewer.md`](windows-event-viewer.md))
- [ ] Disk health was checked if repairs kept failing
- [ ] Logs were reviewed and handled securely
- [ ] The ticket is updated, and escalation completed if required

```cmd
sfc /verifyonly
```

> **In plain English:** Windows' own files are healthy again, and the problem that started this has gone.

---

## Prevention

- **Keep Windows updated** through managed, tested processes
- **Avoid forced shutdowns,** and use reliable power
- **Monitor disk health and free space**
- **Keep reliable backups and restore points**
- **Use official software only,** and avoid "tweaker" and "optimizer" tools
- **Keep endpoint protection updated**
- **Keep a known-good Windows media source** on hand (through approved processes) for offline repair
- **Document recurring corruption** by model and update to find root causes

---

## Lessons Learned

- **DISM first, then SFC.** SFC depends on the component store DISM repairs.
- **Be patient.** Long pauses at a percentage are normal.
- **Elevation matters.** Most failures at the first step are "not administrator".
- **A repeating failure means a deeper cause.** Don't loop forever. Check the disk.
- **Match the media exactly** when supplying a DISM source.
- **These tools don't fix everything.** Hardware, malware, profiles, and applications are separate problems.
- **Read the logs.** They tell you which files, and whether repair worked.
- **Don't use `/ResetBase` casually.**

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Support: Use the System File Checker tool to repair missing or corrupted system files
- Microsoft Learn: DISM image management command-line options, and repair a Windows image
- Microsoft Learn: Component store (WinSxS) cleanup with DISM
- Microsoft Learn: Windows Update error code reference
- Your organization's change management, endpoint security, and incident response procedures
