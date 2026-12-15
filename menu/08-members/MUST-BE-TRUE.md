# Must be true

Sentences a proof checks, written before the thing is built. Each has a file in `proofs/` and saves a picture in `proofs/pictures/`. Claude runs them with `npm run proof`.

1. **A member can't make themselves staff.** Proved by `proofs/01-member-cant-make-themselves-staff.spec.ts`, with two accounts: Ana tries to make herself staff and to make Ben staff, and Ben tries to make Ana staff. The picture shows each answer refused and, afterwards, two members and one staff.
2. **Every cell of `PERMISSIONS.md` is true.** Proved by `proofs/02-every-cell-of-the-table.spec.ts`, which reads the table and tries every cell with a real login (a visitor, a member, a staff member). The picture is the table, green where the rules agree. If a cell is added or changed in the file and not in the rules, a cell goes red.
3. **A member who logs in sees their own bookings and no one else's, and no staff page.** Proved by `proofs/03-member-sees-own-bookings-and-no-staff.spec.ts`, through the login screen. The picture shows Ana's one booking.
4. **Test and live are told apart by `.env` and nothing else.** Proved by `proofs/04-test-and-live-differ-only-in-env.spec.ts`. The picture shows that no file of the app carries a project address or the schema's name.

The proofs leave the data as they found it: each cell makes its own session to work on and removes it. The proofs need the three test accounts and `PROOF_PASSWORD` in `.env`.

Add yours below, in the same shape: the sentence, then the proof file that checks it.
