# PitchPilot

**From a messy client message to a signed-off project brief.**

PitchPilot gives freelancers and the clients they work with one shared place to turn vague requests ("make it pop, ASAP") into clear requirements, a checklist of deliverables, and a brief both sides can approve.

**Live App (Vercel):** https://pitchpilot-five-weld.vercel.app

---

## What you get

- **Client portal** (`/client`): send a request in plain words, answer follow-up questions tied to each requirement, ask for changes, approve the final brief and chat with your freelancer.
- **Freelancer workspace** (`/freelancer`): paste in a conversation, review AI-extracted requirements next to the exact lines they came from, polish the brief in a rich-text editor, track deliverables and client answers, and save everything to a project.
- **Admin portal** (`/admin`): manage users and roles, oversee projects, watch AI usage and fallbacks, and check live system health.
- **Quick analyser** (`/workspace`): a standalone page to analyse a conversation and draft a brief without creating a project.
- **Sign-in** (`/login`): email and password accounts, plus one-click demo logins for the client, freelancer and admin roles.

## How it stays trustworthy

- **Evidence first.** Every requirement the AI proposes must point to a real quote from the conversation. Quotes that can't be matched are rejected, and negations, conditions and contradictions are flagged.
- **Vague wording is called out.** Fuzzy phrases such as "soon" or "modern look" become clarification questions instead of silent assumptions.
- **Graceful fallbacks.** Gemini is the primary model, OpenAI is an optional backup, and a rule-based extractor runs if no model is available.
- **Role-based access.** Passwords are hashed with scrypt, sessions are signed HTTP-only cookies, and clients only ever see their own projects. Demo accounts are kept separate from real ones.
- **Honest storage.** PostgreSQL is used when `DATABASE_URL` is set. Otherwise the app falls back to local demo storage and reports a degraded status in `/api/health` and the admin dashboard.

## Setup

```bash
npm install
cp .env.example .env.local   # then fill in the values
npm run dev
```

Main settings: `GEMINI_API_KEY`, `GEMINI_MODEL`, `SESSION_SECRET` (32+ random characters in production), and optionally `OPENAI_API_KEY` and `DATABASE_URL`.

## Quality checks

```bash
npm run lint && npx tsc --noEmit   # lint and types
npm test                           # unit, access-control and quote-validation tests
npm run build                      # production build
npm run test:e2e                   # Playwright, desktop and mobile
```

## Deploying to Vercel

**Live deployment:** https://pitchpilot-five-weld.vercel.app

1. Add the environment variables above in **Project Settings → Environment Variables**.
2. Deploy from the `main` branch, or run `npx vercel --prod`.
3. Open `/`, `/login`, the three portals, `/workspace` and `/api/health` in a private window to confirm everything loads.
