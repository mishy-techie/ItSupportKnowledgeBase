# Windows Services Management

**Summary:** Windows services are background programs that run without a user signed in, such as Windows Update, printing, networking, and security. This guide explains what services are, how to view and manage them safely, how to troubleshoot services that will not start or keep stopping, and the security points to watch.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops, PowerShell, local and domain accounts)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-task-scheduler.md`](windows-task-scheduler.md), [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md), [`windows-safe-mode.md`](windows-safe-mode.md), [`account-lockout.md`](../Runbooks/account-lockout.md), [`printer-troubleshooting.md`](../Runbooks/printer-troubleshooting.md), [`slow-computer-troubleshooting.md`](../Runbooks/slow-computer-troubleshooting.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** services are the behind-the-scenes workers of Windows. Most "something stopped working" problems come down to a worker that is stopped, disabled, or unable to log in. Managing them well means knowing what each does before you touch it.

---

## Key Concepts

### Startup types
| Startup type | Meaning |
|---|---|
| **Automatic** | Starts when Windows starts |
| **Automatic (Delayed Start)** | Starts shortly after start-up to speed up boot |
| **Manual** | Starts only when needed, by a user, program, or another service |
| **Manual (Trigger Start)** | Starts when a specific event occurs |
| **Disabled** | Cannot be started until the setting is changed |

### Status
A service is **Running**, **Stopped**, or in a transition state such as **Starting** or **Stopping**.

### Log on as
Every service runs under an account:

| Account | Notes |
|---|---|
| **Local System** | Very high privileges on the computer. Use only when needed |
| **Local Service / Network Service** | Limited privileges, safer for many services |
| **A dedicated service account** | Used when network or domain access is needed. Use least privilege |
| **A person's personal account** | **Avoid.** A password change breaks the service and can lock the account |

### Dependencies
Some services need others to run first. If a required service is stopped or disabled, the dependent service will fail to start.

---

## Prerequisites

Before starting, make sure you have:

- **Authorization:** administrator rights, and approval for changes on managed devices
- **Knowledge:** what the service does and what depends on it. Do not guess
- **A record of the current state:** note the original status and startup type **before** you change anything
- **Awareness of policy:** services on managed devices may be controlled by Group Policy or management tools
- **A rollback plan:** know how to reverse the change

> **Note:** Do not stop or disable a service you do not understand. Some services are critical to Windows or security.

---

## Implementation

### 1. View services
**Graphical:** run `services.msc`.

**PowerShell:**
```powershell
Get-Service | Sort-Object Status, DisplayName
Get-Service -Name Spooler
Get-Service | Where-Object { $_.Status -eq 'Stopped' -and $_.StartType -eq 'Automatic' }
```

The last command finds **automatic services that are stopped**, which is a good first check when something has stopped working.

### 2. View details: account, path, and dependencies
```powershell
Get-CimInstance Win32_Service -Filter "Name='Spooler'" | Select-Object Name, DisplayName, State, StartMode, StartName, PathName

Get-Service -Name Spooler -RequiredServices
Get-Service -Name Spooler -DependentServices
```

Command-line alternative:

```cmd
sc.exe qc Spooler
sc.exe query Spooler
```

### 3. Start, stop, and restart a service
```powershell
Start-Service -Name Spooler
Stop-Service -Name Spooler
Restart-Service -Name Spooler
```

- Stopping a service can also stop services that depend on it.
- Check what depends on a service before stopping it.
- Warn users first if stopping the service affects them (for example, printing).

### 4. Change the startup type (if authorized)
```powershell
Set-Service -Name <ServiceName> -StartupType Manual
```

Valid values include `Automatic`, `Manual`, and `Disabled`. Record the **original** value first.

> **Warning:** Disabling services to "speed up" or "harden" a computer without understanding them often causes more problems than it solves. Follow your organization's standards.

### 5. Check the account a service runs as
If a service fails with a logon error, check the account in `services.msc` on the **Log On** tab, or with:

```powershell
Get-CimInstance Win32_Service | Where-Object { $_.StartName -notmatch 'LocalSystem|LocalService|NetworkService' } | Select-Object Name, StartName, State
```

This lists services that run under a named account, which is where password and lockout problems come from.

### 6. Configure recovery actions (if appropriate)
In `services.msc` on the **Recovery** tab, a service can be set to restart automatically after a failure. This helps non-critical services recover from temporary problems, but it can also hide a repeating fault, so keep checking the cause.

### 7. Review service events
Service problems are recorded in the **System** log with the source **Service Control Manager**.

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Service Control Manager'} -MaxEvents 20 |
  Select-Object TimeCreated, Id, Message
```

Useful event IDs (verify against Microsoft documentation):

| Event ID | Meaning |
|---|---|
| `7000` | A service failed to start |
| `7001` | A service failed because a dependency failed |
| `7009` | Timeout waiting for the service to connect |
| `7011` | Timeout waiting for a transaction response |
| `7023` / `7024` | Service terminated with an error |
| `7031` / `7034` | Service terminated unexpectedly |
| `7045` | **A new service was installed** (worth reviewing for security) |

---

## Troubleshooting

### A service will not start
Check in this order:

1. **Is it disabled?** Error 1058 often means so. Set the startup type to Manual or Automatic if authorized.
2. **Dependencies:** are the required services running? Error 1068 means a dependency failed.
3. **Logon account:** has the password changed, or is the account locked or removed? Error 1069 means a logon failure. See [`account-lockout.md`](../Runbooks/account-lockout.md).
4. **Permissions:** does the account have the rights it needs on files, folders, and resources? Error 5 is access denied.
5. **Timeout:** error 1053 means the service did not respond in time. Check for resource problems, a damaged install, or a slow dependency.
6. **Files and installation:** is the program file present and unchanged? Is the path correct?
7. **Event Viewer:** read the details (Event IDs above) for the real cause.
8. **System files:** run `sfc /scannow` and `DISM /Online /Cleanup-Image /RestoreHealth` for Windows components.

### A service keeps stopping or crashing
1. Check event details for the time of each failure.
2. Check recent updates, driver, or software changes.
3. Look for resource problems (see [`slow-computer-troubleshooting.md`](../Runbooks/slow-computer-troubleshooting.md)).
4. Check for conflicts with security software.
5. Check the application's own logs.
6. Update or repair the application, or escalate to the application owner.

### A service is stuck on "Starting" or "Stopping"
1. Wait a short time first. Some services need time.
2. Find the process ID and see what it is doing:

   ```cmd
   sc.exe queryex <ServiceName>
   ```

3. As a **last resort** and only if authorized, end the process by its ID:

   ```cmd
   taskkill /PID <process-ID> /F
   ```

4. Start the service again and check why it hung.

> **Warning:** Forcibly ending a process can cause data loss or corruption. Use it carefully, and not on critical Windows services.

### A service uses too much CPU or memory
Identify the service's process in Task Manager (Details tab, or the Services tab), review its logs, check for updates, and consider restarting it. Repeated problems should go to the application owner. See [`slow-computer-troubleshooting.md`](../Runbooks/slow-computer-troubleshooting.md).

### A service account keeps locking
A service using an old password can lock the account repeatedly. Update the service's password through the approved process, or move it to a dedicated service account. See [`account-lockout.md`](../Runbooks/account-lockout.md) and [`windows-task-scheduler.md`](windows-task-scheduler.md).

### Common services and what they affect
| Service | Affects |
|---|---|
| **Windows Update** (`wuauserv`), **BITS**, **Cryptographic Services** | Updates (see [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md)) |
| **Print Spooler** (`Spooler`) | Printing (see [`printer-troubleshooting.md`](../Runbooks/printer-troubleshooting.md)) |
| **Volume Shadow Copy** (`VSS`) | System Restore and backups (see [`windows-system-restore-troubleshooting.md`](windows-system-restore-troubleshooting.md)) |
| **Windows Event Log** (`EventLog`) | Event recording. Do not disable |
| **DHCP Client, DNS Client** | Network addressing and name lookup |
| **Windows Defender services** | Security protection. Do not disable without approval |

---

## Security Considerations

- **Review services regularly.** Attackers install services to run code and stay on a system. Unknown or recently added services deserve a look.
- **Watch for new services:** System log Event ID `7045` records service installation.
- **Check the service path.** Services with a path containing spaces and **no quotation marks** can sometimes be abused. Report unquoted paths to the security or endpoint team.
- **Protect service files.** If ordinary users can change a service's program file or folder, they can run their own code with the service's privileges.
- **Use least privilege.** Avoid Local System where a lower-privileged account works.
- **Never store passwords in scripts** that configure services.
- **Don't disable security services** (antivirus, firewall, logging) as a troubleshooting shortcut.
- **Treat unknown services as potential incidents.** Do not delete them straight away. Preserve the details and follow your security procedure.

---

## When to Escalate

Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- A critical service cannot start or keeps failing
- Several devices have the same service problem
- You find an unknown or suspicious service
- A service needs changes to permissions, policy, or the account that you cannot make
- System file repair does not fix a Windows service
- A security service is stopped or disabled without explanation
- The service belongs to an application you don't own

**Include in the escalation:** device, service name and display name, status and startup type, account used, error codes and event IDs with times, recent changes, what you tried, and the impact.

---

## Resolution

The task is complete when the service runs in the intended state, dependent functions work, and any change is documented.

| Finding | Typical resolution |
|---|---|
| Service stopped but should run | Start it, and find out why it stopped |
| Service disabled by mistake | Restore its startup type (if authorized) |
| Dependency stopped | Fix the dependency first |
| Wrong or expired password | Update through the approved process |
| Application fault | Update, repair, or escalate to the application owner |
| Damaged Windows files | SFC and DISM |
| Unknown service | Escalate to security |

### Document the change
Record:

- Date, user, device, and Windows version
- Service name, original status and startup type, and the change made
- Reason for the change and approval
- Errors and event IDs
- Result and verification

> **Never** record passwords or other secrets in the ticket.

---

## Verification

- [ ] Service identified correctly and its purpose understood
- [ ] Dependencies checked
- [ ] Original state recorded before changes
- [ ] Change authorized and documented
- [ ] Service status and startup type are as intended
- [ ] No new Service Control Manager errors
- [ ] The affected function or application works
- [ ] Service survives a restart
- [ ] No unexpected services or accounts found
- [ ] User confirms normal operation
- [ ] Ticket updated, and escalation completed if required

```powershell
Get-Service -Name Spooler | Select-Object Name, Status, StartType
```

> **In plain English:** the right services are running as the right accounts, the function that depended on them works, and we know what we changed.

---

## Prevention

- **Document important services** and what depends on them
- **Use dedicated service accounts** with least privilege and protected passwords
- **Monitor critical services** and alert when they stop
- **Review services periodically,** including new and unusual ones
- **Protect service files and folders** with appropriate permissions
- **Control changes** with change management, and record original settings
- **Avoid disabling services as a performance trick**
- **Keep software and Windows updated** (see [`windows-update-administration.md`](windows-update-administration.md))

---

## Lessons Learned

- **Understand it before you stop it.** Dependencies can take down more than you expect.
- **Record the original setting.** You'll need it to undo a change.
- **Check "automatic but stopped" services first.** It finds many hidden causes.
- **Logon failures are common.** A changed password often explains a service that won't start.
- **Read Service Control Manager events.** They state the reason.
- **Don't use personal accounts for services.** They break and lock accounts.
- **Services are also a security surface.** New or odd services need attention.
- **A restart option can hide a problem.** Fix the cause, not just the symptom.

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Learn: Windows services overview and Service Control Manager
- Microsoft Learn: `Get-Service`, `Start-Service`, `Stop-Service`, `Restart-Service`, and `Set-Service`
- Microsoft Learn: `sc.exe` command reference
- Microsoft Learn: Service Control Manager events and system error codes
- Microsoft Learn: Managed service accounts and service account best practices
- Your organization's service account, change management, and incident response policies
