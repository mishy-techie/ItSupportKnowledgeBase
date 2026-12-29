# Windows Credential Manager

**Summary:** Credential Manager is the Windows feature that stores saved sign-in details for websites, network shares, remote desktops, and applications, so users don't have to type them every time. It is helpful, and a very common hidden cause of repeated password prompts and account lockouts after a password change. This guide explains what it stores, how to view and clean up entries safely, and the security points to watch.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops, local, domain, and cloud accounts)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-local-security-policy.md`](windows-local-security-policy.md), [`windows-profile-corruption.md`](windows-profile-corruption.md), [`windows-event-viewer.md`](windows-event-viewer.md), [`account-lockout.md`](../Runbooks/account-lockout.md), [`password-reset.md`](../Runbooks/password-reset.md), [`vpn-troubleshooting.md`](../Runbooks/vpn-troubleshooting.md), [`employee-offboarding.md`](../Runbooks/employee-offboarding.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** Credential Manager is the computer's key ring for passwords. When a password changes, the old copies on the key ring keep being tried, and that is how accounts end up locked. Cleaning up the key ring is often the fix.

---

## What It Stores

Open it by searching for **Credential Manager** in the Start menu, or run:

```cmd
control /name Microsoft.CredentialManager
```

| Section | What it holds | Examples |
|---|---|---|
| **Web Credentials** | Saved website sign-ins from some browsers and apps | A saved login for a web portal |
| **Windows Credentials** | Sign-ins for network resources and Windows features | A file share, a Remote Desktop target, a mapped drive |
| **Certificate-Based Credentials** | Certificates used to sign in | Smart card or certificate sign-ins |
| **Generic Credentials** | Entries created by applications for their own use | Office, collaboration, and other app sign-ins |

Notes:

- Stored credentials are **protected by Windows and tied to the user's account.** The password is not shown in plain text unless the user proves who they are.
- **Entries are named after their target** (a server name, a website, or an app name), which helps you find the right one.
- Credential Manager is **not** where Windows keeps the cached sign-in used for domain logon, and it is separate from Windows Hello (PIN and biometrics).

---

## Prerequisites

Before starting, make sure you have:

- **Authorization:** permission to access the user's device and saved credentials, and the **user's agreement** to remove entries
- **The user present, or their approval,** because removing entries can sign them out of services
- **Information:** what the user cannot access (a share, an application, a website), when it began, and whether the password recently changed
- **Awareness:** entries belong to **one user profile**. Sign in as the affected user (or use their session with permission) to see their entries
- **A note of what you remove,** so you can restore access if needed

> **Note:** Never ask the user for their password, and never reveal or record a saved password.

---

## Implementation

### 1. Find out whether saved credentials are the cause
Typical signs:

- Repeated password prompts for a share, application, or Remote Desktop target
- "Access denied" or "The username or password is incorrect" while the current password works elsewhere
- Account lockouts that began after a password change (see [`account-lockout.md`](../Runbooks/account-lockout.md))
- A mapped drive that won't reconnect
- An app that keeps asking to sign in again
- Remote Desktop using the wrong account

### 2. List the saved entries
**Interface:** open Credential Manager and expand the entries in **Windows Credentials**, **Generic Credentials**, and **Web Credentials**.

**Command line:**
```cmd
cmdkey /list
```

This lists the **target names and user names** only. It does not show passwords.

```cmd
vaultcmd /list
```

`vaultcmd` lists the credential vaults. Details vary by Windows version.

### 3. Identify the entries to fix
Look for entries that:

- Match the **server, share, website, or app** the user cannot reach
- Show a **user name** that is wrong, old, or differs from what the user should use
- Are old or no longer needed

### 4. Update or remove an entry
**In Credential Manager:**
1. Select the entry to expand it.
2. Choose **Edit** to enter the new password (the user should type it), or **Remove** to delete it.
3. Confirm.

**Command line (removal only):**
```cmd
cmdkey /delete:<target-name>
```

> **Warning:** Do **not** use `cmdkey /add` with `/pass`. It puts the password in the command line, where it can end up in history and logs. Let the user enter passwords in the interface, or at the sign-in prompt.

### 5. Sign out and test
1. Ask the user to **sign out and in** (or restart the app).
2. Open the resource again. Windows or the app will prompt for the current credentials.
3. Let the user enter them, and choose to save only if policy allows.
4. Confirm that access works and that the prompt does not return.

### 6. Check for a source of repeated failures
If the account keeps locking, a **different device or service** may still hold the old password: another computer, a phone, a mapped drive, a scheduled task, or a service. See [`account-lockout.md`](../Runbooks/account-lockout.md), [`windows-task-scheduler.md`](windows-task-scheduler.md), and [`windows-services-management.md`](windows-services-management.md).

### 7. Be careful with "clear everything"
Removing **all** saved credentials can sign users out of many services and may break single sign-on. Remove only what is relevant, and keep a list of what you removed.

### 8. Backup and restore (use with care)
Credential Manager offers a vault **backup and restore** option in some versions. Treat any backup file as highly sensitive. Do not use it to move credentials between users, or store it unprotected. Follow your organization's policy.

---

## Troubleshooting

| Problem | Possible cause | What to do |
|---|---|---|
| Keeps asking for a password to a file share | Stale saved credentials, or the wrong account | Remove or update the entry, and reconnect |
| Account locks after a password change | An old password is saved on a device, app, or share | Find and update all stale entries (see [`account-lockout.md`](../Runbooks/account-lockout.md)) |
| Remote Desktop uses the wrong account | A saved credential for that server | Remove the entry for that target, and sign in with the right account |
| Office, Teams, or another app keeps asking to sign in | A damaged or outdated app entry | Sign out of the app, remove only that app's entries, and sign in again |
| Mapped drive won't reconnect after sign-in | Stale credentials, or the network isn't ready | Update credentials, and check the network or VPN |
| Credentials are not saved | Policy blocks saving | Check security policy settings (see [`windows-local-security-policy.md`](windows-local-security-policy.md)) |
| Saved credentials disappeared after a profile rebuild or an administrator reset | Credentials are tied to the user's profile, and may not carry over | The user re-enters them. Don't try to copy protected data between accounts |
| Can't see the user's entries | Looking at the wrong account | Check you are in the affected user's session |
| Web login not saved | Browser's own password manager is separate | Check the browser's settings |

---

## Security Considerations

- **Stored credentials are a target.** Attackers who gain access to a computer may try to extract them, so protect devices with encryption, updates, and endpoint protection.
- **Don't reveal saved passwords** to anyone, including support staff. Users re-enter passwords themselves.
- **Don't store shared administrator or service passwords** in a personal Credential Manager. Use an approved password manager or privileged access tool.
- **Never put passwords on a command line,** in scripts, or in tickets.
- **Remove saved credentials** from devices that are reassigned, returned, or retired (see [`employee-offboarding.md`](../Runbooks/employee-offboarding.md) and [`windows-reset-and-reinstallation.md`](windows-reset-and-reinstallation.md)).
- **On shared computers,** limit or disable saved credentials according to policy.
- Report unusual entries (unknown servers or accounts) to the security team.
- Treat any backup of the vault as sensitive.

---

## When to Escalate

Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- An account keeps locking and you can't find the source
- Several users have the same problem
- Entries point to unknown servers, or you suspect credential theft
- Policy blocks saving credentials and a change is needed
- Single sign-on or certificate problems continue after cleanup
- You need access or authority beyond your role

**Include in the escalation:** device and Windows version, the affected user, the resource, entries found (target names only, no passwords), what you removed or changed, and the impact.

---

## Resolution

The task is complete when the user reaches the resource with the current credentials, the prompt or lockout does not return, and what you changed is recorded.

| Finding | Typical resolution |
|---|---|
| Stale entry for a share or server | Remove or update the entry |
| Old password on another device or app | Update it there as well |
| App sign-in loop | Remove that app's entries and sign in again |
| Policy blocks saving | Review policy and escalate if needed |
| Suspicious entries | Preserve details and escalate to security |

### Document the change
Record:

- Date, user, device, and Windows version
- Symptom and the resource affected
- Entry target names removed or updated (never passwords)
- Result and verification
- Escalation details, if any

> **Never** record passwords or other secrets in the ticket.

---

## Verification

- [ ] The user's identity and consent were confirmed
- [ ] The relevant entries were identified (target names only)
- [ ] Stale or wrong entries were updated or removed
- [ ] The user signed out and in again
- [ ] The resource is reachable with current credentials
- [ ] The password prompt or lockout does not return
- [ ] Other devices and apps that held the old password were checked
- [ ] No passwords were revealed or recorded
- [ ] The user confirms normal access
- [ ] The ticket is updated, and escalation completed if required

> **In plain English:** the old keys are off the key ring, the right ones work, and the problem doesn't come back.

---

## Prevention

- **Tell users to update saved passwords** on all devices and apps after a change
- **Use an approved password manager** instead of ad hoc saved credentials
- **Use SSO and modern authentication** where possible, so fewer passwords are saved
- **Use dedicated service accounts** for tasks and services, not personal accounts
- **Review saved credentials** during device clean-ups and refreshes
- **Remove credentials** when devices are reassigned or retired
- **Monitor sign-in failures** to catch stale credentials early
- **Set policy** on whether credentials may be saved on shared or sensitive devices

---

## Lessons Learned

- **Stale saved passwords cause many lockouts.** Check the key ring early.
- **Remove only what's relevant.** Clearing everything can sign users out of many services.
- **Users type their own passwords.** Don't ask for them or reveal them.
- **Never put a password on a command line.**
- **Credentials belong to one profile.** Rebuilding a profile may mean re-entering them.
- **Fix the source too.** If many devices hold the old password, one cleanup won't stop the lockouts.
- **Treat the vault as sensitive.**

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Support: Accessing Credential Manager
- Microsoft Learn: `cmdkey` and `vaultcmd` command references
- Microsoft Learn: Windows credentials, Windows Hello, and credential protection overview
- Microsoft Learn: Security policy settings related to credential storage
- Your organization's password, privileged access, and incident response policies
