# Eric Mignardi

**IT Support Associate (Entry-Level)** | Ancaster, Ontario

CompTIA A+ and Google IT Support certified, with an Ontario College Diploma in Computer Programming behind it. I'm looking for my first IT support role in the Hamilton–Burlington area, where I can help people solve problems, keep systems running and keep learning on the job.

My programming background is what I bring on top of the certifications. I'm comfortable on the command line, reading error messages and logs, writing small scripts, and understanding how the applications people depend on are built, which helps me find the cause of a problem instead of just the symptom.

### Certifications & Education

- **CompTIA A+** · June 2025
- **Google IT Support Professional Certificate** · May 2025
- **Ontario College Diploma, Computer Programming** · Algonquin College, 2023 – 2024

### Skills

- **Support & troubleshooting:** Windows 10/11, hardware and OS troubleshooting, user support and clear communication with non-technical people
- **Systems administration (home lab):** Windows Server 2025, Active Directory, Group Policy, NTFS permissions, print server, AD Certificate Services, WinRM remote management
- **Help desk & IT asset management (home lab):** osTicket (ticket triage, SLAs, internal notes, escalation, written resolutions), Snipe-IT (asset lifecycle, check-out/check-in, licences, custom fields)
- **Networking:** TCP/IP, DNS, DHCP, LDAP/LDAPS and networking fundamentals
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

### Contact

📫 [mignardi.e@gmail.com](mailto:mignardi.e@gmail.com)
