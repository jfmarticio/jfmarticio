# John — Full-Stack AI Developer

I build software where **web applications, AI systems, and automation meet**.

My work usually starts with a business process that is too manual, fragmented, or expensive — and turns it into a system involving applications, APIs, databases, AI agents, and automated workflows.

```text
User / Event
      │
      ▼
 Web Application
      │
      ├──── Database
      │
      ├──── Authentication
      │
      ├──── External APIs
      │
      ▼
 Automation Layer
      │
      ▼
 AI / Business Logic
      │
      ▼
   Action / Result
```

## What I Build

**Full-Stack Applications**

React and Next.js applications backed by PostgreSQL and Supabase, including authentication, role-based access, file handling, dashboards, and external API integrations.

**AI-Powered Systems**

LLM integrations, structured AI outputs, candidate analysis, conversational systems, AI agents, and application features powered by modern model APIs.

**Automation Infrastructure**

Production-oriented n8n workflows connecting CRMs, databases, APIs, messaging systems, calendars, voice AI platforms, and internal applications.

---

## Selected Engineering Work

### HireFirst — AI Recruitment Platform

An AI-assisted recruitment system designed to help recruiters analyze applicants and generate more useful candidate evaluations.

**Architecture**

```text
Next.js
   │
   ├── Supabase Auth
   ├── PostgreSQL
   ├── Supabase Storage
   └── AI Processing
            │
            ▼
       OpenRouter / LLM
```

Some of the engineering areas explored in the project:

* Multi-tenant data isolation
* PostgreSQL Row Level Security
* Resume and job-description processing
* Structured AI responses
* Candidate scoring
* Generated interview questions
* File validation
* Authentication and authorization
* Rate-limit and failure handling

> Public documentation intentionally describes the architecture at a high level. Production credentials, security rules, internal endpoints, and sensitive infrastructure details are not published.

---

### AI Lead Qualification Architecture

A production-inspired automation architecture for processing incoming leads using AI-assisted qualification.

```text
Lead Source
    │
    ▼
Validation
    │
    ▼
Deduplication
    │
    ▼
AI / Voice Agent
    │
    ▼
Qualification
    │
    ├─────────────┐
    ▼             ▼
Qualified     Unqualified
    │             │
    ▼             ▼
CRM Update     Nurture
    │
    ▼
Scheduling
```

Engineering considerations include:

* Idempotent processing
* Duplicate prevention
* Concurrency management
* Retry strategies
* API failure recovery
* Structured output validation
* CRM synchronization
* Workflow observability

The public version is a sanitized reference architecture and contains no client infrastructure or production credentials.

---

### Automation Patterns

Reusable patterns I use when designing workflow automation systems.

```text
Webhook
   │
   ▼
Validate Request
   │
   ▼
Check Idempotency
   │
   ▼
Process
   │
   ├── Success ─────► Complete
   │
   └── Failure
          │
          ▼
        Retry
          │
          ▼
     Failure Handler
```

Areas I'm particularly interested in:

`Idempotency` · `Retries` · `Concurrency` · `Rate Limiting` · `Webhooks` · `API Integration` · `Observability`

---

## Technology

### Application Development

`TypeScript` `JavaScript` `React` `Next.js` `Node.js` `Tailwind CSS`

### Data & Backend

`PostgreSQL` `Supabase` `REST APIs` `Authentication` `RLS`

### AI

`LLM APIs` `OpenRouter` `AI Agents` `Structured Outputs` `Voice AI`

### Automation

`n8n` `Webhooks` `CRM Integrations` `API Orchestration`

### Infrastructure

`GitHub` `Vercel` `Railway` `Render`

---

## How I Think About Software

I care less about connecting tools and more about what happens when those connections fail.

That means thinking about:

```text
What happens if the API times out?
What happens if the same webhook arrives twice?
What happens if two workers process the same record?
What happens when the AI returns malformed output?
What happens when an external service hits its rate limit?
What data should this user actually be allowed to access?
```

A workflow working once is a demo.

A workflow continuing to work when things go wrong is engineering.

---

## Current Focus

I'm currently going deeper into:

* Agentic application architectures
* Reliable AI workflow orchestration
* Multi-tenant application security
* AI system evaluation
* Background job processing
* Observability and failure recovery
* Production-grade TypeScript applications

---

## Selected Projects

| Project                    | Focus                   | Stack                             |
| -------------------------- | ----------------------- | --------------------------------- |
| **HireFirst**              | AI recruitment platform | Next.js, Supabase, PostgreSQL, AI |
| **AI Automation Patterns** | Workflow architecture   | n8n, APIs, Webhooks               |
| **AI Lead Qualification**  | AI + CRM automation     | n8n, Voice AI, CRM APIs           |
| **Full-Stack Projects**    | Web applications        | React, Next.js, PostgreSQL        |

Some commercial work is intentionally represented through **sanitized architecture studies rather than production source code** to protect client systems and data.

---

## Find Me

**Portfolio:** [your portfolio URL]

**LinkedIn:** [your LinkedIn URL]

**Email:** [your professional email]

---

> I build systems that connect **interfaces, databases, APIs, automation, and AI** — with reliability and security treated as engineering requirements rather than afterthoughts.
