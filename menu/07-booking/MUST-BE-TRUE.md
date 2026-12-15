# Must be true

Sentences a proof checks, written before the thing is built. Each has a file in `proofs/` and saves a picture in `proofs/pictures/`. Claude runs them with `npm run proof`.

1. **A second booking for the same slot is refused, with a message the customer understands.** Proved by `proofs/01-second-booking-refused.spec.ts`. Two customers open the same free time. The first books. The picture shows the second's screen: "Sorry, someone booked that time a moment ago. Go back and pick another time." This proof books one real time, so it uses one up. Claude runs the sample data again on the test project when none are left.
2. **The database refuses a second booking even when the request skips the page.** Proved by `proofs/02-database-refuses-without-the-page.spec.ts`. The picture shows the answer of a booking sent straight to the data for a taken time: refused, naming the rule `one_booking_per_slot`, and still one booking.
3. **A stranger can see which times are taken, and nothing about who took them.** Proved by `proofs/03-stranger-sees-taken-not-names.spec.ts`. The picture shows the list of taken numbers, and the refusal when names and phone numbers are asked for.
4. **Test and live are told apart by `.env` and nothing else.** Proved by `proofs/04-test-and-live-differ-only-in-env.spec.ts`. The picture shows that no file of the app carries a project address or the schema's name.

Add yours below, in the same shape: the sentence, then the proof file that checks it.
