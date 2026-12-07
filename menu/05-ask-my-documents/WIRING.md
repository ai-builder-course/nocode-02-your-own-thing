# Wiring

Scene: https://ai-builder-course.com/scenes/ask-my-documents (placeholder, the address is set when the course site is published)

## Parts and where each one runs

| Part | What it does | Runs on |
| --- | --- | --- |
| Dining room | One page with a question box, and a page listing everything the assistant has read | The visitor's browser, drawn by the server |
| Kitchen | Checks the never list, searches, decides, asks Gemini for the wording, picks the sources, leaves a note for a person | Your laptop now. A server on Vercel once it is online |
| Storeroom | Documents, their pieces with the meaning of each (search by meaning), and a list of questions left for a person. In the schema `lido_docs` | Supabase. Your test project |
| Bouncer | Row rules: anyone reads the documents, anyone may leave a question, nobody reads the questions back | Inside the storeroom |
| Supplier: Gemini | Turns the words of a document piece or a question into numbers for the meaning. Writes the one or two sentences of an answer from the pieces it is given | Google, over the internet. Only the kitchen talks to it |

## What goes where

1. A question goes from the page to the kitchen.
2. The kitchen checks the never list. A match ends here: a person answers, nothing else is sent anywhere.
3. The kitchen sends the question to Gemini to get its meaning, then asks the storeroom for the four pieces closest in meaning.
4. If none is close enough, the answer is "I don't know", with no source, and Gemini is never asked to write anything. The question is left for a person.
5. Otherwise the kitchen sends the question and only those pieces to Gemini, which writes the answer and says which pieces it used.
6. The kitchen shows the answer and the documents of the pieces used, read from the storeroom, not from Gemini's words.

Putting the documents in is a separate step Claude does: the files in the documents folder are cut into pieces, Gemini gives the meaning of each, and a seed file for the storeroom is written. Run again whenever a document changes.

## Keys

| Key | Where it lives | Leaves the laptop? |
| --- | --- | --- |
| Gemini key (`GEMINI_API_KEY`) | `.env`, then the host's settings | Goes to Google with each call, from the kitchen. Never in a page, a script or an answer. A proof checks this |
| Publishable key | `.env`, then the host's settings | Yes, in the page's code. It is made to be public. The bouncer protects the data |
| Scoped token (`SUPABASE_ACCESS_TOKEN`) | `.env`, test project only | Never. Only Claude uses it, to change the tables on test |
| Secret key (`service_role`) | Nowhere in this app | Never. It walks past the bouncer, so the app doesn't have it |

## What leaves the laptop

Every question typed goes to Google (Gemini) to get its meaning, and, when something close was found, with the pieces to write the answer. The documents' text goes to Google once, when they are prepared. The questions a person has to look at are stored in Supabase. The documents here are made up.

## Places

Laptop (your `.env` points at the test project), preview (a copy online, still the test project), live (not here, later). Claude says which one it is in.
