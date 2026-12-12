# How a Zibal payment works

Zibal is an Iranian payment gateway (IPG). Your server talks to it with JSON over HTTPS at
`https://gateway.zibal.ir`. The customer pays on Zibal's own page.

## The four steps

```
 your server                     customer's browser                 Zibal
 ───────────                     ──────────────────                 ─────
 1. POST /v1/request  ───────────────────────────────────────────▶  gives you a trackId
 2.                    send the browser to /start/{trackId}  ────▶  shows the payment page
                                                                    (needs a Referer from your domain)
 3. GET your callbackUrl ◀──────  Zibal sends the browser back   ◀── ?success&status&trackId&orderId
 4. POST /v1/verify   ───────────────────────────────────────────▶  the money is now yours
    (POST /v1/inquiry at any time, to ask how a payment stands)
```

1. **Request.** Your server sends the amount (in **rial**), your `callbackUrl` and your own `orderId`.
   Zibal answers with a `trackId`. Save it next to your order. See [endpoints](endpoints.md#1-request-a-payment).
2. **Start.** Send the customer's browser to `https://gateway.zibal.ir/start/{trackId}`. The browser
   must arrive with a `Referer` header from your registered domain, or Zibal will not show the page.
   See [pitfalls](pitfalls.md#1-the-start-page-needs-a-referer).
3. **Callback.** After paying or cancelling, Zibal sends the browser to your `callbackUrl` with
   `?success=1|0&status=N&trackId=…&orderId=…`. **Do not trust these values.** Use only `trackId`
   to find your order.
4. **Verify.** Your server calls `POST /v1/verify` with the `trackId`. Only `result: 100` (or `201`,
   already verified) means you got the money. Check that the `amount` is the one you stored, then deliver.
   Verify soon: an unverified payment goes back to the customer's card (Zibal says within 20 minutes).

**Inquiry** (`POST /v1/inquiry`) tells you the state of a payment at any time, verified or not. Use it
for payments whose customer never came back to your callback (closed the tab, lost the connection).

## The states a payment goes through

| `status` | meaning | what you do |
| :--- | :--- | :--- |
| -1 | waiting for payment | wait; the customer is still on the page (or left) |
| 2 | paid, not verified | call verify now |
| 1 | paid and verified | deliver (once) |
| 3 | cancelled by the customer | mark the order failed |
| other | failed, refunded or reversed | mark the order failed |

All codes: [codes.md](codes.md).

## A safe design in short

- Store the order with its amount, `orderId` and `trackId` **before** sending the customer to pay.
- In the callback, look the order up by `trackId`, then verify. Never mark it paid from the query string.
- Make delivery happen once: lock the order row while you verify and deliver, and skip it if it is already paid.
- Run a small background job every few minutes: for every order still pending, call inquiry
  (and verify if its `status` is 2). Give up on orders older than an hour or so.
- Use the sandbox (`merchant: "zibal"`) while you build. See [sandbox.md](sandbox.md).

There is also a second flavor, **Lazy**, where Zibal calls your callback with a JSON `POST` and you
verify on another path. See [lazy.md](lazy.md). Most integrations use the normal flow above.
