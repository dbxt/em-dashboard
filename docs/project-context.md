# Project context

## Verified architecture and workflow

- Frontend uses React and TypeScript, built and served with Vite (`package.json`, `vite.config.ts`, `src/`).
- Vitest is the test runner; scripts are `npm test` (`vitest run`), `npm run typecheck` (`tsc --noEmit`), and `npm run build` (`tsc --noEmit && vite build`).
- Dashboard data is simulated in the application (`src/domain/simulate.ts`); no live Jira or GitHub integration was found in the inspected application code.
- `.github/workflows/deploy.yml` triggers on pushes to `main`; it runs `npm ci`, `npm test`, `npm run build`, then deploys `dist/` over FTPS. No pull-request workflow or PR gate was found in the repository.
- Safe local checks are the three package scripts above when dependencies are already installed. Do not install dependencies as part of this bootstrap.

## Dependencies and constraints

Runtime dependencies: React and React DOM. Development dependencies include TypeScript, Vite, the Vite React plugin, and Vitest. The lockfile is `package-lock.json`.

A push to `main` triggers deployment. Do not use that path for validation; deployment requires explicit release authorization.

## Unknowns

- Required Node.js/npm versions for local development were not established from repository documentation; the workflow uses Node.js 22.
- Whether repository branch protection or external PR checks are configured was not verified.
- No assumptions are made about production environment beyond the workflow's FTPS deployment configuration.
