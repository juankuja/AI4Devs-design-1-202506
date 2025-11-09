## 1. LTI Applicant Tracking System (ATS) — Product Overview


### 1. Brief Description

The **LTI Applicant Tracking System (ATS)** is a next-generation recruitment platform designed to help organizations **hire faster, smarter, and more collaboratively**.
It combines intuitive design, real-time teamwork, and AI-driven automation to simplify every step of the hiring process — from posting a job to onboarding a new hire.

Unlike traditional ATS platforms, which are often slow, complex, and disconnected, LTI ATS provides a **modern, AI-enhanced, and collaborative experience** that empowers recruiters and hiring managers to work seamlessly together in one intelligent workspace.

---

### 2. Added Value & Competitive Advantages

The LTI ATS differentiates itself through four strategic pillars that elevate its performance beyond current market offerings:

#### **A. Efficiency & Usability**

* **Modern, intuitive interface:** A clean and responsive UI designed for speed and simplicity, reducing training time and boosting recruiter productivity.
* **Instant setup and configuration:** Start posting jobs and tracking candidates within minutes.
* **Unified candidate timeline:** Centralized view of every candidate’s journey, from application to hire.

#### **B. Real-Time Collaboration**

* **Live feedback and commenting:** Multiple recruiters and hiring managers can interact in real time within the same candidate profile.
* **Activity feed:** Transparent updates of every action across the hiring process.
* **Task management:** Assign, track, and complete recruiting tasks collaboratively.

#### **C. Automation & Workflow Intelligence**

* **No-code workflow builder:** Easily automate repetitive tasks such as email notifications, interview scheduling, and status changes.
* **Adaptive automation:** The system learns from user behavior and suggests optimizations to the workflow.
* **Smart templates:** Pre-built templates for job descriptions, interview questions, and communication.

#### **D. AI Assistance**

* **AI-powered resume parsing:** Automatically extracts and structures key candidate information.
* **Semantic candidate matching:** Matches candidates to roles using meaning-based analysis, not just keywords.
* **AI-generated summaries:** Quickly understand candidate profiles and fit with role requirements.
* **Bias detection (future feature):** Alerts users to potentially biased language or patterns.

#### **E. Data-Driven Insights**

* **Recruitment analytics:** Real-time insights into funnel efficiency, time-to-hire, and source performance.
* **Predictive analytics (roadmap):** Anticipate bottlenecks and hiring needs before they occur.
* **Custom KPIs:** Users can define their own key performance metrics and generate reports on demand.

#### **F. Integration & Scalability**

* **API-first architecture:** Easy integration with HRIS, payroll, and communication tools.
* **Cloud-native and scalable:** Built to grow with organizations of any size.
* **Enterprise-ready security:** Role-based access, encryption, and compliance with GDPR/CCPA standards.

---

### 3. Overview of Main Functions

Below is an overview of the **core functional areas** that define the LTI ATS product:

#### **1. Job Management**

* Create and publish job openings across multiple channels.
* Manage and organize requisitions by team, department, or region.

#### **2. Candidate Management**

* Centralized database of applicants and prospects.
* Resume parsing and structured profile creation.
* Candidate timeline showing communication, feedback, and stage history.

#### **3. Workflow & Automation**

* Visual pipeline builder to customize hiring stages.
* Trigger-based automations (e.g., move to “Interview” → send confirmation email).
* Smart templates for recurring communications.

#### **4. Collaboration Tools**

* Real-time commenting, mentions, and feedback sharing.
* Activity feed and notification center for updates.
* Shared evaluation forms and scorecards.

#### **5. AI & Intelligence Layer**

* AI resume parsing and summarization.
* Semantic candidate-job matching.
* AI suggestions for job descriptions and interview questions.
* Planned: bias detection and predictive hiring analytics.

#### **6. Communication Hub**

* Integrated messaging (email, chat, calendar sync).
* Automated interview scheduling with calendar integration.
* Candidate portal for status tracking and updates.

#### **7. Analytics & Reporting**

* Dashboards for performance metrics and hiring funnel analysis.
* Customizable reports for efficiency, source tracking, and recruiter activity.
* Exportable data for HR teams and leadership reporting.

#### **8. Integrations & Security**

* API-first design for third-party integrations (HRIS, background checks, etc.).
* Enterprise-level data security and role-based permissions.
* Compliance with international data protection standards.

---

**In summary**, the LTI ATS is built to redefine recruitment technology through **AI-enhanced efficiency, deep collaboration, and flexible automation**, offering HR teams a smarter, faster, and more connected hiring experience.

---

## 2. Lean Canvas

<!-- Lean Canvas Diagram Placeholder -->
![Lean Canvas Diagram](./lean-canvas-lti.svg)

---

## 3. Use Cases

### **Use Case 1: Job Creation and Publishing**

#### 🎯 Objective

Allow recruiters and hiring managers to create, approve, and publish job postings efficiently.

#### 👥 User Roles

* **Visitor:** Can view public job listings only.
* **Recruiter (Logged-in):** Creates and manages job postings.
* **Hiring Manager (Logged-in):** Reviews and approves job postings.
* **Administrator (Logged-in):** Configures job templates and monitors compliance.

#### ⚙️ Actions

| Step | Action                                       | Role                      | Dependencies                              |
| ---- | -------------------------------------------- | ------------------------- | ----------------------------------------- |
| 1    | Log in to the system                         | Recruiter, Hiring Manager | Requires **authentication**               |
| 2    | Create new job requisition                   | Recruiter                 | Requires **role permission**              |
| 3    | Fill job details (title, requirements, etc.) | Recruiter                 | Requires **job template or manual entry** |
| 4    | Submit for approval                          | Recruiter                 | Requires **authentication**               |
| 5    | Review and approve job post                  | Hiring Manager            | Depends on **submitted requisition**      |
| 6    | Publish job post to platforms                | Recruiter                 | Requires **approval**                     |
| 7    | View public job postings                     | Visitor                   | No authentication required                |

#### 🔄 Dependencies

* Publishing requires **approval**.
* Job creation and management require **authentication**.
* Job listing viewing available to **visitors**.

#### Diagram

```plantuml
@startuml
title Use Case 1: Job Creation and Publishing

actor Visitor
actor "Recruiter (Logged-in)" as Recruiter
actor "Hiring Manager (Logged-in)" as Manager
actor "Administrator (Logged-in)" as Admin

rectangle "LTI ATS System" {
  usecase "View Public Job Listings" as UC1
  usecase "Create Job Requisition" as UC2
  usecase "Submit for Approval" as UC3
  usecase "Approve Job Posting" as UC4
  usecase "Publish Job to Channels" as UC5
  usecase "Manage Job Templates" as UC6
}

Visitor --> UC1
Recruiter --> UC2
Recruiter --> UC3
Manager --> UC4
Recruiter --> UC5
Admin --> UC6

UC5 --> UC4 : <<requires approval>>
UC3 --> UC2 : <<depends on>>
UC2 --> UC6 : <<uses template>>
@enduml
```

---

### **Use Case 2: Candidate Management and Evaluation**

#### 🎯 Objective

Manage candidate applications and evaluations through the hiring pipeline.

#### 👥 User Roles

* **Visitor:** Can view job listings and start registration.
* **Candidate (Logged-in):** Applies for jobs and tracks status.
* **Recruiter (Logged-in):** Manages and advances candidates in the pipeline.
* **Hiring Manager (Logged-in):** Evaluates candidates and gives feedback.
* **Administrator (Logged-in):** Oversees process and access control.

#### ⚙️ Actions

| Step | Action                                      | Role           | Dependencies                              |
| ---- | ------------------------------------------- | -------------- | ----------------------------------------- |
| 1    | View available job openings                 | Visitor        | No authentication required                |
| 2    | Register and apply for a job                | Candidate      | Requires **registration**                 |
| 3    | AI parses and structures candidate data     | System         | Triggered by **application submission**   |
| 4    | Review and advance candidate in pipeline    | Recruiter      | Requires **authenticated session**        |
| 5    | Assign interview tasks and forms            | Recruiter      | Requires **candidate in active pipeline** |
| 6    | Conduct interview and submit feedback       | Hiring Manager | Requires **assigned evaluation**          |
| 7    | Aggregate evaluations and compute fit score | System (AI)    | Depends on **completed feedback**         |
| 8    | Notify candidate of decision                | Recruiter      | Requires **approval**                     |
| 9    | Track application status                    | Candidate      | Requires **authentication**               |

#### 🔄 Dependencies

* Application submission requires **registration**.
* Feedback requires **assigned evaluation**.
* Notifications require **completed evaluations**.
* Portal tracking requires **authentication**.

#### Diagram

```plantuml
@startuml
title Use Case 2: Candidate Management and Evaluation

actor Visitor
actor "Candidate (Logged-in)" as Candidate
actor "Recruiter (Logged-in)" as Recruiter
actor "Hiring Manager (Logged-in)" as Manager
actor "Administrator (Logged-in)" as Admin
actor "AI Engine" as AI

rectangle "LTI ATS System" {
  usecase "View Job Openings" as UC1
  usecase "Register & Apply" as UC2
  usecase "Parse Resume Data" as UC3
  usecase "Review Candidate" as UC4
  usecase "Assign Interviews" as UC5
  usecase "Provide Feedback" as UC6
  usecase "Aggregate Evaluations" as UC7
  usecase "Send Offer/Rejection" as UC8
  usecase "Track Application Status" as UC9
}

Visitor --> UC1
Candidate --> UC2
AI --> UC3
Recruiter --> UC4
Recruiter --> UC5
Manager --> UC6
AI --> UC7
Recruiter --> UC8
Candidate --> UC9

UC3 --> UC2 : <<triggered by application>>
UC7 --> UC6 : <<depends on feedback>>
UC8 --> UC7 : <<depends on evaluation>>
UC9 --> UC2 : <<requires authentication>>
@enduml
```

---

### **Use Case 3: Workflow Automation and Collaboration**

#### 🎯 Objective

Automate tasks and facilitate real-time collaboration among hiring participants.

#### 👥 User Roles

* **Recruiter (Logged-in):** Configures workflows and automations.
* **Hiring Manager (Logged-in):** Collaborates through comments, approvals.
* **Administrator (Logged-in):** Oversees access rights and automation rules.
* **System (AI):** Suggests optimizations based on user activity.

#### ⚙️ Actions

| Step | Action                                | Role                      | Dependencies                            |
| ---- | ------------------------------------- | ------------------------- | --------------------------------------- |
| 1    | Log in to access workflow panel       | Recruiter                 | Requires **authentication**             |
| 2    | Create automation rule                | Recruiter                 | Requires **existing workflow**          |
| 3    | Assign tasks and deadlines            | Recruiter                 | Requires **existing job requisition**   |
| 4    | Collaborate via comments and mentions | Recruiter, Hiring Manager | Requires **shared access context**      |
| 5    | Suggest optimizations                 | System (AI)               | Depends on **historical user activity** |
| 6    | Track automation performance          | Administrator, Recruiter  | Depends on **active automations**       |

#### 🔄 Dependencies

* Workflow creation requires **authentication**.
* Collaboration requires **shared access** to entities.
* AI suggestions depend on **historical data**.

#### Diagram

```plantuml
@startuml
title Use Case 3: Workflow Automation and Collaboration

actor "Recruiter (Logged-in)" as Recruiter
actor "Hiring Manager (Logged-in)" as Manager
actor "Administrator (Logged-in)" as Admin
actor "AI Engine" as AI

rectangle "LTI ATS System" {
  usecase "Access Workflow Panel" as UC1
  usecase "Create Automation Rules" as UC2
  usecase "Assign Tasks & Deadlines" as UC3
  usecase "Collaborate (Comments, Mentions)" as UC4
  usecase "Suggest Workflow Optimizations" as UC5
  usecase "Monitor Automation Performance" as UC6
}

Recruiter --> UC1
Recruiter --> UC2
Recruiter --> UC3
Manager --> UC4
AI --> UC5
Admin --> UC6

UC2 --> UC1 : <<requires authentication>>
UC3 --> UC2 : <<requires existing workflow>>
UC4 --> UC3 : <<requires shared context>>
UC5 --> UC4 : <<depends on user activity>>
@enduml
```

---

## 4. Data Model

# 🧩 **LTI ATS — Data Model Entities**

## 📘 **1. Core Business Entities**

These represent the **main objects** of the recruitment lifecycle — the central data around which the system operates.

| Entity                  | Description                                                                                                                                                                         |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Job**                 | Represents an open position or requisition. Contains title, department, location, job description, requirements, and metadata such as posting date, status, and assigned recruiter. |
| **JobTemplate**         | Predefined structure for job postings used to standardize requisitions.                                                                                                             |
| **Candidate**           | Represents an applicant or prospect. Stores personal details, contact info, resume data, skills, and candidate source.                                                              |
| **Application**         | The link between a **Candidate** and a **Job**. Includes applied date, status (e.g., New, Interview, Offer), and related communications or evaluations.                             |
| **Interview**           | Represents a scheduled interview, linked to both **Candidate** and **Job**. Contains interviewer list, date/time, format (onsite, virtual), and outcome.                            |
| **Evaluation**          | Feedback submitted by interviewers or hiring managers after an interview. Includes scores, comments, and recommendation.                                                            |
| **Offer**               | Represents a job offer made to a candidate. Includes salary, start date, offer status, and approvals.                                                                               |
| **HiringPipelineStage** | Defines stages (e.g., Applied, Screening, Interview, Offer, Hired) used within a **Workflow**.                                                                                      |
| **Workflow**            | Configurable pipeline that defines the sequence of hiring stages for a given job type or department.                                                                                |

---

## 👥 **2. User & Access Entities**

These define **who uses the system** and **how permissions** and **collaboration** are managed.

| Entity          | Description                                                                                  |
| --------------- | -------------------------------------------------------------------------------------------- |
| **User**        | Core user account with authentication credentials and profile details.                       |
| **Role**        | Defines the functional role of a user (Recruiter, Hiring Manager, Administrator, Candidate). |
| **Permission**  | Defines granular access rights (create job, view candidates, approve offers, etc.).          |
| **Team**        | Represents a group of users collaborating on one or more job requisitions.                   |
| **ActivityLog** | Tracks all user actions for auditing and collaboration feeds.                                |
| **Comment**     | Real-time feedback or note attached to a **Candidate**, **Job**, or **Application**.         |
| **Task**        | Represents assigned work items (e.g., “Review candidate profile”, “Approve job post”).       |

---

## 🔄 **3. Automation & AI Entities**

These define how the system automates workflows and uses machine learning for optimization.

| Entity                  | Description                                                                                     |
| ----------------------- | ----------------------------------------------------------------------------------------------- |
| **AutomationRule**      | Defines a “trigger → action” rule (e.g., “When candidate moves to Interview → Send email”).     |
| **TriggerEvent**        | Defines the initiating event for an automation (status change, feedback submission, etc.).      |
| **AutomationAction**    | Defines the result of a triggered rule (email, status update, task assignment).                 |
| **AIModel**             | Represents an internal AI service for parsing, matching, or prediction.                         |
| **ResumeParsingResult** | Structured data extracted from uploaded resumes (skills, experience, education).                |
| **SemanticMatch**       | Stores candidate–job compatibility scores produced by AI.                                       |
| **AISuggestion**        | Recommendations generated by the AI (e.g., job description improvement, workflow optimization). |

---

## 💬 **4. Communication Entities**

These handle internal and external communications between users and candidates.

| Entity            | Description                                                              |
| ----------------- | ------------------------------------------------------------------------ |
| **Message**       | Represents an email or chat message sent through the ATS.                |
| **Notification**  | System-generated alert (task assigned, feedback received, etc.).         |
| **CalendarEvent** | Linked to interviews or meetings, synced with external calendar systems. |
| **Template**      | Predefined structure for emails, evaluations, or job descriptions.       |

---

## 📊 **5. Analytics & Reporting Entities**

These support insight generation, performance tracking, and data exports.

| Entity         | Description                                                           |
| -------------- | --------------------------------------------------------------------- |
| **Report**     | Generated document summarizing key KPIs or recruitment metrics.       |
| **Dashboard**  | User-configurable view of analytics and key indicators.               |
| **Metric**     | Atomic data point (e.g., Time-to-Hire, Conversion Rate).              |
| **DataSource** | Source of information for analytics (e.g., job data, candidate data). |

---

## 🔐 **6. Security & Integration Entities**

These ensure compliance, integrations, and secure data exchange.

| Entity               | Description                                                                          |
| -------------------- | ------------------------------------------------------------------------------------ |
| **APIKey**           | Access token for external integrations via API.                                      |
| **Integration**      | Configuration record for connected systems (HRIS, Payroll, Background Checks, etc.). |
| **AuditRecord**      | Detailed record of security-relevant actions.                                        |
| **ComplianceRecord** | Data for GDPR/CCPA compliance (e.g., candidate consent logs).                        |
| **Session**          | Tracks user sessions for authentication and activity tracing.                        |

---

## 🌐 **7. External Entities**

Entities not stored natively in the ATS but referenced through integrations.

| Entity                      | Description                                                            |
| --------------------------- | ---------------------------------------------------------------------- |
| **ExternalJobBoard**        | External platform (LinkedIn, Indeed, etc.) where jobs are published.   |
| **HRISSystem**              | Human Resources Information System for post-hire data synchronization. |
| **BackgroundCheckProvider** | External service for candidate screening.                              |
| **EmailServer**             | Manages outbound/inbound email through integrated channels.            |

---

## ✅ **Summary — Entity Group Overview**

| Category                   | Key Entities                                                                         |
| -------------------------- | ------------------------------------------------------------------------------------ |
| **Core Business**          | Job, Candidate, Application, Interview, Evaluation, Offer, Workflow                  |
| **User & Access**          | User, Role, Permission, Team, Comment, Task                                          |
| **Automation & AI**        | AutomationRule, TriggerEvent, AutomationAction, AIModel, SemanticMatch, AISuggestion |
| **Communication**          | Message, Notification, CalendarEvent, Template                                       |
| **Analytics**              | Report, Dashboard, Metric                                                            |
| **Security & Integration** | APIKey, Integration, AuditRecord, ComplianceRecord                                   |
| **External**               | ExternalJobBoard, HRISSystem, BackgroundCheckProvider                                |

---

### Diagram

```mermaid
erDiagram
    %% ================= CORE BUSINESS ENTITIES =================
    Job ||--o{ Application : has
    Job ||--o{ Interview : includes
    Job ||--o{ HiringPipelineStage : defines
    JobTemplate ||--o{ Job : templates

    Candidate ||--o{ Application : submits
    Candidate ||--o{ Interview : attends
    Candidate ||--o{ Evaluation : receives

    Application ||--o{ Interview : schedules
    Application ||--o{ Evaluation : gathers
    Application ||--o{ Offer : leads_to

    Workflow ||--o{ HiringPipelineStage : composed_of

    %% ================= USER & ACCESS ENTITIES =================
    User ||--o{ Role : assigned_to
    Role ||--o{ Permission : grants
    Team ||--o{ User : includes

    User ||--o{ ActivityLog : generates
    User ||--o{ Comment : writes
    User ||--o{ Task : assigned

    %% ================= AUTOMATION & AI ENTITIES =================
    AutomationRule ||--o{ TriggerEvent : triggers
    AutomationRule ||--o{ AutomationAction : executes

    AIModel ||--o{ ResumeParsingResult : produces
    AIModel ||--o{ SemanticMatch : computes
    AIModel ||--o{ AISuggestion : generates

    %% ================= COMMUNICATION ENTITIES =================
    User ||--o{ Message : sends
    User ||--o{ Notification : receives
    User ||--o{ CalendarEvent : schedules

    Template ||--o{ Message : formats
    Template ||--o{ Evaluation : standardizes

    %% ================= ANALYTICS & REPORTING ENTITIES =================
    Dashboard ||--o{ Report : displays
    Report ||--o{ Metric : includes
    Metric ||--o{ DataSource : collected_from

    %% ================= SECURITY & INTEGRATION ENTITIES =================
    Integration ||--o{ APIKey : uses
    Integration ||--o{ ExternalJobBoard : connects_to
    Integration ||--o{ HRISSystem : syncs_with
    Integration ||--o{ BackgroundCheckProvider : verifies

    User ||--o{ AuditRecord : logs
    User ||--o{ ComplianceRecord : maintains

    Session ||--o{ User : belongs_to

    %% ================= EXTERNAL ENTITIES =================
    ExternalJobBoard {
        string name
        string platform
    }

    HRISSystem {
        string name
        string vendor
    }

    BackgroundCheckProvider {
        string providerName
        string serviceURL
    }

    %% ================= KEY ATTRIBUTES (Simplified) =================
    Job {
        string id
        string title
        string department
        string location
        string status
    }

    Candidate {
        string id
        string name
        string email
        string resumeURL
    }

    Application {
        string id
        date appliedDate
        string status
    }

    User {
        string id
        string name
        string email
        string role
    }

    Role {
        string id
        string name
        string description
    }

    AutomationRule {
        string id
        string name
        string triggerType
    }

    AIModel {
        string id
        string modelType
        string version
    }

    Report {
        string id
        string name
        date generatedAt
    }
```

---

# 5. System High-Level Description — Free-Tier MVP Architecture

## 🎯 Objective

Design a **zero-cost, cloud-native architecture** for the MVP of the LTI Applicant Tracking System (ATS) suitable for a **startup** environment. The goal is to deliver functional, scalable, and secure features using only **free-tier services**.

---

## 1. Design Goals

* **$0/month cost** leveraging free-tier plans from popular platforms.
* **No infrastructure management** — fully managed, serverless, or PaaS-based.
* **Scalable enough for early growth** without migrations.
* **Open-source and portable** — avoid vendor lock-in.
* **Secure by design** — HTTPS, JWT auth, and managed data isolation.

---

## 2. Core Design Principles

* **Use free managed services** (Supabase, Render, Vercel) to minimize complexity.
* **Keep the backend simple** — one web service backend handling all domains.
* **Single source of truth** — PostgreSQL database in Supabase.
* **Integrate auth and storage directly** within Supabase.
* **Lightweight CI/CD** — GitHub Actions for deployments.
* **Free notification layer** — email sending via free-tier providers.

---

## 3. Key Components

| Layer                   | Component            | Free Service                                           | Description                                                             |
| ----------------------- | -------------------- | ------------------------------------------------------ | ----------------------------------------------------------------------- |
| **Frontend**            | Web UI               | **Vercel / Netlify**                                   | Static React or Vue app hosted globally with HTTPS.                     |
| **Backend API**         | Application Backend  | **Render (Free Web Service)**                          | Node.js or Python REST API containerized and auto-deployed from GitHub. |
| **Database**            | Relational Data      | **Supabase (PostgreSQL)**                              | Managed Postgres database with 500MB+ free storage and REST API access. |
| **Storage**             | Files / Resumes      | **Supabase Storage**                                   | S3-compatible storage buckets for attachments.                          |
| **Authentication**      | Auth & Sessions      | **Supabase Auth**                                      | Integrated JWT-based authentication with OAuth and email link login.    |
| **Email Notifications** | Transactional Emails | **Resend (Free Tier)** or **Mailgun Sandbox**          | Send account verification and candidate notifications.                  |
| **Background Jobs**     | Async Work           | **Supabase Edge Functions / Render Background Worker** | Run resume parsing and email automation tasks.                          |
| **Monitoring**          | Logs & Metrics       | **Supabase Dashboard + Render Logs + UptimeRobot**     | Free-tier observability stack.                                          |
| **CI/CD**               | Build & Deployment   | **GitHub Actions**                                     | Automate builds and deployment pipelines.                               |

---

## 4. Architecture Overview

* **Frontend**: React app served by Vercel or Netlify with HTTPS by default.
* **Backend**: Single REST API hosted on Render connects to Supabase via secured API keys.
* **Database & Storage**: Supabase PostgreSQL stores jobs, candidates, applications; resumes stored in Supabase Storage.
* **Auth**: Supabase Auth manages all users and permissions using JWTs.
* **Notifications**: Resend or Mailgun handles email communication.
* **Monitoring**: Free-tier tools (Supabase logs, UptimeRobot) for basic uptime and metrics.

---

## 5. Advantages

✅ **$0 infrastructure cost** — all components have free-tier usage.
✅ **No servers to manage** — PaaS and serverless components only.
✅ **Fast iteration** — automatic deploys from GitHub.
✅ **Built-in scalability** — managed scaling on Render and Supabase.
✅ **Easy migration** — open standards (PostgreSQL, REST, JWT).
✅ **Secure** — HTTPS enforced, auth and storage access via JWT.

---

## 6. Future Upgrades Path

| Phase                   | Objective                        | Transition To                       |
| ----------------------- | -------------------------------- | ----------------------------------- |
| **MVP (Now)**           | Fully free-tier deployment       | Vercel + Render + Supabase          |
| **Growth (Later)**      | Scale DB and backend             | Paid Render tiers or AWS Lambda/RDS |
| **Enterprise (Future)** | High availability and automation | Full AWS or GCP microservices setup |

---

*This architecture enables the ATS MVP to launch quickly, securely, and entirely free, providing a professional foundation to validate the product before investing in full-scale infrastructure.*

---

### Architecture Diagram

```mermaid
flowchart LR
  %% ===== Frontend Layer =====
  subgraph Frontend
    direction TB
    User["User (Recruiter / Candidate)"]
    Browser["Web App (React/Vue)"]
    Vercel["Vercel / Netlify (Free Hosting)"]
  end

  User --> Browser --> Vercel

  %% ===== Backend Layer =====
  subgraph Backend
    direction TB
    Render["Render (Free Web Service)\nNode.js / Python API"]
    Worker["Render Background Worker / Supabase Edge Function"]
  end

  Vercel --> Render
  Render --> Worker

  %% ===== Data & Auth Layer =====
  subgraph Data[Supabase Backend]
    direction TB
    SupaDB[("Supabase PostgreSQL (Free Tier)")]
    SupaStorage[("Supabase Storage (Files / Resumes)")]
    SupaAuth[("Supabase Auth (JWT / OAuth)")]
  end

  Render --> SupaDB
  Render --> SupaStorage
  Render --> SupaAuth
  Worker --> SupaDB
  Worker --> SupaStorage

  %% ===== Notification Layer =====
  subgraph Notifications
    direction TB
    Resend["Resend / Mailgun (Free Email Tier)"]
  end

  Render --> Resend

  %% ===== Monitoring Layer =====
  subgraph Monitoring
    direction TB
    Logs["Render Logs / Supabase Dashboard"]
    Uptime["UptimeRobot (Free Monitoring)"]
  end

  Render --> Logs
  Render --> Uptime

  %% ===== Styling =====
  classDef free fill:#e6ffe6,stroke:#33a02c,stroke-width:1px;
  class Vercel,Render,Worker,SupaDB,SupaStorage,SupaAuth,Resend,Logs,Uptime free;
```

---

# 6. System C4 Diagrams — High-Level, Container, and Component Views



## 6.1 Level 1 — Context Diagram

```mermaid
flowchart LR
    %% ===== System Context =====
    User["User (Recruiter / Candidate / Hiring Manager / Admin)"]
    LTI["LTI ATS System"]
    ExtJobBoard["External Job Boards"]
    HRIS["HRIS / Payroll System"]

    User --> LTI
    LTI --> ExtJobBoard
    LTI --> HRIS
```

**Description:**
Shows how external users and systems interact with the LTI ATS. Users access the system through web apps, while the system integrates with external job boards and HRIS/payroll platforms.

---

## 6.2 Level 2 — Container Diagram

```mermaid
flowchart LR
  %% ===== Frontend Layer =====
  subgraph Frontend
    direction TB
    Browser["Web App (React/Vue)"]
  end

  %% ===== Backend Layer =====
  subgraph Backend
    direction TB
    API["LTI ATS REST API / GraphQL API"]
    Worker["Background Worker / Scheduler"]
  end

  %% ===== Data Layer =====
  subgraph Data
    direction TB
    DB["PostgreSQL / Supabase"]
    Storage["File Storage / Resumes"]
    Auth["Authentication & User Management"]
  end

  %% ===== External Systems =====
  ExtJobBoard["External Job Boards"]
  HRIS["HRIS / Payroll System"]

  Browser --> API
  API --> DB
  API --> Storage
  API --> Auth
  Worker --> DB
  Worker --> Storage
  API --> ExtJobBoard
  API --> HRIS
```

**Description:**
Illustrates the containers within the LTI ATS system, including the web frontend, backend API, background worker, data storage, and integrations with external systems.

---

## 6.3 Level 3 — Component Diagram (Backend)

```mermaid
flowchart LR
  subgraph Backend API
    direction TB
    JobService["Job Management Service"]
    CandidateService["Candidate Management Service"]
    WorkflowService["Workflow & Automation Service"]
    CollaborationService["Comments & Notifications Service"]
    AIService["AI & Semantic Matching Service"]
    ReportService["Analytics & Reporting Service"]
  end

  JobService --> DB
  CandidateService --> DB
  CandidateService --> Storage
  WorkflowService --> DB
  WorkflowService --> AIService
  CollaborationService --> DB
  CollaborationService --> Notifications
  AIService --> DB
  AIService --> Storage
  ReportService --> DB
```

**Description:**
Breaks down the backend API into its main components/services, showing how each interacts with the database, storage, AI layer, and notification system.

---
