# AI-Assisted Project Template

A lightweight template to bootstrap new software projects with an AI assistant guiding the initial setup. This template helps you capture the essential project decisions up front (title, purpose, stack, policies, workflows) and keeps them documented for your team.

## What this template does

- Establishes a repository instruction for assistants to answer in English only (see `.github/copilot-instructions.md`).
- Prompts the programmer to define core project meta-information and engineering practices.
- Provides a structured checklist to fill in before coding begins.
- Clarifies governance (open source vs. private), contribution policies, and release packaging.

## The assistant will ask you to define

Fill in the sections below (or keep this as your template checklist):

### 1. Project identity

- Title:
- One-liner purpose:
- Detailed description and goals:
- Target audience/users:

### 2. Tech stack

- Languages and frameworks:
- Key libraries/dependencies:
- Runtime and platform targets:
- Package manager(s):

### 3. Disciplines and architecture

- Primary disciplines (web, mobile, backend, data, ML, embedded, etc.):
- Architectural style (monolith, microservices, modular, serverless, etc.):
- Documentation approach (ADR, architecture diagrams, README-driven dev):

### 4. Recommendations and constraints

- Non-functional requirements (performance, security, privacy, compliance):
- Constraints (time, budget, tooling, hosting):
- Coding style guide(s) to follow (PSR/PEP/Airbnb/Google, etc.):

### 5. Coding style and quality

- Linting and formatting tools (ESLint, Prettier, Black, Ruff, etc.):
- Language-level standards (TypeScript strict, Python typing, etc.):
- Commit convention (Conventional Commits recommended):
- Code review standards:

### 6. Testing discipline

- Test levels (unit, integration, e2e):
- Code coverage targets:
- Test frameworks and runners:
- Test data strategy (fixtures, factories, seed data):

### 7. Local development infrastructure

- Dev environment (Docker/Dev Containers/Nix/Brew):
- Makefile or task runner (make, npm scripts, Just, Taskfile):
- Env management (Direnv, asdf, pyenv, nvm):
- Secrets management in dev (dotenv, 1Password, SOPS, Vault):

### 8. CI/CD

- CI provider (GitHub Actions, GitLab CI, CircleCI, etc.):
- Pipelines (lint, typecheck, test, build, scan, package):
- Artifact storage (packages, images):
- Promotion strategy (dev → staging → prod):

### 9. Deployment targets

- Production hosting (self-hosted, cloud provider, PaaS):
- Web hosting/CDN, custom domains, TLS:
- Runtime topology (single region, multi-region):
- Deployment strategy (blue/green, canary, rolling):

### 10. Self-hosting vs. web hosting

- Supported self-hosting path (docker-compose, Helm charts):
- Managed hosting path (Vercel, Netlify, Fly.io, Heroku, Render, etc.):
- Infrastructure-as-code (Terraform, Pulumi, Bicep):

### 11. Project governance and compliance

- Open source or private:
- Repository URL (canonical remote):
- License (SPDX identifier and link):
- PR/MR policy (approvals, checks required, merge strategy):
- Security policy (SECURITY.md, vulnerability reporting):
- Code ownership (CODEOWNERS):

### 12. Demo and packaging

- Demo environment and link:
- Demo data and reset policy:
- Packaging/distribution (npm/pip/containers/binaries):
- Versioning (SemVer, CalVer) and changelogs:

## Recommended repository structure

- /.github
  - copilot-instructions.md — Repository guidance for AI assistants (English-only output)
  - ISSUE_TEMPLATE/, PULL_REQUEST_TEMPLATE.md (optional)
  - workflows/ (CI pipelines)
- /docs — Architecture, ADRs, diagrams
- /src or /app — Application code
- /tests — Automated tests
- /infra — IaC, k8s/helm, docker-compose

Adapt to your language/framework conventions.

## Contribution and PR/MR policy (template)

- Use Conventional Commits for clarity: feat, fix, docs, chore, refactor, test, ci, build, perf, style, revert.
- Require green CI for merges.
- Enforce code owners for critical paths.
- Prefer small, focused PRs with clear scope and tests.
- Keep documentation (README, docs/) updated alongside code changes.

## License

- License: TODO (e.g., MIT, Apache-2.0, BUSL-1.1). Include a LICENSE file at repo root.

## How to use this template

1) Create a new branch for your project initialization work (example: `project-bootstrap`).
2) Fill out the checklist sections above and commit changes.
3) Set up CI workflows under `.github/workflows/`.
4) Add a license and CODEOWNERS if applicable.
5) Confirm the AI assistant answers in English (per `.github/copilot-instructions.md`).

## Notes

- This template is intentionally minimal. Extend sections as needed for your domain.
- The English-only assistant behavior is guidance; platform safety and system policies take precedence.
