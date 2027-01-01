# Pilot setup guide

**Status: partly ready.** You can prepare the sheet and emails today. The Make scenario has not been built yet, so no reminders are sent.

## What you need

- A Google account with Gmail and Google Sheets
- A [Make](https://www.make.com) account
- Your own payment link, for example from your payment provider
- Two email addresses of your own for testing

## 1. Prepare the sheet

1. Create a blank Google Sheet.
2. Choose **File > Import > Upload** and select [`sample-invoices.csv`](../templates/sample-invoices.csv).
3. Check that the columns match this table. Keep the names exactly as written.

| Column | What to enter |
|---|---|
| Client | Client or company name |
| Email | Where the reminder goes |
| Invoice No | A different number for every invoice |
| Amount | Number only, without a currency symbol |
| Due Date | `YYYY-MM-DD` |
| Payment Link | Your own link for this invoice |
| Status | `Pending`, `Received` or `Paused` |
| Reminders Sent | Start with `0`; updated automatically later |
| Last Sent | Leave empty; updated automatically later |

4. Select the Status column and add a dropdown with `Pending`, `Received` and `Paused`.

Use one currency per sheet during the pilot.

## 2. Approve the emails

Read the files in [`templates/emails/`](../templates/emails) and change the wording until it sounds like you. Words in double braces, such as `{{client_name}}`, are filled in for each invoice. The [template guide](../templates/emails/README.md) explains each one.

## 3. Connect Make (not available yet)

The planned scenario runs every day at 10:00:

1. Read the invoices with status `Pending`.
2. Work out how many days each one is before or after its due date.
3. Send the matching email through Gmail.
4. Add 1 to Reminders Sent and write today's date in Last Sent.
5. At 30 days late, email you instead of the client.

The export and import steps will be added to [`make/`](../make) when the scenario is ready.

## 4. Test before using real clients

Use only your own email addresses first. Check that:

- each email arrives on the right day, and not in spam
- the name, amount, due date and payment link are correct
- a reply reaches your inbox
- `Received` and `Paused` both stop the reminders
- the same reminder is never sent twice

## Keep client data private

Your sheet holds client details, so share it only with people who need it. Never upload it to GitHub.
