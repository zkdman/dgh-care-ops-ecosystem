# Apps, messaging, and deploy pattern

## Operations dashboards

Private business dashboards run on a private network. They are not public and are not linked from this repository.

Release practice:

- Work is packed and reviewed on a staging instance first
- Smoke tests run before a live cutover
- A deploy lock prevents overlapping or in-place live edits
- Live deploys use a documented safe path
- Rollback is a one-step, documented action
- Each live release increments a visible build label

## Crew and maintenance app

An employee resource for the maintenance team:

- Weekday print-ready work lists, grouped for the crew's morning meeting
- Photo-marked paper forms that come back in and update the open-items list
- A crew web app reached by QR code, so workers can see the backlog and close work
- Photos used in this loop are processed so faces are not shown on printed or shared crew materials

## Two-way SMS alert bridge

A Twilio-based bridge sends urgent alerts to the owner and accepts replies. It is registered for carrier A2P messaging. Urgent-only windows and quiet hours are enforced in code. This repository does not include numbers, sender IDs, or message bodies.

## Knowledge vault

A private knowledge vault is kept in sync for the crew's working notes. The sync path and backups are documented internally. Vault content is not part of this repository.
