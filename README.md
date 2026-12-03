# Active Directory Home Lab

> **Also in this repo:** [Windows Server 2022 Group Policy lab](Windows-Server-GPO-Lab) - OU and security group design, domain password and lockout policy, department GPOs with security filtering, removable storage control, logon script and client-side verification.

A hands-on Windows domain built from scratch in VMware Workstation: a Windows Server machine promoted to a domain controller for a new `Amr.local` forest, plus a Windows 10 client joined to the domain. Organizational units, security groups, and user accounts are managed in Active Directory Users and Computers, and every stage is verified from both machines.

## Lab environment

| Component | Details |
| --- | --- |
| Virtualization | VMware Workstation |
| Domain controller | Windows Server 2025 Datacenter, hostname `PDC`, static IP `192.168.1.2`, roles: AD DS + DNS |
| Client | Windows 10, hostname `HR-PC1`, IP `192.168.1.10`, DNS server `192.168.1.2` |
| Domain | `Amr.local` (NetBIOS name `AMR`), new forest |

## What the lab covers

- Installing Active Directory Domain Services and DNS on Windows Server
- Promoting the server to a domain controller for a new `Amr.local` forest
- Creating organizational units (HR, Sales, IT, Finance) and a Groups OU with department security groups (HR-Groups, Sales-Groups, IT-Groups, Finance-Groups)
- Creating domain users (Ahmed Khaled in HR, Sara Khaled in Sales) and adding users to groups
- Joining a Windows 10 client to the domain and granting a domain user local administrator rights on it
- Verifying the setup with `ping`, `ipconfig /all`, `nslookup`, `net localgroup administrators`, `whoami`, and Active Directory Users and Computers

The 45 screenshots below are numbered in the order they were captured.

## Walkthrough

### Server and client preparation

**Step 1** - The server VM is renamed to `PDC`, which requires a restart.

![Step 1](screenshots/step-01.jpg)

**Step 2** - A fresh Windows 10 installation for the client VM.

![Step 2](screenshots/step-02.jpg)

### Joining the client to the domain

**Step 3** - The client is renamed to `HR-PC1` and set to join the `Amr.local` domain in one pass.

![Step 3](screenshots/step-03.jpg)

**Step 4** - Windows asks for an account with permission to join the domain.

![Step 4](screenshots/step-04.jpg)

**Step 5** - The domain administrator credentials are entered.

![Step 5](screenshots/step-05.jpg)

**Step 6** - "Welcome to the Amr.local domain" confirms the join succeeded.

![Step 6](screenshots/step-06.jpg)

**Step 7** - A restart is required to apply the domain membership.

![Step 7](screenshots/step-07.jpg)

### Verifying the client side

**Step 8** - Signed in to `HR-PC1` as domain user `ahmed.khaled`, the client can ping the domain controller at `192.168.1.2`.

![Step 8](screenshots/step-08.jpg)

**Step 9** - `ipconfig /all` on the client: hostname `HR-PC1`, IP `192.168.1.10`, DNS suffix `Amr.local`, DNS server `192.168.1.2`.

![Step 9](screenshots/step-09.jpg)

**Step 10** - `nslookup Amr.local` resolves the domain to the domain controller at `192.168.1.2`.

![Step 10](screenshots/step-10.jpg)

**Step 11** - `net localgroup administrators` on the client shows `AMR\Domain Admins` as a member.

![Step 11](screenshots/step-11.jpg)

**Step 12** - The local Administrators group on the client also includes the domain user `AMR\ahmed khaled`.

![Step 12](screenshots/step-12.jpg)

**Step 13** - `net localgroup administrators` confirms `AMR\ahmed.khaled` was added.

![Step 13](screenshots/step-13.jpg)

### Installing Active Directory Domain Services

**Step 14** - Server Manager dashboard before any roles are installed.

![Step 14](screenshots/step-14.jpg)

**Step 15** - Renaming the server to `PDC` prompts a restart.

![Step 15](screenshots/step-15.jpg)

**Step 16** - Local Server properties: computer name `PDC`, Ethernet0 address `192.168.1.2`.

![Step 16](screenshots/step-16.jpg)

**Step 17** - The Add Roles and Features Wizard.

![Step 17](screenshots/step-17.jpg)

**Step 18** - Selecting the target server `PDC` (`192.168.1.2`) from the server pool.

![Step 18](screenshots/step-18.jpg)

**Step 19** - Role-based installation.

![Step 19](screenshots/step-19.jpg)

**Step 20** - Selecting the Active Directory Domain Services role prompts for its required features.

![Step 20](screenshots/step-20.jpg)

**Step 21** - AD DS is checked and ready to install.

![Step 21](screenshots/step-21.jpg)

**Step 22** - The Features page of the wizard.

![Step 22](screenshots/step-22.jpg)

**Step 23** - The AD DS information page.

![Step 23](screenshots/step-23.jpg)

**Step 24** - AD DS installation in progress.

![Step 24](screenshots/step-24.jpg)

**Step 25** - Installation succeeded; the "Promote this server to a domain controller" link appears.

![Step 25](screenshots/step-25.jpg)

**Step 26** - The post-deployment notification in Server Manager offers the promotion step.

![Step 26](screenshots/step-26.jpg)

### Promoting the server to a domain controller

**Step 27** - The Active Directory Domain Services Configuration Wizard opens at Deployment Configuration.

![Step 27](screenshots/step-27.jpg)

**Step 28** - "Add a new forest" with root domain name `Amr.local`.

![Step 28](screenshots/step-28.jpg)

**Step 29** - The NetBIOS domain name is `AMR`.

![Step 29](screenshots/step-29.jpg)

**Step 30** - Default paths for the AD DS database, log files, and SYSVOL.

![Step 30](screenshots/step-30.jpg)

**Step 31** - All prerequisite checks passed.

![Step 31](screenshots/step-31.jpg)

**Step 32** - The server is successfully configured as a domain controller and restarts automatically.

![Step 32](screenshots/step-32.jpg)

**Step 33** - The server restarting after promotion.

![Step 33](screenshots/step-33.jpg)

**Step 34** - The logon screen now offers the domain account `AMR\Administrator`.

![Step 34](screenshots/step-34.jpg)

**Step 35** - The wizard confirms the server was successfully configured as a domain controller.

![Step 35](screenshots/step-35.jpg)

### Post-promotion health

**Step 36** - Server Manager shows the AD DS and DNS roles healthy.

![Step 36](screenshots/step-36.jpg)

**Step 37** - The dashboard after promotion: AD DS, DNS, and File and Storage Services all green.

![Step 37](screenshots/step-37.jpg)

**Step 38** - Opening Active Directory Users and Computers with `dsa.msc`.

![Step 38](screenshots/step-38.jpg)

### Organizational units, groups, and users

**Step 39** - Active Directory Users and Computers showing the new `Amr.local` domain tree.

![Step 39](screenshots/step-39.jpg)

**Step 40** - The OU structure: HR, Sales, IT, and Finance OUs, plus a Groups OU holding the security groups Finance-Groups, HR-Groups, IT-Groups, and Sales-Groups.

![Step 40](screenshots/step-40.jpg)

**Step 41** - The user Ahmed Khaled in the HR OU, and a successful Add to Group operation.

![Step 41](screenshots/step-41.jpg)

**Step 42** - The user Sara Khaled in the Sales OU.

![Step 42](screenshots/step-42.jpg)

**Step 43** - The domain-joined client `HR-PC1` appears in the Computers container.

![Step 43](screenshots/step-43.jpg)

### Final verification on the server

**Step 44** - The domain controller pings its own address `192.168.1.2` with 0% loss.

![Step 44](screenshots/step-44.jpg)

**Step 45** - `whoami` returns `amr\administrator`, confirming the session runs under the domain admin account, and the DC responds to ping.

![Step 45](screenshots/step-45.jpg)
