# Fenwick Lido: ask us

An assistant for a made-up community pool. It answers questions about opening hours, prices, rules, lost property and lessons, only from the lido's own five documents, and it names the document each answer came from. When the documents don't say, it says "I don't know", names no source, and gives the number of the front desk.

It is a start, not a finished assistant. Day 8 of the course begins here. Day 11 grows it.

## Its shape

An assistant: a page with one question box, a small kitchen on the server, a storeroom, and Gemini as a supplier. The documents are cut into pieces. The storeroom keeps each piece with its meaning as numbers, and can find the pieces closest in meaning to a question. The kitchen looks first. Only if it finds something close does it ask Gemini to write the answer, using those pieces and nothing else. The kitchen, not Gemini, decides what counts as an answer, which sources are shown and which questions are never answered.

## Read these before you change anything

1. `WIRING.md`, the drawing: what runs where, and where the keys are.
2. `QUESTIONS.md`, the twelve scored questions, the never list and the hand-over.
3. `DONT-TOUCH.md`, what the assistant depends on.
4. `MUST-BE-TRUE.md`, the sentences a proof checks.

## First message

> PLAN an assistant on these documents. Before you build, help me write ten questions with the right answers, and two the documents don't answer.

Claude reads the files and does the rest. You never type a command.

## What is made up

The lido, its prices and hours, its phone number and the five documents. No real people.
