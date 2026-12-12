# Endpoints

Base URL: `https://gateway.zibal.ir`. Every call is a `POST` with a JSON body, except the start page.
Every JSON answer has `result` (a number, see [codes.md](codes.md)) and `message` (text).
Zibal answers HTTP 200 even when it refuses, so **always read `result`**.

Official text (Persian): [official/](official/).

## 1. Request a payment

`POST /v1/request`

| field | type | required | what it is |
| :--- | :--- | :--- | :--- |
| `merchant` | string | yes | your gateway's merchant id, from the Zibal panel. Use `zibal` for the sandbox. |
| `amount` | integer | yes | total in **rial** (1 toman = 10 rial). At least 1,000. At most 4,000,000,000, or less if your gateway has a lower limit. |
| `callbackUrl` | string | yes | where Zibal sends the customer back. Its domain must match your gateway's registered website. At most 5,000 characters. |
| `description` | string | | shown in Zibal's reports |
| `orderId` | string | | your own order id. Zibal gives it back in the callback, verify and inquiry. Make it unique. |
| `mobile` | string | | the customer's mobile (`09…`). The payment page then offers their saved cards. |
| `allowedCards` | array of string | | only these 16-digit card numbers may pay |
| `nationalCode` | string | | 10 digits. The card owner's national code must match, or the payment is refused. |
| `checkMobileWithCard` | boolean | | check that the card belongs to `mobile` |
| `percentMode` | integer | | `1` if the split amounts below are percentages. Default `0`. |
| `feeMode` | integer | | `0`: the fee comes out of the payment. `1`: the fee comes from the wallet linked to the gateway. |
| `multiplexingInfos` | array of object | | split the money between beneficiaries (تسهیم). Each item has the fields below. |
| `bankAccount` | string | | in `multiplexingInfos`: the beneficiary's IBAN (شبا) |
| `subMerchantId` | string | | in `multiplexingInfos`: the beneficiary's id in Zibal (`self` is you) |
| `amount` | integer | | in `multiplexingInfos`: this beneficiary's share (rial, or percent with `percentMode: 1`) |
| `wagePayer` | boolean | | in `multiplexingInfos`: the fee is taken from this share (only with `feeMode: 0`) |

```json
{"merchant": "zibal", "amount": 160000, "callbackUrl": "https://shop.example.com/pay/callback",
 "orderId": "ORDER-7799", "description": "Order 7799"}
```

Answer:

```json
{"trackId": 15966442233311, "result": 100, "message": "success"}
```

`trackId` is a large integer: keep it as a 64-bit integer or a string. Anything but `result: 100`
means no payment was opened (common ones: 105 amount too low, 106 bad `callbackUrl` domain,
115 your server's IP is not allowed). See [codes.md](codes.md#request-results).

If the call times out you do not know whether a payment was opened. That is fine: just open a new one.
The customer has not paid anything yet.

## 2. Start (the payment page)

`GET /start/{trackId}`. This is a page, not an API call. Send the customer's browser there.

The browser **must** send a `Referer` header whose domain matches your gateway's registered website,
or Zibal does not show the page. A web page on your site does this for free. A mobile app or a bot
does not. Read [pitfalls.md](pitfalls.md#1-the-start-page-needs-a-referer) before you build this step.

## 3. Callback (Zibal → your server)

Zibal sends the customer's browser to your `callbackUrl` with a `GET` and this query:

| field | what it is |
| :--- | :--- |
| `success` | `1` if the payment went through, else `0` |
| `trackId` | the payment |
| `orderId` | your `orderId`, if you sent one |
| `status` | the payment state (see [codes.md](codes.md#payment-status)) |

Example: `https://shop.example.com/pay/callback?trackId=9900&success=1&status=2&orderId=1`

**Do not trust any of it.** Anyone can open this URL with any values. Use `trackId` only to find your
order, then call verify. Answer the browser with a redirect to a "payment result" page of your own
(or a deep link back into your app).

## 4. Verify

`POST /v1/verify`

| field | type | required | what it is |
| :--- | :--- | :--- | :--- |
| `merchant` | string | yes | as in request |
| `trackId` | integer | yes | the payment to verify |

```json
{"merchant": "zibal", "trackId": 15966442233311}
```

Answer when it worked (`result: 100`):

| field | what it is |
| :--- | :--- |
| `result` | 100 verified now, 201 verified before, 202 not paid. See [codes.md](codes.md#verify-results). |
| `message` | text |
| `status` | payment state; 1 after a good verify |
| `amount` | the amount paid, in rial. **Compare it with the amount you stored.** |
| `orderId` | your order id. Compare it too. |
| `refNumber` | the bank's reference number (integer). Show it on the receipt. |
| `cardNumber` | the card, masked (`62741****44`) |
| `paidAt` | when it was paid, ISO date without a time zone (Iran time) |
| `description` | your description |
| `multiplexingInfos` | how the money was split, if it was |

```json
{"paidAt": "2018-03-25T23:43:01.053000", "amount": 1600, "result": 100, "status": 1,
 "refNumber": 12312, "description": "Hello World!", "cardNumber": "62741****44",
 "orderId": "2211", "message": "success"}
```

- `201` (already verified) is still a success, but it comes **without** the payment details.
  Call inquiry to get them. This happens when your callback and your background job verify the same payment.
- `202` means the customer did not pay, or the payment failed. Call inquiry to see its `status`.
- Verify is safe to repeat. Delivering is not, so deliver only once (see [pitfalls.md](pitfalls.md)).

## 5. Inquiry

`POST /v1/inquiry`. Same body as verify (`merchant`, `trackId`). It changes nothing; it only reports.

| field | what it is |
| :--- | :--- |
| `result` | 100 ok, 203 unknown `trackId`. See [codes.md](codes.md#inquiry-results). |
| `message` | text |
| `status` | the payment state: -1 waiting, 2 paid but not verified, 1 verified, 3 cancelled, … |
| `amount` | rial |
| `orderId` | your order id |
| `refNumber` | bank reference |
| `cardNumber` | masked card |
| `createdAt` | when the payment was opened |
| `paidAt` | when it was paid |
| `verifiedAt` | when it was verified |
| `wage` | Zibal's fee, in rial |
| `description` | your description |
| `multiplexingInfos` | the split, if any (items may also have `walletID`) |
| `iban`, `shaparakFee` | not in the spec, but returned: the IBAN (or `-`) and Shaparak's fee in rial |

Empty values come back as `null` or as `"-"`. Treat both as "none".

```json
{"message": "success", "result": 100, "refNumber": 12312, "status": 1, "amount": 10000,
 "orderId": "231", "description": "Hello World !", "cardNumber": "62741****44",
 "createdAt": "2022-07-06T14:17:52.918000", "paidAt": "2022-07-06T14:18:21.742000",
 "verifiedAt": "2022-07-06T14:18:21.742000", "multiplexingInfos": [], "wage": 0}
```

## Lazy method

`POST /request/lazy` and `POST /verify`: the same idea with a JSON callback. See [lazy.md](lazy.md).
