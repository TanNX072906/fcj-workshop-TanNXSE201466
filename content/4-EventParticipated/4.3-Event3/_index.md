---
title: "Event 3 - Cloud Mastery"
date: 2026-11-28
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Event 3: Cloud Mastery – Taking AI Agents from Experimentation to Production

While previous AI sharing sessions often stopped at prompt engineering or building quick chatbot demos, **Cloud Mastery** offered a completely different perspective: more practical, more rigorous, and deeply focused on systems engineering. Spending the day at Bitexco Financial Tower helped me answer the biggest question in AI today: *How do we make an AI Agent system operate stably, securely, and controllably at enterprise scale?*

> **Event Information**
> - **Event Name:** Cloud Mastery
> - **Date & Time:** 09:00 – 12:00, Wednesday, October 14, 2026
> - **Location:** 26th Floor, Bitexco Financial Tower, Ho Chi Minh City
> - **Role:** Attendee
> - **Speakers:** Phuc Khang, Lam Anh, Khuong Huynh, Bao Nguyen, Khang Duong

---

## Main Content and Activities

The program was structured to progress from foundational infrastructure, security, and context data management to the application orchestration layer. Rather than covering isolated tools, the speakers connected 4 core topics into a complete architecture centered around **Amazon Bedrock AgentCore** and the **Strands** framework:

### 1. Dissecting Operational Infrastructure with Amazon Bedrock AgentCore
The opening session focused on breaking down the infrastructure challenge—a part often overlooked during POCs but the biggest bottleneck when moving to production. **Amazon Bedrock AgentCore** was introduced as a foundational suite of services that saves developers from building infrastructure from scratch, consisting of 5 distinct components:

- **AgentCore Runtime:** Provides a serverless execution environment with complete *session isolation* based on microVMs. Notably, Runtime supports long-running tasks (lasting several hours), auto-scales with load, and enables direct multi-agent communication (*Agent-to-Agent / A2A*).
- **AgentCore Gateway:** Acts as a standardized middleware layer. Existing enterprise resources such as REST APIs, **AWS Lambda**, **OpenAPI/Smithy** specifications, or **MCP servers** are converted into unified *tools* that Agents can easily invoke. Additionally, Gateway handles centralized access control as well as *routing & fallback* across multiple AI models.
- **AgentCore Memory:** Solves state management without requiring developers to provision and operate their own databases. It manages both **short-term memory** (conversational context within the current session) and **long-term memory** (automatically extracting and summarizing knowledge, preferences, and user information across multiple sessions).
- **AgentCore Identity:** Manages identity, authentication via **JWT/OAuth**, and permission *delegation* following the *Least Privilege* principle whenever an Agent interacts with AWS resources or third-party services on behalf of a user.
- **AgentCore Observability:** Brings transparency to the AI Agent "black box" by collecting comprehensive traces, logs, and metrics at every reasoning step (model latency, tool call history, token costs, error states). All telemetry integrates seamlessly with standard ecosystems like **OpenTelemetry**, **Amazon CloudWatch**, and **AWS X-Ray**.

### 2. Designing Strict Authorization at the Gateway Layer (Authorization in Bedrock AgentCore Gateway)
The second session delved into the security risks of granting AI the ability to call tools. When an Agent can connect to numerous APIs or MCP Servers, even a minor authorization flaw can lead to data leaks or unauthorized actions.

The speaker clearly analyzed the two-layer defense model right at the Gateway:
- **Inbound Auth:** Verifies the identity and permissions of the user sending the request via **JWT/OAuth** before it enters the system.
- **Outbound Auth:** Works directly with **AgentCore Identity** to ensure that when the Agent invokes downstream tools or target services, it is only permitted to execute the specific tools and access the exact data scope authorized for the current user—strictly avoiding a shared admin role across sessions.

### 3. The Art of Context Building (Building Context for Agents)
A key reality emphasized during the event: *An Agent's intelligence depends heavily on the quality of the Context fed into it, not just the size of the model.*

This session guided how to design a context aggregation pipeline from 3 sources:
1. Immediate conversation history from the current session.
2. Distilled long-term knowledge from **AgentCore Memory**.
3. External domain data retrieved via **Knowledge Bases**.

The focus was on context optimization techniques: filtering out noise to avoid diluting the LLM's reasoning capabilities, while keeping response latency low and tightly controlling token costs at high traffic volumes.

### 4. Controlled Agent Orchestration with Strands
The final topic introduced **Strands**—a framework that shifts AI Agents from "free-form guessing" to "disciplined execution." Instead of leaving the entire reasoning-and-tool-calling loop to the LLM, developers use Strands to:
- Define clear and consistent *orchestration* flows.
- Set conditional constraints before allowing tool execution.
- Build *exception handling* mechanisms when tools fail or return anomalous data.
- Embed *Human-in-the-Loop* approval checkpoints at sensitive steps to ensure Agent behavior remains predictable.

---

## Outcomes and Value Gained

Attending **Cloud Mastery** was a significant milestone in my internship, delivering practical value in both technical depth and professional skills:

### 1. Architectural Mindset Shift & Core Takeaways
- **Microservices-like Separation of Concerns:** Before the event, I approached AI Agents purely at the application code level (writing prompts, defining local tool functions). After learning about **Bedrock AgentCore**, I realized that for production readiness, reasoning logic must be decoupled from infrastructure: isolated execution (*Runtime*), tool standardization (*Gateway*), state management (*Memory*), and monitoring (*Observability*).
- **Never Rely on Prompts for Security:** The most valuable lesson from the *Authorization* session is that prompts are for guidance, not security boundaries. All access controls must be enforced in code and infrastructure at the Gateway layer combined with Identity under the *Least Privilege* principle.
- **Context Engineering:** I learned that stuffing more data into a prompt does not make an Agent smarter—it only makes the system slower and more expensive. Separating short-term/long-term memory and selecting the right context at the right time is the key to optimizing performance.

### 2. New Technical Skills Acquired
- Mastered the architectural model of **Amazon Bedrock AgentCore** and how to wrap existing resources (Lambda, REST APIs, MCP Servers) into standardized tools.
- Understood how to set up Inbound/Outbound Auth flows with JWT/OAuth for AI systems.
- Learned how to apply the **Strands** framework to control Agent loops and combine **OpenTelemetry / AWS X-Ray / CloudWatch** to trace and debug each tool invocation as transparently as debugging a traditional API.

### 3. Soft Skills and Practical Experience
- **Deep Comprehension and Systematization:** Maintaining high focus across multiple intensive technical sessions helped me sharpen my ability to filter and synthesize core information effectively.
- **Critical Questioning and Production-Ready Thinking:** Observing how speakers analyzed real-world production failure scenarios broadened my perspective from a student writing working code to an engineer building resilient, sustainable systems.

---

## Event Photos

![Event Participation Photo](../../../static\images\4-EventParticipation\event3\IMG_20261114_122141.jpg)