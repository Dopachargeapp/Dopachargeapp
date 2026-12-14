# AGENTS.md — Universal AI Agent Instructions

Before making any code changes in this repository, read [`docs/AI_WORKFLOW.md`](docs/AI_WORKFLOW.md).

## Non-Negotiable Rules
1. **Never push directly to `main`.** Always work on a dedicated branch (`feat/*`, `fix/*`, `chore/*`).
2. **Preserve Lovable compatibility:** Keep React + Vite + TypeScript + Tailwind + shadcn/ui intact. Do not perform broad unrequested refactors.
3. **Verify before finishing:** Run `npm run build` (and lint if configured) before proposing a commit or PR.
4. **No secrets in Git:** Never commit `.env`, API keys, tokens, or credentials.
5. **3-Pillar Discipline:** Code & technical docs live in GitHub; tasks/specs/Wiki live in Notion; business/TFM files & the official `DopaCharge-kit-2026` logo bible live in Google Drive.
6. **Official 2026 Brand Kit:** Use only official vector/PNG logos from `assets/brand-2026/` (derived from `DopaCharge-kit-2026`) and the Dual-Surface W3C COGA palette defined in the Notion Company Wiki.
