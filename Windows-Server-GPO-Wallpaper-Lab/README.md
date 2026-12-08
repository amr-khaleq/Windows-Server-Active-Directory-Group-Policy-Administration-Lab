# Windows Server GPO Wallpaper Lab (AMR NETWORKS)

Group Policy pushing a company desktop wallpaper to a domain-joined Windows 10 client, with the client-side evidence around it: the locked background setting, group-based local Administrators membership, and firewall control handed to Avast.

## Environment (read from the screenshots)

- Domain controller: Windows Server 2025 in VMware Workstation, host name `PDC.AMR.LOCAL`, domain `AMR` (`AMR.LOCAL`), managed with Group Policy Management.
- Client: Windows 10 x64 (10.0.19041.450) in VMware Workstation, domain-joined, session profile `ahmed.khalad`.
- Wallpaper source: `\\PDC\bg.jpg`, a share on the domain controller.

## What the screenshots show

### Wallpaper pushed by GPO

GPO `Wallpaper bg`, edited on `PDC.AMR.LOCAL`.

- Path: `User Configuration > Policies > Administrative Templates > Desktop > Desktop Wallpaper`
- State: Enabled
- Wallpaper name: `\\PDC\bg.jpg`
- Wallpaper style: Fill

### Result on the client

The domain client shows the AMR NETWORKS wallpaper (copper on near-black, "IT INFRASTRUCTURE DEPARTMENT / AUTHORIZED USERS ONLY").

### Background setting locked

`Control Panel > Personalization > Prevent changing desktop background`: the setting's properties dialog has Enabled selected. In the same capture the settings list still shows that row as Not configured, so these two screenshots document the policy being set up, not the moment it was enforced on the client.

### Local Administrators membership

On the client, both `net localgroup administrators` and `Computer Management > Local Users and Groups > Groups > Administrators` list the same members:

- `Administrator` (built-in)
- `AMR\ahmed.khalad`
- `AMR\Domain Admins`
- `AMR\IT-Groups`
- `local admin`

### Firewall managed by Avast

`Windows Defender Firewall with Advanced Security` shows the banner "These settings are being managed by vendor application Avast Antivirus". On all three profiles (Domain, Private, Public): firewall is on, inbound connections that do not match a rule are blocked, outbound connections that do not match a rule are allowed.

## Screenshots

Captured 8 December 2026, 1:42 PM to 3:01 PM.

| File | Shows |
| --- | --- |
| `01-client-local-administrators-net-localgroup.jpg` | `net localgroup administrators` output on the domain client |
| `02-client-local-administrators-computer-management.jpg` | Administrators group properties in Computer Management |
| `03-client-default-desktop.jpg` | Default Windows desktop on the client |
| `04-gpo-desktop-wallpaper-setting.jpg` | Desktop Wallpaper policy enabled with `\\PDC\bg.jpg` |
| `05-client-wallpaper-applied.jpg` | AMR NETWORKS wallpaper on the client desktop |
| `06-gpo-prevent-changing-background-list.jpg` | Prevent changing desktop background selected in the Personalization settings list |
| `07-gpo-prevent-changing-background-enabled.jpg` | Its properties dialog with Enabled selected |
| `08-client-firewall-managed-by-avast.jpg` | Windows Defender Firewall with Advanced Security managed by Avast |

## Notes

Everything here is described from the screenshots only. No configuration, score or test result is claimed beyond what is visible in them.
