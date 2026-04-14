# ClientLoop: Core Architecture & Workflow

## Project Context
ClientLoop is a multi-tenant Appointment & Customer CRM SaaS for local service businesses (salons, clinics, trainers). It is built with Next.js (App Router), TypeScript, Tailwind CSS, shadcn/ui, and Supabase.

## Code Style & Architecture
- **Strict TypeScript:** No `any` types. Define explicit interfaces for all component props and Supabase payloads.
- **Component Structure:** Use functional components with hooks. Keep business logic separated from UI components.
- **Server vs. Client Components:** Default to Server Components (`layout.tsx`, `page.tsx`). Explicitly use `"use client"` only at the leaves of the component tree when interactivity (hooks, state, event listeners) is required.
- **Routing:** Strictly use the Next.js App Router (`src/app/`). Do not use the `pages/` directory.

## UI & Styling
- We use Tailwind CSS for all styling.
- Avoid inline styles. 
- When building UI, prioritize clean, conservative, "B2B SaaS" aesthetics over flashy designs.

## Git & Workflow (CRITICAL)
- **Destructive Actions:** NEVER execute destructive git commands (`reset --hard`, `push --force`, deleting branches) without explicit user confirmation.
- **Dependencies:** Do not install new npm packages without asking for permission first, unless explicitly directed by the prompt.
- **Self-Correction:** If a build fails or a linter throws an error, investigate the root cause. Do not simply bypass the linter or use `@ts-ignore` to suppress the issue.
