---
title: "Week 7 - Serverless Computing & Event-Driven Architecture"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Understand Serverless fundamentals: Zero server management, automated scaling, pay-per-execution.
* Develop, test, and package AWS Lambda functions using Python runtime.
* Integrate Amazon API Gateway, AWS Lambda, and DynamoDB to build a production-grade serverless REST API.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2   | - Study AWS Serverless paradigm: Lambda execution lifecycle, cold starts, concurrency, timeouts<br>- Evaluate cost trade-offs: EC2 vs Serverless architecture | 26/10/2026 | 26/10/2026 | AWS Lambda Documentation |
| 3   | - Create first Python Lambda function<br>- Configure IAM Execution Role granting CloudWatch logging and DynamoDB table permissions | 27/10/2026 | 27/10/2026 | AWS Serverless Workshop |
| 4   | - Explore Amazon API Gateway: HTTP APIs vs REST APIs, Stage variables, CORS handling<br>- Expose Lambda through an API Gateway HTTP endpoint | 28/10/2026 | 28/10/2026 | Amazon API Gateway Guide |
| 5   | - Build end-to-end Serverless CRUD REST API (Task Manager) combining API Gateway, Lambda, and DynamoDB<br>- Test endpoints with Postman and validate CORS responses | 29/10/2026 | 29/10/2026 | Serverless CRUD Tutorial |
| 6   | - Study Event-Driven architecture: Amazon SNS (Pub/Sub) and Amazon SQS (Queues)<br>- Configure SQS dead-letter queues and Lambda event source mappings<br>- Submit Week 7 report | 30/10/2026 | 30/10/2026 | AWS Event-Driven Guide |

### Week 7 Achievements:

* Mastered serverless application development and debugging workflow using AWS Lambda.
* Successfully delivered a fully operational serverless CRUD backend integrated with DynamoDB.
* Acquired foundational grasp of decoupled architectures utilizing SQS message queues and SNS topics.
* Eliminated idle computing overhead by leveraging on-demand invocation billing models.
