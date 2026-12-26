# What we learned building it

Short notes on what shaped Order-to-Cash. The product is proprietary; these notes describe outcomes, not internals.

**Simulate the outside world, honestly.** A real payment provider and carrier would need accounts, contracts and real money. The simulators play them faithfully instead: signed webhooks, 3-D Secure checks, refunds, tracking events, delays and lost parcels. Visitors see the real behaviour without anything real at stake.

**Once means once.** Payment providers retry, so the same event can arrive twice, and events can arrive out of order. Every event is stored once and applied once, and an order only ever moves forward. A repeat is shown on the timeline, not processed again.

**Every failure ends somewhere defined.** Declined, sold out after the payment, delayed, lost, or an unexpected internal error: each has its own end, and where money was taken it goes back automatically.

**AI drafts, people decide.** The confirmation and the apology are drafted by a free model in the customer's language and kept as drafts. The order never waits for them: if the model is busy, the order carries on without one.

**The server sets the price.** The browser sends what was chosen, never what it costs. Prices, VAT and totals are worked out on the server from the catalogue.

**Show the work.** Each order has a live timeline and a back office that adds up orders, revenue and stock. A background automation is easier to trust when you can watch it.
