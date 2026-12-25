# Wiring: how to read a drawing

Nothing is built in this challenge, so there is no app to draw. This file is the key to the ten drawings in `menu/`.

## The four parts and the waiter

| Part | What it does | Where it runs |
| --- | --- | --- |
| Dining room | What a visitor sees and touches: pages, buttons, forms | The visitor's phone or browser |
| Kitchen | Keeps the rules and makes the decisions | A computer that isn't the visitor's |
| Storeroom | Keeps things after everyone goes home: a database of tables | Someone's server |
| Suppliers | Other people's kitchens: payments, email, maps, AI | Someone else's computer |
| Waiter | Carries an order from one part to the next, from a fixed menu. Its name is an API | Between the parts |

## A ticket has five lines

1. Where it goes: which kitchen, and which dish on its menu.
2. What I want.
3. The details.
4. Who I am, often nothing.
5. What I'd like back.

The answer has a status number. Its first digit tells you whose side to look at: 2 worked, 4 is yours, 5 is the kitchen's.

## The seven shapes

A shape is the parts an app has, and where they run.

| Shape | What it is |
| --- | --- |
| 1. A page | A dining room and nothing else. It remembers nothing |
| 2. A page with live data | A page that asks someone else's kitchen, like the weather. It keeps nothing of its own |
| 3. A full app | Its own kitchen and storeroom. It remembers, and it can know who you are |
| 4. A local script | Works on your own device, with your own files. It stops when you close the lid |
| 5. An automation | A small job that runs on a clock, on someone else's computer |
| 6. An assistant | Answers questions from your documents, and says when it can't |
| 7. Many doors, one kitchen | A website, a phone app and an assistant that all ask the same kitchen |

**When does a page become a full app?** When it has to remember what people do in it, or know who they are.

## Keys

None in this folder. Never copy a ticket into a conversation: it may carry something about you.

## What leaves the laptop

Nothing. You only read and draw.

## Places

Everything here is on the laptop. Claude says so.
