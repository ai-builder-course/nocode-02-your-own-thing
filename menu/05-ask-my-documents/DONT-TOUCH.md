# Don't touch

Claude changes these only after you say "yes, change X", and says what breaks first.

- **`QUESTIONS.md`.** The scored set: twelve questions with their right answers and sources, the never list and the hand-over. A question changes only with its right answer, and never to make the score better.
- **The never list.** What the assistant never answers. It is kept by the code before any search, not by a request to Gemini. Adding a line means adding it to the code and to `QUESTIONS.md` together.
- **The hand-over to a person.** The front desk number and the list of questions left for a person. The assistant never promises a person will call back.
- **"Only from the pieces found, with the source."** The kitchen sends Gemini the pieces and nothing else, takes the source from the pieces it used, and says "I don't know" with no source when nothing close was found or Gemini says the pieces don't answer.
- **The line below which the assistant says it doesn't know.** Move it only after scoring `QUESTIONS.md` before and after.
- **The Gemini key stays in the kitchen.** Never in a page, a script that reaches the browser, an answer or a message.
- **The row rules** in `supabase/migrations/`. Nobody reads the left-over questions. Nobody writes documents through the app.
- **The migrations folder.** Change the tables by adding a new file with a name a person can read (`0002_add_a_language_column.sql`), never by editing an old one.
- **No owner login in the app.** The app only uses the publishable key.
- **`proofs/`, `CLAUDE.md` and `.gitignore`.**
- **`APP_SCHEMA`.** This app has its own schema. It never uses `public`.
