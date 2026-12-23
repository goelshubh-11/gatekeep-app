# Gatekeep

QR-code check-in for college events. Register attendees, email each one a single-use QR pass, and scan the passes at the gate from any phone browser.

Built with Node.js, Express and SQLite. The front end is plain HTML and JavaScript and can be installed as a PWA.

## What it does

- **Registration:** add students one at a time, paste them in bulk, or send them in from Microsoft Forms through Power Automate.
- **QR passes:** every student gets a random token, emailed as a QR image through the Brevo API. The code holds only the token, no personal data.
- **Gate scanner:** scans with the phone camera and answers Verified, Already scanned, Wrong event or Invalid.
- **Multiple events:** each event has its own roster, stats and check-in data.
- **Roster:** live check-in status, CSV export and a resend button for each pass.

## How it works

- **A pass can only be used once.** The lookup and the "mark as used" update run inside one SQLite transaction (`verifyTxn` in `db.js`), so two gates scanning the same pass cannot both let it through.
- **A pass only works at its own event.** A valid token from another event is rejected.
- **Roles are checked on the server** for every request:

| Role | Can do |
|---|---|
| Admin | Everything, in every event, including creating events and managing the team |
| Employee | Register students, see the roster and add scanners, in assigned events |
| Scanner | Scan passes, in assigned events |

- **Logins:** passwords are hashed with bcrypt and sessions are JWTs. New users confirm their email with a one-time code.
- **Destructive actions** such as deleting an event need a separate admin key.

## Run it locally

Needs Node.js 18 or newer.

```bash
git clone https://github.com/goelshubh-11/gatekeep-app.git
cd gatekeep-app
npm install
cp .env.example .env    # then fill in your values
npm start
```

Open http://localhost:3000 and log in with the `ADMIN_USERNAME` and `ADMIN_PASSWORD` from your `.env`. That account is created the first time the server starts with an empty database.

Emails need a [Brevo](https://www.brevo.com) API key and a sender address verified in Brevo. Without them the app still runs, but passes and signup codes are not sent.

## Deploy

[DEPLOY.md](DEPLOY.md) covers Railway and Render. Phone cameras only work over HTTPS, so use a hosted URL on event day. [POWER_AUTOMATE.md](POWER_AUTOMATE.md) covers Microsoft Forms.

## Project structure

```
server.js      API routes and permission checks
db.js          SQLite schema and queries, scan transaction
auth.js        password hashing and tokens
mailer.js      QR generation and Brevo emails
public/        scanner, roster and admin interface (PWA)
```

## Data and security

`.env` and `gatekeep.db` hold secrets and personal data. Both are in `.gitignore`; never commit them. Delete the database after the event if your college's data policy asks for it.
