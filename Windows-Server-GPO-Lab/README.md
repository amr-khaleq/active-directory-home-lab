# Windows Server 2022 - Group Policy Lab

Group Policy work built on the Active Directory home lab: a Windows Server 2022 domain controller for the `Amr.local` forest and a Windows 10 client joined to the domain. This folder documents the OU and group design, the domain-wide security policy, the department-level GPOs, and the client-side verification.

## Lab environment

| Component | Details |
| --- | --- |
| Virtualization | VMware Workstation |
| Domain controller | Windows Server 2022, hostname `PDC` (`PDC.AMR.LOCAL`), roles: AD DS + DNS |
| Client | Windows 10, joined to `Amr.local`, tested as the domain user `sara.khaled` |
| Domain | `Amr.local` (NetBIOS name `AMR`) |

## What the lab covers

- OU design: Finance, HR, IT and Sales OUs, each with a matching security group (`Finance-Sec`, `HR-Security`, `IT-Security`, `Sales-Security`)
- Domain password policy and account lockout policy
- Department-level GPOs: Control Panel, Command Prompt, removable storage, Run / Clock / Properties / Task Manager, screen saver
- Security filtering and delegation on the Command Prompt and USB policies
- A logon script (`Calc.bat`) published on a shared volume and assigned through a GPO
- Client-side verification: `gpupdate`, blocked Command Prompt, restrictions dialog, account lockout

## Screenshots

GitHub's web uploader adds a leading counter to each filename. The two-digit step number after that counter is the real order.

| Step | File | What it shows |
| --- | --- | --- |
| 1 | `1-01-aduc-ou-structure-and-security-groups.jpg` | OU tree in Active Directory Users and Computers with the four department OUs and their security groups |
| 2 | `2-02-domain-password-policy.jpg` | Domain password policy: 10 character minimum, complexity enabled, 60 day maximum age, 5 password history |
| 3 | `3-03-domain-account-lockout-policy.jpg` | Domain account lockout: 5 invalid attempts, 30 minute lockout duration, 10 minute reset counter |
| 4 | `4-04-sales-ou-linked-gpos-and-new-gpo.jpg` | The Sales OU with its linked GPOs, and the New GPO dialog for the Command Prompt policy |
| 5 | `5-05-disable-control-panel-enabled.jpg` | Prohibit access to Control Panel and PC settings - Enabled |
| 6 | `6-06-disable-cmd-links-and-hr-security-filtering.jpg` | The Command Prompt GPO linked to Finance, HR, IT and Sales, with Security Filtering set to `HR-Security` only |
| 7 | `7-07-removable-storage-deny-settings.jpg` | Removable storage policy: CD/DVD deny read, all removable storage classes denied, WPD devices denied for read and write |
| 8 | `8-08-disable-usb-storage-delegation.jpg` | The USB storage GPO Delegation tab and security settings, left read-only for Authenticated Users |
| 9 | `9-09-remove-run-menu-enabled.jpg` | Remove Run menu from Start Menu - Enabled |
| 10 | `10-10-remove-clock-enabled.jpg` | Remove Clock from the system notification area - Enabled |
| 11 | `11-11-remove-properties-enabled.jpg` | Remove Properties from the Computer icon context menu - Enabled |
| 12 | `12-12-remove-task-manager-enabled.jpg` | Remove Task Manager - Enabled |
| 13 | `13-13-enable-screen-saver-enabled.jpg` | Enable screen saver - Enabled |
| 14 | `14-14-screen-saver-timeout-900.jpg` | Screen saver timeout set to 900 seconds |
| 15 | `15-15-password-protect-screen-saver-enabled.jpg` | Password protect the screen saver - Enabled |
| 16 | `16-16-logon-script-calc-bat-file.jpg` | `Calc.bat` created on the shared volume used for logon scripts |
| 17 | `17-17-logon-script-assigned-in-gpo.jpg` | The `Calc login` GPO Logon properties with `Calc.bat` assigned and linked to Finance, HR and IT |
| 18 | `18-18-client-gpupdate-success.jpg` | `gpupdate` on the client as `sara.khaled`, computer policy and user policy both completed successfully |
| 19 | `19-19-client-command-prompt-blocked.jpg` | Command Prompt refused on the client: "The command prompt has been disabled by your administrator" |
| 20 | `20-20-client-restrictions-dialog.jpg` | A blocked action returning "This operation has been cancelled due to restrictions in effect on this computer" |
| 21 | `21-21-client-account-locked-out.jpg` | The account locked out on the client after repeated invalid logon attempts |
