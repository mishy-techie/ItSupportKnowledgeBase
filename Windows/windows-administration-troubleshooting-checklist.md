# Windows Administration and Troubleshooting Checklist

**Summary:** A practical, repeatable checklist for approaching any Windows problem or administrative change. It covers how to define the problem, gather evidence, protect data, work from the least to the most disruptive fix, verify the result, and document it. It also acts as a **map**: a table that points each kind of symptom to the right detailed guide.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops, managed or unmanaged)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-administrative-tools.md`](windows-administrative-tools.md), [`windows-computer-management.md`](windows-computer-management.md), [`windows-system-information.md`](windows-system-information.md), [`windows-event-viewer.md`](windows-event-viewer.md), [`windows-recovery-options.md`](windows-recovery-options.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** good troubleshooting is mostly good habits: find out exactly what is wrong, look before you touch, change one thing at a time, and write down what you did. This checklist keeps those habits in front of you, and points to the right guide when you know where the problem is.

---

## How to Use This Checklist

- **For a problem:** work through **Part A**, then use the **symptom map** to open the right guide.
- **For a planned change:** work through **Part B** before you start.
- **For every ticket:** finish with **Part C** (verify, document, escalate).

Steps are in order for a reason. Skipping ahead to fixes before gathering evidence is the most common cause of making things worse.

---

## Prerequisites

Before starting, make sure you have:

- **Authorization:** you are allowed to inspect and change this device
- **Identity of the requester verified,** where the request involves access or accounts
- **Administrator access** through the right, approved account
- **Basic tools:** Task Manager, Event Viewer, Settings, and an elevated PowerShell or Command Prompt
- **Your knowledge base:** these guides and the Runbooks folder

---

## Part A: Troubleshooting Checklist

### 1. Define the problem
- [ ] What exactly is wrong? (the exact words and any error message or code)
- [ ] Who is affected? (one user, one device, a group, everyone)
- [ ] Where? (one location, one network, one application)
- [ ] When did it start, and does it come and go?
- [ ] What is the business impact and urgency?
- [ ] Has it ever worked? What is different now?

**Scope decides everything.** One device points to local causes. Many devices point to a shared cause: network, server, update, or policy. Widespread problems should be treated as incidents (see [`incident-escalation.md`](../Runbooks/incident-escalation.md)).

### 2. Identify the device
- [ ] Device name, model, serial number
- [ ] Windows edition, version, and build
- [ ] Domain, Entra, or workgroup, and how it is managed
- [ ] Last restart, free disk space, and key hardware

See [`windows-system-information.md`](windows-system-information.md).

### 3. Check what changed
Most problems follow a change. Ask and check:

- [ ] Windows or driver updates
- [ ] New software, extensions, or security tools
- [ ] New hardware, dock, or peripherals
- [ ] Password changes
- [ ] Policy, network, or location changes
- [ ] Power loss or forced shutdown

### 4. Protect data first
- [ ] Is the user's data backed up or synced?
- [ ] Could the next step lose data? If so, protect it first
- [ ] Is a restore point available? (see [`windows-system-restore.md`](windows-system-restore.md))
- [ ] BitLocker recovery key available through the approved process?

### 5. Check the basics
- [ ] Restart (a proper restart, not only shut down)
- [ ] Power, cables, and connections
- [ ] Free disk space
- [ ] Date, time, and time zone
- [ ] Network and internet connection
- [ ] Account status (locked, expired, disabled)
- [ ] Is it really a Windows problem, or an application or service problem?

### 6. Read the evidence
- [ ] **Event Viewer** around the time of the problem ([`windows-event-viewer.md`](windows-event-viewer.md))
- [ ] **Reliability Monitor** (`perfmon /rel`) for a timeline of failures
- [ ] **Task Manager and Resource Monitor** for CPU, memory, disk, and network ([`windows-resource-monitor.md`](windows-resource-monitor.md))
- [ ] **Services** and **Device Manager** for stopped services or device errors ([`windows-services-management.md`](windows-services-management.md), [`windows-device-manager.md`](windows-device-manager.md))
- [ ] **Windows Update history** ([`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md))

### 7. Isolate the cause
Narrow it down by changing **one variable at a time**:

- [ ] Another **user** on the same device (profile problem?)
- [ ] Another **device** with the same user (device problem?)
- [ ] Another **network** (network problem?)
- [ ] **Safe Mode** (driver or software problem?) ([`windows-safe-mode.md`](windows-safe-mode.md))
- [ ] Another **application** doing the same thing (application problem?)

### 8. Choose the least disruptive fix
Work from gentle to drastic:

| Order | Approach |
|---|---|
| 1 | Restart, reconnect, retry |
| 2 | Fix a setting, service, driver, or stale credential |
| 3 | Remove or roll back the recent change (update, driver, software) |
| 4 | Repair system files (`sfc /scannow`, `DISM`) |
| 5 | System Restore |
| 6 | In-place repair |
| 7 | Reset or reinstall (last resort) |

See [`windows-recovery-options.md`](windows-recovery-options.md) and [`windows-reset-and-reinstallation.md`](windows-reset-and-reinstallation.md).

### 9. Apply the fix
- [ ] Follow Part B before any change
- [ ] Change **one thing at a time**
- [ ] Record what you changed and the result of each change
- [ ] Stop and escalate if you reach the limit of your authority or confidence

---

## Part B: Before Any Administrative Change

- [ ] **Authorized:** approval recorded (change process, ticket, or manager)
- [ ] **Reason and source:** you know why, and the guidance comes from a trusted source
- [ ] **Scope understood:** one device, or many? One user, or everyone?
- [ ] **Management checked:** is the setting controlled by Group Policy or Intune? (see [`windows-group-policy-basics.md`](windows-group-policy-basics.md))
- [ ] **Original value recorded**
- [ ] **Backup made:** exported setting, restore point, or full backup
- [ ] **Tested first** in a lab or on a pilot device, where possible
- [ ] **Rollback plan:** you know exactly how to undo it
- [ ] **A working administrator path** remains, so you can't lock yourself or others out
- [ ] **Users told** if the change affects them
- [ ] **One change at a time**, with the time and result noted

Registry edits need extra care: see [`windows-registry-basics.md`](windows-registry-basics.md).

---

## Part C: After the Fix

### Verify
- [ ] The original symptom is gone
- [ ] It survives a **restart** and a **sign-out and sign-in**
- [ ] Related functions still work (sign-in, network, printing, key applications)
- [ ] No new errors in Event Viewer
- [ ] Security tools and management agents are running
- [ ] The user confirms it is fixed

### Document
- [ ] Symptom, scope, and timeline
- [ ] Device details
- [ ] Evidence found (events, error codes, screenshots, sanitized)
- [ ] What you tried, in order, with results
- [ ] The final fix and who approved it
- [ ] How to undo it
- [ ] Anything left to do

### Escalate when
- [ ] Many users or devices are affected
- [ ] A security incident is suspected
- [ ] Data may be lost
- [ ] Hardware failure is suspected
- [ ] A critical business service is affected
- [ ] The fix needs authority or access you don't have
- [ ] You have used up reasonable troubleshooting

Use [`incident-escalation.md`](../Runbooks/incident-escalation.md).

### Ticket note template
```text
Problem:        [Exact symptom and error]
Scope:          [Who/what is affected]
Started:        [Date/time and what changed]
Device:         [Name, model, Windows version/build]
Evidence:       [Events, codes, findings]
Steps taken:    [In order, with results]
Fix:            [What worked, approved by]
Rollback:       [How to undo]
Verified:       [How and by whom]
Follow-up:      [Anything remaining]
```

---

## Symptom Map

| Symptom | Start here |
|---|---|
| Computer slow or freezing | [`slow-computer-troubleshooting.md`](../Runbooks/slow-computer-troubleshooting.md), [`windows-resource-monitor.md`](windows-resource-monitor.md), [`windows-process-management.md`](windows-process-management.md) |
| Blue screen or random restarts | [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md), [`windows-safe-mode.md`](windows-safe-mode.md) |
| Won't start, boot errors, repair loops | [`windows-startup-repair.md`](windows-startup-repair.md), [`windows-recovery-environment.md`](windows-recovery-environment.md) |
| Updates failing or stuck | [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md) |
| Planning or managing updates | [`windows-update-administration.md`](windows-update-administration.md) |
| Need to undo a recent change | [`windows-system-restore.md`](windows-system-restore.md), [`windows-system-restore-troubleshooting.md`](windows-system-restore-troubleshooting.md) |
| Don't know which recovery option to use | [`windows-recovery-options.md`](windows-recovery-options.md) |
| Windows badly damaged, or device being reassigned | [`windows-reset-and-reinstallation.md`](windows-reset-and-reinstallation.md) |
| Temporary profile, missing desktop, can't load profile | [`windows-profile-corruption.md`](windows-profile-corruption.md) |
| Repeated password prompts or lockouts | [`windows-credential-manager.md`](windows-credential-manager.md), [`account-lockout.md`](../Runbooks/account-lockout.md) |
| Forgotten password | [`password-reset.md`](../Runbooks/password-reset.md) |
| A device or driver isn't working | [`windows-device-manager.md`](windows-device-manager.md) |
| A service won't start or keeps stopping | [`windows-services-management.md`](windows-services-management.md) |
| Scheduled job didn't run | [`windows-task-scheduler.md`](windows-task-scheduler.md) |
| A setting keeps reverting, or policy isn't applying | [`windows-group-policy-basics.md`](windows-group-policy-basics.md), [`windows-local-security-policy.md`](windows-local-security-policy.md) |
| "Command not recognized" or wrong program version | [`windows-environment-variables.md`](windows-environment-variables.md) |
| Wrong app opens a file | [`windows-file-associations.md`](windows-file-associations.md) |
| Website goes to the wrong place | [`windows-hosts-file.md`](windows-hosts-file.md), [`wi-fi-connectivity.md`](../Runbooks/wi-fi-connectivity.md) |
| Need to read logs | [`windows-event-viewer.md`](windows-event-viewer.md) |
| Need device details | [`windows-system-information.md`](windows-system-information.md) |
| Need to change the registry | [`windows-registry-basics.md`](windows-registry-basics.md) |
| Wi-Fi, VPN, or printer problems | [`wi-fi-connectivity.md`](../Runbooks/wi-fi-connectivity.md), [`vpn-troubleshooting.md`](../Runbooks/vpn-troubleshooting.md), [`printer-troubleshooting.md`](../Runbooks/printer-troubleshooting.md) |
| Setting up or handing over a computer | [`laptop-setup-checklist.md`](../Runbooks/laptop-setup-checklist.md), [`new-employee-onboarding.md`](../Runbooks/new-employee-onboarding.md), [`employee-offboarding.md`](../Runbooks/employee-offboarding.md) |

---

## Resolution

A ticket is resolved when the problem is fixed and verified, the user agrees, the documentation is complete, and nothing critical is left unassigned.

---

## Verification

- [ ] The problem was clearly defined, with its scope
- [ ] Evidence was gathered before fixes were applied
- [ ] Data was protected before risky steps
- [ ] The least disruptive suitable fix was used
- [ ] Changes were authorized and made one at a time
- [ ] The result was verified after a restart
- [ ] The user confirmed the fix
- [ ] Documentation and rollback notes are complete
- [ ] Escalation was used when needed

> **In plain English:** you understood the problem, fixed it carefully, proved it was fixed, and left a clear record.

---

## Prevention

- **Standardize builds and updates** so fewer surprises occur
- **Keep backups and restore points** so mistakes are recoverable
- **Use change control** for every administrative change
- **Monitor** devices, logs, and disk space so problems are found early
- **Keep this knowledge base current,** and add what you learn from each ticket
- **Practise in a lab** so procedures are familiar before an emergency
- **Train** people to describe problems clearly and report early

---

## Lessons Learned

- **Define before you fix.** A precise description saves hours.
- **Scope first.** One device or many changes the whole approach.
- **Ask what changed.** It is the most productive question in support.
- **Protect data before anything risky.**
- **One change at a time.** Otherwise you never know what worked.
- **Gentle before drastic.** Resets are for last.
- **Write it down.** The next person, and your future self, will thank you.
- **Escalating is part of the job.**

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Learn: Windows troubleshooting and administration documentation
- Microsoft Learn: Windows release health and known issues
- ITIL guidance on incident, problem, and change management
- Your organization's change management, service desk, and incident response procedures
