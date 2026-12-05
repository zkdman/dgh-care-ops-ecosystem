# Architecture

High-level view of the facility-management ecosystem. Names below are roles and component types, not hosts, accounts, or endpoints.

## Diagram

```mermaid
flowchart TD
  Owner[Owner] -->|goals and approvals| Orch[Orchestrator]
  Orch -->|assigns work| Build[Builder bots]
  Orch -->|assigns work| Spec[Specialist bots]
  Orch -->|consults| Adv[Advisor bots]
  Build --> Gates[Gate roles]
  Spec --> Gates
  Gates -->|pass or fix| Orch
  Orch -->|after review and approval| Services[Services]
  Orch -->|after review and approval| Resources[Employee resources]
  Orch -->|after review and approval| Apps[Apps]
  Services --> Ops[Shift summaries / hospital tracking / industry brief / SMS alerts / supply estimates]
  Resources --> Crew[Maintenance print lists and crew web app]
  Apps --> Dash[Operations dashboards]
```

## Layers

1. **Owner.** Sets goals. Approves high-risk actions such as outside sends, payments, deletions, connector changes, and use of secrets.
2. **Orchestrator.** A chief-of-staff bot that opens a tracked task for each request, routes it to the right specialist, collects results, and reports back. It does not skip independent review.
3. **Specialist crew.** Builder bots write and harden software and routines. Domain specialists handle research, legal questions, operations, analysis, and writing. Advisor bots are consulted on judgment calls.
4. **Gate roles.** Quality assurance reviews every finished deliverable. A security and compliance role reviews privacy and secret handling. A process role reviews how the crew works. Legal review is used for contracts and regulated questions. A usage role watches cost and volume.
5. **Outputs.** Services, employee resources, and apps that run on schedules or on demand, each with a send or deploy guard where output leaves the box.

## Design principles

- Narrow lanes per bot, with one orchestrator responsible for routing
- Independent review before anything is delivered or sent
- Risk classification before an action runs
- Production data stays in approved connectors and private systems; this repository holds no live data
- Releases to the operations dashboards go through staging, smoke tests, a deploy lock, and a documented rollback path
