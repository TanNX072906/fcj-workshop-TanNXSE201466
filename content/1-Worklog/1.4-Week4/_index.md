---
title: "Week 4 - Cloud Storage Solutions (Amazon S3, EBS, EFS)"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* Understand differences among storage models: Object (S3), Block (EBS), and File (EFS).
* Configure Amazon S3 features: Bucket Policies, Static Website Hosting, Lifecycle Rules, Versioning.
* Deploy and mount Amazon EFS distributed file systems across multiple EC2 instances simultaneously.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2   | - Study Amazon S3 Storage Classes (Standard, Intelligent-Tiering, Glacier, Deep Archive)<br>- Evaluate latency, cost models, and data retrieval SLAs | 05/10/2026 | 05/10/2026 | AWS S3 Documentation |
| 3   | - Create S3 Bucket with Versioning enabled and automated Lifecycle transition rules<br>- Configure Server-Side Encryption (SSE-S3 and KMS-managed keys) | 06/10/2026 | 06/10/2026 | S3 Storage Optimization Guide |
| 4   | - Host a personal static website using Amazon S3 Static Website Hosting<br>- Formulate S3 Bucket Policies to permit secure public read access under current AWS standards | 07/10/2026 | 07/10/2026 | AWS Static Web Hosting Tutorial |
| 5   | - Deep dive into Amazon EFS: distributed architecture, POSIX file permissions, AZ Mount Targets<br>- Provision EFS and mount it concurrently to 2 EC2 instances across different subnets | 08/10/2026 | 08/10/2026 | Amazon EFS User Guide |
| 6   | - Benchmark performance differences and architectural use cases: EBS vs EFS vs S3<br>- Draft first technical blog article about S3 storage tiering | 09/10/2026 | 09/10/2026 | AWS Cloud Journey Blog draft |

### Week 4 Achievements:

* Mastered Amazon S3 object storage mechanics and cost optimization lifecycle workflows.
* Successfully hosted and served a static website directly from Amazon S3.
* Implemented and verified Multi-AZ concurrent file sharing with Amazon EFS.
* Developed architectural judgment for selecting appropriate storage types based on business trade-offs.
