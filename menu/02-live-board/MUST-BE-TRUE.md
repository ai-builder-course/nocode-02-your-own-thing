# Must be true

Sentences a proof checks, written before the thing is built. Each has a file in `proofs/` and saves a picture in `proofs/pictures/`. Claude runs them with `npm run proof`.

1. **When the service is down, the board says so and shows no invented number.** Proved by `proofs/01-service-down-no-invented-number.spec.ts`. The service is stood in by a dead address. The picture shows the board's message and no digit.
2. **Every number on the board is the service's number, and the AI's sentence has no number in it.** Proved by `proofs/02-numbers-come-from-the-service.spec.ts`. Two pictures: the numbers with a sentence, and the numbers with a note that a sentence with a number in it was dropped.
3. **When the AI is down, the board still shows the real numbers and says it has no sentence.** Proved by `proofs/03-ai-down-board-still-works.spec.ts`.
4. **The Gemini key is never in anything sent to the browser.** Proved by `proofs/04-no-key-in-the-page.spec.ts`.

The proofs use stand-ins for both suppliers and a fake key, so they cost nothing and run with no network. Whether the real Gemini answers is checked by hand, once, by Claude.

Add yours below, in the same shape: the sentence, then the proof file that checks it.
