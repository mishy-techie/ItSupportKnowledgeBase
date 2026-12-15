# Windows Safe Mode

**Summary:** Safe Mode starts Windows with only the essential drivers and services. It is a diagnostic and repair environment: if a problem disappears in Safe Mode, the cause is probably a driver, startup program, or other add-on software. This guide explains the types of Safe Mode, how to enter and leave it, what to do while you are in it, and the risks.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-startup-repair.md`](windows-startup-repair.md), [`windows-system-restore.md`](windows-system-restore.md), [`windows-services-management.md`](windows-services-management.md), [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** Safe Mode is like starting a car with only the engine and no accessories. If it runs fine that way, the problem is probably one of the accessories (a driver or program), and you can start narrowing it down.

---

## Types of Safe Mode

| Type | What it loads | Use for |
|---|---|---|
| **Safe Mode** (minimal) | Only essential drivers and services, no network | Removing drivers, software, or updates; basic repairs |
| **Safe Mode with Networking** | Same, plus network drivers | Downloading approved drivers or tools, or reaching internal resources |
| **Safe Mode with Command Prompt** | Minimal, with a command prompt instead of the desktop | Advanced repair when the desktop will not load |

Signs you are in Safe Mode: the words "Safe Mode" appear in the screen corners, the screen resolution is low, and some features are missing.

---

## When to Use It

**Good uses**
- Windows crashes or restarts during normal startup (see [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md))
- A new driver, update, or program caused problems
- The display, graphics, or startup behaves badly
- You need to remove or disable a stubborn program, driver, or service
- You need to check whether a problem is caused by third-party software
- You need to run a System Restore (see [`windows-system-restore.md`](windows-system-restore.md))

**Poor uses**
- Normal day-to-day work
- Problems that are clearly network or hardware faults
- Anything that needs security tools or management agents that are not running in Safe Mode

---

## Prerequisites

Before starting, make sure you have:

- **Authorization:** administrator rights and approval on managed devices
- **Backup status:** important data is backed up before any repair
- **Sign-in details:** the user's account must be usable in Safe Mode. A Windows Hello **PIN** may not work in Safe Mode, so you may need the account password through the approved process
- **BitLocker awareness:** on encrypted devices, entering Safe Mode may require the BitLocker recovery key. Retrieve it through your approved process, and never record it in a ticket
- **Information:** what changed before the problem began

---

## Implementation

### 1. Enter Safe Mode (Windows starts and you can sign in)
**Option A: Settings**
1. Open **Settings > System > Recovery**.
2. Next to **Advanced startup**, select **Restart now**.
3. Choose **Troubleshoot > Advanced options > Startup Settings > Restart**.
4. After the restart, press **4** (Safe Mode), **5** (Safe Mode with Networking), or **6** (Safe Mode with Command Prompt).

**Option B: Shift + Restart**
1. On the sign-in screen or Start menu, hold **Shift** and select **Restart**.
2. Continue with **Troubleshoot > Advanced options > Startup Settings > Restart**.

**Option C: System Configuration (msconfig)**
1. Run `msconfig`, open the **Boot** tab, and tick **Safe boot** (choose **Minimal** or **Network**).
2. Restart.

> **Warning:** With `msconfig`, the computer will keep starting in Safe Mode **until you turn the setting off** (see step 4).

### 2. Enter Safe Mode (Windows will not start properly)
1. Windows normally starts the **Windows Recovery Environment (WinRE)** automatically after repeated failed start-ups.
2. If it does not, interrupt the start-up (following your organization's approved method, such as powering off during the logo several times) or boot from Windows installation or recovery media.
3. In WinRE choose **Troubleshoot > Advanced options > Startup Settings > Restart**, then press **4**, **5**, or **6**.

See [`windows-startup-repair.md`](windows-startup-repair.md) if Windows will not start at all.

### 3. Work in Safe Mode
Typical tasks, always documented and authorized:

- **Uninstall a recent update, driver, or program** that started the problem
- **Roll back or reinstall a driver.** Use Device Manager (`devmgmt.msc`) to uninstall or roll back the driver
- **Disable a service or startup item** (see [`windows-services-management.md`](windows-services-management.md))
- **Run System Restore** (`rstrui.exe`)
- **Run SFC and DISM** to repair system files:

  ```cmd
  sfc /scannow
  DISM /Online /Cleanup-Image /RestoreHealth
  ```

- **Run an approved malware scan** (note that many security tools do not run fully in Safe Mode)
- **Check Event Viewer** for errors around the time of the problem

Make **one change at a time** and note it, so you know what made the difference.

### 4. Leave Safe Mode
- **If you entered through Startup Settings:** a normal **restart** returns to normal Windows.
- **If you used `msconfig`:** run `msconfig`, open the **Boot** tab, **untick Safe boot**, click OK, and restart.
- **If you used the command line** (for example, `bcdedit /set {current} safeboot minimal`), reverse it with:

  ```cmd
  bcdedit /deletevalue {current} safeboot
  ```

Then restart and confirm the computer starts normally.

### 5. Interpret the result
| Observation | What it suggests |
|---|---|
| Problem **does not happen** in Safe Mode | A driver, service, startup program, or other add-on is the likely cause |
| Problem **still happens** in Safe Mode | Windows core, hardware, drivers loaded in Safe Mode, or disk problems |
| Safe Mode itself crashes | Hardware, disk, or severe system corruption |
| Cannot reach Safe Mode | Start-up damage; see [`windows-startup-repair.md`](windows-startup-repair.md) |

---

## Troubleshooting

| Problem | Possible cause | What to do |
|---|---|---|
| Computer keeps starting in Safe Mode | Safe boot is still set | Untick **Safe boot** in `msconfig`, or use `bcdedit /deletevalue {current} safeboot` |
| Cannot sign in | PIN or biometric not available in Safe Mode | Use the account password via the approved process |
| Asked for a BitLocker recovery key | Boot configuration changed | Obtain the key through the approved process |
| Safe Mode with Networking has no network | Driver or service not loaded | Try another approach, or use offline tools |
| Cannot find the Startup Settings option | Windows RE not available or disabled | Use recovery media; see [`windows-startup-repair.md`](windows-startup-repair.md) |
| Screen resolution is low | Normal in Safe Mode | Expected until you return to normal mode |
| Security tool or management agent not running | Many do not run in Safe Mode | Scan and manage normally after leaving Safe Mode |
| Safe Mode crashes or restarts | Hardware or disk problem | Protect data and escalate |

---

## Security Considerations

- Many **security and endpoint management tools do not run** in Safe Mode, so a device in Safe Mode is less protected. Keep it offline where possible and do not leave it in Safe Mode.
- Do not use Safe Mode to bypass security controls. Everything done in it should be authorized and documented.
- Be careful with Safe Mode with Networking on a device you suspect is infected.
- Do not disable security services just because you can in Safe Mode.
- Treat unexpected Safe Mode use on managed devices as something to investigate.

---

## When to Escalate

Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- Windows cannot be started even in Safe Mode
- Safe Mode crashes or shows disk errors
- A BitLocker recovery key is unavailable
- The cause of a problem cannot be found, or several devices are affected
- Malware or a security incident is suspected
- Data loss is possible
- The fix needs access beyond your authority

**Include in the escalation:** device and Windows version, symptoms and stop codes, whether it works in Safe Mode, what you changed, and the result.

---

## Resolution

The task is complete when the underlying cause is fixed, Safe Mode is turned off, and the computer starts and runs normally.

### Document the change
Record:

- Date, user, device, and Windows version
- Why Safe Mode was needed and how it was entered
- What you changed (drivers, programs, services, updates)
- Result and verification
- Confirmation that Safe Mode was exited

> **Never** record passwords or BitLocker recovery keys in the ticket.

---

## Verification

- [ ] Backup confirmed before changes
- [ ] Safe Mode entered using an approved method
- [ ] Problem behavior in Safe Mode recorded
- [ ] Changes made one at a time and documented
- [ ] Safe Mode turned off, and computer starts normally
- [ ] Original problem no longer occurs in normal mode
- [ ] Security tools and management agents running again
- [ ] User confirms normal operation
- [ ] Ticket updated

> **In plain English:** the problem is found and fixed, the computer is back in normal mode, and everything works.

---

## Prevention

- **Keep drivers and updates managed and tested** so fewer problems need Safe Mode (see [`windows-update-administration.md`](windows-update-administration.md))
- **Create a restore point before risky changes** (see [`windows-system-restore.md`](windows-system-restore.md))
- **Keep recovery information ready:** recovery media and BitLocker keys, through approved processes
- **Keep Windows Recovery Environment enabled and healthy**
- **Document known-problem drivers and software**
- **Keep backups** of important data

---

## Lessons Learned

- **A problem that disappears in Safe Mode points to add-ons.** That narrows things quickly.
- **Don't forget to turn it off.** Computers left in `msconfig` Safe boot confuse users.
- **Change one thing at a time.** Otherwise you cannot tell what fixed it.
- **PINs may not work.** Know the account password process before you start.
- **Have the BitLocker key available** before entering Safe Mode on encrypted devices.
- **Safe Mode reduces protection.** Keep time in it short and keep the device off risky networks.

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Support: Start your PC in Safe Mode in Windows
- Microsoft Learn: Windows Recovery Environment (Windows RE) and Advanced startup options
- Microsoft Learn: System Configuration (`msconfig`) and `bcdedit`
- Microsoft Learn: BitLocker recovery overview
- Your organization's recovery, security, and incident response procedures
