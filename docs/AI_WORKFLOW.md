# DopaCharge — AI & Engineering Workflow (Single Source of Truth)

This document is the canonical rulebook for **all human contributors and AI coding agents** (Antigravity, Claude Code, Lovable, Cursor, etc.) working on the DopaCharge codebase.

---

## 1. Startup 3-Pillar Architecture

Every piece of information has exactly **one** home:

| Pillar | Single Source of Truth For | Never Put Here |
| :--- | :--- | :--- |
| **GitHub** | Source code, UI components, database migrations, technical docs (`docs/`), CI/CD, AI rules | Heavy media/PDFs, business decks, legal contracts, secrets |
| **Notion** | Product roadmap, sprint tasks, user stories, meeting notes, feature specs | Source code snippets as primary truth |
| **Google Drive** | TFM deliverables, investor/legal docs, brand assets, heavy files | Active source code |

---

## 2. Branching & Safety Rules (Zero-Risk Policy)

**Golden Rule:** NEVER commit or push directly to `main` from a local editor or AI agent.

- **`main`**: Live branch synced with **Lovable**. Must always build cleanly. Only updated via approved Pull Requests (or Lovable sync).
- **`backup/*`**: Immutable snapshot branches/tags (e.g. `backup/nora-initial`) created before major changes. Never delete or force-push.
- **`feat/<author>-<topic>`**: Feature branches (e.g. `feat/piero-onboarding`, `feat/claude-settings-ui`).
- **`fix/<author>-<topic>`**: Bugfix branches.
- **`chore/<author>-<topic>`**: Tooling, docs, or CI updates.

### Before starting any task
1. Run `git fetch origin && git checkout -b feat/<author>-<topic> origin/main`.
2. Link the corresponding **Notion Task URL** in the Pull Request description.
3. Verify `npm run build` passes locally before opening a PR.

---

## 3. Lovable Compatibility Guardrails

Because part of the team builds visually in **Lovable**, all external editors and AI agents MUST preserve Lovable compatibility:

- **Keep the core stack intact**: React + Vite + TypeScript + Tailwind CSS + shadcn/ui. Do not swap Vite for Next.js/Webpack or replace Tailwind.
- **Do not break `index.html` or `vite.config.ts`** without explicit human approval.
- **Avoid unrequested refactors**: Touch only the files strictly needed for the current task to minimize merge conflicts with Lovable.
- **Environment variables**: Never commit `.env` files or API keys. Document required keys in `.env.example`.

---

## 4. Commit & PR Conventions

Use Conventional Commits:
- `feat: ...` (new feature)
- `fix: ...` (bug fix)
- `docs: ...` (documentation only)
- `chore: ...` (tooling, config, CI)
- `refactor: ...` (code change without behavior change)
