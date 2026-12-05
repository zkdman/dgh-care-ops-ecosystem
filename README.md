# Facility-management ecosystem

Technical overview of a Grok Bot–orchestrated facility-management ecosystem for a licensed adult residential care network in California.

This repository describes architecture and operating practices only. It does not contain source code for production systems, credentials, personal data, or internal endpoints.

## What this is

The network operates licensed adult residential care facilities serving adults with chronic, serious mental illness. A crew of 16 Grok Bots, led by an orchestrator, designs, reviews, and runs a facility-management ecosystem of:

- **Services** — scheduled operational outputs such as shift summaries, hospital-transition tracking, a weekday industry and licensing brief, supply estimates from photos, and a two-way SMS alert bridge
- **Employee resources** — weekday maintenance work lists, photo-marked return forms, and a crew web app reached by QR code
- **Apps** — private operations dashboards with staging, smoke tests, a deploy lock, and rollback

## Why the production code is not in this repo

The live systems handle regulated care operations. Publishing those codebases or data would be inappropriate. This repository exists so reviewers can see how the system is structured, how work is gated, and how data is classified, without exposure of secrets or personal information.

## Contents

- [ARCHITECTURE.md](ARCHITECTURE.md) — system overview and diagram
- [docs/components.md](docs/components.md) — orchestrator, specialist crew, and gate roles
- [docs/routines-and-connectors.md](docs/routines-and-connectors.md) — scheduled work and third-party connectors
- [docs/apps-and-deploy.md](docs/apps-and-deploy.md) — dashboards, crew app, messaging bridge, and release pattern
- [docs/governance.md](docs/governance.md) — data classification, approvals, audit, and QA

## Status

The services, employee resources, and apps described here are in production. The network is actively pursuing continued expansion.
