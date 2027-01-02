# Changelog

Notable changes to this project are listed here, newest first.

## Unreleased

### Added (2027-01-02)

- Pilot sheet template with formulas and eight invented invoices
- Two Make scenarios: daily client reminders, and a check email to the owner the day before
- Owner check email
- Setup guide for running the pilot

### Changed (2027-01-02)

- Overdue emails now show the actual number of days late
- All pilot users share one private sheet, instead of one sheet each
- The sheet, its guide and the Make scenarios are fully in English
- The person who sent the invoice is now called the sender, not the owner, in the sheet, emails and docs
- The Pilot Gmail setting is now called Send-From Email, and the setup guide explains where replies go
- The setup guide starts with a short "How it works" section, and the Make steps are simpler
- This repository now covers only the Google Sheets and Make version, so the README and requirements no longer describe a web app

### Removed (2027-01-02)

- The empty `app/` folder, and the sample CSV in the web app's planned format

### Fixed (2027-01-02)

- Make no longer reports an error on days when there is nothing to send

### Tested (2027-01-02)

- First pilot test with invented invoices: 6 emails sent, 4 to the test client and 2 to the test owner
- Invoices marked Received or Paused got no email, and a second run sent no repeats

### Added (2027-01-01)

- Project structure, README and MIT license
- First draft of the requirements and the pilot setup guide
- Four client reminder emails and one owner alert
- Sample invoices with invented data
