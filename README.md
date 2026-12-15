# Skillio

> **Multi-tenant LMS SaaS for institutions that don't want to share their data.**

Skillio lets independent institutions manage **courses, students, lectures, payments, notes, live classes and AI-powered learning workflows** on a shared platform — while keeping tenant data and authorization boundaries isolated.

```text
┌─────────────────────────────────────────────────────────────┐
│                         SKILLIO                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Institution A        Institution B        Institution C   │
│        │                     │                     │         │
│     Courses               Courses               Courses     │
│     Students              Students              Students    │
│     Payments              Payments              Payments    │
│        │                     │                     │         │
│        └─────────────────────┼─────────────────────┘         │
│                              │                               │
│                     Shared Application                      │
│                              │                               │
│                    Tenant-scoped Access                     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Why Skillio?

A normal LMS asks:

```text
"Is this user logged in?"
```

A multi-tenant LMS has harder questions:

```text
Who is this user?
        ↓
Which institution are they accessing?
        ↓
Does this resource belong to that institution?
        ↓
What is their role?
        ↓
Do they actually have access?
        ↓
Can this operation be safely retried?
```

Skillio is built around those boundaries.

---

## Architecture

```mermaid
flowchart TB
    Client[Web Client]

    Client --> Auth[Authentication]
    Auth --> Tenant[Tenant Context]
    Tenant --> RBAC[Authorization]

    RBAC --> API[Application Services]

    API --> Mongo[(MongoDB)]
    API --> Redis[(Redis)]

    Redis --> Queue[BullMQ]
    Queue --> Workers[Background Workers]

    API --> Razorpay[Razorpay]
    API --> Bunny[Bunny Stream]
    API --> Cloudinary[Cloudinary]
    API --> AI[AI Teaching Assistant]

    Workers --> Mongo
    Workers --> Bunny
    Workers --> Cloudinary
```

The interesting part isn't the stack.

It's the **boundaries between the components**.

---

## Multi-Tenancy

Skillio uses a **shared application + shared database** architecture.

```text
                    SKILLIO
                       │
              ┌────────┴────────┐
              │                 │
          Shared API       Shared MongoDB
              │                 │
      ┌───────┼────────┐ ┌──────┼──────┐
      ▼       ▼        ▼ ▼      ▼      ▼
   Tenant A Tenant B Tenant C  ...    ...
```

Every protected resource is associated with an institution.

The application therefore treats tenant context as part of the authorization boundary rather than trusting an `institutionId` sent by the client.

```js
// Conceptual example

Course.findOne({
  _id: courseId,
  institutionId
});
```

The important invariant:

```text
User
 ↓
Institution Membership
 ↓
Tenant Context
 ↓
Authorization
 ↓
Tenant-scoped Resource
```

---

## Request Lifecycle

A protected request roughly follows:

```text
HTTP Request
     │
     ▼
┌──────────────┐
│ Authenticate │
└──────┬───────┘
       ▼
┌────────────────┐
│ Resolve Tenant │
└───────┬────────┘
        ▼
┌────────────────┐
│ Check Role /   │
│ Membership     │
└───────┬────────┘
        ▼
┌────────────────┐
│ Check Resource │
│ Ownership      │
└───────┬────────┘
        ▼
┌────────────────┐
│ Domain Logic   │
└───────┬────────┘
        ▼
┌────────────────┐
│ Tenant-scoped  │
│ Database Query │
└────────────────┘
```

This prevents the classic multi-tenant failure:

```text
User A → Institution A
             │
             └── modifies ID ──→ Institution B
```

The backend still rejects the request.

---

## Course Access

Course access isn't simply:

```text
loggedIn === true
```

Skillio evaluates access through multiple boundaries:

```text
Authentication
      ↓
Tenant membership
      ↓
Course belongs to tenant
      ↓
Lecture belongs to course
      ↓
Free preview?
      │
      ├── YES → Allow
      │
      └── NO
           ↓
     Enrollment / Entitlement
           ↓
         Allow
```

That same model is used when protecting lectures, resources and other institution-owned content.

---

## Secure Video Delivery

Videos are delivered through **Bunny Stream** rather than treating a permanent media URL as authorization.

```text
Student
   │
   ▼
Skillio API
   │
   ├── Authentication
   ├── Tenant validation
   ├── Course access
   ├── Lecture ownership
   └── Entitlement
          │
          ▼
   Playback Authorization
          │
          ▼
     Bunny Stream
          │
          ▼
     CDN / Streaming
```

The application decides **who can watch**.

The streaming infrastructure handles **how the video is delivered**.

---

## Payments

Razorpay payments are treated as a state-management problem, not just a button click.

```text
Student
   │
   ▼
Create Order
   │
   ▼
Razorpay
   │
   ▼
Payment
   │
   ├──────────────┐
   ▼              ▼
Success         Failure
   │
   ▼
Server-side Verification
   │
   ▼
Payment State
   │
   ▼
Enrollment Sync
```

The frontend never becomes the source of truth for payment success.

---

## Idempotency

Distributed systems retry.

Webhooks retry.

Requests retry.

Workers retry.

So:

```text
Payment Webhook #1
        ↓
   Process Payment
        ↓
     Enrollment
```

followed by:

```text
Payment Webhook #2
        ↓
      Same Event
        ↓
     No Duplicate
```

is a requirement, not an edge case.

The same principle applies to background jobs and other operations where duplicate side effects would be dangerous.

---

## Redis + BullMQ

Slow or retryable work doesn't need to block the HTTP request.

```text
             API
              │
              ▼
        ┌───────────┐
        │  BullMQ   │
        └─────┬─────┘
              │
           Redis
              │
       ┌──────┼──────┐
       ▼      ▼      ▼
    Worker  Worker  Worker
       │      │      │
       └──────┼──────┘
              ▼
       Async Processing
```

This provides a foundation for:

- background processing
- retries
- delayed jobs
- scheduled work
- worker concurrency
- failure isolation

The important question isn't *"Did the job run?"*

It's:

> **"What happens if it runs twice?"**

---

## AI Teaching Assistant

Skillio also includes an AI teaching layer built around LMS-specific tools.

```text
                  AI Assistant
                       │
              ┌────────┴────────┐
              ▼                 ▼
        LMS Tools          Context Retrieval
              │
              ▼
       Authorization
              │
              ▼
        Tenant Context
              │
              ▼
          Skillio Data
```

The AI isn't trusted with authorization.

A model can request an operation.

The backend decides whether that operation is allowed.

```text
LLM says:
"Fetch Course X"

        ↓

Backend asks:
"Does this user have access to Course X?"

        ↓

YES → execute
NO  → reject
```

This prevents AI tooling from becoming an accidental cross-tenant access layer.

---

## Authentication & Security

Skillio includes authentication and security flows around:

```text
Email / Password
Google Authentication
Phone OTP
JWT Authentication
Institution Invitations
Role-based Authorization
Tenant Isolation
```

Security-sensitive flows include:

```text
OTP
 ├── Normalize
 ├── Hash
 ├── Expire
 └── Limit Attempts

Invitation
 ├── Generate Token
 ├── Hash Token
 ├── Expire
 └── Single-use Activation
```

The principle is simple:

> **The frontend controls the experience. The backend controls access.**

---

## Engineering Decisions

| Problem | Approach |
|---|---|
| Multiple institutions | Shared multi-tenant architecture |
| Data isolation | Tenant-scoped authorization + queries |
| Authentication | JWT + supported auth providers |
| Async work | Redis + BullMQ |
| Payments | Razorpay + server-side verification |
| Video | Bunny Stream |
| Media | Cloudinary |
| Course access | Enrollment + entitlement checks |
| AI workflows | LMS-scoped tools |
| Background processing | Dedicated workers |

---

## The Interesting Part

Skillio isn't interesting because it has:

```text
React
Node
MongoDB
Redis
Razorpay
AI
```

Those are tools.

The interesting part is keeping these invariants true:

```text
┌──────────────────────────────────────────────────┐
│                                                  │
│  Institution A cannot read Institution B data.  │
│                                                  │
│  Students cannot bypass course entitlements.    │
│                                                  │
│  Payments cannot blindly trust the frontend.    │
│                                                  │
│  Retries cannot create duplicate side effects.  │
│                                                  │
│  Background jobs can fail without corrupting     │
│  application state.                              │
│                                                  │
│  AI tools cannot bypass authorization.           │
│                                                  │
└──────────────────────────────────────────────────┘
```

That's the engineering problem.

---

## Stack

```text
Frontend      → React · Redux · Tailwind CSS

Backend       → Node.js · Express.js · REST APIs · JWT

Database      → MongoDB · Aggregation Pipelines

Async         → Redis · BullMQ · Background Workers

Payments      → Razorpay

Video         → Bunny Stream

Media         → Cloudinary

AI            → LLMs · LMS-specific Tooling

Infrastructure → Docker · AWS / Cloud
```

---

## Project Structure

```text
Skillio/
├── client/
│   ├── components/
│   ├── pages/
│   ├── store/
│   └── services/
│
├── server/
│   ├── controllers/
│   ├── routes/
│   ├── middleware/
│   ├── models/
│   ├── services/
│   ├── workers/
│   └── utils/
│
└── README.md
```

---

## In One Sentence

> **Skillio is a multi-tenant learning SaaS engineered around tenant isolation, authorization, asynchronous processing, secure content delivery, payments, and AI-powered workflows — because the difficult part of an LMS isn't serving a course, it's serving the right course to the right person without breaking everything around it.**

---
