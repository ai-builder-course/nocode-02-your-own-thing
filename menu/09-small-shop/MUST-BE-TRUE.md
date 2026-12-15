# Must be true

Sentences a proof checks, written before the thing is built. Each has a file in `proofs/` and saves a picture in `proofs/pictures/`. Claude runs them with `npm run proof`. The proofs sign their own test messages, the way Stripe does: no Stripe account is needed.

1. **The same payment message sent twice makes one order.** Proved by `proofs/01-same-message-twice-one-order.spec.ts`. The picture shows "created", then "already had it", and one order.
2. **A payment message with a wrong or missing signature is refused and makes no order.** Proved by `proofs/02-wrong-signature-refused.spec.ts`. The picture shows three refusals and an empty list of orders.
3. **The page the customer comes back to never makes an order and never says the payment went through.** Proved by `proofs/03-thanks-page-makes-no-order.spec.ts`. The picture shows the thank-you page.
4. **A stranger can see the ten products, but no orders, and can't write an order.** Proved by `proofs/04-stranger-sees-products-no-orders.spec.ts`. The picture shows ten products and two refusals.

Add yours below, in the same shape: the sentence, then the proof file that checks it.
