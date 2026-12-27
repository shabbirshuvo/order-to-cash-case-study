# Order-to-Cash: from the order to the money, on n8n

**A shop order that sees itself through.** A visitor orders e-bike parts from Halden Bikes, a made-up shop, and pays on Demo Pay, a payment simulator. From there n8n takes over: it reserves the stock, numbers the invoice and writes the PDF, has a free AI model draft the confirmation, and hands the parcel to a simulated carrier. Every step appears live on the order's timeline. Switch on a failure, and the workflow shows how it deals with it.

[🎬 Watch the video](https://youtu.be/zbdu560CXRg) · [▶ Try the live demo](https://orders.shabbir.pro) · [Deutsche Fassung](README.de.md)

[![Order-to-Cash demo video](media/poster-en.jpg)](https://youtu.be/zbdu560CXRg)

> This repository is the case study: what the product does and how well it works. The application is proprietary and not published; **a code walkthrough is available in interviews.** Halden Bikes, its customers and its addresses are fictional; no real money moves and nobody is contacted.

---

## The problem

Between "order placed" and "money in the bank" a small online shop runs a dozen steps: payment confirmation, stock, invoice, confirmation email, shipping label, tracking. Most shops glue these together with plugins and hope. When a payment provider sends the same webhook twice, an item sells out at the wrong moment or a parcel goes missing, someone fixes it by hand, often after the customer has already complained.

Order-to-Cash shows the same chain built as one visible, reliable workflow:

- **Events, not hope.** The payment provider and the carrier report by signed webhooks. Each event is checked, stored once and applied once, so a webhook sent twice changes nothing and a late one can't move an order backwards.
- **Every failure has a branch.** A declined card, a failed 3-D Secure check, an item sold out after the payment, a delayed or lost parcel: each ends in a defined state, with a refund where money was taken and an apology drafted for the customer.
- **Nothing happens in the dark.** The order page shows each step as it happens, in English or German, and the back office shows orders, revenue and stock at a glance.
- **AI where it helps, never in charge.** A free model drafts the confirmation and the apology for a person to check. If it's busy, the order goes through without a draft; money, stock and shipping never depend on it.

## What a visitor can do

1. Fill a cart from the Halden Bikes catalogue (prices with 19 % VAT, test money only) and pick one of three sample addresses.
2. Optionally switch on a failure: an item selling out, the payment webhook arriving twice, a carrier delay or a lost parcel.
3. Decide on Demo Pay what the payment does: succeed, be declined, run out of funds, or go through a 3-D Secure check that passes or fails.
4. Follow the order live: stock reserved, invoice numbered, PDF ready to download, confirmation drafted, pickup booked, parcel picked up, in transit, delivered.
5. See the refund and the apology draft when something goes wrong.
6. Open the back office: orders by status, revenue in test money (refunds subtracted), duplicates caught, stock on the shelf.
7. Without an account: start as a guest with a filled cart and place two orders.

| | |
|---|---|
| ![Landing page](screenshots/01-landing-light.png) | ![The shop](screenshots/02-shop-light.png) |
| ![Demo Pay](screenshots/03-pay-light.png) | ![An order, live](screenshots/04-order-dark.png) |
| ![A lost parcel, refunded](screenshots/05-lost-de-dark.png) | ![Back office](screenshots/06-back-office-dark.png) |

More screenshots, in light and dark: [`screenshots/`](screenshots/).

## Results

| | Result |
|---|---|
| End-to-end test of the whole chain | **65 checks pass**: orders in English and German from payment to delivery, every failure switch, repeated, late and forged webhooks |
| Same webhook twice | applied once; the second is recorded and shown on the timeline, nothing else changes |
| Failure cases (declined, sold out, delayed, lost, an internal error after the payment) | each ends in a defined state; where money was taken it is refunded automatically |
| Abuse limits | per visitor per minute and per day, platform-wide per day and per month, guests limited per browser and per network, and a switch that pauses new orders |
| On the live site | a test order was confirmed after 36 seconds and delivered by the simulated carrier after 96 |
| Six orders at the same moment | all delivered in under two and a half minutes, each with its draft; no crash, no restart |
| Server memory | n8n runs within a fixed limit of 256 MB of RAM (plus swap), shared with the other demos, and stayed inside it during that test |
| Running cost | **€0 a month** on top of an existing server |

## Safety, privacy and cost

- **No real payments, no real parcels.** Demo Pay and the carrier are simulators built into the site. No card details are asked for, no payment provider or carrier account exists, and no money moves.
- **No personal addresses.** Orders ship to one of three fictional sample addresses; the visitor's own address is never asked for.
- **Nobody is contacted.** Confirmations and apologies are drafts on the order page, clearly marked and never sent.
- **Visitor input is checked before it reaches a workflow.** The cart, the address and the failure switch come from fixed lists; prices are worked out on the server, never taken from the browser.
- **Forged events are refused.** Webhooks without a valid signature, or out of their time window, never reach the workflow.
- **Hard caps instead of a bill:** free AI models only, no payment card on any provider, and limits on every order path.
- **Two languages all the way through:** the shop, the timeline, the invoice and the drafts follow the visitor's language.

## Tech (high level)

n8n for the order workflow, Next.js and TypeScript for the shop and its simulators, PostgreSQL, free AI models for the drafts; automated tests on every part; self-hosted on one server next to the other demos.

---

Built by [Shabbir](https://shabbir.pro). Code walkthrough available in interviews.
