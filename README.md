Network, Linux infrastructure and AWS cloud work, based in Chicago, IL.

Before I had a certificate to my name, I ran game servers and a small VPS hosting business, handling Linux administration, DNS, firewall rules, and real outages for paying users. Most of what is here comes out of weekly homelab and cloud lab work.

### Certifications
- Cisco CCNA (200-301)
- Google IT Support Professional Certificate
- IBM IT Support Professional Certificate
- CompTIA A+ (Core 1 passed, Core 2 in progress)

### Stack
- **Networking:** TCP/IP, routing & switching, VLANs, subnetting, DNS, DHCP, VPNs, firewall rules
- **Systems:** Linux (Ubuntu/Debian), Windows, Active Directory, Microsoft 365, Entra ID, Intune
- **Cloud & IaC:** AWS (VPC, EC2, S3, IAM, CloudWatch), Microsoft Azure, Terraform
- **Scripting:** Python, Bash

### Lab Repositories
- [vps-baseline](https://github.com/melihcicen/vps-baseline): `ss` / `sshd -T` port & SSH auditor and Ubuntu first-boot baseline script with `sshd -t` rollback protection
- [aws-vpc-lab](https://github.com/melihcicen/aws-vpc-lab): 2-AZ AWS VPC Terraform baseline with CloudWatch Flow Logs, cost-safe NAT toggle, and Python CIDR subnet calculator
- [sg-blast](https://github.com/melihcicen/sg-blast): finds multi-hop paths through AWS security groups (public ALB to app tier to database) from Terraform or `describe-security-groups` JSON
- [netpath-diff](https://github.com/melihcicen/netpath-diff): snapshots and diffs routing tables, interface MTUs and split-DNS resolver state on macOS and Linux
