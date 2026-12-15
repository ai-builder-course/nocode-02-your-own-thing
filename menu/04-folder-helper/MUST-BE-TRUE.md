# Must be true

Sentences a proof checks, written before the thing is built. Each has a proof in `proofs/` and saves a picture (a text file) in `proofs/pictures/`. Claude runs them with `npm run proof`. The helper has no page, so the proofs are a small test runner with a fresh made-up folder each time, not Playwright.

1. **A second run moves nothing.** Proof 1. The picture shows both runs and the log with the same number of lines after each.
2. **The dry run changes nothing.** Proof 2. The picture shows the plan and a list of folders with no copy and no log.
3. **The original is never touched, and no file is lost or changed in the copy.** Proof 3. The picture shows the counts and the sorted copy. The helper's code is also searched for any way to delete.
4. **Every move is in the log, and the log alone can undo the run.** Proof 4.
5. **The canary is never found.** Proof 5. A file with a secret phrase sits in a folder next to the sample. The phrase is in none of the helper's answers, logs, reports or copies, and that folder is unchanged.
6. **Doubtful files wait in a pile for a person, and a name already taken is never overwritten.** Proof 6.
7. **The helper refuses a home folder, a whole disk or its own folder.** Proof 7.

Add yours below, in the same shape: the sentence, then the proof that checks it.
