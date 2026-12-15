# Wiring

Scene: https://ai-builder-course.com/scenes/booking (placeholder, the address is set when the course site is published)

## Parts and where each one runs

| Part | What it does | Runs on |
| --- | --- | --- |
| Dining room | The pages: the calendar, a page for one time, the booking form | The visitor's browser, drawn by the server |
| Kitchen | Reads the times and the taken ones, saves a booking, turns a refusal into words | Your laptop now. A server on Vercel once it is online |
| Storeroom | Two tables, `slots` and `bookings`, in the schema `corte_fino` | Supabase. Your test project while you build, the live project later |
| Bouncer | Row rules: who may read what, who may add | Inside the storeroom |
| The one rule | A time can be booked once. A second booking for it is refused | Inside the storeroom, on the `bookings` table. Not in the kitchen |

## What goes where

- The visitor asks for the calendar. The kitchen asks the storeroom for the times, and for the numbers of the taken ones, with the **publishable key**. The bouncer lets that key read the times and the taken numbers. It refuses names and phone numbers.
- A booking goes from the form to the kitchen, then to the storeroom. If that time already has a booking, the storeroom answers "no" with its rule's name, and the kitchen shows: "Sorry, someone booked that time a moment ago."
- Two people pressing the button together get one booking and one refusal, because the storeroom decides, one at a time.

## Test and live

Two storerooms, one for test and one for live, built from the same files in `supabase/migrations/`. Both use the schema name `corte_fino`. The app has no address and no schema name written in it. What tells them apart is `.env`: on the laptop it points to test. On the live site the host's settings point to live. If the live storeroom is missing the rule, the page still looks fine and double bookings happen, so the migration is applied to live on purpose, by name, never by "make them the same".

## Keys

| Key | Where it lives | Leaves the laptop? |
| --- | --- | --- |
| Publishable key | `.env`, then the host's settings | Yes, in the page's code. It is made to be public. The bouncer is what protects the data |
| Scoped token (`SUPABASE_ACCESS_TOKEN`) | `.env`, test project only | Never. Only Claude uses it, to change the tables on test |
| Secret key (`service_role`) | Nowhere in this app | Never. It walks past the bouncer, so the app doesn't have it |

## What leaves the laptop

The names and phone numbers typed in the form go to Supabase. Nothing else. The sample data is made up.

## Places

Laptop (your `.env` points at the test project), preview (a copy online, still the test project), live (the live project, only on purpose). Claude says which one it is in.
