![Manjunath — Python Backend Engineering](profile-header.png)

<p align="center">
  <strong>Computer Science Engineering Student</strong><br>Bengaluru, India<br>
  <a href="mailto:manjunath.novus@gmail.com">Email</a> &nbsp;·&nbsp;
  <a href="https://github.com/manjunath-novus?tab=repositories">Repositories</a> &nbsp;·&nbsp;
  <a href="https://github.com/manjunath-novus">GitHub</a>
</p>

I build backend systems in Python. I’m especially interested in what happens when two people try to book the same seat or a worker crashes halfway through a job.

## Featured projects

### [SlotGuard](https://github.com/manjunath-novus/slotguard) · Seat reservations

`Python` `FastAPI` `PostgreSQL` `Redis`

I use PostgreSQL row locks and a partial unique index to keep two customers from holding the same seat. Requests for different seats can proceed independently.

> **100 requests · 1 seat · 1 hold**  
> The other 99 requests returned HTTP 409. The same test passed with Redis offline.

### [RelayFlow](https://github.com/manjunath-novus/relayflow) · Webhook delivery

`Python` `FastAPI` `MongoDB` `Amazon SQS`

I use a transactional outbox to save an event and its pending publication in one MongoDB transaction. A background worker publishes the event ID to SQS and retries failed sends with exponential backoff.

> **Recovery after a crash**  
> If a worker stops mid-task, another worker can pick up the event when the lease expires. The client doesn't need to resubmit it.

## Selected work

| Project | Engineering focus |
| --- | --- |
| **[LLM Gateway](https://github.com/manjunath-novus/llm-gateway)** | Redis rate limits, spending budgets, and automatic failover between model providers. |
| **[Cloud Security Intelligence](https://github.com/manjunath-novus/cloud-security-intelligence)** | Tenant isolation, IAM risk assessment, and remediation approvals for cloud resources. |
| **[CivicAI](https://github.com/manjunath-novus/CivicAI)** | Municipal complaint routing, ML-assisted classification, and optimistic locking to prevent lost updates. |

## Technical skills

- **Languages** &nbsp; Python, SQL, TypeScript, JavaScript
- **Backend** &nbsp; FastAPI, SQLAlchemy, REST APIs
- **Data** &nbsp; PostgreSQL, MongoDB, Redis
- **Cloud & tools** &nbsp; Amazon SQS, Docker, GitHub Actions, Linux, Git
- **Testing** &nbsp; pytest, integration tests, concurrency tests
- **Frontend** &nbsp; React, Next.js

---

<p align="center">
  <strong>Open to backend internships and entry-level software engineering roles</strong><br>
  <a href="mailto:manjunath.novus@gmail.com">manjunath.novus@gmail.com</a>
</p>
