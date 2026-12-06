# Identity Lifecycle Home Lab: Joiner, Mover, Leaver in Active Directory

Home lab project. December 2026. All names and data are made up.

## Goal

I want to work in identity and access management. This project shows the three stages every account goes through: a new hire joins, an employee moves to a new job, and an employee leaves. I built a small company on my own computer and took one fake employee through all three.

## Setup

- VirtualBox on my Windows PC
- One virtual machine named DC01, running Windows Server 2025 Standard Evaluation (Desktop Experience), with 4 GB of memory, 2 processors, and a 50 GB disk
- Active Directory Domain Services, with a new domain called corp.lab
- Four organizational units: Sales, HR, IT, and Disabled Users
- Three security groups: Sales-Team, HR-Team, and IT-Team

## What I did

**Joiner.** I created Sam Sample (ssample) in the Sales unit, set a temporary password that must change at first login, and added Sam to Sales-Team. I wrote the date and ticket number in the account description.

![Sam created in the Sales OU](01-ssample-created.png)
![Sam is a member of Sales-Team](02-ssample-member-of.png)
![Description shows joiner ticket 001](03-ssample-description-joiner-ticket-001.png)
![Sales-Team members](03b-sales-team-members.png)

**Mover.** Sam moved from Sales to HR. I moved the account to the HR unit, removed Sam from Sales-Team, added Sam to HR-Team, and updated the description.

![Sam moved to the HR OU](04-ssample-moved-to-hr-ou.png)
![Sam is a member of HR-Team](05-ssample-member-of-hr-team.png)

**Leaver.** Sam resigned. I took a snapshot first, then disabled the account, removed the group membership, and moved the account to Disabled Users. The description says when it was disabled and that it should be deleted after 30 days.

![Account disabled](06-ssample-disabled.png)
![Groups removed](07-ssample-groups-removed.png)
![Sam in Disabled Users](08-ssample-in-disabled-users.png)

## Change log

| Date | Ticket | Person | Action | From | To | Reason |
| --- | --- | --- | --- | --- | --- | --- |
| 12/05/2026 | 1 | Sam Sample (ssample) | Joiner | n/a | Sales OU, Sales-Team | New hire |
| 12/05/2026 | 2 | Sam Sample (ssample) | Mover | Sales | HR OU, HR-Team | Reassigned |
| 12/05/2026 | 3 | Sam Sample (ssample) | Leaver | HR | Disabled Users | Resigned |

## Rules I followed

- Access comes from group membership, not from permissions given to one person.
- Every change gets a date, a ticket number, and a reason, in both the account description and the log.
- Accounts are disabled first and deleted later, so files can be recovered if someone needs them.
- On a move, old access comes off when new access goes on.
- I took a snapshot before each risky step so I could go back.

## Problems I hit and how I fixed them

- **VMware download blocked.** The download page asked for a trade-compliance screening, so I switched to VirtualBox, which needs no account.
- **Installer came back after setup.** The virtual machine booted from the install disc again. I removed the disc from the virtual drive.
- **Login failed after promoting the server.** I was typing the Directory Services Restore Mode password. The login uses the Administrator password I made during the Windows install.

## What I learned

- A leaver takes four steps in a set order: disable, remove access, move, and document. Skipping one leaves a gap.
- A log makes changes easy to check later. 


## Ticket-Based Identity Lifecycle Practice

Expanded my Active Directory Identity Lifecycle Lab by completing simulated help desk tickets for employee onboarding, department transfers, and departures.

### Scenarios Completed

**Joiner – HD-1001**
- Created a new Active Directory user account.
- Assigned the user to the appropriate OU and security group.
- Configured the account to require a password change at first login.
- Added manager and job title information.
- Documented account creation in a change log.
# Sarah Mitchell – Ticket-Based Identity Lifecycle Practice

![Sarah created in the HR OU](01-sarah-joiner.png)
![Sarah is a member of HR-Team](02-sarah-member-of.png)
![Sarah's description shows joiner ticket 002](03-sarah-description-joiner-ticket-002.png)

**Mover – HD-1002**
- Transferred an employee from HR to Sales.
- Updated department, job title, and manager information.
- Removed old department group membership.
- Added new department group membership.
- Verified updated group membership and account status.

![Sarah transferred to the Sales OU](04-sarah-moved-to-sales-ou.png)
![Sarah is a member of Sales-Team](05-sarah-member-of-sales-team.png)
![Sarah's manager and title updated](06-sarah-manager-title-updated.png)

**Leaver – HD-1003**
- Disabled the employee's Active Directory account.
- Removed department security group membership.
- Moved the account into the Disabled Users OU.
- Updated the account description with departure information.
- Documented the changes and intended account deletion date.

![Sarah moved to Disabled Users OU](07-sarah-moved-to-disabled-users.png)
![Sarah's Sales-Team membership removed](08-sarah-sales-group-removed.png)
![Sarah's description shows leaver ticket 003](09-sarah-description-leaver-ticket-003.png)
![Sarah's account is disabled](10-sarah-account-disabled.png)

### Additional IAM Concepts Practiced

- Organizational Units versus security groups
- Group-based access management
- Least privilege
- Access reviews and recertification
- Access approval and resource ownership
- Separation of duties
- Account lifecycle documentation

### Documentation

- Recorded simulated ticket activity and account changes in an Excel change log.
- Captured screenshots documenting account creation, department transfers, group membership changes, and account deactivation.
