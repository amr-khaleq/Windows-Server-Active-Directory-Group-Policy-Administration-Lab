# Windows Server / Active Directory Lab

A Windows Server and Active Directory lab built in VMware Workstation: a domain controller, a domain-joined Windows 10 client, and the Group Policy work between them.

## Lab environment

- Domain controller: Windows Server 2025 in VMware Workstation, host name `PDC.AMR.LOCAL`, domain `AMR` (`AMR.LOCAL`)
- Client: Windows 10 x64 (10.0.19041.450) in VMware Workstation, joined to the domain
- Built and documented with Active Directory Users and Computers and Group Policy Management

## Folders

### [Windows-Server-GPO-Lab](Windows-Server-GPO-Lab/README.md)

OU and security group design, the domain-wide password and account lockout policy, department GPOs for Control Panel, CMD, USB storage, Run, Clock, Properties, Task Manager and the screen saver, a logon script, and the client-side check of each policy.

### [Windows-Server-GPO-Wallpaper-Lab](Windows-Server-GPO-Wallpaper-Lab/README.md)

A GPO that pushes the desktop wallpaper from `\\PDC\bg.jpg` to the client, the setting that stops the background being changed, local Administrators membership by domain group, and the firewall being managed by Avast.

Screenshot files are numbered in the order they belong, and each folder README lists them in that order with one line each.

## Scope

Everything here is described from the lab screenshots: the settings that were configured and what the client showed. No results, scores or tests beyond that are claimed.
