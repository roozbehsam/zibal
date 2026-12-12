# Zibal payment gateway: rules for coding agents

Copy this file into a project that integrates Zibal (or point your agent at it). The details are in
[docs/](docs/); this page is the short version.

## The API

- Base URL `https://gateway.zibal.ir`. JSON over HTTPS. HTTP 200 even on refusals: **always read `result`**.
- `POST /v1/request {merchant, amount, callbackUrl, orderId, description}` → `{trackId, result: 100}`.
- Browser → `GET /start/{trackId}`: the payment page.
- Browser ← `GET {callbackUrl}?success=&status=&trackId=&orderId=`.
- `POST /v1/verify {merchant, trackId}` → `{result: 100, status: 1, amount, refNumber, orderId, paidAt, cardNumber}`.
- `POST /v1/inquiry {merchant, trackId}` → the payment's `status` at any time.
- Sandbox: `merchant: "zibal"`, same host.
- Full reference: [docs/endpoints.md](docs/endpoints.md). Codes: [docs/codes.md](docs/codes.md).

## Must do

1. **Amounts are in rial**, not toman. Minimum 1,000.
2. **Save the order (amount, `orderId`, `trackId`) before** sending the customer to pay.
3. **Never trust the callback query.** Use only `trackId` to find the order, then call verify.
4. **Paid means verify said `result` 100 or 201**, and verify's `amount` and `orderId` match the stored order.
5. **201 = already verified, with no details.** Treat it as paid; call inquiry for the details.
6. **Deliver once.** Lock the order row, check it is pending, verify, mark paid and deliver in one transaction.
7. **Verify fast** (within 20 minutes of payment, or Zibal refunds). Verify inside the callback.
8. **Add a background job** (every few minutes) for pending orders: inquiry; `status` 2 → verify;
   -1 → wait; 1 → mark paid; anything else → failed; too old → expired.
9. **A timeout is not a refusal.** Keep the order pending and retry; verify is safe to repeat.
10. **`trackId` is 64-bit.** Store it as `bigint` or text.
11. Empty values come back as `null` or `"-"`.

## The Referer trap (mobile apps and bots)

`/start/{trackId}` needs a `Referer` header whose main domain matches the gateway's registered website
(and the `callbackUrl`'s domain). Browsers send it when a page on your site links there. **Apps and bots
send none, and a server 302 does not add one.** The fix: give the app a URL on your own domain that serves
a tiny HTML page with `Referrer-Policy: origin` which then does `window.location.replace("https://gateway.zibal.ir/start/{trackId}")`.
The sandbox does not check the Referer, so test this with the real merchant before launch.
Details and a page template: [docs/pitfalls.md](docs/pitfalls.md#1-the-start-page-needs-a-referer).

## Status in one line

`-1` wait · `2` verify now · `1` paid · anything else failed (`3` = cancelled). Unknown status → keep pending.

## When in doubt

Read Zibal's official text in [docs/official/](docs/official/) (Persian, generated from Zibal's
OpenAPI file at https://api.zibal.ir/static/helpdocs/ipg.json). Do not guess a code's meaning.
