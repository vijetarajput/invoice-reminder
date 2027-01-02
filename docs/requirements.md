# Requirements

Status: draft, 2 January 2027. To be updated after the first user interviews.

## Goal

Help a small business get paid sooner by sending the right reminder on the right day, without the owner having to remember it.

## Who it is for

Freelancers, IT and marketing agencies, and consultants who send invoices by email. Shops and wholesalers who work mainly on WhatsApp are not the focus.

## Scope

A private Google Sheet, two Make scenarios and one Gmail account.

| # | Feature | Done when |
|---|---|---|
| 1 | Invoice list | Each invoice is one row, and a row with a missing or invalid value shows the reason and is not emailed |
| 2 | Automatic email reminders | Each reminder goes out once, on its scheduled day, with the payment link |
| 3 | Check with the sender | The day before each client email, the sender is asked whether the invoice has been paid |
| 4 | Editable wording | The wording of every email can be changed in the sheet |
| 5 | Received and Paused | Selecting either one stops all later reminders for that invoice |

## Reminder schedule

| Day | Recipient | Purpose |
|---|---|---|
| 3 days before due | Client | Friendly heads-up |
| 1 day late | Client | Reminder with payment link |
| 7 days late | Client | Direct follow-up, asks for a payment date |
| 15 days late | Client | Firm final reminder |
| 30 days late | Sender | Suggests a phone call; the client gets no email |

## Rules

- A client receives at most four emails for one invoice.
- Only invoices with status **Pending** are emailed.
- Emails go out in the sender's name (the person the client owes), and client replies go straight to the sender.
- The client pays the business directly. The tool never receives or holds money.
- Real client data is never stored in this repository.

## Daily runs

Make sends reminders once a day at 10:00 and sender checks at 10:30. If a run is missed, a client reminder can still go out up to 2 days later. The 30-day alert goes out on the next run. A missed sender check is not sent again.

## Out of scope

- WhatsApp
- Collecting payments
- Creating invoices, or accounting
- Login, file upload and a dashboard
- A mobile app

## What to measure

- Average days from due date to payment, before and after using the tool
- Share of invoices paid late
- Time spent on follow-ups each week

Money received after a reminder was not necessarily caused by it, so compare before and after instead of claiming every payment.

## Open questions

- Do the target users send invoices by email or on WhatsApp?
- Do senders find the "Has this been paid?" check the day before each reminder useful?
- Does one sheet need to support more than one currency?
