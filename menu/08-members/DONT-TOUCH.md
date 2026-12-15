# Don't touch

Claude changes these only after you say "yes, change X", and says what breaks first.

- **The row rules** in `supabase/migrations/`. They are the bouncer, and `PERMISSIONS.md` is what they keep. Without them the tables are open to anyone with the page's key, or shut to everyone.
- **`PERMISSIONS.md`.** Change a cell in words first, then change the rule that keeps it, then run the proof that tries every cell. Never only one of the three.
- **`DATA-MAP.md`.** If the app starts keeping something new about people, the map says so first.
- **The role column.** Nothing in the app writes it. Don't add a button, a form or a rule that lets a member or the page set a role. Staff are made in the table view.
- **Who is asking comes from the login.** Never from a field in a form, a link or a cookie the page writes by itself.
- **The migrations folder.** Change the tables by adding a new file with a name a person can read (`0002_add_phone_to_profiles.sql`), never by editing an old one.
- **The rule that a session can be booked once.** In the migration, never only in a page.
- **The scoped token and `PROOF_PASSWORD` in `.env`.** Test project only. They stay out of messages and pictures. The three test accounts never exist on live with these passwords.
- **No owner login in the app.** The app only uses the publishable key and the visitor's own pass. An owner's key walks past every row rule.
- **`proofs/`, `CLAUDE.md` and `.gitignore`.**
- **`APP_SCHEMA`.** This app has its own schema. It never uses `public`.
