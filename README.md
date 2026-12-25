# 🧠 CampusMind AI — Intelligent Multi-Agent Examination & Academic Coordination System

<p align="center">
  <img src="https://img.shields.io/badge/Project-Day%2004-6366F1?style=for-the-badge" alt="Day 04">
  <img src="https://img.shields.io/badge/n8n-Workflow%20Automation-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n">
  <img src="https://img.shields.io/badge/Architecture-Multi--Agent-8B5CF6?style=for-the-badge" alt="Multi-Agent">
  <img src="https://img.shields.io/badge/Agents-5-0EA5E9?style=for-the-badge" alt="5 Agents">
  <img src="https://img.shields.io/badge/LLMs-Claude%20%7C%20DeepSeek%20%7C%20Gemini-4285F4?style=for-the-badge" alt="Multi-Model">
  <img src="https://img.shields.io/badge/Status-Implemented-22C55E?style=for-the-badge" alt="Status">
</p>

<p align="center">
  <b>Plan Smarter. Detect Conflicts. Coordinate Academics.</b>
</p>

---

## 📌 Project Introduction

**CampusMind AI** is an AI-powered examination planning and academic coordination system built with **n8n**, **multiple AI models**, and **specialized AI Agents**.

It automates important stages of examination management through **five interconnected agents**. Each agent has a dedicated responsibility: academic data extraction, timetable scheduling, resource allocation, conflict detection, and final report generation.

By combining multiple AI models with specialized tools, CampusMind AI demonstrates how multi-agent orchestration can support complex academic planning workflows.

### 🔎 Quick Facts

| | |
|---|---|
| 📦 **Project** | CampusMind AI |
| ⚙️ **Platform** | n8n |
| 🧠 **Architecture** | Sequential Multi-Agent (5 agents) |
| ✨ **Models** | Anthropic Claude, DeepSeek, Google Gemini |
| 🧰 **Custom Tools** | Day Finder, Clash Checker (JavaScript) |
| 🗂️ **Memory** | Separate memory per agent (Memory 1–5) |
| 📅 **Training Stage** | Four-Day Agentic AI & n8n Training |

> ⚠️ **Proposal, not final authority:** The workflow generates a **proposed** examination report. It has no human approval step and no database, so schedules should be reviewed before they are published. See [Limitations](#️-current-implementation-and-limitations).

---

## 🎯 Problem Definition

Planning college examinations means coordinating many requirements at once:

- 📚 Subjects and student information
- 📅 Examination dates and holidays
- 🗓️ Timetable preparation
- 🏛️ Examination halls and seating capacity
- 👩‍🏫 Faculty and invigilator allocation
- ⚠️ Scheduling conflicts and resource availability
- 📄 Final examination reports and student notifications

Managing these manually is time-consuming and error-prone.

> **Core problem:** How can AI help coordinate a multi-step academic planning process where each step depends on the output of the previous one?
>
> **Proposed approach:** Use a sequential multi-agent architecture in n8n, where each specialized agent processes the output of the previous agent.

---

## 💡 Project Goals

1. Automate academic information extraction
2. Generate examination timetables from supplied data
3. Allocate examination rooms and invigilators
4. Identify potential scheduling and resource conflicts
5. Evaluate examination risks
6. Generate consolidated examination reports
7. Prepare student-facing examination notices
8. Demonstrate multi-agent orchestration using n8n

---

## 📸 Project Showcase

### 🧩 Workflow Overview

<div align="center">


<img width="1642" height="922" alt="image" src="https://github.com/user-attachments/assets/d1dae052-7fef-47f5-82c0-0db6696b2664" />

</div>

<br>

### 🎬 Full Execution Demo

A walkthrough of an examination request moving through all five agents to the final report.

https://github.com/user-attachments/assets/8d2f1a29-e4c6-4d36-81bb-f87bd289db00

---

## 🏗️ Multi-Agent Architecture

Five specialized agents are connected in a sequence. Each agent has its own language model, memory, and (where needed) tool, connected as AI connections.

```mermaid
flowchart TD
    A["User Examination Request"]
    B["Chat Trigger"]

    C["Agent 01<br/>Academic Data Agent"]
    D["Agent 02<br/>Scheduling Agent"]
    E["Agent 03<br/>Resource Agent"]
    F["Agent 04<br/>Prediction Agent"]
    G["Agent 05<br/>Coordinator Agent"]

    H["Edit Fields"]
    I["Final Examination Report"]

    A --> B --> C --> D --> E --> F --> G --> H --> I

    C1["Anthropic Model<br/>Memory 1 + Calculator 1"]
    D1["DeepSeek Model<br/>Memory 2 + Day Finder"]
    E1["Anthropic Model<br/>Memory 3 + Calculator 3"]
    F1["Gemini 3.1 Flash Lite<br/>Memory 4 + Clash Checker"]
    G1["Gemini 3.5 Flash Lite<br/>Memory 5 + Calculator 5"]

    C1 -.-> C
    D1 -.-> D
    E1 -.-> E
    F1 -.-> F
    G1 -.-> G

    classDef input fill:#172554,stroke:#1e3a8a,color:#ffffff
    classDef agent fill:#6D28D9,stroke:#4c1d95,color:#ffffff
    classDef support fill:#B45309,stroke:#78350f,color:#ffffff
    classDef output fill:#0F766E,stroke:#115e59,color:#ffffff

    class A,B input
    class C,D,E,F,G agent
    class C1,D1,E1,F1,G1 support
    class H,I output
```

> Dotted lines are AI connections (language model, memory, tools), not ordinary sequential execution.

---

## 🤖 The Five Agents

### 1️⃣ Agent 01 — Academic Data Agent

**Responsibility:** Extracts and organizes academic information from the user's request.

**Tasks:**

- Identify examination subjects
- Extract student numbers
- Identify examination rooms and seating capacity
- Extract teacher information
- Identify examination dates
- List holidays explicitly provided by the user
- Calculate student totals when required

**Connected components:** Anthropic Chat Model, Memory 1, Calculator 1

> 💡 It flags missing information instead of inventing academic data.

---

### 2️⃣ Agent 02 — Scheduling Agent

**Responsibility:** Creates an examination timetable from the extracted academic information.

**Tasks:**

- Prepare examination dates
- Organize subjects into a timetable
- Avoid scheduling multiple exams on the same day
- Skip supplied holidays
- Avoid Sundays
- Determine weekdays using the Day Finder tool

**Connected components:** DeepSeek Chat Model, Memory 2, Day Finder

---

### 3️⃣ Agent 03 — Resource Agent

**Responsibility:** Assigns examination resources to scheduled examinations.

**Tasks:**

- Allocate examination rooms
- Assign invigilators
- Check room seating capacity against student numbers
- Consider resource availability
- Identify potential double-booking issues

**Connected components:** Anthropic Chat Model, Memory 3, Calculator 3

---

### 4️⃣ Agent 04 — Prediction Agent

**Responsibility:** Reviews the examination plan and identifies potential conflicts and risks.

**Tasks:**

- Examine the generated timetable
- Check for scheduling issues
- Run the Clash Checker tool
- Identify missing information and potential errors
- Assign a risk level with reasons

| Risk Level | Meaning |
|---|---|
| 🟢 **LOW** | Few or no issues found |
| 🟡 **MEDIUM** | Some issues need attention |
| 🔴 **HIGH** | Significant issues need review |

**Connected components:** Gemini 3.1 Flash Lite, Memory 4, Clash Checker

---

### 5️⃣ Agent 05 — Coordinator Agent

**Responsibility:** Consolidates the outputs of the previous agents into a final examination report.

**Tasks:**

- Prepare the consolidated examination timetable
- Summarize room allocations
- Summarize invigilator assignments
- Include identified risks
- Highlight problems requiring human attention
- Prepare a short student examination notice
- Calculate totals when required

**Connected components:** Gemini 3.5 Flash Lite, Memory 5, Calculator 5

---

## 🔗 Workflow Connections

| Stage | Component | Role |
|---|---|---|
| 01 | Chat Trigger | Receives the examination request |
| 02 | Academic Data Agent | Extracts and organizes data |
| 03 | Scheduling Agent | Builds the timetable |
| 04 | Resource Agent | Allocates rooms and invigilators |
| 05 | Prediction Agent | Checks conflicts and assigns risk |
| 06 | Coordinator Agent | Produces the final report |
| 07 | Edit Fields | Prepares the Coordinator's output for the workflow response |

---

## 🧰 Supporting Tools and Memory

| Component | Connected Agent | Purpose |
|---|---|---|
| 🧮 **Calculator 1** | Academic Data | Student total calculations |
| 📅 **Day Finder** | Scheduling | Determines the weekday from a date |
| 🧮 **Calculator 3** | Resource | Seating capacity calculations |
| ⚠️ **Clash Checker** | Prediction | Checks timetable data for conflicts |
| 🧮 **Calculator 5** | Coordinator | Final report calculations |
| 🗂️ **Memory 1–5** | All five agents | Separate conversational context per agent |

### 📅 Day Finder

A custom JavaScript tool. It accepts a date in `YYYY-MM-DD` format and returns its weekday.

### ⚠️ Clash Checker

A custom JavaScript tool that accepts a JSON array with these fields:

| Field | Description |
|---|---|
| `Subject` | Name of the examination subject |
| `Date` | Examination date |
| `Room` | Assigned room |
| `Teacher` | Assigned invigilator or teacher |

It checks for missing fields and detects multiple entries scheduled on the same date.

### 🗂️ Memory Architecture

Each agent has its own memory connection and session key. This keeps the conversational context of the five agents separate.

---

## 🤖 AI Model Configuration

Different models are assigned to different stages of the workflow.

| Agent | AI Model |
|---|---|
| 1️⃣ Academic Data Agent | Anthropic Claude Sonnet 5 |
| 2️⃣ Scheduling Agent | DeepSeek |
| 3️⃣ Resource Agent | Anthropic Claude Sonnet 5 |
| 4️⃣ Prediction Agent | Google Gemini 3.1 Flash Lite |
| 5️⃣ Coordinator Agent | Google Gemini 3.5 Flash Lite |

This demonstrates a **multi-model approach**, where different AI models are assigned to specialized responsibilities.

---

## 🔄 How the Workflow Operates

### Step 1 — User Input

The user submits examination requirements through the n8n Chat Trigger. The input may contain subjects, student counts, examination dates, available rooms, seating capacities, teachers, and holidays.

### Step 2 — Academic Data Extraction

The Academic Data Agent extracts and organizes the supplied information, and identifies missing information instead of inventing academic data.

### Step 3 — Timetable Generation

The Scheduling Agent receives the original request and the previous agent's output. It prepares a timetable that considers the supplied holidays and weekday restrictions.

### Step 4 — Resource Allocation

The Resource Agent receives the timetable and academic information. It assigns rooms and invigilators while considering seating requirements and availability.

### Step 5 — Conflict Detection and Risk Prediction

The Prediction Agent reviews the generated plan and invokes the Clash Checker tool. It identifies potential issues and assigns risk levels with explanations.

### Step 6 — Final Coordination

The Coordinator Agent consolidates the previous output into the final report. The **Edit Fields** node prepares the Coordinator's output for the workflow response.

---

## 💬 Example Use Case

### 🏫 College Examination Planning

A college administrator provides subjects, student counts, available halls, invigilators, examination dates, and holidays. CampusMind AI processes the request through its five-agent pipeline.

**Expected output:**

1. 📋 Extracted academic information
2. 🗓️ Proposed examination timetable
3. 🏛️ Room and invigilator allocation
4. ⚠️ Conflict and risk report
5. 📄 Consolidated examination report
6. 📢 Draft student examination notice

> The quality and completeness of the output depend on the information supplied and the accuracy of each agent's processing.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| ⚡ **n8n** | Workflow automation and orchestration |
| ✨ **Anthropic Claude** | Academic data extraction and resource planning |
| 🧠 **DeepSeek** | Examination timetable generation |
| 🔷 **Google Gemini** | Risk analysis and final coordination |
| 🟨 **JavaScript** | Custom date and conflict-checking tools |
| 🤖 **AI Agents** | Specialized task execution |
| 🗂️ **Simple Memory** | Agent-specific conversational context |
| 🧮 **Calculator** | Mathematical operations |
| 📄 **JSON** | Workflow export and configuration |

---

## 🚀 Installation and Setup

### 📋 Prerequisites

- An n8n instance (local or cloud)
- Anthropic API access, or a supported AI Gateway configuration
- DeepSeek API access, or a supported AI Gateway configuration
- Google Gemini API credentials
- Internet connectivity

### Step 1 — Import the Workflow

Import `campusmind-ai.json` into your n8n instance.

### Step 2 — Configure the AI Models

Configure your own credentials for:

- Anthropic Chat Model
- DeepSeek Chat Model
- Google Gemini Chat Models

### Step 3 — Verify Agent Connections

Make sure each agent has the correct language model, memory, and tools connected.

### Step 4 — Verify the Custom Tools

Test the **Day Finder** and **Clash Checker** tools on their own, and verify that the calculators return correct results.

### Step 5 — Execute the Workflow

Open the chat, submit examination planning requirements, review each agent's output, and verify the final consolidated report.

> 🔐 **Note:** Never publish API keys or credentials in the workflow export. Configure your own after importing.

---

## ⚠️ Current Implementation and Limitations

The workflow demonstrates sequential multi-agent examination planning, with some validation limitations.

| Area | Current Implementation |
|---|---|
| 📋 Academic data extraction | AI Agent |
| 🗓️ Timetable generation | AI Agent |
| 🏛️ Room allocation | AI Agent |
| 👩‍🏫 Invigilator allocation | AI Agent |
| ⚠️ Risk assessment | AI Agent with Clash Checker |
| 📄 Final report | Coordinator Agent |
| ✅ Human approval | Not implemented |
| 🗄️ Database persistence | Not implemented |

### 🔧 Important Technical Limitations

1. **Clash Checker scope:** The code detects multiple exams on the same date globally. It does not check whether the same students are enrolled in both exams.
2. **Resource conflict validation:** The tool accepts room and teacher fields, but its current code does not independently detect room or teacher double-booking.
3. **Risk assessment:** Risk levels are generated by the Prediction Agent. They are not computed by a formal risk-scoring algorithm.
4. **Model availability:** The configured model names and credentials must be valid and accessible in your n8n instance.
5. **Human approval:** The workflow produces a proposed report but has no administrative approval step before official schedules are published.
6. **Data persistence:** There is no database for permanently storing schedules or historical allocations.

---

## 🔮 Future Enhancements

The following are proposed improvements, not current capabilities.

- [ ] Student-level examination clash detection
- [ ] Room and invigilator availability validation
- [ ] Genetic Algorithm-based timetable optimization
- [ ] PostgreSQL integration for academic data management
- [ ] Administrative approval and publishing workflow
- [ ] Automated student notifications
- [ ] PDF examination timetable generation
- [ ] Interactive examination dashboard
- [ ] Historical examination analytics
- [ ] Langfuse integration for observability
- [ ] Promptfoo integration for agent evaluation

---

## 🧠 Technical Concepts Demonstrated

| Concept | Description |
|---|---|
| 🤖 **Multi-Agent Architecture** | Splitting a complex task across specialized agents |
| 🔗 **Sequential Orchestration** | Each agent consumes the previous agent's output |
| 🧠 **Multi-Model Integration** | Using Claude, DeepSeek, and Gemini in one workflow |
| 🟨 **Custom JavaScript Tools** | Building Day Finder and Clash Checker tools for agents |
| 🗂️ **Agent-Specific Memory** | Separate memory and session keys per agent |
| ⚠️ **Conflict Detection & Risk Assessment** | Reviewing a plan and flagging issues |
| 📄 **Report Generation** | Consolidating multiple outputs into one report |

---

## 🎓 Training Journey and Acknowledgement

This implementation is part of a **Four-Day Hands-on Agentic AI and n8n Training Journey**, which explored AI-powered workflow automation, agent architecture, integrations, and intelligent applications.

| Contribution | Name |
|---|---|
| 🎓 **Trainer and Technical Guidance** | Santhosh NC |
| 🤖 **AI Learning Assistant** | Sam |

---

## 💭 Project Philosophy

> *Examination planning is not just about assigning dates. It is about coordinating students, subjects, rooms, faculty, and academic constraints.*

---

## 👨‍💻 Developer

<div align="center">

### ⚡ Lalith Krish

**AI & Data Science Engineer**

*Building intelligent systems • AI applications • Geospatial intelligence • Data-driven solutions*

<br>

<a href="mailto:lalithkrish2006@gmail.com">
  <img src="https://img.shields.io/badge/📧%20Email-lalithkrish2006%40gmail.com-EA4335?style=for-the-badge" alt="Email">
</a>
<a href="https://www.linkedin.com/in/lalithkrish-data/">
  <img src="https://img.shields.io/badge/LinkedIn-Lalith%20Krish-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
</a>
<a href="https://github.com/Lalithkrish06">
  <img src="https://img.shields.io/badge/GitHub-Lalithkrish06-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
</a>
<a href="https://lalithkrish.dev/">
  <img src="https://img.shields.io/badge/🌐%20Portfolio-lalithkrish.dev-000000?style=for-the-badge" alt="Portfolio">
</a>

</div>

---

## ⭐ Support the Project

If you find this project useful or inspiring:

⭐ Star the repository<br>
🍴 Fork the project<br>
🐛 Report issues<br>
💡 Suggest improvements<br>
📢 Share the project

Your support helps the project grow. 🚀

---

<div align="center">

### 🧠 CampusMind AI

**Intelligent Coordination for Smarter Examination Management.**

Built with ❤️ using n8n, Claude, DeepSeek & Gemini.

⭐ **Thanks for visiting!** ⭐

</div>
