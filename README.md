# Eric Mignardi

**IT Support Associate (Entry-Level)** | Ancaster, Ontario

CompTIA A+ and Google IT Support certified, with an Ontario College Diploma in Computer Programming behind it. I'm looking for my first IT support role in the Hamilton–Burlington area, where I can help people solve problems, keep systems running and keep learning on the job.

My programming background is what I bring on top of the certifications. I'm comfortable on the command line, reading error messages and logs, writing small scripts, and understanding how the applications people depend on are built, which helps me find the cause of a problem instead of just the symptom.

### Certifications & Education

- **CompTIA A+** · June 2025
- **Google IT Support Professional Certificate** · May 2025
- **Ontario College Diploma, Computer Programming** · Algonquin College, 2023 – 2024

### Skills

- **Support & troubleshooting:** Windows 10/11, hardware and OS troubleshooting, layer-by-layer network troubleshooting, user support and clear communication with non-technical people
- **Systems administration (home lab):** Windows Server 2025, Active Directory, Group Policy, NTFS permissions, print server, AD Certificate Services, WinRM remote management, AD sign-in for network devices over LDAPS
- **Help desk & IT asset management (home lab):** osTicket (ticket triage, SLAs, internal notes, escalation, written resolutions), Snipe-IT (asset lifecycle, check-out/check-in, licences, custom fields)
- **Networking:** TCP/IP, DNS, DHCP, routing and static routes, firewall rules and logs (OPNsense), remote-access VPN (OpenVPN), LDAP/LDAPS, packet analysis (Wireshark)
- **Monitoring & incident response:** uptime checks (HTTP, TCP, DNS, LDAPS, ping), alerting, incident workflow from detection to root cause, MTTA/MTTR, outage drills and post-incident write-ups
- **Virtualization & containers:** VMware Workstation, Docker, Docker Compose
- **Scripting & automation:** PowerShell (modules, CIM/WMI, REST APIs, Pester tests), Git & GitHub
- **Tools:** Vercel hosting, Claude Code
- **Programming (supporting):** TypeScript, Python, Java, SQL (PostgreSQL)

### Experience

**Contract Software Developer** · Expert CPQ Solutions Inc.

- Manage the company's GitHub organization and Vercel hosting for client projects
- Work directly with clients in requirements gathering, turning what non-technical users need into clear written specs
- Test and review each build before it goes live, then deploy to Vercel
- Delivered a customer-facing product configurator for an elevator cab interior manufacturer, where customers submit quote requests that are emailed to both the sales team and the customer

### Projects

| Project | What it is | Stack |
| --- | --- | --- |
| [Help Desk-in-a-Box](https://github.com/ericmignardi/helpdesk-in-a-box) | Help desk home lab for a fictional 25-person Hamilton manufacturer: a Windows Server 2025 domain with OUs, security groups, Group Policy (password/lockout, drive maps, printer and software deployment), DNS, DHCP and NTFS file shares, plus an osTicket help desk that staff sign in to with their AD accounts over secure LDAP. Includes 10 documented support tickets (lockouts, permissions, GPO scope, DNS, printing, service accounts) worked from report to resolution | Windows Server 2025, AD DS, Group Policy, AD CS, osTicket, Docker, PowerShell, VMware |
| [IT Asset Inventory](https://github.com/ericmignardi/it-asset-inventory) | IT asset management for the same company: Snipe-IT in Docker tracks every computer, laptop, tablet and printer, and a PowerShell module I built with Claude Code collects real hardware details from domain computers over WinRM (enabled by Group Policy, limited to the DC) and syncs them to Snipe-IT through its REST API, matching by serial number and flagging conflicts instead of creating duplicates. Covered by 48 Pester tests. Includes 5 documented asset tickets (new-hire laptop, offboarding return, slow-PC diagnosis from inventory data, lost laptop, serial mismatch) and a traced, documented fix for a bug in Snipe-IT's API | Snipe-IT, Docker Compose, MariaDB, PowerShell, CIM/WinRM, REST API, Pester, Group Policy, Active Directory, osTicket |
| [Remote-Access VPN & Network Troubleshooting Lab](https://github.com/ericmignardi/remote-access-vpn-lab) | Work-from-home access for the same company: an OPNsense firewall at the edge of the office network runs an OpenVPN server, and staff sign in with their AD accounts over LDAPS, limited to a VPN security group and checked through a least-privilege service account. From a simulated home network, the VPN gives them the file shares, internal DNS and Group Policy. Includes Wireshark captures (DHCP, DNS, the TCP handshake, SMB, a firewall drop, the tunnel from outside and inside) and 5 documented network tickets worked layer by layer: a blocked VPN port, a missing return route, DNS not pushed to clients, group-based access, and a firewall that couldn't resolve its own domain controller | OPNsense, OpenVPN, Active Directory, LDAPS, Windows Server 2025, Wireshark, PowerShell, VMware, osTicket |
| [Bayview Status](https://github.com/ericmignardi/bayview-status) | Uptime monitoring, incident response and a public status page for the same company, built with Claude Code from a PRD and phased plan I wrote. It checks the lab's real services (DNS and LDAPS on the domain controller, osTicket, Snipe-IT and the OPNsense firewall), opens an incident after two failed checks, alerts IT on Discord, and gives staff a plain-language status page with no internal details. Includes 3 documented outage drills run in the lab (a stopped DNS service, a stopped help desk container, and a powered-off domain controller that set off an alert storm) with detection time, MTTA/MTTR and prevention, and a one-command Docker demo with 90 days of history | TypeScript, Node.js, PostgreSQL, React, Docker Compose, Playwright, GitHub Actions, DNS, LDAPS, Discord webhooks |

### Contact

📫 [mignardi.e@gmail.com](mailto:mignardi.e@gmail.com)
