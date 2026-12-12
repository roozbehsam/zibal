# Pitfalls

These are the things that break real Zibal integrations. Most are easy to miss in the official docs,
and some do not show up in the sandbox at all.

## 1. The start page needs a Referer

Zibal shows `https://gateway.zibal.ir/start/{trackId}` only to a browser that sends a `Referer` header
from your gateway's registered website. Without it the customer sees an error instead of the payment page.

**Why.** Shaparak (Iran's payment regulator) requires three addresses to match for every payment:

1. the website your gateway is registered for (in the Zibal panel),
2. the domain of the `callbackUrl` you send in request,
3. the `Referer` the browser sends to the start page.

They are compared by **main domain only**: subdomains and paths are ignored, so `api.shop.ir`,
`pay.shop.ir/x` and `shop.ir` all match. ([Zibal's article](https://help.zibal.ir/article/why-referrer-header-is-required), Persian.)

**Websites** are fine: when a page on your site links or redirects to the start page, the browser sends the Referer.

**Mobile apps and bots are not.** If your app opens the start URL in the system browser, a Custom Tab,
or a link from a Telegram bot, no Referer is sent.

**The fix that works everywhere:** give the app a link to a small page on **your own domain**, and let
that page send the browser on to Zibal. The browser then arrives with your domain as the Referer.

```html
<!doctype html>
<html lang="fa" dir="rtl">
<head>
  <meta charset="utf-8">
  <meta name="referrer" content="origin">
  <title>انتقال به درگاه پرداخت</title>
  <script>window.location.replace("https://gateway.zibal.ir/start/TRACK_ID");</script>
</head>
<body>
  <p><a href="https://gateway.zibal.ir/start/TRACK_ID">اگر منتقل نشدید، اینجا را بزنید</a></p>
</body>
</html>
```

- Serve it at something like `GET https://api.shop.ir/pay/{orderId}`. Look the order up and put its
  `trackId` in the page (escape it, or better, check it is all digits).
- Also send the HTTP header `Referrer-Policy: origin`, so the Referer is `https://api.shop.ir/` and does not
  leak the path.
- **An HTTP 302 redirect from your server does not fix it.** A browser keeps the Referer of the
  original request across redirects, and when an app opened your URL that Referer is empty. It has to be a
  page that loads and then navigates.
- If the order is no longer pending, redirect to your result page instead of to Zibal.

Other ways, if you control the web view: Android `WebView.loadUrl(url, mapOf("Referer" to "https://shop.ir/"))`
or an iOS `URLRequest` with the header set. The official spec also shows `android-app://com.example.yourapp`
as a Referer example; that does not match a website domain, so test it on your real gateway before you rely on it.

**The sandbox does not check the Referer.** Your flow can pass every sandbox test and still fail in production.
Test the start page with your real merchant id before launch.

## 2. Register the right domain in the panel

Your gateway's website in the Zibal panel must have the same main domain as your `callbackUrl`
(else request fails with `result: 106`) and as the page that sends the browser to Zibal.
If your API is on `api.shop.ir` and your site on `shop.ir`, that is fine. If your API is on a different
domain than your site, register the API's domain, or host the callback and the forwarding page on the site's domain.

If you restricted the gateway to some server IPs in the panel, every new server IP must be added
(else `result: 115`).

## 3. Amounts are in rial

Not toman. 50,000 toman = 500,000 rial. The minimum is 1,000 rial (`result: 105`).
Store the exact rial amount with the order, and compare it with the `amount` verify returns.

## 4. Never trust the callback's query

`success=1&status=1` in the callback URL proves nothing; anyone can type it. Use the `trackId` to find
your order, call verify, and decide from verify's answer only. Also check that the `amount` and `orderId`
from verify match your order. If they do not, do not deliver; log it loudly.

## 5. Verify quickly

Zibal returns an unverified payment to the customer's card. The official docs say this happens if you
do not verify within 20 minutes of the payment. So:

- verify in the callback itself, not later in a queue that may be slow;
- run a background job every few minutes that calls inquiry for pending orders and verifies any with `status: 2`,
  because some customers never come back to your callback (they close the tab, or lose the connection).

## 6. 201 means "already verified", and has no details

The second verify of a payment answers `result: 201` with no `amount`. It is still a success.
Get the details with inquiry. This happens when the callback and your background job race.

## 7. Deliver once

The callback can arrive twice (the customer refreshes), and your background job can verify at the same
time. Lock the order (for example `SELECT … FOR UPDATE`), check it is still pending, verify, mark it paid
and deliver, all in one transaction.

## 8. A timeout is not a "no"

If verify times out, you do not know if it worked. Keep the order pending and try again (verify is safe
to repeat). If request times out, just open a new payment; nothing was paid.

## 9. HTTP 200 does not mean success

Zibal answers HTTP 200 for refusals too. Always check `result`.

## 10. `trackId` is big

It is a 64-bit integer (like `15966442233311`). In JavaScript it fits in a `Number`, but keep it as a
string in your database or as `bigint`, never as a 32-bit int.

## 11. Times have no time zone

`paidAt`, `createdAt` and `verifiedAt` look like `2022-07-06T14:18:21.742000`, with no zone. They are Iran time.
Use your own clock for anything important.
