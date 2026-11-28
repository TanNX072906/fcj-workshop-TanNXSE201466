---
title: "Event 1 - Kickoff FCAJ Buildrathon 2026"
date: 2026-09-26
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Summary Report: “Kickoff FCAJ Buildrathon 2026: Code the Future with CMC Global”

> 📌 **Event Link:** [Buildrathon Kickoff: Code the Future with CMC Global (Luma)](https://luma.com/8fe9vvps)  
> 📅 **Date & Time:** 09:00 – 11:20, September 26, 2026  
> 📍 **Location:** AWS Vietnam Office — 26th Floor, Bitexco Financial Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City  
> 🙋 **Role:** Attendee  

---

### Event Objectives

- Officially launch the 6-month **FCAJ Buildrathon 2026 (Season 01)** journey for the AI & Cloud community in Vietnam, bringing together over 300 builders.
- Introduce the Buildrathon goals, format, judging criteria, and an overview of AWS Cloud, Generative AI, and AI Agents.
- Connect students and aspiring Cloud/AI engineers directly with **CMC Global's HR team** to explore real career opportunities.
- Share practical insights on designing and building a **Chatbot / AI Agent to assist Support teams** in enterprise environments.

---

### Speakers & Partners

- **CMC Global HR Team:** Shared recruitment directions, open job opportunities, and hosted 1-on-1 career fast-track networking sessions at the event.
- **Gia Hung:** Shared practical perspectives on the current Cloud/AI job market and what employers look for in candidates.
- **Lu Hoan Thien (AWS Study Group):** Shared the *"Pay It Forward"* community spirit and the 6-month direction of FCAJ Buildrathon 2026.
- **Bui Truong Nhat (Tech Lead, CMC Global):** Shared the technical journey of building **Triage Bot** to assist the Support team, from **Idea to Production**.

---

### Key Highlights

#### 1. FCAJ Buildrathon 2026 Kickoff & Networking (09:00 – 09:45)
- Overview of **FCAJ Buildrathon 2026 Season 01**: participation guidelines, 6-month roadmap, evaluation criteria, and expectations for building practical solutions on AWS.
- **Ice-breaking session** allowing attendees to network, share their technical backgrounds, and form teams for upcoming challenges.

#### 2. Career Opportunities with CMC Global HR
- Representatives from **CMC Global's HR team** introduced the company's engineering culture, Cloud/AI projects, and open roles for students, freshers, and junior engineers.
- **1-on-1 career networking** with CMC Global HR gave attendees direct feedback on resumes, required skills, and fast-track recruitment paths.

#### 3. Technical Deep-Dive by Bui Truong Nhat (Tech Lead, CMC Global) — Triage Bot from Idea to Production
- **Stage 1 — Idea & Problem Scoping:** Started from the Support team's pain point of manually triaging repetitive tickets. Scoped **Triage Bot** with clear responsibilities: ingesting incoming requests, classifying severity/category, suggesting resolutions from internal docs, and routing to the right owner.
- **Stage 2 — PoC & Core Technical Architecture:**
  - **RAG & Knowledge Pipeline:** Normalized historical tickets, runbooks, and FAQs into vector embeddings so the bot retrieves grounded internal context instead of relying on model memory.
  - **Structured Output & Routing:** Designed strict prompt schemas (JSON) extracting `category`, `severity`, and `confidence_score` for seamless integration with the Support ticketing workflow.
- **Stage 3 — Production Hardening:**
  - **Guardrails & Human-in-the-Loop:** Enforced confidence thresholds—when uncertain or handling critical incidents, the bot falls back to human Support engineers with a summarized context to prevent hallucinations.
  - **Latency, Cost & Security:** Optimized context size and cached frequent queries to lower latency and token costs, while sanitizing sensitive data (PII) before LLM calls.
  - **Observability & Continuous Evaluation:** Logged interactions, tracked triage accuracy, and collected Support team feedback to iteratively refine prompts and refresh the Knowledge Base.

---

### Key Takeaways & Outcomes

- **Practical Chatbot / AI Agent mindset:** Learned that an effective Support Chatbot starts with understanding the Support team's workflow, data quality, and output guardrails rather than focusing solely on the model.
- **Clearer career direction:** Gained concrete insights into what **CMC Global** looks for in Cloud/AI candidates, helping me align my portfolio, projects, and skill preparation.
- **Real-world engineering lessons:** Technical sharing from Bui Truong Nhat on taking Triage Bot from Idea to Production provided actionable ideas that I can apply directly when integrating GenAI features into **Project F**.
- **Community networking:** Connected with fellow AWS and AI builders in the First Cloud AI Journey community.

---

### Event Photos
![Event photo](../../../static/images/4-EventParticipation/event1/image_event1.jpg)

> Overall, **Kickoff FCAJ Buildrathon 2026** delivered incredible energy alongside 300+ builders, deepened my understanding of how to design a Chatbot for Support teams, and opened up valuable career insights with CMC Global.
