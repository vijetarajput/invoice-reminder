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
| 5 | AI-drafted messages | The tone goes from polite to firm, and no wording is sent until the sender has approved the template |
| 6 | Received and Paused | Selecting either one stops all later reminders for that invoice |
| 7 | Dashboard | Shows the total outstanding, total late and total received |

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

## Risk level

The first version uses simple rules based on days late, amount, and how often the client has paid late before. The exact limits will be set with pilot users.

## Pilot

The pilot uses one private Google Sheet for all pilot users, two Make scenarios and one Gmail account. It covers the reminder schedule and the rules above, and asks the sender the day before each client email whether the invoice has been paid. Login, file upload, AI drafting and risk levels wait for the web app.

Make sends reminders once a day at 10:00 and sender checks at 10:30. If a run is missed, a client reminder can still go out up to 2 days later. The 30-day alert goes out on the next run. A missed sender check is not sent again.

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
- Do senders find the "Has this been paid?" check the day before each reminder useful?
- Does one sheet need to support more than one currency?
- What would users pay for a hosted version?
