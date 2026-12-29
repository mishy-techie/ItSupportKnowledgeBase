# Windows Hosts File

**Summary:** The hosts file is a plain text file that Windows checks to turn names (such as a website address) into IP addresses, before it asks a DNS server. It is useful for testing and for temporary fixes, and it is also a favorite target for malware. This guide explains how it works, how to view and edit it safely, why changes sometimes seem to be ignored, and how to spot tampering.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops, PowerShell)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-registry-basics.md`](windows-registry-basics.md), [`windows-process-management.md`](windows-process-management.md), [`windows-event-viewer.md`](windows-event-viewer.md), [`wi-fi-connectivity.md`](../Runbooks/wi-fi-connectivity.md), [`vpn-troubleshooting.md`](../Runbooks/vpn-troubleshooting.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** the hosts file is a tiny personal phone book on the computer. If a name is in it, Windows uses that number and never asks the normal directory (DNS). That makes it handy for tests, and dangerous if someone puts wrong entries in it.

---

## How It Works

- **Location:** `C:\Windows\System32\drivers\etc\hosts` (no file extension)
- **Format:** one entry per line, an IP address, then one or more names. Anything after `#` is a comment.

  ```text
  # Example entries (fictional)
  192.0.2.10    testsite.example.local    # points the name to a test server
  0.0.0.0       blocked.example.com       # blocks a name
  ```

- **Order of lookup:** Windows normally checks the hosts file **before** DNS. The DNS client cache also holds entries read from it.
- **Default content:** a fresh Windows hosts file contains only comments, which explain the format.
- **Permissions:** changing it needs administrator rights. Security software often watches it.
- The addresses `192.0.2.x` are reserved for documentation, and are used here as fictional examples.

---

## Prerequisites

Before starting, make sure you have:

- **Authorization:** approval for the change, and awareness of whether the device is managed
- **Administrator rights**
- **A clear reason:** what name should map to what address, for how long, and who asked
- **Verified information:** the IP address comes from a trusted source, never from an unverified message or website
- **A plan to remove the entry** when it is no longer needed

---

## Implementation

### 1. View the file (safe)
Show only the active entries (lines that are not comments):

```powershell
Get-Content C:\Windows\System32\drivers\etc\hosts |
  Where-Object { $_.Trim() -and $_ -notmatch '^\s*#' }
```

No output means there are no active entries, which is normal for a default file.

### 2. Back up the file
```cmd
copy C:\Windows\System32\drivers\etc\hosts C:\Backup\hosts.bak
```

### 3. Edit the file (only if authorized)
1. Open **Notepad** (or another approved editor) **as administrator**: search for Notepad, right-click, and choose **Run as administrator**.
2. Choose **File > Open**, go to `C:\Windows\System32\drivers\etc`, set the file filter to **All files**, and open `hosts`.
3. Add one line per entry, using spaces or a tab between the address and the name.
4. Add a **comment** with the date, your name or ticket number, and the reason.
5. Save the file as `hosts`, **without** adding `.txt`.

Example (fictional):

```text
192.0.2.10    testsite.example.local    # TKT-1234, test server, remove after testing
```

> **Note:** If the file cannot be saved, you are probably not running the editor as administrator, or security software is protecting it. Do not bypass protection. Ask the endpoint or security team.

### 4. Make Windows notice the change
```cmd
ipconfig /flushdns
```

Then restart the browser or application you are testing.

### 5. Test the change
Use a tool that **respects the hosts file**:

```cmd
ping testsite.example.local
```

```powershell
Resolve-DnsName testsite.example.local
Test-NetConnection -ComputerName testsite.example.local -Port 443
```

> **Warning:** `nslookup` does **not** use the hosts file. It queries the DNS server directly, so it can show a different answer from what the computer actually uses. This is the most common reason people think a hosts entry "didn't work".

### 6. Remove the entry when finished
1. Open the file as administrator and delete the line (or put `#` at the start to disable it).
2. Save, then run `ipconfig /flushdns`.
3. Test again that the name resolves normally.

Record the removal in the ticket.

---

## Common Uses

| Use | Example |
|---|---|
| **Test a website before DNS changes** | Point a name at a new server's address to check it before it goes live |
| **Reach a system by name when DNS is unavailable** | Temporary workaround only. Use proper DNS for lasting fixes |
| **Block a name on one computer** | Map it to `0.0.0.0` (not a substitute for proper web filtering) |
| **Local development** | Map a test name to `127.0.0.1` |

Hosts file entries are **per computer** and easy to forget. They are a poor long-term solution.

---

## Troubleshooting

| Problem | Possible cause | What to do |
|---|---|---|
| Change seems ignored | Tested with `nslookup`, the DNS cache not flushed, or a typo | Use `ping` or `Resolve-DnsName`, run `ipconfig /flushdns`, and check the line |
| Browser still goes to the old address | Browser cache, proxy, VPN, or secure DNS settings | Clear the cache, restart the browser, and test with another tool |
| Cannot save the file | Not administrator, wrong location, or protected by security software | Run the editor as administrator. Ask the endpoint team if blocked |
| File saved as `hosts.txt` | The editor added `.txt` | Rename it to `hosts` (no extension) |
| Entry has no effect | Wrong format, a comment `#` in front, or the address and name are separated badly | Check spacing and that the line is not commented out |
| Name resolves to an unexpected address | An old or unauthorized entry | Review the file. Remove entries that are not authorized |
| Antivirus alerts about the hosts file | Defender or security software detected changes (for example, blocking security or update sites) | Investigate carefully (see **Security Considerations**) |
| Works for one user but not another | Different browsers, proxies, or VPN profiles | Test the same way on both |
| Internal names fail only on VPN | DNS and VPN settings | See [`vpn-troubleshooting.md`](../Runbooks/vpn-troubleshooting.md) |
| Name works with a different network | DNS problem, not hosts | See [`wi-fi-connectivity.md`](../Runbooks/wi-fi-connectivity.md) |

---

## Security Considerations

- **Malware often edits the hosts file** to redirect users from real sites (banks, security vendors, update servers) to fake or blocked ones, or to stop security software updating.
- **Warning signs:** lots of unfamiliar entries, entries for security or update websites, entries pointing to unknown addresses, a very large file, or lines far below the visible comments.
- **If you find suspicious entries, do not just delete them.** Take a copy of the file, note the date it was modified (`Get-Item` shows `LastWriteTime`), and follow your security procedure.
- **Limit who can edit the file,** and use endpoint protection that watches it.
- **Never accept an IP address for a hosts entry from an unverified source.** It sends the computer to wherever that address points.
- **Remove temporary entries** when testing is finished, and record the change.
- Do not use the hosts file to disable security or update services.
- Never record passwords or secrets in tickets.

---

## When to Escalate

Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- The file has unexpected or suspicious entries
- Entries point security, update, or banking names somewhere unexpected
- The file keeps being changed
- The file is controlled by policy or security software and needs a central change
- Several devices have the same problem
- DNS or network infrastructure looks responsible
- A security incident is suspected

**Include in the escalation:** device and Windows version, a copy of the file (sanitized), its last modified time, the names and addresses involved, what you tried, and the impact.

---

## Resolution

The task is complete when the name resolves as intended, nothing else is affected, the temporary entry is removed (if it was temporary), and the change is documented.

| Finding | Typical resolution |
|---|---|
| Test entry needed | Add it with a comment, then remove it when finished |
| Old or stray entry | Remove it (if authorized) |
| Suspicious or malicious entries | Preserve and escalate to security |
| DNS problem, not hosts | Fix DNS or network |
| Change blocked by security software | Escalate to the endpoint team |

### Document the change
Record:

- Date, user, device, and Windows version
- Reason, approval, and ticket number
- Entry added or removed, and the source of the IP address
- Backup location
- Result and verification
- Removal date for temporary entries

---

## Verification

- [ ] The change was authorized
- [ ] A backup of the file was made
- [ ] The editor was run as administrator, and the file was saved as `hosts`
- [ ] The DNS cache was flushed
- [ ] The name resolves as intended, checked with `ping` or `Resolve-DnsName`
- [ ] The application works as expected
- [ ] No unexpected entries exist in the file
- [ ] Temporary entries are removed, or scheduled for removal
- [ ] The change is documented
- [ ] The ticket is updated, and escalation completed if required

```powershell
Get-Content C:\Windows\System32\drivers\etc\hosts | Where-Object { $_.Trim() -and $_ -notmatch '^\s*#' }
```

> **In plain English:** the computer goes where it should, the file contains only what we put there on purpose, and test entries don't linger.

---

## Prevention

- **Use real DNS** for lasting name changes, and keep hosts entries for short tests only
- **Comment every entry** with the date, ticket, and reason
- **Review the hosts file during audits** and after security events
- **Use endpoint protection** that monitors the file, and keep it up to date
- **Restrict who has administrator rights**
- **Keep a clean standard image** with the default hosts file
- **Educate users** not to follow instructions that tell them to edit the hosts file
- **Remove temporary entries** as part of closing the ticket

---

## Lessons Learned

- **`nslookup` doesn't use the hosts file.** `ping` and `Resolve-DnsName` do.
- **Flush the DNS cache** after every change.
- **Comment everything.** A forgotten entry causes mysterious problems months later.
- **Check the file name.** `hosts.txt` is not `hosts`.
- **A modified hosts file can be a security warning.** Preserve it before you fix it.
- **Don't take addresses from unverified sources.**
- **Temporary means temporary.** Remove the entry when the test is done.

### My notes
_Add your own lessons here from lab exercises or real tickets:_

- 

---

## References

- Microsoft Learn: Name resolution in Windows and the hosts file
- Microsoft Learn: `ipconfig /flushdns`, `Resolve-DnsName`, and `Test-NetConnection`
- Microsoft Support: Microsoft Defender Antivirus detections related to hosts file changes
- Your organization's DNS, endpoint security, change management, and incident response policies
