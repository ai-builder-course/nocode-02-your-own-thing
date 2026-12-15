# Wiring

Scene: https://ai-builder-course.com/scenes/live-board (placeholder, the address is set when the course site is published)

## Parts and where each one runs

| Part | What it does | Runs on |
| --- | --- | --- |
| Dining room | The board: a small table of numbers and one sentence | The visitor's browser, drawn by the server |
| Kitchen | Asks the weather service for the facts, asks Gemini for the sentence, checks the sentence has no number, puts both on the page | Your laptop now. A server on Vercel once it is online |
| Facts supplier | Open-Meteo, a free weather service. No key | Someone else's computer |
| Words supplier | Gemini, an AI. Needs a key | Someone else's computer |

## What goes where

- The visitor asks for the board. The kitchen asks Open-Meteo for today's and tomorrow's weather. Those numbers go to the page as they came.
- The kitchen then sends Gemini the numbers and asks for one sentence with no digits in it. If the sentence has a digit, the kitchen throws it away. The page then says it has no sentence.
- If Open-Meteo doesn't answer, the board says so and shows no number. If Gemini doesn't answer, the board shows the numbers and says it has no sentence.
- The kitchen remembers the sentence for half an hour for the same numbers, and counts its calls to Gemini per day. After 40 it stops asking. That is the cap on spending.

## Keys

| Key | Where it lives | Leaves the laptop? |
| --- | --- | --- |
| Gemini key (`GEMINI_API_KEY`) | `.env` on the laptop, then the host's settings | To Gemini only, with each call. Never to the page |
| Open-Meteo | None needed | Not applicable |

## What leaves the laptop

Each time the board is built: the place (a point in Leeds) goes to Open-Meteo. The weather numbers, in words, go to Gemini. No visitor's data goes anywhere: the board asks nobody anything.

## What a call costs

Gemini is paid by the word. One sentence is a few dozen words, so a call costs a tiny fraction of a cent. The cap and the half hour's memory keep it that way when many people look.

## Places

Laptop (your `.env`), preview (a copy online, with the key set in the host's settings), live (not here, later). Claude says which one it is in.
