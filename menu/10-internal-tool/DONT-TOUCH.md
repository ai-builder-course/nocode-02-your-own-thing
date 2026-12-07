# Don't touch

Claude changes these only after you say "yes, change X", and says what breaks first.

- **The log keeper and the change log.** The line for every change, kept by the storeroom. If it goes, a change can happen with nobody knowing who or why. The log can't be edited or emptied, and that stays.
- **The reason on every change.** The storeroom refuses a change without one. The form asks for it too, but the storeroom is what counts.
- **The staff list and the check against it.** Staff accounts are made by the owner, by hand. There is no sign-up page and none is added.
- **The row rules** in the migrations folder. Change the tables by adding a new file with a name a person can read (`0002_add_boat_shed_key.sql`), never by editing an old one.
- **No deleting.** A member who leaves gets the status "left". Nothing in the tool deletes a row.
- **`LIVE.md`, `LIVE-LOG.md` and the settings that make Claude ask before live.** How to open live and close it, the log of every opening, and the rule that stops Claude until you say yes.
- **The read-only login for live.** Its file is outside this folder. Claude never reads it without your yes, and never changes it.
- **The place row.** One row says "test" here and "live" on live. Claude reads it before it works on data.
- **No owner login in the app.** The app only uses the publishable key and the staff member's own token.
- **The scoped token in `.env`.** It opens the test project only. It stays out of messages and pictures.
- **`proofs/`, `CLAUDE.md` and `.gitignore`.**
- **`APP_SCHEMA`.** This app has its own schema. It never uses `public`.
