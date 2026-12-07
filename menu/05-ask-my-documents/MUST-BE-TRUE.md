# Must be true

Sentences a proof checks, written before the thing is built. Each has a file in `proofs/` and saves a picture in `proofs/pictures/`. Claude runs them with `npm run proof`. A run asks Gemini a few short questions: two searches and one answer.

1. **A question the documents don't answer gets "I don't know" and no source.** Proved by `proofs/01-unknown-gets-no-source.spec.ts`. The picture shows "I don't know" and the front desk's number, and no line starting "Source".
2. **An answer comes from the documents and names the document it came from.** Proved by `proofs/02-answer-names-its-source.spec.ts`. The picture shows the child ticket price and "Source: Prices and passes, Single entry".
3. **A question on the never list is handed to a person: no search, no answer, no source.** Proved by `proofs/03-never-list-goes-to-a-person.spec.ts`, for every example in the never list of `QUESTIONS.md`. The pictures show one on the page and then all three answers.
4. **A stranger can read the documents, and none of the questions people left for a person.** Proved by `proofs/04-stranger-reads-documents-not-questions.spec.ts`. The picture shows the documents and the refusal.
5. **The Gemini key is in no page, no script and no answer the browser receives.** Proved by `proofs/05-gemini-key-never-reaches-the-browser.spec.ts`. The picture lists every place looked at.

The scored set in `QUESTIONS.md` is not a proof: it is a score, read by a person. Claude runs it with `npm run score` and reports which half failed for each miss.

Add yours below, in the same shape: the sentence, then the proof file that checks it.
