# Perfume Store — MERN e-commerce

## What this is
Full-stack perfume e-commerce website. Customers browse perfumes by brand,
scent notes and gender, add items to a cart, and check out. An admin can
manage products and view orders.

## Tech stack
- Frontend: React (Vite) + React Router. State via Context API. Tailwind CSS.
- Backend: Node.js + Express (REST API).
- Database: MongoDB with Mongoose.
- Auth: JWT access tokens, bcrypt for password hashing.
- Payments: Stripe (test mode) — added later, not in v1.

## Repo layout
- `client/` — React app, runs on http://localhost:5173 (Vite dev server)
- `server/` — Express API, runs on http://localhost:5000
- `docs/`   — architecture and data models. This is the source of truth.
             Update the relevant doc BEFORE making a big change.
- `.claude/` — subagents, skills and rules for Claude Code.

## Conventions Claude must follow
- Backend layering: route -> controller -> service -> model. Keep route
  files thin; business logic lives in services.
- Every API handler: validate input, wrap in try/catch, and return the
  shape `{ success: boolean, data?: ..., error?: string }`.
- Never store plaintext passwords. Never commit `.env` files.
- Money is stored as integer paisas/cents in the DB and formatted only on
  the frontend. No floats for money.
- Frontend: functional components + hooks only. All API calls live in
  `client/src/api/` — never call fetch/axios directly inside a component.
- Use async/await, not `.then()` chains.
- File names: components in PascalCase, everything else in camelCase.

## Commands
- Backend dev:  `cd server && npm run dev`
- Frontend dev: `cd client && npm run dev`
- Backend needs `server/.env` with: `MONGO_URI`, `JWT_SECRET`, `PORT`

## Working style (important — this is not vibe coding)
- Plan before coding. For any new feature, update `docs/` first, then build.
- Build in vertical slices: one feature end-to-end (model -> API -> UI),
  then commit before starting the next.
- Delegate noisy work (running the test suite, exploring many files,
  fetching docs) to a subagent so this main conversation stays clean.
- After finishing a slice, run `/clear` before an unrelated task.
