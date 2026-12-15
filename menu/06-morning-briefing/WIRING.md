# Wiring

Scene: https://ai-builder-course.com/scenes/morning-briefing (placeholder, the address is set when the course site is published)

## Parts and where each one runs

| Part | What it does | Runs on |
| --- | --- | --- |
| Clock | At 06:30 UTC every day, presses the job's "Run workflow" button on GitHub, with a token from the Vault | Supabase. Your test project (pg_cron and pg_net) |
| Button | Starts the job. The clock presses it, or a person in GitHub's Actions tab. The run's name says which | GitHub |
| Job | Reads the messages, writes the log, sends the email. Then it is gone | A fresh computer GitHub lends it for a minute |
| Source | The messages. A made-up file in the repository for now. Later an address on the internet | The repository, or someone else's computer |
| Storeroom | One table, the log, in the schema `lantern_briefing` | Supabase. Your test project |
| Bouncer | A row rule on the log: the job may add lines, never read, change or delete them | Inside the storeroom |
| Mailman | Resend, which sends the one email | Someone else's computer |
| Your inbox | Where the email lands | Yours |

## What goes where

1. The clock in the test project presses the button on GitHub, with the one token it may use: start this repo's workflows. GitHub starts the job. The job has only the keys GitHub's Secrets hand it.
2. The job reads the messages from the last 24 hours.
3. **Log first.** It writes one line in the log for each message. If the log refuses, the job stops there: no email, and the run shows red.
4. **Email second.** It sends one email to one address through Resend. Then it writes a line saying so.
5. If anything fails, it tries to leave an "error" line, and the run shows red.

## The log

One line per thing: which run, when, who started it (the clock, a button, a person on a laptop), what kind (read, email or error), and what. Lines are only added. You read them in the storeroom's table view.

## Keys

| Key | Where it lives | Leaves the laptop? |
| --- | --- | --- |
| Publishable key | GitHub's Secrets (and `.env` on the laptop) | Goes to Supabase with each line. The bouncer limits it to adding lines |
| Resend key | GitHub's Secrets (and `.env` on the laptop, if you try it there) | Goes to Resend with the email. A key made for this job only |
| The address it sends to | GitHub's Secrets | Goes to Resend |
| Proof read key (`PROOF_READ_KEY`) | `.env.proof`, test project's secret key, gitignored | Never. Only the proofs read it, to look at the log. The app and the job never do. Never the live project's key |
| Scoped token | `.env`, test project only | Never. Only Claude uses it, to change the tables on test |

## What leaves the laptop

Nothing, until the job runs: it runs on GitHub. The message texts go to Supabase (the log holds only each subject) and to Resend (the email holds the full text).

## Places

Laptop (your `.env`, to try the job once by hand), preview (the job on GitHub, pointed at the test project), live (not here, later). Claude says which one it is in.

## The clock's limits

The clock fires on the minute, in UTC. It needs two things to press the button: the token in the Vault and the repo's name in the `clock` table. Without either it fires and does nothing. The token has an end date: when it passes, the clock presses and GitHub says no, so put the date in your calendar. A free Supabase project that nobody uses for a week is paused, and a paused project's clock stops; the job's daily rows keep it in use. GitHub's own schedule (a `cron` line in the workflow) isn't used: in the course's tests it didn't fire at all, and GitHub says it may be late or dropped when busy. Claude can't see the Vault or GitHub's history from here: the proofs try the job as the clock would start it.
