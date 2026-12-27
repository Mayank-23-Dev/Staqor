# Staqor

> **AI-graded coding practice platform with an in-browser IDE and live, replayable solution portfolios.**

LeetCode-style platforms test algorithms — not real UI and product-building skill. Staqor lets developers build frontend/backend challenges (HTML/CSS, JS/DOM, React, bug-fixes, full-stack specs) directly in the browser, receive structured **AI feedback via Groq LLMs**, and share working, replayable submissions with recruiters.

---

## Key Features

- **In-Browser Monaco IDE + Sandboxed Preview:** Code in HTML/CSS/JS tabs with live iframe execution — zero deployments or local setup.
- **AI-Graded Evaluation Pipeline:** Server-side API route (`/api/evaluate`) checks attempt limits, runs Groq LLM evaluation with fallback model cascades against challenge rubrics, and logs structured feedback to Supabase.
- **Challenge Browser & Dashboard:** Filter, search, and paginate coding challenges; track progress and submission heatmap on your profile.
- **Live Recruiter-Ready Portfolios:** Public profiles (`/profile/[username]`) let anyone inspect and replay passed solutions read-only in Monaco + iframe `srcdoc`.
- **Admin Studio & Sandbox Tester:** CRUD workflow for authoring challenges and dry-running rubrics against model solutions and edge cases.

## Architecture Overview

```text
Browser (Next.js App Router)
 └─ App Shell (Supabase Auth)
      ├─ Challenge Browser (filter / search / paginate)
      ├─ Workspace: Markdown Spec + Monaco Editor + Sandboxed iframe
      ├─ Run / Submit → /api/evaluate → attempt checks → Groq LLM → Supabase
      └─ Public Profile (read-only Monaco + iframe replay)

Admin Panel → Challenge CRUD → Sandbox Tester → Groq rubric dry-run
```

For deeper documentation, see [`PRD.md`](PRD.md) and [`Architecture.md`](Architecture.md).

## Tech Stack

- **Framework:** Next.js (App Router), React, TypeScript
- **Editor & UI:** Monaco Editor (`@monaco-editor/react`), Tailwind CSS, shadcn/ui (Radix), GSAP, Lenis, Framer Motion
- **Backend & DB:** Supabase (PostgreSQL, Auth, SSR), Next.js Route Handlers, Zod
- **AI Grading:** Groq SDK (multi-model fallback cascade)

## Local Development

```bash
git clone https://github.com/Mayank-23-Dev/Staqor.git
cd Staqor
npm install

# Copy env template and fill in Supabase + Groq keys
cp .env.local.example .env.local

npm run dev
```

### Scripts

- `npm run dev` — Start local development server
- `npm run build` — Production build
- `npm run start` — Start production server
- `npm run lint` — Run ESLint / Next lint

## License

MIT — see [LICENSE](LICENSE).
