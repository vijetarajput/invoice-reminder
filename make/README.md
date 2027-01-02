# Make scenarios

| File | Runs daily at | What it does |
|---|---|---|
| [`1-client-reminders.json`](1-client-reminders.json) | 10:00 | Emails every invoice marked `YES` under **Aaj Bhejna Hai?** (send today?), then writes the date in Last Sent |
| [`2-owner-check.json`](2-owner-check.json) | 10:30 | Asks the owner about every invoice marked `YES` under **Kal Bhejna Hai?** (send tomorrow?) |

Both write today's date in the Settings tab first. If Gmail refuses an email, the scenario notes it in the Problem column and carries on with the next row.

The files contain no accounts, email addresses or sheet IDs. They were rebuilt from the tested scenarios with those details removed, and importing them has not been tested yet.

To set them up, follow the [setup guide](../docs/setup-guide.md).

Before committing a new export, remove all connection details, email addresses, sheet IDs, passwords and API keys.
