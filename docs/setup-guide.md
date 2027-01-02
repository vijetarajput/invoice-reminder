# Pilot setup guide

This guide sets up daily invoice reminders with Google Sheets, Make and Gmail. You don't need to write code.

## How it works

1. You add an invoice to the sheet, with its due date and the client's email.
2. The day before each reminder, the **sender** (the person the client owes) gets an email: "Has this been paid?"
3. If the sender does nothing, the client gets the reminder the next day. This happens 3 days before the due date, and again 1, 7 and 15 days after it.
4. If the client replies, the reply goes to the sender.
5. When the money arrives, change the status to `Received`. The reminders stop.

If an invoice is still unpaid after 30 days, the sender gets an email saying it is time to call the client.

The sheet works out what to send each day. Make, an automation website, reads the sheet once a day and sends the emails through your Gmail.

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
| Send-From Email | The Gmail address that sends every email. It must be the account you connect in Make in step 4. |
| Test Client Email | Your first test address. Only the test rows use it. |
| Test Reply-To Email | Your second test address. Only the test rows use it, as their Sender Email. |
| Send-From Name | The name, not an address, at the end of emails to the sender |
| Currency | The symbol shown before each amount |

Leave Run Date and Today alone. Catch-up Days is how long a client reminder can still go out after a missed run.

Replies go to two places:

- **Client replies** go to the Sender Email in that invoice's row.
- **The sender's replies**, such as "Paid", go to the Send-From Email in the Settings tab.

If you send reminders only for your own business, use the same address for both. Every reply then arrives in one inbox. Use the account's main address, because Gmail doesn't put mail you send to your own alias in your inbox.

Changing Send-From Email in the sheet does not change which account sends the emails. To do that, also connect the new account in Make.

## 3. Approve the emails

Read the **Emails** tab and change the wording until it sounds like you. Leave words in double braces, such as `{{client_name}}`, as they are. The [template guide](../templates/emails/README.md) explains each one.

## 4. Connect the sheet to Make

In Make, an automation is called a **scenario**, and each round step in it is a **module**. There are two scenarios to set up. Finish the first one, then repeat the same steps for the second.

| File | What it does | Time |
|---|---|---|
| [`1-client-reminders.json`](../make/1-client-reminders.json) | Emails your clients | 10:00 |
| [`2-sender-check.json`](../make/2-sender-check.json) | Asks the sender the day before | 10:30 |

**Import the file**

1. Open the file from the table and click GitHub's download button.
2. In Make, create a new scenario.
3. Click the **three dots** in the upper-right corner, then **Import blueprint**.
4. Click **Choose File**, select the file you downloaded, and click **Save**. The modules appear on the screen.

**Connect your accounts**

5. Click each Google Sheets module. There are 4 in the first scenario and 3 in the second. In each one, choose or add your Google account, and replace `YOUR_SPREADSHEET_ID` with the sheet ID from step 1.
6. Click the Gmail module and connect the Gmail account you entered as Send-From Email.

**Finish**

7. Not in India? Replace `Asia/Kolkata` with your [time zone name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones), such as `Europe/London`, in every module that contains it.
8. Set the schedule to every day, at the time in the table.
9. Save, but **leave the scenario switched off**. You will test it first.

These two files have not been import-tested yet. If something looks different, Make's [blueprint guide](https://help.make.com/blueprints) has more detail.

## 5. Test with your own addresses

The sheet comes with eight invented invoices that use your two test addresses. Their due dates move with today's date, so the test works on any day.

Open each scenario and click **Run once**. You should get 4 reminders at the Test Client Email address, and 2 emails at the Test Reply-To Email address: a 30-day alert and a day-before check. Check that:

- the emails are not in spam
- the name, amount, due date and payment link are correct
- replying to a client reminder addresses the sender
- the `Received` and `Paused` invoices got no email
- running the client reminders again sends nothing

## 6. Add real invoices

1. Clear columns A to L of the test rows. Don't delete the rows, because columns M to V hold the formulas.
2. Enter one invoice per row in columns A to J:

| Column | What to enter |
|---|---|
| Sender Name, Sender's Business Name, Sender Email | Who sent the invoice. Client replies go to the Sender Email. |
| Client, Client Email | Who has to pay |
| Invoice No | A different number for every invoice |
| Amount | Number only, without a currency symbol |
| Due Date | `YYYY-MM-DD` |
| Payment Link | The sender's own link for this invoice |
| Status | `Pending`, `Received` or `Paused` |

3. Look at **Send Today?**. A red cell names what is wrong, for example `EMAIL MISSING` or `INVALID DATE`. That invoice is not emailed until you fix it.
4. Switch both scenarios on.

The formulas reach row 301. For more invoices, copy columns M to V further down.

## Every day

- When a sender replies "Paid", change the status to `Received`.
- Use `Paused` to stop reminders for a while.
- Check the Problem column. Text there means an email was refused on that date.

## Keep client data private

Share the sheet only with people who need it, and never upload it to GitHub.
