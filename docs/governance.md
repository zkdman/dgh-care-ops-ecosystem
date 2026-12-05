# Data classification, approvals, audit, and QA

The crew runs on a written operating charter. The charter is iterated in reviewed versions. The goal is that the orchestrator gets work right and keeps it right.

## Data classification

- Resident identity is minimized. In most outputs, residents appear only as initials, and only when the output cannot function without a unique identifier.
- Staff names, contact details, facility names, and addresses are treated as operationally sensitive and are not published in public documents such as this repository.
- Resident or staff health details do not belong in public write-ups or in this repository.
- Credentials, keys, and tokens are stored only in approved secret stores. They are never committed, pasted into public issues, or written into prompts that will be stored in this repository.

## Approval model

Actions are classified by risk before they run.

- Routine, in-lane work may proceed after the relevant gates pass.
- Outside sends, money, deletions, connector changes, and use of secrets require the owner's own words. A bot may not approve those actions for the owner.
- A ground-stop flag can halt bot-to-bot messaging across the crew.

## Audit and QA flow

1. A specialist produces a draft or a proposed change.
2. Quality assurance reviews it against the request and the charter, independently of the author.
3. Security and compliance review is added when privacy, classification, or secrets are in play. Legal review is added when the work is contractual or regulated.
4. Fixes are re-checked by quality assurance before the work is treated as done.
5. If the output would leave the box, a send or deploy guard runs pre-checks and post-checks, including a ledger where duplicate sends must be prevented.
6. Completion is a written close-out, not a silent finish.

## What this repository will never contain

Source secrets, private keys, tokens, passwords, hostnames, IP addresses, internal URLs, mailbox addresses, telephone numbers, resident names or initials, staff names, facility names or street addresses, or any export of operational records.
