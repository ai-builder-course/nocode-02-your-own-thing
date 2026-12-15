# Don't touch

Claude changes these only after you say "yes, change X", and says what breaks first.

- **The key stays in the kitchen.** Gemini's key is only ever used on the server. A page that holds it lets every visitor spend your money. It is never in a page, a picture, a message or the saved history.
- **The cap on Gemini calls** (`GEMINI_DAILY_CAP`) and the half hour's memory of the sentence. They are the price limit.
- **The rule that the AI never writes a number.** The facts come from the service, copied as they are. The sentence is thrown away if it has a digit in it.
- **A missing number is a failure, never a guess.** When the service doesn't answer, the board says so. It never fills in a number from memory or from the AI.
- **The addresses of the suppliers** (`FACTS_URL`, `GEMINI_URL`) stay empty in real use. They exist so a proof can point them at a stand-in or at a dead address.
- **`proofs/`, `CLAUDE.md` and `.gitignore`.**
