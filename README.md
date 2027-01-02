# invoice-reminder

Polite, scheduled email reminders for unpaid invoices. Free and open source, built with Google Sheets, Make and Gmail.

**Status: pilot.** It has been tested with invented invoices, and has no real users yet. To run it yourself, follow the [setup guide](docs/setup-guide.md).

## The problem

Freelancers, small agencies and consultants often get paid late. Following up means checking a spreadsheet, remembering who is overdue, and writing an awkward email. Invoices get forgotten, and the money arrives later than it should.

## What it does

1. Reads your invoices from a spreadsheet: client, email, invoice number, amount and due date.
2. Shows how many days late each invoice is.
3. Emails each client on a fixed schedule, using templates you have approved and your own payment link.
4. Stops as soon as you mark the invoice **Received** or **Paused**.
5. Tells you when it is time to call the client yourself.

| When | Who gets an email | Template |
|---|---|---|
| 3 days before the due date | Client | [Friendly heads-up](templates/emails/1-before-due.md) |
| 1 day late | Client | [Reminder](templates/emails/2-one-day-late.md) |
| 7 days late | Client | [Direct follow-up](templates/emails/3-seven-days-late.md) |
| 15 days late | Client | [Firm final reminder](templates/emails/4-fifteen-days-late.md) |
| The day before each client email | You, not the client | [Has this been paid?](templates/emails/6-day-before-check-sender.md) |
| 30 days late | You, not the client | [Time to call](templates/emails/5-thirty-days-late-sender.md) |

## What it does not do

- Hold or move money. Clients pay you directly through your own payment link.
- Create invoices or do your accounting.
- Send WhatsApp messages.

## What comes next

This version is meant to stay small. The next changes will be fixes for problems that people find while setting it up or using it. If you get stuck, please [open an issue](https://github.com/vijetarajput/invoice-reminder/issues), without any real client details.

## What is in this repository

| Path | Contents |
|---|---|
| [`docs/requirements.md`](docs/requirements.md) | What it must do, and the rules it follows |
| [`docs/setup-guide.md`](docs/setup-guide.md) | How to run the pilot yourself |
| [`templates/invoice-reminder-sheet.xlsx`](templates/invoice-reminder-sheet.xlsx) | The pilot sheet, with formulas and invented invoices |
| [`templates/emails/`](templates/emails) | The reminder emails |
| [`make/`](make) | The two Make scenarios, ready to import |

## Privacy

Never commit real client names, emails, invoices, passwords or API keys. All sample data here is invented.

## License

[MIT](LICENSE)
