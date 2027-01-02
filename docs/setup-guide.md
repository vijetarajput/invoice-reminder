# Pilot setup guide

This guide sets up daily invoice reminders with Google Sheets, Make and Gmail. You don't need to write code.

## What you need

- A Google account, with Gmail for sending the reminders
- A [Make](https://www.make.com) account. The free plan allowed two active scenarios and 1,000 credits a month in January 2027.
- Two email addresses of your own for testing

## 1. Add the sheet to Google Drive

1. Download [`invoice-reminder-sheet.xlsx`](../templates/invoice-reminder-sheet.xlsx) and upload it to Google Drive.
2. Open it and choose **File > Save as Google Sheets**. Use the new copy from here on.
3. In **File > Settings**, set your time zone.
4. Copy the sheet ID from the address bar. It is the long part between `/d/` and `/edit`.

Keep the sheet private. It will hold client details.

## 2. Fill in the Settings tab

| Setting | What to enter |
|---|---|
| Pilot Gmail | The Gmail address that sends the emails |
| Test Client Email | Your first test address |
| Test Owner Email | Your second test address |
| Sender Name | The name at the end of emails to the owner |
| Currency | The symbol shown before each amount |

Leave Run Date and Aaj (today) alone. Catch-up Days is how long a client reminder can still go out after a missed run.

## 3. Approve the emails

Read the **Emails** tab and change the wording until it sounds like you. Leave words in double braces, such as `{{client_name}}`, as they are. The [template guide](../templates/emails/README.md) explains each one.

## 4. Import the scenarios into Make

Do this for both files in [`make/`](../make):

1. Create a new scenario. Click the three dots at the top right, choose **Import blueprint**, select the file and click **Save**. Make's [blueprint guide](https://help.make.com/blueprints) has more detail.
2. Open each Google Sheets module, connect your Google account, and replace `YOUR_SPREADSHEET_ID` with your sheet ID.
3. Open the Gmail module and connect the Gmail account that sends the emails.
4. Set the schedule to every day, at 10:00 for client reminders and 10:30 for the owner check.
5. If you are not in India, replace `Asia/Kolkata` with your time zone in every module that contains it.
6. Save, and leave the scenario switched off.

## 5. Test with your own addresses

The sheet comes with eight invented invoices that use your two test addresses. Their due dates move with today's date, so the test works on any day.

Run each scenario once by hand. You should get 4 reminders at the client address, and 2 emails at the owner address: a 30-day alert and a day-before check. Check that:

- the emails are not in spam
- the name, amount, due date and payment link are correct
- replying to a client reminder addresses the owner
- the `Received` and `Paused` invoices got no email
- running the client reminders again sends nothing

## 6. Add real invoices

1. Clear columns A to L of the test rows. Don't delete the rows, because columns M to V hold the formulas.
2. Enter one invoice per row in columns A to J:

| Column | What to enter |
|---|---|
| Owner, Business, Owner Email | Who sent the invoice. Client replies go to this email. |
| Client, Client Email | Who has to pay |
| Invoice No | A different number for every invoice |
| Amount | Number only, without a currency symbol |
| Due Date | `YYYY-MM-DD` |
| Payment Link | The owner's own link for this invoice |
| Status | `Pending`, `Received` or `Paused` |

3. Look at **Aaj Bhejna Hai?** (send today?). A red cell names what is wrong, for example `EMAIL MISSING` or `DATE GALAT` (wrong date). That invoice is not emailed until you fix it.
4. Switch both scenarios on.

The formulas reach row 301. For more invoices, copy columns M to V further down.

## Every day

- When an owner replies "Paid", change the status to `Received`.
- Use `Paused` to stop reminders for a while.
- Check the Problem column. Text there means an email was refused on that date.

## Keep client data private

Share the sheet only with people who need it, and never upload it to GitHub.
