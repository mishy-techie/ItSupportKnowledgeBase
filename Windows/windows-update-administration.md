# Windows Update Administration

**Summary:** How to plan, configure, deploy, and monitor Windows updates across an organization's computers, so devices stay secure and stable without surprising users or breaking business applications. This guide is about **managing updates well**. For fixing updates that fail, see the troubleshooting guide.

**Environment:** Controlled IT support environment (Windows 10 and Windows 11 desktops and laptops, managed through Group Policy, Windows Update for Business, Microsoft Intune, WSUS, or similar tools)

**Tested on:** _Add the Windows version and build you tested on, and the date._

**Related documents:** [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md), [`laptop-setup-checklist.md`](../Runbooks/laptop-setup-checklist.md), [`new-employee-onboarding.md`](../Runbooks/new-employee-onboarding.md), [`incident-escalation.md`](../Runbooks/incident-escalation.md)

> **In plain English:** updates are like regular maintenance on a car. Skip them and the risk grows quietly. Do them without a plan and you break down at the worst moment. Good administration means updating regularly, testing first on a few computers, choosing sensible times, and checking that it all worked.

---

## Why Updates Matter

- **Security:** Most updates fix known vulnerabilities that attackers actively exploit.
- **Stability:** They fix bugs and improve reliability.
- **Compatibility and support:** Devices that fall too far behind can become unsupported or incompatible.
- **Compliance:** Many security standards and audits expect timely patching.

Delaying updates carries risk, and so does rolling them out untested. The goal is a controlled middle path.

---

## Types of Updates

| Type | What it is | Typical handling |
|---|---|---|
| **Quality (cumulative) updates** | Monthly security and reliability fixes. Microsoft usually releases them on the second Tuesday of the month ("Patch Tuesday") | Deploy regularly after testing |
| **Feature updates** | New Windows versions with major changes | Plan carefully, test thoroughly, deploy in stages |
| **Out-of-band updates** | Urgent fixes released outside the normal schedule | Assess urgency and deploy quickly if needed |
| **Driver and firmware updates** | Hardware-related updates | Test per hardware model; follow the manufacturer's guidance |
| **Microsoft Defender definition updates** | Security intelligence for antivirus | Usually automatic and frequent |
| **.NET and Microsoft 365 Apps updates** | Updates to frameworks and Office | Managed separately in many environments |
| **Optional or preview updates** | Early or non-security releases | Usually not deployed broadly |

---

## Update Management Options

Choose the approach that fits your organization's size and tools.

| Option | Best for | Notes |
|---|---|---|
| **Windows Settings (standalone)** | Single, unmanaged computers | Not suitable for organizations |
| **Group Policy** | On-premises domain environments | Controls behavior through administrative templates |
| **Windows Update for Business** | Cloud-connected or hybrid environments | Controls deferrals and deadlines through policy |
| **Microsoft Intune update rings and feature update policies** | Cloud-managed devices | Staged deployment and reporting in one console |
| **Windows Autopatch** | Organizations wanting Microsoft-managed rollout | Check licensing and availability |
| **WSUS** | On-premises control over which updates are approved | Microsoft has announced WSUS is deprecated, meaning it continues to be supported but gets no new features. Check Microsoft's current guidance |
| **Microsoft Configuration Manager** | Larger environments with advanced needs | Often used with other tools |

> **Note:** Use one main method per device. Mixing policies from several sources (for example, Group Policy and Intune) can cause conflicts, and is a common cause of update problems.

---

## Prerequisites

Before changing anything, make sure you have:

- **Authorization:** approval through your organization's change management process
- **Access:** administrator rights in the update management tool (Group Policy, Intune, WSUS, or similar)
- **A clear inventory:** a list of devices, Windows versions, and hardware models
- **A test group:** a small set of representative devices (different models and roles) for early testing
- **Business input:** critical applications, busy periods, and times when restarts must be avoided
- **Support readiness:** the Service Desk knows what is being deployed and when
- **Backups and a rollback plan** for important data and systems

---

## Implementation

### 1. Define the update policy
Document the rules in plain terms:

- How quickly security updates must be installed (for example, within a set number of days)
- How feature updates are planned and approved
- Who approves updates, and who handles urgent ones
- What happens when a device is out of compliance
- How users are told about updates and restarts

### 2. Set up deployment rings
Roll out in stages so problems are caught early.

| Ring | Who | Purpose | Example timing |
|---|---|---|---|
| **Ring 0: Test** | IT staff and lab devices | Find problems first | Immediately |
| **Ring 1: Pilot** | A small group of representative users | Check real-world use | After a few days |
| **Ring 2: Broad** | Most users | General deployment | After the pilot is clean |
| **Ring 3: Critical** | Business-critical or sensitive systems | Extra caution | Last, with extra testing |

Adjust the timings to your organization's risk tolerance and security requirements.

### 3. Test before wide deployment
- [ ] Install on the test ring
- [ ] Check that critical applications, printing, VPN, and sign-in still work
- [ ] Check for driver problems on each hardware model
- [ ] Look for slowness, crashes, or boot problems
- [ ] Review known issues published by Microsoft for the update
- [ ] Record results before approving the next ring

### 4. Configure update behavior
Typical settings you will decide on:

| Setting | Purpose |
|---|---|
| **Deferral period** | How long to wait before offering quality or feature updates |
| **Deadline** | When Windows must install and restart, to keep devices compliant |
| **Active hours or maintenance window** | When restarts are avoided or allowed |
| **Restart behavior** | Notifications, grace periods, and automatic restarts |
| **Update source** | Microsoft directly, or an internal server |
| **Driver update handling** | Whether drivers come through Windows Update |
| **Feature update target version** | Which Windows version devices should stay on or move to |

In **Group Policy**, these settings are found under *Computer Configuration > Administrative Templates > Windows Components > Windows Update*. In **Intune**, they are configured in *Update rings for Windows 10 and later* and *Feature updates for Windows 10 and later* policies. Menu names change over time, so check Microsoft's current documentation.

> **Warning:** Group Policy and Intune write these settings to the registry. Do not edit the registry by hand unless authorized, and back up before you do.

### 5. Communicate with users
Before major rollouts, tell users:

- What is being updated and when
- Whether a restart is needed, and roughly how long it takes
- What to do before it starts (save work, leave the computer on and plugged in)
- Who to contact if there is a problem

### 6. Deploy in stages and monitor
- Release to one ring at a time
- Watch for failures, support tickets, and unusual behavior
- Pause the rollout if problems appear (most tools allow this)
- Move to the next ring only when the previous one is stable

### 7. Check the current configuration on a device
To see which update policies apply:

```cmd
gpresult /r
```

To read the policy settings stored in the registry (viewing only, no changes):

```powershell
Get-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate' -ErrorAction SilentlyContinue
```

To check the installed Windows version and recently installed updates:

```powershell
Get-ComputerInfo | Select-Object OsName, OsVersion, OsBuildNumber
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 10
```

### 8. Monitor compliance
Track, for each device:

- Windows version and build
- Date of the last successful update
- Whether a restart is pending
- Failed updates and error codes
- Devices that have not reported in

Use the reporting in Intune, Configuration Manager, or WSUS, or your endpoint management tool. Investigate devices that fall behind. Failures should be handled using [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md).

### 9. Handle urgent and out-of-band updates
When a serious security issue is announced:

1. Assess the risk, and which devices are affected.
2. Test quickly on the test ring.
3. Get emergency change approval.
4. Deploy faster than normal, and monitor closely.
5. Document what was done.

### 10. Plan feature updates and lifecycle
- Each Windows version has a **support lifecycle** after which it no longer gets security updates. Keep a list of versions in use and their end-of-support dates.
- Windows 10 reached the end of its standard support on 14 October 2025. Devices that cannot move to a supported version or enrol in an extended security updates programme no longer receive regular security updates. Check Microsoft's current guidance for the latest position.
- Check hardware compatibility before moving devices to a newer Windows version.
- Plan feature updates well ahead, with testing, communication, and a rollback plan.

### 11. Keep a rollback plan
- Know how to pause updates, uninstall a problem update, or roll back a feature update (see [`windows-update-failure-troubleshooting.md`](windows-update-failure-troubleshooting.md))
- Know who is authorized to do it
- Do not remove security updates without approval

### When to escalate
Use [`incident-escalation.md`](../Runbooks/incident-escalation.md) when:

- An update causes widespread problems
- Many devices fail the same update
- Update policies conflict or devices are not reporting
- A critical security update cannot be deployed in time
- A critical business application breaks after an update
- Devices cannot be updated because the Windows version is out of support

**Include in the escalation:** the update name and KB number, the number and types of devices affected, the ring or group, error codes, when it started, the update management tool used, what you tried, and the business impact.

### Common administration scenarios

| Scenario | What to do |
|---|---|
| New security update released | Test on Ring 0, then deploy by ring |
| Update breaks an application | Pause the rollout, report, and roll back if authorized |
| Devices keep restarting at busy times | Review active hours, deadlines, and restart settings |
| Devices not reporting compliance | Check connectivity, policies, and the management agent |
| Conflicting update settings | Find the policy sources (`gpresult /r`) and keep one main method |
| New Windows version available | Plan, test, and stage the feature update |
| Device is on an unsupported Windows version | Plan an upgrade or replacement, and escalate |
| Remote workers are behind on updates | Check connectivity, VPN dependence, and cloud-based management |

---

## Resolution

The update administration task is complete when:

1. The update has been deployed to every ring as planned.
2. Compliance reports show the expected devices are up to date.
3. Failures and exceptions have been investigated or assigned an owner.
4. Users and the Service Desk have been informed of the outcome.
5. Changes have been documented.

### Document the change
Record:

- The update name and KB number, or the Windows version
- The date, who approved it, and the rings used
- Test results and any problems found
- Policy settings changed, and where
- Devices that failed or were excluded, and why
- Rollback actions taken, if any

> **Never** record passwords, tokens, recovery keys, or other secrets in documentation.

---

## Verification

- [ ] Change approved and documented
- [ ] Update tested on the test ring
- [ ] Critical applications and services tested
- [ ] Pilot ring reviewed before broad deployment
- [ ] Users told about restarts and timing
- [ ] Update deployed by ring as planned
- [ ] Compliance report reviewed
- [ ] Failed devices investigated
- [ ] No unexpected restarts, crashes, or application failures reported
- [ ] Support tickets after the rollout reviewed
- [ ] Policy configuration checked on sample devices
- [ ] Unsupported or out-of-date devices identified
- [ ] Documentation updated

> **In plain English:** the right updates reached the right computers in the right order, they were checked along the way, and we have proof and a record.

---

## Prevention

- **Use rings** so one bad update never reaches everyone at once
- **Use one main management method** and avoid conflicting policies
- **Keep a current device inventory** so no computer is forgotten
- **Review and update policies** regularly, as Windows tools change
- **Set sensible deadlines and restart rules** to balance security and user disruption
- **Monitor compliance continuously**, not just after big releases
- **Track Windows version support dates** and plan upgrades early
- **Keep drivers and firmware in a managed, tested process**
- **Document and review update incidents** to improve the next rollout
- **Train the Service Desk** on what is being deployed and how to respond

---

## Lessons Learned

- **Test first, every time.** A small test ring catches problems that affect the whole organization.
- **Don't skip updates to avoid problems.** Delay has a cost, and security updates are urgent.
- **One management method per device.** Conflicting policies cause confusing failures.
- **Communicate before big changes.** Surprise restarts damage trust in IT.
- **Reports matter.** Without compliance data, you only find missing updates during an incident.
- **Plan for end of support.** Old Windows versions become a security risk.
- **Always have a rollback plan.** You will need it sooner or later.
- **Record every policy change.** It helps the next person understand what is configured and why.

### My notes
_Add your own lessons here from lab exercises or real deployments:_

- 

---

## References

- Microsoft Learn: Windows Update for Business, deployment rings, and update policies
- Microsoft Learn: Microsoft Intune update rings and feature update policies
- Microsoft Learn: Group Policy settings for Windows Update
- Microsoft Learn: WSUS and Microsoft Configuration Manager software updates
- Microsoft Learn: Windows Autopatch
- Microsoft: Windows lifecycle and end of support, and Windows release health
- Microsoft Update Catalog (official update downloads)
- Your organization's patch management, change management, and incident response policies
