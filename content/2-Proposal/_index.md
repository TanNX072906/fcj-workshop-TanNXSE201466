---
title: "Proposal"
date: 2026-11-27
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Project F — Multi-Season Event, Budget, and AI Platform for Student Clubs
## A Unified AWS Cloud-Native Solution Combining Serverless Containers, a Secure CDN, and Generative AI

### 1. Executive Summary
**Project F** helps university student clubs and academic organizations with 50–200 members and 10–20 event seasons per year manage the full event lifecycle across leadership terms. It covers member records, budgeting and receipt-backed expense approvals, versioned documents and media, and AI-assisted synthesis of post-mortems, FAQs, and feedback. The platform uses AWS WAF, CloudFront, S3, ECS Fargate, RDS for PostgreSQL, Cognito, SES, and Bedrock.

### 2. Problem Statement
### What’s the Problem?
Student clubs rely on spreadsheets, personal Google Drive folders, and separate group chats. When leadership changes, plans, incident response procedures, and participant feedback can be lost. Budget reconciliation lacks direct links to original receipts, and manually summarizing hundreds of free-text survey responses takes hours.

### The Solution
**Project F** serves the React frontend from private S3 through CloudFront OAC and AWS WAF. Java 21 and Spring Boot run on ECS Fargate behind an ALB with auto scaling across two Availability Zones. RDS for PostgreSQL 18 stores identity and financial records in a private subnet. Browsers upload receipts and media directly to S3 using presigned URLs. Cognito handles authentication, SES sends notifications, and Bedrock in Sydney supports survey summaries, FAQ suggestions, incident analysis, and multi-season RAG chat.

### Benefits and Return on Investment
The platform standardizes workflows for HR, Planning, Media, and Academic teams. SQL views reuse previous-season data to speed up budget preparation. AI summaries reduce the time needed to review surveys. The proposal estimates **77.74 USD/month** on demand and **37.11 USD/month** after its assumed Free Tier deductions, with promotional credits covering early deployment costs.

### 3. Solution Architecture
The design separates edge delivery through CloudFront and S3, direct file uploads through presigned URLs, elastic business processing through ECS Fargate and RDS, and on-demand AI synthesis through Bedrock in Sydney. The main deployment spans two Availability Zones in Singapore and uses GitHub Actions with AWS IAM OIDC.

![Project F AWS Cloud Architecture](/images/2-Proposal/project-f-architecture.png)

*(Official AWS Architecture Diagram XML: [project-f-architecture.xml](../../static/attachments/project-f-architecture.xml) | Live Production URL: [https://d1tfb39o1ucbfq.cloudfront.net](https://d1tfb39o1ucbfq.cloudfront.net))*

### AWS Services Used
- **AWS WAF**: Edge Layer-7 firewall enforcing IP rate limiting (2,000 req/5 min/IP) and 4 AWS Managed Rule Groups against SQLi, XSS, and botnets.
- **Amazon CloudFront & CloudFront Functions**: Unifies the SPA (`/*`) and REST API (`/api/*`) under a single HTTPS domain with edge routing for React Router through `project-f-spa-rewrite`. API responses retain their original JSON `403` and `404` status codes.
- **Amazon S3**: Two private buckets (`BlockPublicAccess = true`) — `project-f-fcode-web` (SPA static bundle via OAC) and `project-f-fcode` (receipts, documents, and media via Pre-signed URLs with S3 Lifecycle transitions to Standard-IA and Glacier).
- **Amazon VPC & S3 Gateway Endpoint** — The `10.0.0.0/16` VPC has two public subnets and one private subnet in the documented deployment. The gateway endpoint routes S3 traffic within AWS without a NAT Gateway.
- **Application Load Balancer (ALB)** — Routes HTTP traffic to the `project-f-backend-ecs` target group on port 8080. The documented health path is `/api/swagger-ui/index.html`. The `project-f-alb` security group accepts traffic only from the CloudFront managed prefix list (`pl-31a34658`).
- **Amazon ECS on AWS Fargate & Application Auto Scaling**: Runs Spring Boot containers (`0.25 vCPU, 1 GB RAM`), accepts traffic on port `8080` only from the ALB security group, and scales from 1 to 2 tasks across 2 AZs when CPU > 70% or Memory > 80%.
- **Amazon ECR**: Stores the private `project-f-backend` Docker image, built in multiple stages with `eclipse-temurin:21-jre-alpine`, and uses a lifecycle policy to clean up old builds.
- **Amazon RDS for PostgreSQL 18**: Managed database (`db.t4g.micro`, encrypted with KMS) in a private subnet. Port `5432` accepts traffic only from the ECS Fargate security group.
- **Amazon Cognito**: Manages member identity and account provisioning through backend-driven authentication. The backend validates RS256 JWTs using JWKS, and the frontend stores no Cognito keys.
- **Amazon SES** — Sends account and password-reset emails through `SesV2Client` using the verified production sender domain `@sealfpthackathon.io.vn`. The SDK flow uses no static SMTP password.
- **Amazon Bedrock** — Fast and deep inference profiles in Sydney support multi-season chat, receipt scanning, survey reports, FAQ suggestions, and incident analysis.
- **AWS IAM (OIDC), SSM Parameter Store, CloudWatch, SNS, CloudTrail & AWS Budgets**: The `ecsTaskExecutionRole` pulls ECR images, injects SSM `SecureString` values, and writes logs. The `project-f-ecs-task-role` calls S3, Cognito, SES, and Bedrock without static credentials. CloudWatch, SNS, CloudTrail, and AWS Budgets cover logs, metrics, alerts, auditing, and cost monitoring.

### Component Design
- **Unified Edge & Web Interface**: React 19 + TypeScript + Vite SPA communicating over `/api/v1/*` on the same CloudFront origin, eliminating Mixed Content issues and complex cross-domain cookie/CORS overhead.
- **Backend-driven authentication** — Spring Boot handles sign-in, token refresh, and OTP password reset through `/api/v1/auth/*`. When administrators create or import members, the backend provisions Cognito users, sends email through SES, and links `auth_user_id` once delivery succeeds.
- **Offloaded Media Pipeline**: `S3Presigner` issues 10-minute signed PUT/GET URLs (enforcing $\le 15\text{ MB}$ for receipts and $\le 50\text{ MB}$ for documents), keeping 100% of binary file streams off Fargate containers.
- **Business Logic & Data Layer**: Structured using *Package-by-Feature (Vertical Slices)* in Spring Boot 3.3.4, leveraging PostgreSQL `UUID`, `ENUM`, `ARRAY`, `JSONB`, read-only SQL views for budget reconciliation, and `projectf_private.*` functions for account linking.
- **Resilient GenAI Layer (`AiModelRouter` & `LlmGateway`)**: Routes prompts by complexity to minimize token spend, caches reports in PostgreSQL using *Snapshot Watermarks*, and fails over transparently to **Google Gemini API** and `LocalHeuristicAiEngine`.

### 4. Technical Implementation
**Implementation Phases**
Delivered by a 3-member team under a *Dual-Axis Ownership* model (each member owning one full-stack vertical slice and one AWS infrastructure pillar) across 4 phases:
- **Domain Modeling & Cloud Architecture Design** — Prepare the requirements, PostgreSQL schema, multi-AZ VPC diagram, and pricing estimate in weeks 3–4.
- **Core Cloud Foundation & Shared Services** — Set up the VPC, subnets, S3 gateway endpoint, private RDS, Cognito, SES, and shared presigned URL module in weeks 5–6.
- **Full-Stack Vertical Slices & GenAI Integration** — Complete event and member management, budgeting and approvals, documents and the knowledge hub, and Bedrock model routing in weeks 7–8.
- **Containerization, Edge Security, CI/CD & FinOps** — Deploy ECR, ALB, Fargate scaling, CloudFront OAC and WAF, GitHub Actions OIDC, CloudWatch, SNS, and CloudTrail in weeks 9–11.

**Technical Requirements**
- **Application Stack**: Java 21, Spring Boot 3.3.4, Spring Security OAuth2 Resource Server, AWS SDK for Java (`s3`, `cognitoidentityprovider`, `ses`, `bedrockruntime`), React 19, TypeScript, Vite.
- **Cloud & DevSecOps**: Docker (`linux`), GitHub Actions OIDC (`AssumeRoleWithWebIdentity`), AWS CLI, strict 3-tier Security Group chaining (`pl-31a34658 -> alb-sg -> projectf-ecs-sg -> rds-sg`), and zero hardcoded credentials.

### 5. Timeline & Milestones
**Project Timeline**
- **Weeks 3–4 (Planning & Design)** — Complete the system specification, PostgreSQL ERD, AWS diagram, and cost estimate.
- **Weeks 4–6 (Cloud Foundation)** — Set up the multi-AZ VPC, PostgreSQL 18, Cognito sign-in, and direct S3 uploads.
- **Weeks 7–8 (Feature Slices & GenAI)** — Deliver the three vertical slices, SES v2 notifications, and four Bedrock features.
- **Weeks 9–10 (Production & Keyless CI/CD)**: Go live on ECS Fargate + CloudFront + AWS WAF with automated GitHub Actions OIDC deployments.
- **Week 11 (Observability, FinOps & Handover)** — Set up scaling and alerts, audit activity, test load, and finalize the bilingual report and workshop.

### 6. Budget Estimation
You can view the live public estimate on the [AWS Pricing Calculator](https://calculator.aws/#/estimate?id=b6a208ca352a8b02801e4ce27856c27ab144462f).  
Or download the [Exported Budget Estimate File (JSON)](../../static/attachments/aws-pricing-calculator-estimate.json).

### Infrastructure Costs
- **AWS Services (`ap-southeast-1` & `ap-southeast-2` Baseline & AWS Free Tier Deductions)**:
    - **AWS Fargate**: **13.27 USD/month** (Linux/x86, 1 baseline task `0.25 vCPU`, `1 GB RAM`, 730 hours/month, 20 GB free ephemeral storage).
    - **Application Load Balancer**: 18.63 USD/month On-Demand → **0.00 USD/month in Year 1** (750 hrs ALB + 15 LCUs included in AWS Free Tier).
    - **Amazon RDS for PostgreSQL**: 21.01 USD/month On-Demand (`db.t4g.micro` Single-AZ, 20 GB `gp2` SSD) → **0.00 USD/month in Year 1** (750 hrs `db.t4g.micro` + 20 GB SSD + 20 GB Backup free).
    - **Amazon S3 Standard**: 0.57 USD/month On-Demand (20 GB storage, 10,000 PUT/POST/LIST, 50,000 GET) → **0.43 USD/month in Year 1** (first 5 GB + 2,000 PUT + 20,000 GET free).
    - **Data Transfer**: 0.60 USD/month On-Demand (5 GB inbound, 5 GB outbound to Internet) → **0.00 USD/month** (within 100 GB/month Always Free outbound allowance).
    - **Amazon CloudFront**: **0.06 USD/month** (1 GB POST/PUT JSON to Origin; 20 GB egress & 200,000 HTTPS requests covered by 1 TB & 10M Always Free tier).
    - **AWS WAF (`project-f-waf`)**: **10.12 USD/month** (1 Web ACL, 1 Custom Rate Rule, 4 AWS Managed Rule Groups, 0.2M requests).
    - **Amazon Simple Email Service (SES)**: 0.20 USD/month On-Demand (2,000 outbound emails/month) → **0.00 USD/month in Year 1** (3,000 emails/month free).
    - **Amazon Bedrock — Anthropic Claude Haiku 4.5 (`ap-southeast-2` Sydney)**: **2.28 USD/month** (On-Demand Standard, ~1,825 requests/month at 400 avg input tokens & 150 avg output tokens per request).
    - **Amazon Elastic Container Registry (ECR)**: 0.05 USD/month On-Demand (0.5 GB private repository storage, 0 GB data transfer) → **0.00 USD/month** (within 500 MB free tier).
    - **Public IPv4 Address (Amazon VPC)**: **10.95 USD/month** (3 public IPv4 addresses × 730 hours/month × 0.005 USD/hour: 2 ALB node IPs across 2 Public Subnets and 1 ECS Fargate Task IP).
    - **Always Free Supporting Services (0.00 USD/month)**: Amazon Cognito (`< 10,000 MAU`), S3 Gateway VPC Endpoint (`projectf-vpce-s3`), Standard SSM Parameter Store, CloudWatch (`< 5 GB` logs w/ 7-day retention & 3 Alarms), Amazon SNS (`< 1,000` email notifications), AWS CloudTrail (1st Management Trail), and AWS IAM OIDC.

- **Total Estimate**:
    - **Standard On-Demand (11 Services in AWS Pricing Calculator)**: **77.74 USD/month** (**932.88 USD/12 months**).
    - **Effective Monthly Cost with AWS Free Tier (-40.63 USD/month)**: **37.11 USD/month** *(and **0.00 USD/month** net out-of-pocket during the project under 200 USD in AWS Promotional Credits)*.

### Cost Optimization Strategies
- **AWS Free Tier Maximization**: Eliminates 40.63 USD/month across RDS, ALB, CloudFront, Cognito, SSM, and observability tooling.
- **Serverless & Pay-Per-Use Elasticity**: Combines ECS Fargate Auto Scaling (`Min = 1, Max = 2`), S3 + CloudFront static hosting, and Bedrock tiered model routing (`Haiku` vs. `Sonnet v2`) with PostgreSQL Snapshot Caching (saving >85% on repeat token calls).
- **Automated Data Lifecycles**: S3 Lifecycle rules transition archived event assets to `Standard-IA` (30 days) and `Glacier` (90 days), paired with 1-day ECR untagged cleanup and 7-day CloudWatch log retention.
- **Compute Right-Sizing & Network FinOps**: Offloads heavy file transfers via S3 Pre-signed URLs to fit comfortably within `0.25 vCPU / 1 GB RAM`, uses Graviton `db.t4g.micro`, and replaces costly NAT Gateways (32.85 USD/month) with CloudFront Prefix-Locked Security Groups and a free S3 Gateway VPC Endpoint.

### 7. Risk Assessment
#### Risk Matrix
- **Billing Spikes from Bot Traffic or Idle Resources**: High impact, medium probability.
- **Regional GenAI Throttling or Quota Limits**: Medium impact, medium probability.
- **Origin-Bypass Attacks or Secret Exposure**: High impact, low probability.
- **Faulty Container Deployment Causing API Downtime**: High impact, low probability.

#### Mitigation Strategies
- **Cost Governance**: Enforce WAF rate limiting (2,000 req/5m/IP), automated S3/ECR/Log lifecycles, and proactive **AWS Budgets (`ProjectF-Monthly-Cap`)** alerts.
- **AI Resilience**: Implement automatic retries and **Multi-Provider Fallback** from Amazon Bedrock to Google Gemini API and `LocalHeuristicAiEngine`.
- **Defense-in-Depth Security**: Lock `alb-sg` to the CloudFront Prefix List, block direct internet access to Fargate and Private RDS, and enforce GitHub OIDC + SSM `SecureString`.

#### Contingency Plans
- Rely on **ECS Deployment Circuit Breaker with Auto-Rollback** to revert unhealthy releases automatically if `/api/v3/api-docs` health checks fail.
- Maintain automated RDS backups.

### 8. Expected Outcomes
#### Technical Improvements
Replaces fragmented spreadsheets and chat drives with a secure, Multi-AZ elastic AWS platform featuring zero-bandwidth S3 media uploads and automated GenAI post-event analytics.
#### Long-term Value
Preserves institutional event and financial knowledge across generations of student leaders while serving as a reusable, cost-optimized AWS reference architecture for university organizations.
