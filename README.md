# Classroom Collaborative Writing

Minimal monorepo scaffold for the classroom collaborative writing app.

## Current Layout

```text
.
|-- apps/
|   |-- web/                 # Existing Vite React app
|   |-- api-worker/          # Placeholder scaffold
|   |-- realtime-worker/     # Placeholder scaffold
|   `-- feedback-worker/     # Placeholder scaffold
|-- packages/
|   |-- contracts/
|   |-- domain/
|   |-- authz/
|   |-- ui/
|   `-- config/
|-- supabase/
|-- tests/
|-- scripts/
`-- docs/
```

## Commands

From repo root:

```bash
npm run dev
npm run build
npm run lint
npm run preview
```

These proxy to the web app in `apps/web`.
