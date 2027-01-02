# invoice-reminder

Polite, scheduled email reminders for unpaid invoices, driven by a simple spreadsheet.

**Status: pilot.** The Google Sheets, Make and Gmail version has been tested with invented invoices, and has no real users yet. The web app has not been started. To run the pilot yourself, follow the [setup guide](docs/setup-guide.md).

## The problem

Freelancers, small agencies and consultants often get paid late. Following up means checking a spreadsheet, remembering who is overdue, and writing an awkward email. Invoices get forgotten, and the money arrives later than it should.

## What the tool will do

1. Read your invoices from a spreadsheet: client, email, invoice number, amount and due date.
2. Show who is late, by how much, and who to chase first.
3. Email each client on a fixed schedule, using templates you have approved and your own payment link.
4. Stop as soon as you mark the invoice **Received** or **Paused**.
5. Tell you when it is time to call the client yourself.

| When | Who gets an email | Template |
|---|---|---|
| 3 days before the due date | Client | [Friendly heads-up](templates/emails/1-before-due.md) |
| 1 day late | Client | [Reminder](templates/emails/2-one-day-late.md) |
| 7 days late | Client | [Direct follow-up](templates/emails/3-seven-days-late.md) |
| 15 days late | Client | [Firm final reminder](templates/emails/4-fifteen-days-late.md) |
| The day before each client email | You, not the client | [Has this been paid?](templates/emails/6-day-before-check-sender.md) |
| 30 days late | You, not the client | [Time to call](templates/emails/5-thirty-days-late-sender.md) |

## What it will not do

- Hold or move money. Clients pay you directly through your own payment link.
- Create invoices or do your accounting.
- Send WhatsApp messages in the first version.

## Plan

1. **Pilot:** Google Sheets, Make and Gmail, with a few users.
2. **Version 1:** an open source web app, if the pilot shows that people use it.
3. **Version 2:** WhatsApp reminders.

## What is in this repository

| Path | Contents |
|---|---|
| [`docs/requirements.md`](docs/requirements.md) | What the first version must do |
| [`docs/setup-guide.md`](docs/setup-guide.md) | How to run the pilot yourself |
| [`templates/invoice-reminder-sheet.xlsx`](templates/invoice-reminder-sheet.xlsx) | The pilot sheet, with formulas and invented invoices |
| [`templates/sample-invoices.csv`](templates/sample-invoices.csv) | Invented invoices in the web app's planned upload format |
| [`templates/emails/`](templates/emails) | The reminder emails |
| [`make/`](make) | The two Make scenarios, ready to import |
| [`app/`](app) | Reserved for the web app |

## Privacy

Never commit real client names, emails, invoices, passwords or API keys. All sample data here is invented.

## License

[MIT](LICENSE)
