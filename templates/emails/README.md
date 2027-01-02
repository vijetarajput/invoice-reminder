# Email templates

Four emails for the client, and two for the sender, the person the client owes: a check the day before each client email, and an alert at 30 days late. The pilot sheet holds its own copy in the **Emails** tab, so edit the wording there. Read and edit them before any are sent.

| Placeholder | Filled with |
|---|---|
| `{{client_name}}` | Client |
| `{{invoice_no}}` | Invoice No |
| `{{amount}}` | Amount, with your currency |
| `{{due_date}}` | Due Date |
| `{{payment_link}}` | Payment Link |
| `{{client_email}}` | Email (30-day alert only) |
| `{{days_late}}` | Days since the due date |
| `{{send_from_name}}` | Send-From Name in the Settings tab (emails to the sender only) |
| `{{last_sent}}` | Last Sent (30-day alert only) |
| `{{sender_name}}` | Sender Name |
| `{{business_name}}` | Sender's Business Name |

In the pilot, one Gmail account, the Send-From Email, sends every email. Client emails carry the Sender Email as Reply-To, so replies reach the sender directly. The sender's own replies, such as "Paid", go to the Send-From Email.
