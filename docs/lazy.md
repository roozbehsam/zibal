# The Lazy method

A second way to take payments. It is the same four steps, with three differences:

| | normal | Lazy |
| :--- | :--- | :--- |
| request | `POST /v1/request` | `POST /request/lazy` (same body) |
| callback | the **browser** comes back with a `GET` and a query string | Zibal sends a JSON `POST` to your `callbackUrl` |
| verify | `POST /v1/verify` | `POST /verify` (same body) |

The start page is the same (`GET /start/{trackId}`, with the same Referer rule).

## Lazy request

`POST /request/lazy` takes the same fields as `POST /v1/request` (see [endpoints.md](endpoints.md#1-request-a-payment))
and answers the same way: `trackId`, `result`, `message`. Its result codes are the request ones in
[codes.md](codes.md#request-results). The official docs advise against using `allowedCards` with Lazy.

## Lazy callback

Zibal sends a `POST` with a JSON body to your `callbackUrl`:

```json
{
  "success": "1",
  "trackId": "15966442233311",
  "orderId": "1234",
  "status": null,
  "cardNumber": "62741****44",
  "hashedCardNumber": "432DA439OSD345"
}
```

| field | what it is |
| :--- | :--- |
| `success` | `"1"` if paid, else `"0"` |
| `trackId` | the payment (a string here) |
| `orderId` | your order id |
| `status` | always `null`: in Lazy you decide the order's state yourself |
| `cardNumber` | the card, masked |
| `hashedCardNumber` | the card, hashed (useful to recognize the same card again) |

The same rule applies: trust nothing in it, find the order by `trackId`, and verify.

## Lazy verify

`POST /verify` with `merchant` and `trackId`. The answer looks like the normal verify. One more result code:
`-1` means another request for this payment is being processed; try again shortly.

## The 20-minute rule

The official docs say this in the Lazy section: if you verify on your side and do not verify within
20 minutes of the payment, the money goes back to the customer's card. Treat it as true for both methods.
