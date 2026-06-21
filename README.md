# Galxo Programming Portfolio

A modern, CMS-driven developer portfolio built with **Next.js 16**, **Sanity**, and **AI-powered chat**. Content updates in Sanity appear on the live site instantly — no redeploy required. Visitors can explore projects, skills, and services, then ask an AI assistant questions about your background in natural language.

> Built to demonstrate full-stack development, headless CMS architecture, and production-ready UI patterns for employers and clients reviewing technical work.

---

## Highlights

| Area | What this project shows |
|------|-------------------------|
| **Frontend** | React 19, App Router, Server Components, container queries, dark mode, motion-driven UI |
| **Backend / CMS** | Sanity schema design, GROQ, live content API, visual editing, draft preview |
| **Auth & AI** | Clerk-protected sessions, OpenAI ChatKit workflow integration |
| **Data flow** | Server Actions, typed Sanity queries, generated TypeScript types |
| **DX & quality** | TypeScript strict mode, Biome lint/format, React Compiler |

---

## Live Sections

The portfolio is composed of modular sections, each backed by Sanity content:

- **Hero** — Animated headline, profile image, social links, availability status
- **About** — Short and full bio pulled from a singleton profile document
- **Skills** — Interactive chart grouped by category with proficiency levels
- **Projects** — Featured work with tech stack references, live demos, and GitHub links
- **Services** — Offerings for freelance or contract work
- **Contact** — World map visualization, contact details, and a form that writes to Sanity

Additional sections are implemented and ready to enable: **Blog**, **Testimonials**, **Experience**, **Education**, **Certifications**, and **Achievements**.

---

## AI Portfolio Assistant

A sidebar chat powered by **OpenAI ChatKit** lets visitors ask questions like *"What's your experience?"* or *"What have you built?"* The assistant is grounded in portfolio content via a configured workflow.

- Clerk authentication secures chat session creation
- Server Action handles session token exchange with OpenAI
- Profile context (name, bio, contact) is fetched from Sanity at runtime

---

## Tech Stack

### Core

- [Next.js 16](https://nextjs.org/) — App Router, Server Components, Server Actions
- [React 19](https://react.dev/) — with React Compiler enabled
- [TypeScript](https://www.typescriptlang.org/)
- [Tailwind CSS v4](https://tailwindcss.com/)
- [Sanity v4](https://www.sanity.io/) — headless CMS with embedded Studio

### UI & UX

- [shadcn/ui](https://ui.shadcn.com/) + [Radix UI](https://www.radix-ui.com/)
- [Motion](https://motion.dev/) — animations and transitions
- [Recharts](https://recharts.org/) — skills visualization
- [next-themes](https://github.com/pacocoursey/next-themes) — light / dark mode
- [Tabler Icons](https://tabler.io/icons) & [Lucide](https://lucide.dev/)

### Integrations

- [Clerk](https://clerk.com/) — authentication middleware
- [OpenAI ChatKit](https://platform.openai.com/docs/guides/chatkit) — AI chat sidebar
- [next-sanity](https://github.com/sanity-io/next-sanity) — live content, visual editing, draft mode

### Tooling

- [Biome](https://biomejs.dev/) — linting and formatting
- Sanity TypeGen — end-to-end types from GROQ queries to components

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Next.js App (Vercel)                    │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────────────────┐ │
│  │  Portfolio  │  │ Sanity Studio│  │  Server Actions     │ │
│  │  (RSC + SC) │  │  /studio     │  │  contact, chat sess │ │
│  └──────┬──────┘  └──────┬───────┘  └──────────┬──────────┘ │
│         │                │                      │           │
│         └────────────────┼──────────────────────┘           │
│                          ▼                                  │
│              sanityFetch + SanityLive (real-time)           │
└──────────────────────────┬──────────────────────────────────┘
                           │
              ┌────────────┴────────────┐
              ▼                         ▼
       Sanity Content API          Clerk + OpenAI
       (GROQ, CDN images)          (auth + ChatKit)
```

**Content model** — 13 Sanity document types: profile, projects, skills, services, experience, education, testimonials, certifications, achievements, blog posts, contact submissions, navigation, and site settings.

**Real-time updates** — `SanityLive` keeps the frontend in sync with CMS changes without a rebuild.

**Preview workflow** — Draft mode and visual editing let you preview unpublished content before it goes live.

---

## Project Structure

```
├── app/
│   ├── (portfolio)/          # Public portfolio routes
│   └── (sanity)/studio/      # Embedded Sanity Studio
├── actions/                  # Server Actions (contact form, chat sessions)
├── components/
│   ├── sections/             # Page sections (Hero, Projects, Skills, …)
│   ├── chat/                 # AI chat sidebar
│   └── ui/                   # shadcn/ui primitives
├── sanity/
│   ├── schemaTypes/          # CMS content schemas
│   └── lib/                  # Client, live fetch, image helpers
├── Data/                     # Sample NDJSON seed data + import scripts
└── lib/                      # Shared utilities and config
```

---

## Getting Started

### Prerequisites

- Node.js 20+
- A [Sanity](https://www.sanity.io/) project
- [Clerk](https://clerk.com/) application (for AI chat)
- [OpenAI API key](https://platform.openai.com/) with ChatKit workflow configured

### 1. Clone and install

```bash
git clone https://github.com/ProgramingWithDave/galxo-programming-portfolio.git
cd galxo-programming-portfolio
npm install
```

### 2. Environment variables

Create a `.env.local` file in the project root:

```env
# Sanity
NEXT_PUBLIC_SANITY_PROJECT_ID=
NEXT_PUBLIC_SANITY_DATASET=
NEXT_PUBLIC_SANITY_API_VERSION=2025-10-25
NEXT_PUBLIC_SANITY_STUDIO_URL=http://localhost:3000/studio
SANITY_API_TOKEN=
SANITY_VIEWER_TOKEN=

# Clerk
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=

# OpenAI ChatKit
OPENAI_API_KEY=
NEXT_PUBLIC_CHATKIT_WORKFLOW_ID=
```

### 3. Run the development server

```bash
npm run dev
```

| URL | Purpose |
|-----|---------|
| [http://localhost:3000](http://localhost:3000) | Portfolio site |
| [http://localhost:3000/studio](http://localhost:3000/studio) | Sanity Studio (content management) |

### 4. Seed sample content (optional)

Sample portfolio data lives in `Data/` as NDJSON files. See `Data/README.md` and `Data/DATA-OVERVIEW.md` for import instructions.

```bash
# Windows
Data\import-all.bat

# macOS / Linux
Data/import-all.sh
```

### 5. Generate Sanity types

After schema changes:

```bash
npm run typegen
```

---

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start Next.js development server |
| `npm run build` | Production build |
| `npm run start` | Run production server |
| `npm run lint` | Lint with Biome |
| `npm run format` | Format code with Biome |
| `npm run typegen` | Extract schema and generate Sanity TypeScript types |

---

## Deployment

Deploy the Next.js app to [Vercel](https://vercel.com/) (recommended) or any Node.js host.

1. Connect the GitHub repository
2. Add all environment variables from `.env.local`
3. Deploy — Sanity Studio is served at `/studio` on the same domain

Set `SANITY_STUDIO_PREVIEW_ORIGIN` and `NEXT_PUBLIC_SANITY_STUDIO_URL` to your production URL for draft preview and visual editing.

---

## Skills Demonstrated

This repository is intended as a **technical showcase**, not just a landing page:

- **Schema-first CMS design** — relational Sanity schemas with singletons, references, and structured navigation
- **Type-safe data fetching** — GROQ queries with generated types (`sanity.types.ts`)
- **Modern React patterns** — async Server Components, Suspense boundaries, client islands where needed
- **Accessible UI** — Radix primitives, semantic HTML, responsive layout with container queries
- **Secure server logic** — validated Server Actions, authenticated API routes, environment-based secrets
- **AI integration** — production-style ChatKit workflow with user-scoped sessions
- **Content editor experience** — custom Studio structure, draft mode, live preview

---

## Repository

**GitHub:** [github.com/ProgramingWithDave/galxo-programming-portfolio](https://github.com/ProgramingWithDave/galxo-programming-portfolio)

---

## License

This project is private (`"private": true` in `package.json`). Contact the author for usage or licensing questions.
