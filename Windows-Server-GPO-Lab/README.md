# Windows Server GPO Lab

Screenshots from a Group Policy lab on **Windows Server 2022** (domain `AMR.LOCAL`, domain controller `PDC.AMR.LOCAL`) with a Windows 10 client joined to the domain.

## What the lab covers

**1. OU and group design**
Organizational units for Builtin, Computers, Domain Controllers, Finance, ForeignSecurityPrincipals, Groups, HR, IT, Managed Service Accounts, Sales, Security Groups and Users. One security group per department: Finance-Security, HR-Security, IT-Security, Sales-Security.

**2. Domain-wide password and lockout policy** (Default Domain Policy)
- Password history 5, maximum age 60 days, minimum age 1 day, minimum length 10 characters, complexity enabled, reversible encryption disabled
- Account lockout: 5 invalid logon attempts, 30 minute lockout duration, counter reset after 10 minutes, administrator account lockout enabled

**3. Department GPOs**
- Disable Control Panel, linked to the Sales OU
- Disable CMD, linked to Finance, HR and IT, with security filtering to HR-Security
- Disable USB Storage, with delegation left at read-only for Authenticated Users
- Removable Storage Access set to deny read and write access to CD and DVD devices, deny read and write access to WPD devices, and deny all access to all removable storage classes
- Remove Run, Remove Clock, Remove Properties and Remove Task Manager, each with the Remove Clock GPO also shown on its scope tab
- Screen saver: enabled, 900 second timeout, password protected

**4. Logon script**
`Calc.bat` assigned as the logon script in the "Calc login" GPO, which is linked to Finance, HR and IT; the Sales link is listed with link enabled set to No. The script file itself is not among these screenshots.

**5. Client verification (Windows 10)**
`gpupdate` completed for both computer and user policy, command prompt blocked by policy, restrictions dialog on a blocked action, and the account locked out after the configured number of bad passwords.

## Screenshots

The files are numbered in the order they belong, and this list follows that order.

| # | File | Shows |
|---|------|-------|
| 01 | `01-aduc-ou-structure-and-security-groups.jpg` | OU tree in Active Directory Users and Computers, and the four department security groups |
| 02 | `02-domain-password-policy.jpg` | Default Domain Policy: password policy |
| 03 | `03-domain-account-lockout-policy.jpg` | Default Domain Policy: account lockout policy |
| 04 | `04-sales-ou-linked-gpos-and-new-gpo.jpg` | Sales OU linked GPOs, with the New GPO dialog naming "Disable CMD" |
| 05 | `05-disable-control-panel-enabled.jpg` | Prohibit access to Control Panel and PC settings: Enabled |
| 06 | `06-disable-cmd-links-and-hr-security-filtering.jpg` | Disable CMD scope: linked to Finance, HR and IT, with HR-Security being added to the security filtering |
| 07 | `07-removable-storage-deny-settings.jpg` | Removable Storage Access: CD/DVD, WPD devices and all removable storage classes denied |
| 08 | `08-disable-usb-storage-delegation.jpg` | Disable USB Storage: delegation tab, with one entry's security settings open |
| 09 | `09-remove-run-menu-enabled.jpg` | Remove Run menu from Start Menu: Enabled |
| 10 | `10-remove-clock-enabled.jpg` | Remove Clock from the system notification area: Enabled |
| 11 | `11-remove-clock-gpo-scope-linked-to-sales.jpg` | Remove Clock scope tab: linked to the Sales OU, Authenticated Users security filtering |
| 12 | `12-remove-properties-enabled.jpg` | Remove Properties from the Computer icon context menu: Enabled |
| 13 | `13-remove-task-manager-enabled.jpg` | Remove Task Manager: Enabled |
| 14 | `14-enable-screen-saver-enabled.jpg` | Enable screen saver: Enabled |
| 15 | `15-screen-saver-timeout-900.jpg` | Screen saver timeout set to 900 seconds |
| 16 | `16-password-protect-screen-saver-enabled.jpg` | Password protect the screen saver: Enabled |
| 17 | `17-logon-script-assigned-in-gpo.jpg` | Calc.bat assigned in the "Calc login" GPO, with the link status for each OU |
| 18 | `18-client-gpupdate-success.jpg` | gpupdate on the Windows 10 client: computer policy and user policy completed successfully |
| 19 | `19-client-command-prompt-blocked.jpg` | Command prompt blocked on the client |
| 20 | `20-client-restrictions-dialog.jpg` | Restrictions dialog when a blocked action is attempted |
| 21 | `21-client-account-locked-out.jpg` | Account locked out on the client |

## Note on the captures

Several of these show a policy's properties dialog with Enabled selected while the settings list behind it still reads Not configured, because that list had not refreshed yet. Those show the setting being configured. The client screenshots (18 to 21) show the policies taking effect.

Everything here is described from the screenshots only. No score, certification or test result is claimed beyond what is visible in them.
