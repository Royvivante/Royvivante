# Roy Vivante

Backend-leaning full-stack engineer. I design relational schemas, build authenticated APIs, and handle the infrastructure around them -- rate limiting, TLS, secure file serving, deployment. Two production systems running, both built end-to-end.

## Quick Links

| | |
|---|---|
| **Live project** | [top-tzipuim.vercel.app](https://top-tzipuim.vercel.app) |
| **Backend (Python)** | [shebahub-backend](https://github.com/Royvivante/shebahub-backend) |
| **Full-stack (TypeScript)** | [top-cipuyim](https://github.com/Royvivante/top-cipuyim) |
| **Frontend (React)** | [shebahub-frontend](https://github.com/Royvivante/shebahub-frontend) |

## Design Approach

I start from the data model and work outward. Normalized schemas with FK constraints, not string fields. Separate permission models instead of role enums, so adding a user type means a new table -- not a migration on User. Security at the infrastructure layer (Nginx rate limiting, X-Accel-Redirect) in addition to application-level checks.

## Systems I Built

### ShebaHub -- Medical Research Collaboration Platform
Backend API for Sheba Medical Center. Manages the lifecycle of research positions: mentors publish projects, students apply with academic profiles, admins moderate and audit. Dual-role users (a person can be both student and mentor via separate OneToOne profiles), file uploads with ClamAV virus scanning, and 10+ normalized reference tables for medical specialties, institutions, and academic ranks.

Custom User model with email auth, UUID PKs, account lockout after 5 failed attempts. JWT with refresh tokens, per-endpoint throttling, auto-generated OpenAPI docs. Production Nginx config with 3 rate-limiting zones and secure media serving via X-Accel-Redirect.

**Stack:** Django 4.2, DRF, PostgreSQL, JWT, OpenAPI 3.0, Nginx, ClamAV
**Frontend:** React 19, Vite, role-based route guards, token refresh interceptor, RTL

### Top Cipuyim -- E-Commerce Platform (Production)
Live e-commerce system for a vehicle protection business. Product catalog, Stripe checkout with stock reservation to prevent overselling during concurrent purchases, drag-and-drop CMS homepage builder (9 section types), customer CRM, admin panel with analytics.

Pluggable payment provider pattern (Stripe + mock for dev). 12 Supabase migrations covering the full schema lifecycle. 23 server action modules. Zustand stores for cart/filter/UI state. Hebrew-first RTL. 194 TypeScript files in strict mode.

**Stack:** Next.js 16, TypeScript, Supabase (PostgreSQL + RLS), Stripe, Zustand, Vercel
**Live:** [top-tzipuim.vercel.app](https://top-tzipuim.vercel.app)

## Technical Range

| Domain | Tools |
|--------|-------|
| Backend (Python) | Django, DRF, PostgreSQL, JWT, Gunicorn, Nginx |
| Backend (TypeScript) | Next.js Server Actions, Supabase, Stripe API, Zod |
| Frontend | React 19, Next.js, Vite, Tailwind CSS, Zustand, Framer Motion |
| Database | PostgreSQL schema design, Row-Level Security, migrations, normalized reference data |
| Infrastructure | Vercel CI/CD, Nginx (TLS, rate limiting, reverse proxy), Docker |
| API Design | REST, OpenAPI 3.0, versioned endpoints, JWT auth flows |

## Currently

Looking for a backend or full-stack engineering role. Open to Python or TypeScript stacks. Based in Israel, open to remote.

## Contact

[LinkedIn](https://www.linkedin.com/in/royvivante) · roy.vivantee@gmail.com
