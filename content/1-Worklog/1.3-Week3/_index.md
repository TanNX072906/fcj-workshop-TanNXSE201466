---
title: "Week 3 - Cloud Networking with Amazon VPC"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* Master AWS networking architecture: Amazon Virtual Private Cloud (VPC), Subnets, CIDR notations.
* Configure Internet Gateway, Route Tables, and NAT Gateway across a Multi-AZ layout.
* Differentiate and configure Stateful Security Groups vs Stateless Network Access Control Lists (NACLs).

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2   | - Study CIDR notation, IPv4 subnetting design for cloud environments<br>- Plan VPC IP scheme (10.0.0.0/16) featuring 2 Public Subnets and 2 Private Subnets across 2 AZs | 28/09/2026 | 28/09/2026 | https://000003.awsfcaj.com |
| 3   | - Provision custom VPC via AWS Console<br>- Create Internet Gateway (IGW), attach to VPC, configure Public Route Table targeting IGW (0.0.0.0/0) | 29/09/2026 | 29/09/2026 | https://000003.awsfcaj.com |
| 4   | - Launch a NAT Gateway in the Public Subnet<br>- Configure Private Route Table targeting NAT Gateway allowing private instances safe outbound internet access | 30/09/2026 | 30/09/2026 | VPC Routing Guide |
| 5   | - Hands-on validation: Deploy a Bastion Host in Public Subnet and internal server in Private Subnet<br>- Configure SSH agent forwarding and verify secure jumpbox access | 01/10/2026 | 01/10/2026 | AWS Security Bastion Patterns |
| 6   | - Explore VPC Flow Logs and VPC Endpoints (Gateway vs Interface Endpoints)<br>- Document custom VPC topology diagram and present to study group | 02/10/2026 | 02/10/2026 | AWS Well-Architected Framework |

### Week 3 Achievements:

* Designed and implemented a compliant Multi-AZ custom VPC following AWS Well-Architected guidelines.
* Successfully configured traffic routing through Internet Gateways and NAT Gateways.
* Demonstrated secure private instance administration through Bastion Host jump servers.
* Understood the operational value of VPC Flow Logs for network traffic auditing.
