# Must be true

Sentences a proof checks, written before the thing is built. Each has a file in `proofs/` and saves a picture in `proofs/pictures/`. Claude runs them with `npm run proof`.

1. **Every change to a record leaves a line with who, when and why.** Proved by `proofs/01-every-change-leaves-a-line.spec.ts`. A change made in the page, a new member made in the page and a change that skips the page each leave a line. The picture shows the change log with all three, with the staff member's e-mail and the reason.
2. **A change with no reason is refused, and nothing changes.** Proved by `proofs/02-change-without-reason-refused.spec.ts`. The picture shows the refusals, the same status before and after, and the same number of lines.
3. **Someone who is not on the staff list sees no records and can change none.** Proved by `proofs/03-not-staff-sees-nothing.spec.ts`. The pictures show the "Not on the staff list" page, then empty answers.
4. **Nobody can edit or delete a line of the log, not even with the owner key.** Proved by `proofs/04-log-cannot-be-edited.spec.ts`. The picture shows four refusals and the line unchanged.

Add yours below, in the same shape: the sentence, then the proof file that checks it.
