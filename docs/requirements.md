# Requirements

Status: draft, 1 January 2027. To be updated after the first user interviews.

## Goal

Help a small business get paid sooner by sending the right reminder on the right day, without the owner having to remember it.

## Who it is for

Freelancers, IT and marketing agencies, and consultants who send invoices by email. Shops and wholesalers who work mainly on WhatsApp are not the focus of the first version.

## Scope of version 1

One company, one role. Everyone who logs in sees the same data.

| # | Feature | Done when |
|---|---|---|
| 1 | Login | Only people from the company can open the tool |
| 2 | Excel/CSV upload | Client, email, invoice number, amount and due date are imported, and rows with missing or invalid values are listed with the reason |
| 3 | Today's list | Every unpaid invoice shows days late, amount and risk level, with the most urgent first |
| 4 | Automatic email reminders | Each reminder goes out once, on its scheduled day, with the payment link |
| 5 | AI-drafted messages | The tone goes from polite to firm, and no wording is sent until the owner has approved the template |
| 6 | Received and Paused | Selecting either one stops all later reminders for that invoice |
| 7 | Dashboard | Shows the total outstanding, total late and total received |

## Reminder schedule

| Day | Recipient | Purpose |
|---|---|---|
| 3 days before due | Client | Friendly heads-up |
| 1 day late | Client | Reminder with payment link |
| 7 days late | Client | Direct follow-up, asks for a payment date |
| 15 days late | Client | Firm final reminder |
| 30 days late | Owner | Suggests a phone call; the client gets no email |

## Rules

- A client receives at most four emails for one invoice.
- Only invoices with status **Pending** are emailed.
- Emails go out in the owner's name, and client replies go straight to the owner.
- The client pays the business directly. The tool never receives or holds money.
- Real client data is never stored in this repository.

## Risk level

The first version uses simple rules based on days late, amount, and how often the client has paid late before. The exact limits will be set with pilot users.

## Pilot

The pilot uses Google Sheets, Make and Gmail, with a separate sheet and setup for each user. It covers the reminder schedule, the rules above, and a basic summary inside the sheet. Login, file upload, AI drafting and risk levels wait for the web app.

Make runs once a day at 10:00. If a run is missed, a reminder due that day could be skipped, so the pilot needs a way to notice failed runs.

## Out of scope for version 1

- WhatsApp (planned for version 2)
- Collecting payments
- Creating invoices, or accounting
- Several companies in one installation
- A mobile app

## What to measure

- Average days from due date to payment, before and after using the tool
- Share of invoices paid late
- Time spent on follow-ups each week

Money received after a reminder was not necessarily caused by it, so compare before and after instead of claiming every payment.

## Open questions

- Do the target users send invoices by email or on WhatsApp?
- Should the owner be asked "Has this been paid?" the day before each reminder?
- Does one sheet need to support more than one currency?
- What would users pay for a hosted version?
