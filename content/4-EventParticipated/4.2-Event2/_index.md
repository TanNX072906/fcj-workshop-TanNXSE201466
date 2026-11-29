---
title: "Event 2 - AWS Cloud Day and AI"
date: 2026-11-28
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Event Summary: AWS Cloud Day and AI

### 1. General Information

> 📌 **Event Link:** [AWS Cloud Day and AI](https://apj.awsevents.com/sites/aws-cloud-day-hanoi-watch-party-attendee?fbclid=IwY2xjawUgRspwZG9mBWV4dG4DYWVtAjEwAGJyaWQRMUt1MUFxcmx6cXNOUHBGd0hzcnRjBmFwcF9pZBAyMjIwMzkxNzg4MjAwODkyAAEedmVYdvMJNehvIQH3b6k1LV6y4UXIOKYAn5tOVINq-l9Vai7Kzp94tK-VdYk_aem_zbS9DcNowWQZlB42xmk5Xw)  
> 📅 **Date:** Tuesday, September 29, 2026  
> 📍 **Location:** AWS Vietnam Office — 26th Floor, Bitexco Financial Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City  
> 🙋 **Role:** Attendee  

### Event Overview

AWS Cloud Day and AI connected Amazon's global architectural design mindset with real-world operational challenges faced by leading technology and financial enterprises in Vietnam. Across 1 special Keynote and 39 deep-dive sessions, the event focused on answering one central question: How do we build AI systems that are reliable, cost-controlled, and production-ready?

---
![Event Venue Photo](../../../static/images/4-EventParticipation/event2/IMG_20260929_090444.jpg)

## 2. Featured Speakers

| Speaker Group | Notable Representatives | Key Highlights |
| :--- | :--- | :--- |
| **Amazon (Keynote)** | **Dr. Werner Vogels** – CTO & VP, Amazon | Fault-tolerant system design mindset and the *Renaissance Developer* archetype. |
| **AWS Experts** | Solutions Architects, Specialist SAs & Professional Services | Agentic AI architecture, Bedrock AgentCore, IAM/STS security, and cost optimization. |
| **Pioneering Enterprises** | **VPBank, TCBS, VIB, Techcom Life, TechX, Katalon, GoTymeX...** | Real-world case studies: 600 TB Lakehouse, AI-DLC, GitOps, and incident operations. |

---

## 3. Three Strategic Pillars (Core Takeaways)

### Pillar 1: Systems Thinking & Resilient Architecture
The opening message from **Dr. Werner Vogels** emphasized designing systems grounded in operational reality rather than chasing trends:
- **Choose technology based on access patterns:** No single database solves every problem. Selecting a data store must be driven by *access patterns*, consistency requirements, and scale.
- **Measure with Tail Latency (P99.9):** Averages often hide poor user experiences. Systems must isolate failure domains and validate real-world resilience through **GameDay** exercises.

### Pillar 2: Modernizing Data Platforms for the AI Era
Clean, well-governed data is a mandatory foundation before deploying AI Agents:
- **Large-scale consolidation (VPBank):** Migrated over **600 TB** of data to **Amazon Redshift** combined with a Lakehouse architecture, enabling cross-departmental data sharing while maintaining strong performance and *governance*.
- **Standardizing input data:** Leveraged **Amazon S3**, **Apache Iceberg**, and an open catalog to guarantee data freshness, *lineage*, and access control.

### Pillar 3: Agentic AI, Controlled Operations & the Engineer's Role
Bringing AI into production requires balancing automation, security, and human accountability:
- **AI-native SDLC (TCBS & Katalon):** Applied **Kiro** and the **AI-DLC** workflow across the development lifecycle to shorten development time by **26%**, paired with independent quality verification.
- **Agent Architecture & Orchestration:** Combined **Strands / LangGraph**, **Bedrock AgentCore**, and the **MCP** protocol to manage state, memory, and tool invocations—always weighing the trade-off between complexity and latency.
- **Security, GitOps & Cost Control:** Eliminated static keys using **IAM / STS** (*Least Privilege*), deployed infrastructure via **GitOps (EKS, Argo CD / FluxCD)**, and monitored GenAI systems with cost guardrails (*model routing*, *kill switches*).
- **Renaissance Developer:** AI helps write code faster, but engineers still hold *ownership*, understand the business problem, and bear ultimate responsibility in production.

---

## 4. Personal Takeaways

1. **Start with the problem, not the technology:** Always thoroughly analyze query patterns, latency requirements (P99), and costs before finalizing a storage service or AI model.
2. **Aim for Production Readiness:** A project is only truly complete when it has proper Observability (logs/metrics), a fast rollback plan, and incident response playbooks.
3. **Master AI tools while maintaining control boundaries:** Leverage AI to accelerate coding, but always independently verify logic and security (IAM/Security Groups) and keep human approval in the loop for any impact on live systems.

---

### Event Photos
![Photo with Attendee Badge](../../../\static\images\4-EventParticipation\event2\IMG_20260929_084659.jpg)