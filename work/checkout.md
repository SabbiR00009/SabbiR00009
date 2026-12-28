[← Md Sabbir Hossain](https://github.com/SabbiR00009) · [Chinese Bazar repository](https://github.com/SabbiR00009/Chinese-Bazar)

# Two buyers, one last pair

*Chinese Bazar · TypeScript, React, Cloudflare Workers and D1*

Two buyers see the same pair in stock. Both get a valid price. Both click **Place order** before the catalog refreshes. At that point a stock check in the browser is already out of date.

I designed checkout so the database decides which order succeeds. The same design also has to handle a buyer who submits twice because the first response never arrived.

## Three ways to get the wrong order

| What happened | What checkout does |
| --- | --- |
| The buyer submits the same request twice | Returns the original order using the buyer ID and a unique request ID. |
| Two buyers try to reserve the last pair | Saves one order. The second attempt fails the stock check and leaves no partial order. |
| The seller’s email service is down | Keeps the order and queues the notification for another attempt. |

## Where the guarantees come from

**Recalculate the price.** The server checks the current catalog, bundle offers, coupon and delivery fee. If the total changed, the customer has to review it again. A small example from the [pricing tests](https://github.com/SabbiR00009/Chinese-Bazar/blob/fe598f00fa5665c41e3a185eaf68f04e8d764ebb/tests/commerce.test.mjs#L20-L29) shows why the biggest bundle can be misleading.

| Buying four units | Total |
| --- | ---: |
| Four singles at ৳600 each | ৳2,400 |
| One three-pack at ৳1,400 and one single | ৳2,000 |
| Two two-packs at ৳900 each | **৳1,800** |

The [pricing function](https://github.com/SabbiR00009/Chinese-Bazar/blob/fe598f00fa5665c41e3a185eaf68f04e8d764ebb/lib/pricing.ts#L7-L18) works up from zero units. For each quantity, it compares adding a single item with adding each bundle that fits. It keeps the cheapest exact combination.

**Save the order and reserve stock together.** The [checkout handler](https://github.com/SabbiR00009/Chinese-Bazar/blob/fe598f00fa5665c41e3a185eaf68f04e8d764ebb/lib/api.ts#L50-L99) submits the order, inventory changes and notification event in one D1 batch. The [database constraints](https://github.com/SabbiR00009/Chinese-Bazar/blob/fe598f00fa5665c41e3a185eaf68f04e8d764ebb/db/schema.ts#L8-L29) prevent negative stock and duplicate requests from the same customer. If a write fails, the batch rolls back.

**Send the notification after the order is saved.** The event stays pending until the email succeeds. A retry can send the notification without repeating checkout or touching inventory.

## How I checked it

The [concurrency test](https://github.com/SabbiR00009/Chinese-Bazar/blob/fe598f00fa5665c41e3a185eaf68f04e8d764ebb/tests/commerce.test.mjs#L318-L336) submits two requests together, then checks for one successful order, zero remaining stock and one seller notification. Separate tests cover [duplicate submissions](https://github.com/SabbiR00009/Chinese-Bazar/blob/fe598f00fa5665c41e3a185eaf68f04e8d764ebb/tests/commerce.test.mjs#L229-L258) and [email failures](https://github.com/SabbiR00009/Chinese-Bazar/blob/fe598f00fa5665c41e3a185eaf68f04e8d764ebb/tests/commerce.test.mjs#L300-L316).

All six focused tests passed on Node.js 22.21.0 with the project’s migrations, an in-memory SQLite database and simulated email delivery. These tests cover application behavior. Production traffic and live payment processing are outside their scope.

<details>
<summary>Run the six checks locally</summary>

From the [linked revision](https://github.com/SabbiR00009/Chinese-Bazar/tree/fe598f00fa5665c41e3a185eaf68f04e8d764ebb) with dependencies installed, run the following in the repository root.

```sh
node --experimental-strip-types --test --test-name-pattern="pricing |verified checkout records|mail outage|two buyers competing" tests/commerce.test.mjs
```

</details>
