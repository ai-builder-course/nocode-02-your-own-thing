# Must be true

Sentences a proof checks, written before the thing is built. Each has a file in `proofs/` and saves a picture in `proofs/pictures/`. Claude runs them with `npm run proof`.

1. **A request for a thing that doesn't exist is refused.** Proved by `proofs/01-missing-bike-refused.spec.ts`. The picture shows the form with "That bike doesn't exist, so nothing was saved."
2. **A stranger can see the bikes but none of the requests.** Proved by `proofs/02-stranger-sees-no-requests.spec.ts`. The picture shows the first bikes, three at most, and an empty list of requests.

Add yours below, in the same shape: the sentence, then the proof file that checks it.
