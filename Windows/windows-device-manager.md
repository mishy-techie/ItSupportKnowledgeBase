# Windows Device Manager

**Summary:** Device Manager is the built-in Windows tool that lists the hardware in a computer (and the virtual devices Windows creates) and the drivers that run them. It is the first place to look when a device does not work, such as a missing Wi-Fi adapter, a USB device that is not recognised, or a display that misbehaves. This guide explains how to read it, how to find and fix driver problems safely, and when a problem is really hardware.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops, PowerShell)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-system-information.md`](windows-system-information.md), [`windows-safe-mode.md`](windows-safe-mode.md), [`windows-event-viewer.md`](windows-event-viewer.md), [`windows-update-administration.md`](windows-update-administration.md), [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md), [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md), [`wi-fi-connectivity.md`](../Runbooks/wi-fi-connectivity.md), [`printer-troubleshooting.md`](../Runbooks/printer-troubleshooting.md), [`laptop-setup-checklist.md`](../Runbooks/laptop-setup-checklist.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** a driver is the translator between Windows and a piece of hardware. Device Manager shows which translators are working. When a device fails, it is often a driver problem, which is much easier and cheaper to fix than a hardware fault.

---

## Reading Device Manager

Open it with `devmgmt.msc`, or right-click the Start button and choose **Device Manager**.

Devices are grouped by type (**Display adapters**, **Network adapters**, **Universal Serial Bus controllers**, and so on). Expand a group to see its devices.

| Sign | What it means |
|---|---|
| **Yellow triangle with an exclamation mark** | Windows detected a problem with the device or its driver |
| **Down-arrow icon** | The device is disabled |
| **"Unknown device"** or **"Other devices"** | Windows found hardware but has no driver for it |
| **Missing group or device** | Not detected, disabled in firmware, or not connected |

**Show hidden devices:** choose **View > Show hidden devices** to see devices that are not currently connected, and some system devices.

### The device's properties
Double-click a device. Useful tabs:

| Tab | What it shows |
|---|---|
| **General** | **Device status**, including the problem description and **error code** |
| **Driver** | Provider, date, version, and buttons to update, roll back, disable, or uninstall |
| **Details** | Technical properties, such as **Hardware IDs** (useful for finding the right driver) |
| **Events** | A history of driver installs and changes for the device |
| **Power Management** | Whether Windows may turn the device off to save power (on some devices) |

---

## Common Error Codes

The **General** tab shows a code with the status message. Common ones (verify against Microsoft documentation for your Windows version):

| Code | Typical meaning | Where to start |
|---|---|---|
| **10** | The device cannot start | Update or reinstall the driver, check the connection |
| **22** | The device is disabled | Enable it |
| **28** | The drivers are not installed | Install the approved driver |
| **31** | The device isn't working properly, because Windows can't load the driver | Reinstall or update the driver |
| **43** | Windows stopped the device because it reported problems | Check the driver, connection, power, and for a hardware fault |
| **52** | Windows cannot verify the driver's digital signature | Use a properly signed, approved driver |

A code points to an area, not an exact cause.

---

## Prerequisites

Before starting, make sure you have:

- **Authorization:** permission to change drivers, especially on managed devices
- **Administrator rights** to install, update, roll back, disable, or uninstall drivers
- **Information:** which device, what the symptom is, when it began, and what changed (a Windows update, driver update, new hardware, or a move to a new dock or port)
- **Approved sources:** your organization's approved driver sources (Windows Update, your management tool, or the manufacturer)
- **Backup status:** confirm important data is backed up before changing storage or system drivers
- **A restore point** for risky driver changes (see [`windows-system-restore.md`](windows-system-restore.md))
- **Device details:** model and Windows version (see [`windows-system-information.md`](windows-system-information.md))

---

## Implementation

### 1. Identify the device and its status
In Device Manager, find the device with the warning, open its **Properties**, and note:

- The **device name** and **class**
- The **error code and message**
- The **driver version and date**

If the device is missing, look under **Other devices**, check **Show hidden devices**, and check that it is enabled in the computer's firmware (BIOS or UEFI).

**PowerShell, to list devices with problems:**
```powershell
Get-PnpDevice -PresentOnly | Where-Object { $_.Status -ne 'OK' } |
  Select-Object FriendlyName, Class, Status, InstanceId

Get-CimInstance Win32_PnPEntity | Where-Object { $_.ConfigManagerErrorCode -ne 0 } |
  Select-Object Name, ConfigManagerErrorCode, DeviceID
```

**List installed drivers:**
```powershell
Get-CimInstance Win32_PnPSignedDriver | Where-Object { $_.DeviceName } |
  Select-Object DeviceName, Manufacturer, DriverVersion, DriverDate |
  Sort-Object DeviceName
```

### 2. Do the simple checks first
- [ ] Restart the computer
- [ ] Reconnect the device, try **another port** or cable, and remove hubs or docks to test
- [ ] Check it is **enabled** (right-click the device and choose **Enable device** if you see it)
- [ ] Check that the **computer's firmware** hasn't disabled the device
- [ ] Check **Windows Update** for optional or recent driver updates (see [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md) if updates fail)
- [ ] Try the device on **another computer** to separate a device fault from a computer problem

### 3. Check what changed
A new problem usually follows a change. Check:

- **Recent Windows or driver updates** (Windows Update history, and the **Events** tab of the device)
- New software, such as security tools or virtual adapters
- Hardware changes (new dock, new memory, a moved cable)
- Power events (sudden shutdowns)

### 4. Roll back a driver (if a recent update broke it)
1. Open the device's **Properties > Driver** tab.
2. Choose **Roll Back Driver**, if it is available. It only exists when Windows kept a previous version.
3. Follow the prompts, and restart.

Get approval first, and report the faulty driver so it can be paused (see [`windows-update-administration.md`](windows-update-administration.md)).

### 5. Update or install the right driver
Use the **approved** source, in this order of preference:

1. Your organization's management or driver deployment tool
2. **Windows Update**
3. The **manufacturer's website** for that exact model and Windows version

To install:
- **Update driver > Search automatically for drivers**, or
- **Update driver > Browse my computer for drivers**, and select the driver you downloaded from the approved source

Use the **Hardware IDs** on the **Details** tab to match the device if its name is unknown.

> **Warning:** Do **not** use "driver updater" programs or download drivers from unofficial websites. They are a common source of malware and unstable drivers.

### 6. Reinstall the device
If updating doesn't help:

1. Right-click the device and choose **Uninstall device**.
2. Only tick **Attempt to remove the driver for this device** if you intend to remove the driver too, and have another copy ready.
3. Restart, or choose **Action > Scan for hardware changes**.
4. Windows will detect the device and reinstall a driver.

### 7. Check power management
For devices that keep disconnecting (Wi-Fi, USB, Bluetooth):

- On the device's **Power Management** tab, check whether **Allow the computer to turn off this device to save power** is ticked
- Change it only if policy allows
- Also check the Windows power plan (see [`slow-computer-troubleshooting.md`](../Runbooks/slow-computer-troubleshooting.md))

### 8. Test in Safe Mode if the computer is unstable
If a driver causes crashes or prevents Windows from starting, use **Safe Mode** to disable, roll back, or uninstall it (see [`windows-safe-mode.md`](windows-safe-mode.md) and [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md)).

### 9. Look for a hardware fault
Suspect hardware when:

- The device fails on another computer too
- The error code returns after a clean driver install
- Errors appear in several devices on the same port, hub, or dock
- Event logs show hardware or disk errors (see [`windows-event-viewer.md`](windows-event-viewer.md))
- The device is physically damaged

Run the manufacturer's diagnostics where available, and escalate for repair or replacement.

### 10. Record the result
Record the device, code, driver version before and after, and what fixed it. This helps build a list of known-good driver versions.

---

## Common Scenarios

| Scenario | Likely cause | What to try |
|---|---|---|
| Wi-Fi or network adapter missing | Driver, disabled adapter, or firmware | Enable it, reinstall the driver, check firmware (see [`wi-fi-connectivity.md`](../Runbooks/wi-fi-connectivity.md)) |
| USB device not recognised | Cable, port, power, or driver | Try another port, cable, or computer |
| Display problems after an update | Graphics driver | Roll back or reinstall the approved driver (Safe Mode if needed) |
| No sound | Audio driver or the wrong output device | Check the device and driver, and the sound settings |
| Printer not detected over USB | Cable, port, or driver | See [`printer-troubleshooting.md`](../Runbooks/printer-troubleshooting.md) |
| Bluetooth won't pair | Driver, radio disabled, or interference | Check the adapter, driver, and power settings |
| Docking station devices fail | Dock driver or firmware | Update the dock's driver and firmware from the manufacturer |
| Blue screen mentioning a driver | Faulty or incompatible driver | See [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md) |
| New computer shows unknown devices | Missing chipset or other drivers | Install the manufacturer's approved drivers (see [`laptop-setup-checklist.md`](../Runbooks/laptop-setup-checklist.md)) |

---

## Security Considerations

- **Drivers run with very high privileges.** A malicious or flawed driver can compromise the whole system. Use only signed drivers from approved sources.
- **Avoid "driver updater" tools** and unofficial downloads.
- **Don't disable security-related devices** (such as the TPM or smart card readers) as a troubleshooting step without approval.
- **Don't turn off driver signature checks** to force an unsigned driver to install.
- **Unexpected new or hidden devices** can be a sign of unwanted software. Report them.
- **Keep firmware and drivers updated** through managed processes. Some older drivers are known to be vulnerable.
- Be careful with devices that can store data (USB drives). Follow your removable media policy.

---

## When to Escalate

Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- The device fails on other computers, suggesting a hardware fault
- A driver update has caused problems on several devices
- Error codes persist after a clean, approved driver install
- A device needs a firmware update or a driver that isn't approved
- The computer crashes or cannot start because of a driver
- Storage or system devices show errors (protect data first)
- A security issue is suspected
- You need access or authority beyond your role

**Include in the escalation:** device and Windows version, the device name, class, and Hardware IDs, error code, driver version and date, what changed beforehand, what you tried, and the impact.

---

## Resolution

The task is complete when the device works normally, the driver is approved and stable, and the change is documented.

| Finding | Typical resolution |
|---|---|
| Device disabled | Enable it |
| Missing driver | Install the approved driver |
| A recent update broke it | Roll back, and report the update |
| Damaged driver | Uninstall the device and reinstall |
| Power management issue | Adjust the setting, if permitted |
| Firmware issue | Update through the approved process |
| Hardware fault | Escalate for repair or replacement |

### Document the change
Record:

- Date, user, device, and Windows version
- Device name, error code, and symptoms
- Driver version and date before and after
- Source of the driver, and the approval
- Actions taken, and the result
- Escalation details, if any

> **Never** record passwords or other secrets in the ticket.

---

## Verification

- [ ] The device and its error code were recorded
- [ ] Simple checks were done first
- [ ] The change that triggered the problem was identified, where possible
- [ ] Only an approved, signed driver was installed
- [ ] Device Manager shows no warning on the device
- [ ] The device works as expected, and survives a restart
- [ ] No new problems with other devices
- [ ] No related errors in Event Viewer
- [ ] The user confirms it works
- [ ] The ticket is updated, and escalation completed if required

```powershell
Get-PnpDevice -PresentOnly | Where-Object { $_.Status -ne 'OK' } | Select-Object FriendlyName, Class, Status
```

> **In plain English:** the hardware is recognised, the right driver is running it, and it keeps working after a restart.

---

## Prevention

- **Manage drivers centrally** and test updates on a pilot group first (see [`windows-update-administration.md`](windows-update-administration.md))
- **Use approved driver sources only**
- **Keep firmware (BIOS/UEFI) and drivers current** through managed processes
- **Create restore points** before driver changes
- **Keep a list of known-good driver versions** per model
- **Standardize hardware models** so fewer driver combinations need support
- **Monitor devices** that frequently show errors
- **Record fixes** so the next case is faster

---

## Lessons Learned

- **The error code tells you where to start,** but not the cause.
- **Check what changed.** A recent update or new hardware explains most problems.
- **Try another port and another computer.** It quickly separates hardware from driver faults.
- **Roll back first** when a driver update causes a fresh problem.
- **Don't use driver updater tools.** They cause more problems than they solve.
- **Hardware IDs identify unknown devices.** They are on the Details tab.
- **Docks and hubs cause many "device" problems.** Test without them.
- **Record driver versions** so you know what works.

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Learn: Device Manager and driver installation in Windows
- Microsoft Support: Device Manager error codes
- Microsoft Learn: `Get-PnpDevice`, `Get-CimInstance Win32_PnPEntity`, and `Win32_PnPSignedDriver`
- Microsoft Learn: `pnputil` and the driver store
- Device manufacturers' driver and firmware documentation
- Your organization's driver, update management, and incident response policies
