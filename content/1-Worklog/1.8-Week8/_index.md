---
title: "Week 8 - Containerization & Orchestration (Docker & Amazon ECS)"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Understand benefits of containerization compared to traditional virtual machine virtualization.
* Author Dockerfiles, build optimized container images, and publish to Amazon Elastic Container Registry (ECR).
* Deploy and manage containerized services on Amazon ECS using serverless AWS Fargate launch type.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2   | - Study Docker architecture: Images, Containers, Dockerfile, and multi-stage builds<br>- Containerize a Python FastAPI/Flask backend application with minimal image footprint | 02/11/2026 | 02/11/2026 | Docker Official Guide |
| 3   | - Learn Amazon Elastic Container Registry (ECR)<br>- Create ECR private repository, authenticate Docker daemon via AWS CLI, and push image tags | 03/11/2026 | 03/11/2026 | Amazon ECR User Guide |
| 4   | - Understand Amazon ECS components: Clusters, Task Definitions, Services, EC2 vs Fargate launch modes<br>- Define Task Definition specifying container resources, port bindings, and env variables | 04/11/2026 | 04/11/2026 | Amazon ECS Developer Guide |
| 5   | - Provision ECS Cluster and launch ECS Fargate service in serverless container mode<br>- Attach ECS Service to Application Load Balancer target group for public traffic ingress | 05/11/2026 | 05/11/2026 | AWS Modern Apps Workshop |
| 6   | - Validate rolling updates: Publish new image tag to ECR and observe zero-downtime rolling replacement in ECS<br>- Submit Week 8 report | 06/11/2026 | 06/11/2026 | ECS Deployment Best Practices |

### Week 8 Achievements:

* Mastered application containerization and consistent environment packaging with Docker.
* Managed secure container artifact storage on Amazon ECR.
* Deployed production-ready microservices on AWS Fargate eliminating operating system maintenance.
* Demonstrated automated zero-downtime deployment pipelines for containerized releases.
