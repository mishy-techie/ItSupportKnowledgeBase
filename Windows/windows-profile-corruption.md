# Windows User Profile Corruption

**Summary:** A Windows user profile holds a person's desktop, documents, settings, and application data. When it becomes damaged, the user may be signed in with a "temporary profile", see an empty desktop, be unable to sign in at all, or have apps and the Start menu misbehave. This guide explains how to confirm a profile problem, protect the user's data, repair or rebuild the profile safely, and prevent a repeat.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops, local, domain, and cloud (Microsoft Entra) accounts)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-registry-basics.md`](windows-registry-basics.md), [`windows-safe-mode.md`](windows-safe-mode.md), [`windows-system-restore.md`](windows-system-restore.md), [`windows-reset-and-reinstallation.md`](windows-reset-and-reinstallation.md), [`windows-system-information.md`](windows-system-information.md), [`account-lockout.md`](../Runbooks/account-lockout.md), [`password-reset.md`](../Runbooks/password-reset.md), [`slow-computer-troubleshooting.md`](../Runbooks/slow-computer-troubleshooting.md), [`employee-offboarding.md`](../Runbooks/employee-offboarding.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** a profile is like a person's personal office inside the computer: their desk, drawers, and settings. If the office is damaged, the person's *belongings* are usually still there, just hard to reach. The job is to rescue the belongings first, then rebuild the office.

---

## Profile or Account Problem?

Make sure the problem really is the profile. Different problems look similar.

| What the user sees | Likely cause | Where to go |
|---|---|---|
| "Incorrect password" or "account locked" | Credentials or lockout | [`password-reset.md`](../Runbooks/password-reset.md), [`account-lockout.md`](../Runbooks/account-lockout.md) |
| Signs in, but desktop is empty, with a "temporary profile" message | **Profile problem** | This guide |
| "The User Profile Service failed the sign-in" | **Profile problem** | This guide |
| Signs in but is very slow | Profile size, scripts, redirection, or resources | [`slow-computer-troubleshooting.md`](../Runbooks/slow-computer-troubleshooting.md), then this guide |
| One app misbehaves but everything else is fine | App-level data or settings | The application's own repair options |
| No one can sign in on the computer | Wider authentication or system problem | Escalate |

---

## Key Concepts

- **Profile folder:** each user's data is stored in `C:\Users\<username>`.
- **`NTUSER.DAT`:** a hidden file in the profile that holds the user's registry settings. Damage here is a common cause of profile failures.
- **Profile registry entries:** Windows tracks each profile under `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList`, with one key per user, named by the user's **SID** (a unique security ID).
- **Temporary profile:** when Windows cannot load the real profile, it may create a temporary one (often in `C:\Users\TEMP`). **Anything saved there is deleted at sign-out.**
- **Local, roaming, and redirected data:** some environments store parts of the profile on a server (roaming profiles or folder redirection) or in the cloud (such as OneDrive Known Folder Move). Server-side problems need different handling.

---

## Symptoms

A user may report:

- "We can't sign in to your account" or "You've been signed in with a temporary profile"
- "The User Profile Service failed the sign-in. User profile cannot be loaded"
- Desktop, files, and settings are missing, or look like a brand-new account
- Black screen, endless spinner, or immediate sign-out after signing in
- Start menu, search, or taskbar does not work, but only for this user
- The problem follows the user on one computer, but other users there are fine
- Apps lose settings every time the user signs in
- The problem began after a crash, power loss, forced shutdown, full disk, or update

---

## Prerequisites

Before starting, make sure you have:

- **Authorization:** approval to access the profile, and the user's agreement to handle their data
- **Administrator access** through a different account (not the damaged profile)
- **Information:** account type (local, domain, or Entra), whether roaming profiles, folder redirection, or OneDrive backup are used, when it began, and what happened just before
- **A safe place for backup copies,** such as approved external or network storage with enough space
- **Awareness of privacy:** user profiles contain personal and business data. Copy only what is needed, and do not browse private files
- **BitLocker awareness:** have the recovery key available through the approved process in case boot or Safe Mode steps ask for it. Never record it in a ticket

> **Warning:** Do **not** delete a profile until its data is backed up and the backup is checked.

---

## Implementation

### 1. Record the symptoms and scope
Note the exact message, the user and computer, and whether other users on the same computer are affected. If several users are affected, treat it as a possible wider problem and see **When to Escalate**.

### 2. Do the basic checks
- [ ] Restart the computer and try again
- [ ] Check free disk space (profiles fail to load or save when the disk is full):

  ```powershell
  Get-PSDrive C | Select-Object @{n='FreeGB';e={[math]::Round($_.Free/1GB,1)}}
  ```

- [ ] Check the user is signing in to the correct computer and account
- [ ] Check the network connection if roaming profiles, folder redirection, or cloud sync are used
- [ ] Ask whether the problem started after an unexpected shutdown, update, or software install

### 3. Sign in with another administrator account
Use a different authorized administrator account for the investigation. If a **temporary profile** is in use, make sure the user knows not to save work in it, because it will be lost.

### 4. Check Event Viewer
Open **Event Viewer > Windows Logs > Application** and look for events from **User Profile Service**, around the time of the failure.

```powershell
Get-WinEvent -FilterHashtable @{LogName='Application'; ProviderName='Microsoft-Windows-User Profiles Service'} -MaxEvents 20 |
  Select-Object TimeCreated, Id, Message
```

Common events (verify against Microsoft documentation):

| Event ID | Typical meaning |
|---|---|
| `1511` | Windows cannot find the local profile and is signing the user in with a temporary profile |
| `1515` | Windows has backed up the profile and will try to use the backup next time |
| `1530` | Windows detected that registry files are still in use by another application, such as security software |

Also note any related disk or file system errors in the **System** log.

### 5. Find the user's profile and SID
Get the user's SID, and list the profiles on the computer:

```powershell
Get-CimInstance Win32_UserProfile |
  Select-Object LocalPath, SID, Loaded, LastUseTime |
  Sort-Object LastUseTime -Descending
```

If the user can sign in at all, `whoami /user` shows their SID. Note the profile folder and SID for the affected user.

### 6. Check the profile registry entries (advanced)
Open the profile list in Registry Editor, looking at the key for the user's SID:

```powershell
Get-ChildItem 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList' |
  ForEach-Object { Get-ItemProperty $_.PSPath | Select-Object PSChildName, ProfileImagePath, State }
```

A common sign of damage is **two keys with the same SID, one ending in `.bak`**. This often means Windows tried to protect the profile after a failed load.

> **Warning:** Do not edit these entries without reading [`windows-registry-basics.md`](windows-registry-basics.md). Export the key first, make one change at a time, and record the original values. If you are not confident, escalate. Wrong changes can make the account unusable.

### 7. Test with a different profile
To find out whether the problem is the profile or the computer or account:

1. Use an approved method to sign in with a **different user** on the same computer, or create a **temporary test account** (delete it afterward).
2. If the other user works normally, the problem is probably the affected user's profile.
3. If the other user has the same problem, investigate the computer (see [`windows-system-information.md`](windows-system-information.md), [`windows-safe-mode.md`](windows-safe-mode.md)) or a wider cause.

### 8. Check for interfering software and system health
- Security or backup software holding `NTUSER.DAT` open can cause event `1530`. Check with your endpoint team. Do not turn off protection permanently
- Run system file repair if Windows looks unstable:

  ```cmd
  sfc /scannow
  DISM /Online /Cleanup-Image /RestoreHealth
  ```

- Check the disk for errors (see [`blue-screen-of-death-bsod.md`](../Runbooks/blue-screen-of-death-bsod.md)). If the disk is unhealthy, **protect the data first** and escalate

### 9. Back up the user's data
Do this **before** any repair that changes or deletes the profile.

1. Locate the profile folder (for example, `C:\Users\jdoe`).
2. Ask the user which data matters. Typical folders: Desktop, Documents, Downloads, Pictures, Videos, Music, and browser bookmarks or exports.
3. Check whether data is already protected in OneDrive or on a redirected server location.
4. Copy the data to approved storage, preserving timestamps:

   ```cmd
   robocopy "C:\Users\jdoe\Documents" "E:\Backup\jdoe\Documents" /E /COPY:DAT /XJ /R:1 /W:1 /LOG:E:\Backup\jdoe_documents.log
   ```

   Repeat for each folder. `/XJ` skips junction points, which prevents endless copy loops in profiles. Replace `E:` with the backup location.
5. Check that the copied data opens correctly and the file counts look right.

> **Important:** Do not copy `NTUSER.DAT` or the whole `AppData` folder back into the new profile. They may carry the corruption with them.

### 10. Choose the repair route

| Situation | Route |
|---|---|
| Profile registry entry shows a `.bak` pair and is otherwise intact | Careful registry correction (authorized, backed up, step 11) |
| Profile is damaged, or the fix above does not work | **Rebuild the profile** (step 12): the most reliable fix |
| Roaming profile or folder redirection problem | Escalate to the server or identity team |
| Many users, or new users also affected | Escalate: possible default profile, policy, or server issue |
| Only one app misbehaves | Repair that app's own data, not the Windows profile |

### 11. Correct a `.bak` profile entry (advanced, only if authorized)
1. Make sure the data backup in step 9 is complete.
2. Export the `ProfileList` key to a `.reg` file.
3. In the `ProfileList` key, identify the pair for the user's SID: the original key and the `.bak` key.
4. Follow your organization's approved procedure, or Microsoft's guidance, to correct the entries, which typically involves renaming the keys so that the correct key has the proper profile path and **State** value.
5. Restart and test the sign-in.

If the profile still fails, use step 12. Record every change you made.

### 12. Rebuild the profile (most reliable)
This creates a clean new profile and brings the user's data across.

1. Confirm the backup is complete and checked (step 9).
2. Sign in as a different administrator.
3. **Remove the old profile** in a supported way, for example:
   - **System Properties > Advanced > User Profiles > Settings**, select the profile, and click **Delete**, or
   - With PowerShell:

     ```powershell
     Get-CimInstance Win32_UserProfile -Filter "SID='<user-SID>'" | Remove-CimInstance
     ```

     Use the correct SID. Confirm it twice before running.

   > **Warning:** Removing a profile deletes its folder and registry entry. It is permanent. Do not run this unless the backup is verified.

4. Restart the computer.
5. Have the **user sign in**. Windows builds a fresh profile from the default profile.
6. Copy the backed-up **data** (Documents, Desktop, Pictures, etc.) into the new profile.
7. Reconnect what the profile held: mail profile (Outlook), browser sign-in and sync, printers, mapped drives, OneDrive sync, application sign-ins, and wallpaper or personal settings.
8. Do not restore old application settings wholesale. Let the user re-enter them, or restore only specific, known-good items.

For Microsoft Entra or other cloud-managed users, the user may regain much of their settings and files automatically from OneDrive or the cloud after signing in.

### 13. Check that the problem is fixed
Have the user sign in, sign out, and sign in again, and restart the computer, to confirm the new profile persists. Check that their files, applications, and email work (see **Verification**).

### 14. Remove temporary access
Delete any temporary test accounts, remove temporary admin rights, and securely remove or hand over any backup copies once the user confirms their data is complete and the retention period has passed (follow your policy).

---

## Troubleshooting

| Problem | Possible cause | What to do |
|---|---|---|
| New profile also fails | Default profile, policy, disk, or system problem | Check disk space and system files; escalate (default profile or policy) |
| Signs in with a temporary profile every time | Profile registry or permissions problem | Review the `ProfileList` entries; escalate or rebuild |
| Event `1530` is repeated | Software holding profile files open | Check security and backup software with the endpoint team |
| Profile loads slowly | Very large profile, redirection, or network latency | Check profile size, cloud sync, and network (see [`slow-computer-troubleshooting.md`](../Runbooks/slow-computer-troubleshooting.md)) |
| Data copy is very slow or loops | Junction points, large files, or a failing disk | Use `robocopy` with `/XJ`; check disk health |
| Some files cannot be copied | Permissions, in use, or damaged files | Check permissions; try again from another administrator account; escalate if still blocked |
| Apps lose settings after rebuild | Settings were not stored in the new profile | Re-enter or restore specific settings carefully |
| Roaming profile problems | Server, share, or sync issue | Escalate to the server team |
| User cannot find files after rebuild | Data not copied back, or the wrong folder | Check the backup and where files were placed |

---

## Security Considerations

- A profile can contain **personal and sensitive business data**, including saved passwords, browser data, tokens, and email. Handle it with care, and do not browse personal files.
- Copy only what is needed, and store backups only in **approved locations** with proper access control.
- Do not copy another user's profile to a different account, since it could expose credentials and sensitive data.
- **Do not delete a profile** on a device involved in a **security incident** or legal hold until the security team agrees, since it can destroy evidence.
- Remove temporary admin access and test accounts when you are done.
- Never record passwords, tokens, or recovery keys in the ticket.
- Repeated or widespread profile failures on several devices, or profile files modified unexpectedly, should be reported to the security team.

---

## When to Escalate

Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- Several users or devices are affected
- New profiles also fail, or the default profile may be damaged
- Roaming profile, folder redirection, or server storage is involved
- The disk shows errors or may be failing
- Valuable data cannot be copied or is missing
- Security or backup software is interfering
- A security incident or legal hold may apply
- Registry changes are needed and you are not authorized or confident
- The fix needs access or authority beyond your role

**Include in the escalation:** device and Windows version, account type, symptoms and event IDs, whether other users are affected, what you tried, backup status, and the business impact.

---

## Resolution

The task is complete when the user can sign in to a healthy profile, their data and settings are restored, and the cause is recorded.

| Finding | Typical resolution |
|---|---|
| Low disk space | Free space, then sign in again |
| `.bak` profile registry pair | Correct the entries (authorized, backed up) |
| Damaged profile | Rebuild the profile and restore data |
| Roaming or redirected profile issue | Escalate to server or identity team |
| Interfering software | Adjust through the endpoint team |
| Disk or hardware problem | Protect data and escalate |
| App-level corruption only | Repair that app's data or profile |

### Document the change
Record:

- Date, user, device, and Windows version
- Symptoms, events, and scope
- Backup location (no secrets), and verification
- Repair route and each change made
- Registry exports and original values, if edited
- Data restored, and anything not recovered
- Result and verification
- Cleanup of temporary access and test accounts

> **Never** record passwords, tokens, or BitLocker recovery keys in the ticket.

---

## Verification

- [ ] Symptoms, scope, and events recorded
- [ ] User's data backed up and the backup checked before any deletion
- [ ] Repair route authorized and documented
- [ ] User signs in normally, with no temporary profile message
- [ ] Desktop, files, and key folders are present
- [ ] Email, browser, and key applications work
- [ ] Printers, mapped drives, VPN, and cloud sync reconnected
- [ ] The profile persists after sign-out, sign-in, and restart
- [ ] No new User Profile Service errors in Event Viewer
- [ ] Temporary accounts and admin rights removed
- [ ] User confirms normal operation and that no data is missing
- [ ] Ticket updated, and escalation completed if required

> **In plain English:** the user signs in to their own, healthy desktop with their files in place, and it still works after a restart.

---

## Prevention

- **Back up user data** with OneDrive Known Folder Move, folder redirection, or another approved method, so a profile problem never means lost files
- **Keep enough free disk space** and alert on low space
- **Avoid forced shutdowns.** Ask users to sign out and shut down normally, and use reliable power for desktops
- **Keep Windows, drivers, and security software updated** through managed processes
- **Check security and backup software settings** so they don't lock profile files
- **Monitor disk health** and User Profile Service errors
- **Keep a clean standard image** and default profile
- **Limit profile size** where policies allow (for example, large local downloads)
- **Document** whether roaming profiles or redirection are used, and who owns them
- **Educate users** to store work in approved, backed-up locations, never in a temporary profile

---

## Lessons Learned

- **Rescue the data first.** The profile can be rebuilt, but deleted data may not be recoverable.
- **A temporary profile is a warning.** Work saved in it is lost at sign-out. Tell the user straight away.
- **Check the disk space and the disk health first.** A full or failing disk causes many profile failures.
- **Test with another user.** It shows quickly whether the problem is the profile or the computer.
- **Rebuilding beats repairing a badly damaged profile.** It takes similar time and is more reliable.
- **Don't copy everything back.** `NTUSER.DAT` and old `AppData` can carry the damage into the new profile.
- **Privacy matters.** Copy only what is needed, and keep it secure.
- **Prevent it with cloud or redirected folders.** Then a rebuild is a minor event.

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Learn: User profiles overview and troubleshooting user profile problems in Windows
- Microsoft Learn: Win32_UserProfile (CIM class) and `Get-CimInstance`
- Microsoft Learn: `robocopy` command reference
- Microsoft Learn: Folder redirection, roaming user profiles, and OneDrive Known Folder Move
- Microsoft Learn: User Profile Service events and Windows registry information for advanced users
- Your organization's backup, data protection, change management, and incident response policies
