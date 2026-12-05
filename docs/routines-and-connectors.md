# Routines, schedules, and connectors

Scheduled work runs unattended inside written windows, with guards that can stop a send. The items below are in production. Exact clock times and recipient lists are omitted.

## Services that run on a schedule

- **Overnight shift summaries.** Compiled from staff notes and facility photos, including meal photos. A send guard, photo checks that keep faces and private details out, and a ledger that prevents a duplicate send. Backed by a large automated test suite.
- **Hospital-transition tracking.** A twice-daily internal digest so admissions, discharges, and coordination with case managers and discharge planners stay visible to administrators.
- **Weekday industry and licensing brief.** Sector and regulatory news, plus tracking of Community Care Licensing PIN notices from the California Department of Social Services.
- **Supply and pallet estimates.** Counts and estimates for bulk deliveries taken from photographs.

## Connectors

The crew uses standard product integrations. This document names product families only. It does not name accounts, tenants, mailboxes, or webhook URLs.

- Microsoft Outlook — internal operational mail
- Microsoft Teams — workplace collaboration where tickets and coordination already live
- Microsoft OneDrive — file storage used by the business
- Twilio — two-way SMS alert bridge, registered for carrier A2P messaging

New connectors, and changes to existing ones, require the owner's own approval.

## Quiet hours

Unsolicited chat and texts are suppressed overnight. Texts are limited to urgent items inside set windows. Those rules are enforced in code, not only as reminders.
