# Must be true

Sentences a proof checks, written before the thing is built. Each has a proof in `proofs/` and saves a picture (a text file) in `proofs/pictures/`. Claude runs them with `npm run proof`. The job has no page, so the proofs are a small test runner, not Playwright. They use a stand-in for Resend that records what would be sent.

1. **A run nobody pressed left a row in the log.** Proof 1. The clock's time is checked in the migrations, then the job runs as if the clock had pressed the button. The picture shows the log, every line marked as started by the clock.
2. **The log is written before the email is sent.** Proof 2. The picture shows how many lines were in the log when the email arrived. With the log broken on purpose, no email is sent and the run is red.
3. **One email, to one address.** Proof 3. The picture shows the one email recorded. A list of two addresses is refused.
4. **A failed email leaves an error line and a red run.** Proof 4. The picture shows the log with the error line and no line saying the email was sent.
5. **The job's key can add log lines but not read, change or delete them.** Proof 5.
6. **No key is written in any file.** Proof 6.

A green run on GitHub only means the job did not crash. These sentences are what "right" means.

Add yours below, in the same shape: the sentence, then the proof that checks it.
