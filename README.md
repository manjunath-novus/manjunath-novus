<div align="center">

# Manjunath

**Python Backend Engineering · Distributed Systems · Cloud Computing**

Computer Science Engineering Student · Bengaluru, India

[GitHub](https://github.com/manjunath-novus) · [Email](mailto:manjunath.novus@gmail.com)

</div>

I build Python APIs and test how they behave when requests compete for the same data or a service goes offline. Right now, I'm working on seat reservations with PostgreSQL and webhook delivery with MongoDB and Amazon SQS.

I'm open to **backend engineering internships** and **entry-level software engineering roles**.

## What I'm building

### [SlotGuard](https://github.com/manjunath-novus/slotguard) · Seat reservation engine

In a concurrency test, **100 requests competed for one seat**. One customer received a temporary hold and the other 99 received HTTP 409 responses. The result was the same with Redis offline.

- PostgreSQL row locks serialize requests for the same seat while allowing requests for other seats to proceed.
- A partial unique index enforces one active reservation per seat. A single transaction expires an overdue hold and creates its replacement.

**Stack** · Python, FastAPI, PostgreSQL, Redis

### [RelayFlow](https://github.com/manjunath-novus/relayflow) · Webhook delivery platform

If the API crashes after accepting an event but before sending it to the queue, RelayFlow can resume publishing without asking the client to resubmit.

- The API saves the event and a pending outbox record in one MongoDB transaction. Retrying the same request with the same idempotency key creates no extra work.
- A background publisher sends event IDs to Amazon SQS, retries failed sends with exponential backoff, and reclaims unfinished work when a lease expires.

**Stack** · Python, FastAPI, MongoDB, Amazon SQS, Boto3

## Other projects

| Project | What I built |
| --- | --- |
| [LLM Gateway](https://github.com/manjunath-novus/llm-gateway) | An async API gateway that tracks usage, uses Redis to enforce rate limits and budgets, and routes requests to a fallback provider when one fails. |
| [Cloud Security Intelligence](https://github.com/manjunath-novus/cloud-security-intelligence) | A multi-tenant dashboard for reviewing cloud configurations, identifying IAM risks, and tracking remediation approvals and verification. |
| [CivicAI](https://github.com/manjunath-novus/CivicAI) | A municipal platform that uses machine learning to classify complaints from residents and helps officers track each case. |

## Technical skills

| Area | Technologies |
| --- | --- |
| Languages | Python, SQL, TypeScript, JavaScript |
| Backend | FastAPI, SQLAlchemy, REST APIs |
| Databases and caching | PostgreSQL, MongoDB, Redis |
| Cloud and tooling | Amazon SQS, Azure fundamentals, Docker, GitHub Actions, Git, Linux |
| Testing | pytest, unit tests, integration tests, concurrency tests |
| Frontend | React, Next.js |
