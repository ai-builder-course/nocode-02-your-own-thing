# Wiring

Scene: https://ai-builder-course.com/scenes/list-and-detail (placeholder, the address is set when the course site is published)

## Parts and where each one runs

| Part | What it does | Runs on |
| --- | --- | --- |
| Dining room | The pages: the list of bikes, a page for one bike, the request form | The visitor's browser, drawn by the server |
| Kitchen | Reads the bikes, saves a request | Your laptop now. A server on Vercel once it is online |
| Storeroom | Two tables, `bikes` and `rentals`, in the schema `rueda_bikes` | Supabase. Your test project, never the live one |
| Bouncer | Row rules on both tables: who may read what, who may add | Inside the storeroom |

## What goes where

- The visitor asks for a page. The kitchen asks the storeroom for bikes with the **publishable key**. The bouncer lets that key read bikes and add a rental. It lets it read no rentals.
- A request goes from the form to the kitchen, then to the storeroom. A bike number that isn't in `bikes` is refused by the pointer, whatever the form said.

## Keys

| Key | Where it lives | Leaves the laptop? |
| --- | --- | --- |
| Publishable key | `.env`, then the host's settings | Yes, in the page's code. It is made to be public. The bouncer is what protects the data |
| Scoped token (`SUPABASE_ACCESS_TOKEN`) | `.env`, test project only | Never. Only Claude uses it, to change the tables on test |
| Secret key (`service_role`) | Nowhere in this app | Never. It walks past the bouncer, so the app doesn't have it |

## What leaves the laptop

The names and dates typed in the form go to Supabase. Nothing else. The sample data is made up.

## Places

Laptop (your `.env` points at the test project), preview (a copy online, still the test project), live (not here, later). Claude says which one it is in.
