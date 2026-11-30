---
title: "Week 5 - Database Administration on AWS (RDS with PostgreSQL)"
date: 2026-11-29
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

- Deploy an Amazon RDS relational database (PostgreSQL/MySQL) with a High Availability Multi-AZ architecture.
- Learn the necessary AWS services for the project.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| Mon | - Study Amazon RDS architecture: DB Subnet Groups<br> - Analyze Automated Backups and DB Snapshots mechanisms | 12/10/2026 | 12/10/2026 | [000005 - Amazon Relational Database Service (Amazon RDS)](https://000005.awsfcaj.com) |
| Tue | - Create a DB Subnet Group consisting of 2 Private Subnets across 2 different AZs<br>- Launch a Single-AZ RDS MySQL instance for testing; configure Security Group to allow connections only from EC2 | 13/10/2026 | 13/10/2026 | [000005](https://000005.awsfcaj.com) |
| Wed | - Test database connection mechanisms<br> + Connect via an internal AWS EC2 service<br> + Enable Public Access for the DB and allow public access from the Security Group | 14/10/2026 | 14/10/2026 | [000005](https://000005.awsfcaj.com) |
| Thu | - Launch a new PostgreSQL database and clean up lab-related resources | 15/10/2026 | 15/10/2026 | [000005](https://000005.awsfcaj.com) |
| Fri | - Work on the project specification and write database initialization scripts | 16/10/2026 | 21/10/2026 |  |

### Week 5 Achievements:

- Successfully set up a secure Amazon RDS relational database placed inside a Private Subnet.
- Learned how to access RDS and clearly recognized the security risks of improper Security Group configurations.