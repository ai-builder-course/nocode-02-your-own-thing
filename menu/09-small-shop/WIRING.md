# Wiring

Scene: https://ai-builder-course.com/scenes/small-shop (placeholder, the address is set when the course site is published)

## Parts and where each one runs

| Part | What it does | Runs on |
| --- | --- | --- |
| Dining room | The pages: the ten products, a Buy button on each, the thank-you page | The visitor's browser, drawn by the server |
| Kitchen | Reads the products, asks Stripe for a payment page, and receives Stripe's message | Your laptop now. A server on Vercel once it is online |
| Storeroom | Two tables, `products` and `orders`, in the schema `cuenco_shop` | Supabase. Your test project, never the live one |
| Bouncer | Row rules: anyone may read products, nobody but the kitchen may touch orders | Inside the storeroom |
| Stripe | Holds the card, takes the money, sends a signed message when a payment is done | Stripe's sandbox. No real money |

## What goes where

1. The visitor presses Buy. The kitchen reads the price from the storeroom, never from the page, and asks Stripe for a payment page.
2. The visitor pays on Stripe's page, not on ours. We never see the card number.
3. Stripe sends the visitor back to our thank-you page. That page is only words. It writes nothing.
4. Separately, Stripe sends a signed message to the kitchen's webhook address. The kitchen checks the signature. If it matches, it writes one order. If not, it refuses and writes nothing.
5. The database refuses a second order for the same message or the same payment, so Stripe sending twice, which it does, makes one order.

## Keys

| Key | Where it lives | Leaves the laptop? |
| --- | --- | --- |
| Publishable key (Supabase) | `.env`, then the host's settings | Yes, in the page's code. It is made to be public. The bouncer protects the data |
| Stripe sandbox secret key | `.env`, then the host's settings | Never. Only the kitchen uses it |
| Webhook signing secret | `.env`, then the host's settings | Never. It is how the kitchen knows a message is Stripe's |
| Database secret key (`service_role`) | `.env`, then the host's settings | Never. Used by the webhook only, after the signature is checked. It walks past the bouncer |
| Scoped token (`SUPABASE_ACCESS_TOKEN`) | `.env`, test project only | Never. Only Claude uses it, to change the tables on test |
| Stripe live keys | Not here. The live set, see `LAUNCH.md` | Never |

## What leaves the laptop

The product number goes to Stripe, with the price read from the storeroom. The buyer's email comes back in Stripe's message and is saved in `orders`. Nothing else. The sample data is made up.

## Places

Laptop (your `.env` points at the test project and Stripe's sandbox), preview (a copy online, still the sandbox), live (not here, later, and only after `LAUNCH.md`). Claude says which one it is in.
