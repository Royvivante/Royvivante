# Roy Vivante

Backend‑leaning full‑stack engineer — I design relational schemas, build authenticated APIs, and operate the infrastructure around them (rate limiting, TLS, secure file serving, deployment). I focus on backend systems, data pipelines, and AI‑assisted features for production applications.

## Quick Links

| | |
|---|---|
| **Live project** | [top-tzipuim.vercel.app](https://top-tzipuim.vercel.app), [shebahub.hitheal.org.il](https://shebahub.hitheal.org.il/) |
| **LinkedIn** | [royvivante](https://www.linkedin.com/in/royvivante) |

---

## Professional Summary

B.Sc. Computer Science (GPA 88) with hands‑on experience building backend, full‑stack, and AI‑integrated systems for production. I design scalable data models, secure APIs, and privacy‑aware pipelines. Currently building a private AI‑assisted recruitment platform and contributing backend services to a medical research platform. Open to junior backend or full‑stack roles that combine systems engineering with applied AI.

## Design Approach

I start from the data model and work outward: normalized schemas with FK constraints, explicit permission models instead of stringly‑typed role enums, and clear separation between data, business logic, and presentation. I prefer small, well‑tested services, deterministic migrations, and observable production systems (structured logs, metrics, and error reporting).

---

## Systems I Built

### SPSJOBS — Private Recruitment Platform (internal)
AI‑assisted recruitment platform designed to improve candidate discovery and recruiter workflows.

- Backend systems for processing and searching recruitment data across hundreds of thousands of CVs and candidate documents.
- Document ingestion pipelines for PDF, DOC, DOCX, TXT, JSON: extraction, parsing, normalization, PII redaction, and structured profile generation.
- Bilingual (Hebrew/English) recruitment domain model for roles, skills, technologies, and experience levels.
- Explainable ranking and intelligent search to improve relevancy and recruiter trust.
- Claude API integration for document understanding and structured extraction, deployed with privacy‑first handling and PostgreSQL/Alembic migrations.

**Stack:** Python, Django, PostgreSQL, Claude API, Docker, AWS


### ShebaHub — Medical Research Collaboration Platform
Backend API and platform used by clinicians and researchers to publish and apply for research positions.

- Custom user model (UUID PKs), JWT with refresh tokens, role‑based access controls, and per‑endpoint throttling.
- REST APIs and PostgreSQL models for projects, applications, user profiles, and approval workflows.
- Production deployment with Nginx (TLS), structured logging, performance profiling, and ClamAV for file scanning.

**Stack:** Django 4.2, DRF, PostgreSQL, JWT, Nginx


### Top Cipuyim — E‑commerce Platform (Production)
Live e‑commerce site with product catalog, Stripe checkout, and admin CMS.

- Stripe integration with stock reservation to prevent overselling during concurrent purchases.
- Supabase migrations and Row‑Level Security for tenant isolation.
- React + Next.js storefront with server actions and an admin CMS.

**Stack:** Next.js, TypeScript, Supabase (Postgres + RLS), Stripe, Vercel

---

## Technical Range

| Domain | Tools |
|--------|-------|
| Backend (Python) | Django, DRF, PostgreSQL, JWT, Gunicorn, Nginx |
| Backend (TypeScript) | Next.js Server Actions, Supabase, Stripe API, Zod |
| Frontend | React, Next.js, Vite, Tailwind CSS, Zustand |
| Database | PostgreSQL schema design, Row‑Level Security, migrations |
| Infrastructure | Docker, Vercel CI/CD, Nginx (TLS, rate limiting) |
| API Design | REST, OpenAPI, versioned endpoints, JWT auth |

---

## Currently

Actively developing the SPSJOBS recruitment platform and contributing to ShebaHub. Looking for backend or full‑stack roles (Python or TypeScript). Based in Israel; open to remote.

---

## Contact

[LinkedIn](https://www.linkedin.com/in/royvivante) · roy.vivantee@gmail.com
