# Testing with the sandbox

Zibal has a free test account. Use `"merchant": "zibal"` on the real host, `https://gateway.zibal.ir`.
No sign-up, no money.

- Request, verify and inquiry answer like in production.
- The start page shows a fake bank page with a **pay** and a **cancel** button.
- After a button, Zibal sends the browser to your `callbackUrl`, like in production.
- **It does not check the Referer**, so it cannot tell you whether your start step will work in
  production. See [pitfalls.md](pitfalls.md#1-the-start-page-needs-a-referer).
- Your `callbackUrl` can be any domain in the sandbox, even `localhost`. Zibal only redirects the browser
  there; it does not call it from its servers.

## Try it with curl

```sh
# 1. open a payment of 10,000 rial
curl -s https://gateway.zibal.ir/v1/request -H 'Content-Type: application/json' \
  -d '{"merchant":"zibal","amount":10000,"callbackUrl":"http://localhost:8000/callback","orderId":"test-1"}'
# → {"trackId": 4123456789, "result": 100, "message": "success"}

# 2. open https://gateway.zibal.ir/start/4123456789 in a browser and press pay
#    the browser goes to http://localhost:8000/callback?success=1&status=2&trackId=4123456789&orderId=test-1

# 3. verify
curl -s https://gateway.zibal.ir/v1/verify -H 'Content-Type: application/json' \
  -d '{"merchant":"zibal","trackId":4123456789}'
# → {"result": 100, "status": 1, "amount": 10000, "refNumber": ..., ...}

# 4. verify again → {"message": "previously verifed", "result": 201}   (no amount)

# 5. ask at any time
curl -s https://gateway.zibal.ir/v1/inquiry -H 'Content-Type: application/json' \
  -d '{"merchant":"zibal","trackId":4123456789}'
```

If you press **cancel**, the callback gets `success=0&status=3`, and verify answers `result: 202`.
Verify before paying answers `{"message": "transaction failed", "result": 202}`.

What the sandbox answers that the spec does not say (seen on 2026-12-12):

- In the sandbox, verify gives `refNumber: null` and `cardNumber: null`. Your code must accept empty values.
- Inquiry before payment shows `"cardNumber": "-"` and `"iban": "-"`: a dash means empty.
- Inquiry also returns `iban` and `shaparakFee` (rial), which are not in the spec.
- Before payment, inquiry gives `status: -1` and `paidAt: null`.

## Automated tests

For unit tests, fake Zibal with a small HTTP mock that answers request, verify and inquiry from a
dictionary of payments. Cover at least:

- paid → verify 100 → delivered once; a second callback → 201 → nothing more delivered;
- cancelled (status 3) → order failed;
- verify returns a different `amount` than you stored → not delivered;
- Zibal does not answer (timeout) → order stays pending, the background job settles it later;
- the customer never comes back → the background job finds `status: 2` with inquiry, verifies and delivers.

For an end-to-end test against the real sandbox, a script can do what the browser does. The sandbox's start
page has links of the form `https://gateway.zibal.ir/redirect/<id>` for pay, and the same link with
`?cancel=1` for cancel. This is how the page looked when this was written, not a documented API, so the test
may break if Zibal changes the page. Keep such a test opt-in.
