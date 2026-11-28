---
title: "Week 5 - Databases on AWS (Amazon RDS & DynamoDB)"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Understand key differences between Relational (SQL) and NoSQL cloud databases.
* Deploy Amazon Relational Database Service (RDS PostgreSQL/MySQL) in High Availability Multi-AZ configuration.
* Explore fully managed NoSQL with Amazon DynamoDB, designing Partition Keys, Sort Keys, and GSIs.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2   | - Study Amazon RDS architecture: DB Subnet Groups, Parameter Groups, Option Groups<br>- Analyze automated backups and manual snapshot restoration strategies | 12/10/2026 | 12/10/2026 | Amazon RDS Documentation |
| 3   | - Create DB Subnet Group spanning 2 private subnets across 2 AZs<br>- Provision RDS MySQL Multi-AZ instance; configure Security Group restricting port 3306 to web tier EC2 | 13/10/2026 | 13/10/2026 | AWS RDS Lab Guide |
| 4   | - Conduct automated failover simulation test on RDS Multi-AZ instance<br>- Provision an RDS Read Replica to offload read-heavy database workloads | 14/10/2026 | 14/10/2026 | RDS High Availability Guide |
| 5   | - Study Amazon DynamoDB: Tables, Items, Attributes, Partition Key (PK) & Sort Key (SK)<br>- Create DynamoDB table with Global Secondary Index (GSI) for product catalog querying | 15/10/2026 | 15/10/2026 | DynamoDB Developer Guide |
| 6   | - Develop Python Boto3 script executing CRUD operations against DynamoDB<br>- Weekly sync and progress demonstration with mentor | 16/10/2026 | 16/10/2026 | Boto3 DynamoDB Documentation |

### Week 5 Achievements:

* Successfully configured secure private-tier RDS PostgreSQL/MySQL database.
* Tested and verified automatic failover mechanisms in Multi-AZ disaster recovery setups.
* Mastered DynamoDB NoSQL fundamentals with on-demand capacity planning.
* Created Python Boto3 automation scripts for cloud data querying and updates.
