# Don't touch

Claude changes these only after you say "yes, change X", and says what breaks first.

- **The row rules** in `supabase/migrations/`. They are the bouncer. Without them the tables are open to anyone with the page's key, or shut to everyone.
- **The migrations folder.** Change the tables by adding a new file with a name a person can read (`0002_add_bike_colour.sql`), never by editing an old one.
- **The scoped token in `.env`.** It opens the test project only. Don't swap it for a login or a key that opens more. It stays out of messages and pictures.
- **No owner login in the app.** The app only uses the publishable key. An owner's key walks past every row rule, so a page that has it has no bouncer.
- **The pointer from `rentals` to `bikes`.** It is what refuses a rental for a bike that doesn't exist.
- **`proofs/`, `CLAUDE.md` and `.gitignore`.**
- **`APP_SCHEMA`.** This app has its own schema. It never uses `public`.
