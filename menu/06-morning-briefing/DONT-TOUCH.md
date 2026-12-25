# Don't touch

Claude changes these only after you say "yes, change X", and says what breaks first.

- **The job's own keys in GitHub's Secrets.** The job has a publishable key and a Resend key made for it, and nothing stronger. Don't give it an owner key or your own personal keys. They are never in a file, a picture or a message.
- **`.env.proof`.** The test project's secret key, for the proofs only, as `PROOF_READ_KEY`. Test project, never live. The app and the job never read it, and it is never in GitHub's Secrets, a picture or a message. You paste it there yourself.
- **The log table and its row rule.** The job may add lines and never read, change or delete them. A log the job can edit is not a log.
- **The order: log first, email second.** If the log can't be written, no email is sent.
- **The one address.** The email goes to one address, the one in GitHub's Secrets. Never a list, never a copy to someone else, never an address typed into a file.
- **One email a run.** Even if a hundred messages came in.
- **The migrations folder.** Change the table by adding a new file with a name a person can read (`0002_add_run_length.sql`), never by editing an old one.
- **The workflow file** keeps the permissions it has: the job may read the repository and nothing else.
- **The clock's token** stays in the Vault. The clock reads it there when it presses the button. Never copy it into a table, a migration or a file.
- **`APP_SCHEMA`.** The job has its own schema. It never uses `public`.
- **`proofs/`, `CLAUDE.md` and `.gitignore`.**
