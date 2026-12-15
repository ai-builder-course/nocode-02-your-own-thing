# Cuenco Ceramics

A small online shop, made up. Ten things for sale, a Buy button on each, and a payment on Stripe's own page, in Stripe's sandbox, where no real money moves. When Stripe says a payment is done, the shop writes one order.

It is a start, not a finished shop. Day 15 of the course begins here.

## Its shape

A full app with money: a page, a small kitchen on the server, a storeroom with two tables (`products` and `orders`), and Stripe as a supplier. The page never decides who paid. Stripe sends a signed message to the kitchen, the kitchen checks the signature, and only then writes an order.

## Read these before you change anything

1. `WIRING.md`, the drawing: what runs where, and where the keys are.
2. `DONT-TOUCH.md`, what the shop depends on.
3. `MUST-BE-TRUE.md`, the sentences a proof checks.
4. `LAUNCH.md`, the list to try before real money. At the start, most of it is not done.

## First message

> TEACH me Stripe's sandbox from its docs, one question at a time. Then PLAN the checkout. The webhook decides.

Claude reads the files and does the rest. You never type a command.

## What is made up

The shop, the ten products, the prices. No real people, no real card. The sandbox has test cards that Stripe publishes.
