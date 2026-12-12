# Codes

Zibal uses two kinds of numbers:

- **`result`**: did *this call* work? (100 = yes). Every answer has one.
- **`status`**: what state is *the payment* in? (1 = paid and verified). In verify, inquiry and the callback.

English text here is a translation. The official Persian tables: [official/tables.md](official/tables.md).

## Payment status

| status | meaning | final? |
| :--- | :--- | :--- |
| -2 | internal error | yes, failed |
| -1 | waiting for payment | no |
| 1 | paid and verified | yes, paid |
| 2 | paid, **not verified** (call verify now) | no |
| 3 | cancelled by the customer | yes, failed |
| 4 | invalid card number | yes, failed |
| 5 | not enough money in the account | yes, failed |
| 6 | wrong card password | yes, failed |
| 7 | too many requests | yes, failed |
| 8 | too many internet payments today | yes, failed |
| 9 | internet payment amount over today's limit | yes, failed |
| 10 | invalid card issuer | yes, failed |
| 11 | switch error | yes, failed |
| 12 | card not reachable | yes, failed |
| 15 | refunded | yes |
| 16 | being refunded | yes |
| 18 | reversed | yes, failed |
| 21 | invalid merchant | yes, failed |

A simple rule: **-1 → wait, 2 → verify, 1 → paid, anything else → failed.** If you get a status
that is not in this table, keep the order pending and let your background job look again later.

## Request results

For `POST /v1/request` and `POST /request/lazy`.

| result | meaning |
| :--- | :--- |
| 100 | success |
| 102 | `merchant` not found |
| 103 | `merchant` inactive, or the gateway contract is not signed |
| 104 | `merchant` invalid |
| 105 | `amount` must be at least 1,000 rial |
| 106 | `callbackUrl` invalid: it must start with http or https, and its domain must match the gateway's registered website |
| 107 | `percentMode` invalid (only 0 and 1) |
| 108 | one or more beneficiaries in `multiplexingInfos` are invalid |
| 109 | one or more beneficiaries in `multiplexingInfos` are inactive |
| 110 | with `feeMode: 0`, no item in `multiplexingInfos` is the `wagePayer` and there is no `self` beneficiary |
| 111 | `amount` is not the sum of the shares in `multiplexingInfos` |
| 112 | not enough money in the fee wallet |
| 113 | `amount` is over the limit (4,000,000,000 rial overall; your gateway may have a lower one) |
| 114 | national code invalid |
| 115 | your server's IP is not registered in the Zibal panel |
| 116 | `feeMode` invalid (whole numbers only) |
| 117 | `callbackUrl` too long (5,000 characters at most) |
| 118 | `multiplexingInfos` badly formed (each item needs `bankAccount` or `subMerchantId`) |
| 140 | `callbackUrl` missing |
| 141 | the share the fee is taken from (`wagePayer` or `self`) is smaller than the fee |

## Verify results

For `POST /v1/verify`. The Lazy verify (`POST /verify`) uses the same codes, plus -1.

| result | meaning | what you do |
| :--- | :--- | :--- |
| -1 | (Lazy only) another request for this payment is being processed | try again shortly |
| 100 | verified now | check the amount, then deliver |
| 102 | `merchant` not found | fix your config |
| 103 | `merchant` inactive | fix your config |
| 104 | `merchant` invalid | fix your config |
| 115 | your server's IP is not registered in the Zibal panel | add it in the panel |
| 201 | already verified | treat as paid; get the details from inquiry |
| 202 | not paid, or failed | call inquiry for the `status` |
| 203 | `trackId` invalid | not a payment of this merchant |

## Inquiry results

For `POST /v1/inquiry`.

| result | meaning |
| :--- | :--- |
| 100 | report created |
| 102 | `merchant` not found |
| 103 | `merchant` inactive |
| 104 | `merchant` invalid |
| 203 | `trackId` invalid |
