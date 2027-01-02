# Email templates

Four emails for the client, and two for the owner: a check the day before each client email, and an alert at 30 days late. The pilot sheet holds its own copy in the **Emails** tab, so edit the wording there. Read and edit them before any are sent.

| Placeholder | Filled with |
|---|---|
| `{{client_name}}` | Client |
| `{{invoice_no}}` | Invoice No |
| `{{amount}}` | Amount, with your currency |
| `{{due_date}}` | Due Date |
| `{{payment_link}}` | Payment Link |
| `{{client_email}}` | Email (owner alert only) |
| `{{days_late}}` | Days since the due date |
| `{{sender_name}}` | Sender Name in the Settings tab (owner emails only) |
| `{{last_sent}}` | Last Sent (owner alert only) |
| `{{owner_name}}` | Your name |
| `{{business_name}}` | Your business name |

In the pilot, one Gmail account, the Sender Email, sends every email. Client emails carry the owner's address as Reply-To, so replies reach the owner directly. Owner replies, such as "Paid", go to the Sender Email.
