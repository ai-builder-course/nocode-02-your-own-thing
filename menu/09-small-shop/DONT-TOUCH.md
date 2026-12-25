# Don't touch

Claude changes these only after you say "yes, change X", and says what breaks first.

- **The signature check in the webhook.** It is the only thing that tells Stripe's message from a stranger's. Without it, anyone who finds the address can write "paid" orders.
- **Who decides that someone paid.** Only the webhook, never a page, a button or the thank-you page.
- **The two "one only" rules on orders** (one order per message, one per payment), in `supabase/migrations/`. They are what makes the same message, sent twice, one order.
- **The price comes from the storeroom.** The page sends a product number and nothing else.
- **The secret key is used in one place only,** the webhook, after the signature check. No page, no other file. It walks past every row rule.
- **The row rules** in `supabase/migrations/`. Change the tables by adding a new file with a name a person can read (`0002_add_shipping_address.sql`), never by editing an old one.
- **The live keys file.** Not in this folder, and never opened by Claude on a normal day. See `LAUNCH.md`.
- **Sandbox keys only** on laptop and preview.
- **`LAUNCH.md`.** The launch list stays as it is; you add lines, you don't remove them.
- **The scoped token in `.env`.** It opens the test project only. It stays out of messages and pictures.
- **`proofs/`, `CLAUDE.md` and `.gitignore`.**
- **`APP_SCHEMA`.** This app has its own schema. It never uses `public`.
