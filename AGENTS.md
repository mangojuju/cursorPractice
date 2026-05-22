# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview

This is a Vue 3 + Vite frontend-only SPA (`json-admin/`) providing visual JSON editing and JSON↔Excel conversion. No backend, database, or external API dependencies.

### Running the Development Server

```bash
cd json-admin
npm run dev
```

The Vite dev server starts on `http://localhost:5173/`. Use `--host 0.0.0.0` flag if you need network access.

### Build

```bash
cd json-admin
npm run build
```

Output goes to `json-admin/dist/`. A chunk size warning for the main JS bundle is expected and not an error.

### Notes

- There are no lint or test scripts configured in `package.json`. The project uses only `dev`, `build`, and `preview` scripts.
- The `package-lock.json` is committed; always use `npm install` (not `npm ci`) for flexibility with version ranges.
- The `xlsx` dependency has a known high-severity npm audit finding; this is acknowledged and acceptable for this admin tool.
- Hot module replacement (HMR) works out of the box with Vite — no restart needed after editing `.vue` or `.js` files.
