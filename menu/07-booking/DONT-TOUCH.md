# Don't touch

Claude changes these only after you say "yes, change X", and says what breaks first.

- **The rule that a time can be booked once.** It is in `supabase/migrations/`, on the bookings table. Without it two people can book the same chair and the page can't prevent it. Never replace it with a check in the page.
- **The row rules** in `supabase/migrations/`. They are the bouncer. Without them the tables are open to anyone with the page's key, or shut to everyone. Names and phone numbers stay unreadable to strangers.
- **The migrations folder.** Change the tables by adding a new file with a name a person can read (`0002_add_haircut_length.sql`), never by editing an old one. Live gets a new file only when you say so.
- **The two schemas, test and live.** The app has no project address and no schema name in it. `.env` is the only difference between them. Never write either into the app.
- **`SPEC.md`.** It is the agreement of what this app does and never does. Change it first, in words, before changing the app.
- **The scoped token in `.env`.** It opens the test project only. Don't swap it for a login or a key that opens more. It stays out of messages and pictures.
- **No owner login in the app.** The app only uses the publishable key. An owner's key walks past every row rule, so a page that has it has no bouncer.
- **`proofs/`, `CLAUDE.md` and `.gitignore`.**
