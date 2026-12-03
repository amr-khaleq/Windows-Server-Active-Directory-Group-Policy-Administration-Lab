# Windows Server GPO Lab

Screenshots from a Group Policy lab on **Windows Server 2022** (domain `amr.local`, domain controller `PDC.AMR.LOCAL`) with a Windows 10 client joined to the domain.

## What the lab covers

**1. OU and group design**
Organizational units for Computers, Domain Controllers, Finance, HR, IT, Sales, Groups, Security Groups, Managed Service Accounts and ForeignSecurityPrincipals. One security group per department: Finance-Security, HR-Security, IT-Security, Sales-Security.

**2. Domain-wide password and lockout policy** (Default Domain Policy)
- Password history 5, maximum age 60 days, minimum age 1 day, minimum length 10 characters, complexity enabled
- Account lockout: 5 invalid logon attempts, 30 minute lockout duration, counter reset after 10 minutes, administrator account lockout enabled

**3. Department GPOs**
- Disable Control Panel, linked to the Sales OU
- Disable CMD, linked to Finance, HR and IT, with security filtering to HR-Security
- Disable USB Storage, using Removable Storage Access to deny CD/DVD read access and block all removable storage classes and WPD devices, with delegation left at read-only for Authenticated Users
- Remove Run, Remove Clock, Remove Properties and Remove Task Manager
- Screen saver enforced at 900 seconds with password protection

**4. Logon script**
`Calc.bat` on the shared volume, assigned through the "Calc login" GPO linked to Finance, HR and IT.

**5. Client verification (Windows 10)**
`gpupdate` completed for both computer and user policy, command prompt blocked by policy, restrictions dialog on a blocked action, and the account locked out after the configured number of bad passwords.

## Screenshot order

Each file carries a numeric upload prefix, then the two-digit step number, then the description. Follow the two-digit step number for the intended order.

| Step | File | Shows |
|------|------|-------|
| 01 | 9-01-aduc-ou-structure-and-security-groups.jpg | OU tree and the department security groups |
| 02 | 4-02-domain-password-policy.jpg | Default Domain Policy password settings |
| 03 | 5-03-domain-account-lockout-policy.jpg | Account lockout settings |
| 04 | 6-04-sales-ou-linked-gpos-and-new-gpo.jpg | Sales OU linked GPOs and creating a new GPO |
| 05 | 7-05-disable-control-panel-enabled.jpg | Prohibit access to Control Panel and PC settings |
| 06 | 8-06-disable-cmd-links-and-hr-security-filtering.jpg | Disable CMD links and HR-Security filtering |
| 07 | 10-07-removable-storage-deny-settings.jpg | Removable Storage Access deny settings |
| 08 | 11-08-disable-usb-storage-delegation.jpg | Disable USB Storage delegation and security settings |
| 09 | 12-09-remove-run-menu-enabled.jpg | Remove Run menu from Start Menu |
| 10 | 13-10-remove-clock-enabled.jpg | Remove Clock from the notification area |
| 11 | 14-11-remove-properties-enabled.jpg | Remove Properties from the Computer icon menu |
| 12 | 15-12-remove-task-manager-enabled.jpg | Remove Task Manager |
| 13 | 16-13-enable-screen-saver-enabled.jpg | Enable screen saver |
| 14 | 17-14-screen-saver-timeout-900.jpg | Screen saver timeout, 900 seconds |
| 15 | 18-15-password-protect-screen-saver-enabled.jpg | Password protect the screen saver |
| 16 | 19-16-logon-script-calc-bat-file.jpg | Calc.bat on the shared volume |
| 17 | 20-17-logon-script-assigned-in-gpo.jpg | Logon script assigned in the Calc login GPO |
| 18 | 21-18-client-gpupdate-success.jpg | gpupdate on the Windows 10 client |
| 19 | 22-19-client-command-prompt-blocked.jpg | Command prompt blocked by policy |
| 20 | 23-20-client-restrictions-dialog.jpg | Restrictions dialog on a blocked action |
| 21 | 24-21-client-account-locked-out.jpg | Account locked out after bad passwords |
