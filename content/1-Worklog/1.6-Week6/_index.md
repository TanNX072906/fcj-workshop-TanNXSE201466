---
title: "Week 6 - High Availability & Auto Scaling (ALB & ASG)"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Understand architectural principles of fault tolerance and high availability on AWS.
* Configure Application Load Balancer (ALB) with health checks and target group routing.
* Set up Auto Scaling Groups (ASG) with Dynamic Scaling Policies responding to traffic spikes.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2   | - Study Elastic Load Balancing: ALB (Layer 7), NLB (Layer 4), and Gateway Load Balancers<br>- Analyze Health Checks, Target Groups, and path-based routing rules | 19/10/2026 | 19/10/2026 | AWS ELB Documentation |
| 3   | - Provision an internet-facing Application Load Balancer across two Public Subnets<br>- Configure Target Group and verify round-robin traffic distribution across web servers | 20/10/2026 | 20/10/2026 | AWS Scaling Workshop |
| 4   | - Deep dive into Auto Scaling Groups (ASG) and Launch Templates<br>- Create Launch Template with bootstrap User Data script for automated web server installation | 21/10/2026 | 21/10/2026 | EC2 Auto Scaling Guide |
| 5   | - Deploy ASG configured with Min=2, Desired=2, Max=5 instances attached to ALB target group<br>- Implement Target Tracking Policy targeting 50% average CPU utilization | 22/10/2026 | 22/10/2026 | AWS Performance Optimization |
| 6   | - Conduct stress testing using Linux `stress` tool to simulate heavy traffic<br>- Observe ASG scale-out triggers and subsequent scale-in termination after load reduction<br>- Submit Week 6 report | 23/10/2026 | 23/10/2026 | FCAJ Lab Report Week 6 |

### Week 6 Achievements:

* Achieved deep understanding of High Availability designs without Single Points of Failure.
* Configured Application Load Balancers with intelligent path-based routing and health checks.
* Demonstrated automated elasticity and self-healing cloud server infrastructure using ASG.
* Improved cost efficiency by dynamically right-sizing compute resources in real time.
