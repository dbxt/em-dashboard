# Quality gates

## Current gates

`package.json` defines `npm test`, `npm run typecheck`, and `npm run build`. The deploy workflow runs test and build, but only on pushes to `main`; it then deploys over FTPS. No PR gate is configured in the repository.

Dependencies were not installed in this fresh clone (`node_modules` is absent). Accordingly, test, typecheck, and build were not run or verified in this bootstrap. No `npm ci` or `npm install` was run.

## Risk and protected baselines

This bootstrap is documentation-only and low risk. Preserve existing tests, typecheck, and build as baselines; do not weaken or replace them. Changes to application code, dependencies, build configuration, or workflows require appropriate checks and review. A push to `main` triggers deployment and is not a safe validation action. No deployment, live probe, settings change, or paid action was performed.

## Bootstrap verification

Inspected package scripts, project structure, and the complete deployment workflow trigger and steps. Confirmed documentation references existing paths and scripts. The diff is limited to new Markdown documentation; no application, test, package, Vite, or workflow files are changed. No link checker or CI integration was added.
