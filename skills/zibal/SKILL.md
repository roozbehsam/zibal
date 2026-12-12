---
name: zibal
description: Integrate the Zibal (زیبال) Iranian payment gateway (IPG). Use when writing or reviewing code that calls gateway.zibal.ir (request, start, callback, verify, inquiry, lazy), handles Zibal result or status codes, or when a Zibal payment page does not open from a mobile app or bot (Referer).
---

# Zibal payment gateway

Zibal's own docs (help.zibal.ir/ipg) are rendered in the browser and are empty to tools that do not run
JavaScript. Use the docs in this repo instead.

## Read first

- The rules, short: [AGENTS.md](../../AGENTS.md)
- The flow: [docs/flow.md](../../docs/flow.md)
- Every endpoint and field: [docs/endpoints.md](../../docs/endpoints.md)
- Every code: [docs/codes.md](../../docs/codes.md)
- What breaks in real projects: [docs/pitfalls.md](../../docs/pitfalls.md)
- Testing: [docs/sandbox.md](../../docs/sandbox.md)
- Zibal's official text (Persian): [docs/official/](../../docs/official/)

If this skill was copied without the repo, fetch them from
https://raw.githubusercontent.com/roozbehsam/zibal/main/llms-full.txt (everything in one file).

## Rules that are easy to get wrong

1. Amounts are in **rial** (minimum 1,000).
2. HTTP 200 even on refusal: check `result` (100 = ok).
3. The callback's query is not proof of payment. Find the order by `trackId`, then call `POST /v1/verify`.
4. Paid = verify `result` 100 or 201 **and** `amount` and `orderId` match the stored order. 201 has no
   details; get them from `POST /v1/inquiry`.
5. Deliver once (lock the order row). Verify within 20 minutes. Add a background job that settles pending
   orders with inquiry (`status` 2 → verify, -1 → wait, 1 → paid, else failed).
6. `GET /start/{trackId}` needs a `Referer` from the gateway's registered domain. Apps and bots must open a
   page on your own domain that forwards with JavaScript (`Referrer-Policy: origin`); a 302 does not work.
   The sandbox (`merchant: "zibal"`) does not check this.

## When you write the integration

- Keep all Zibal calls in one small client module (request, verify, inquiry, `start_url`).
- Treat `null` and `"-"` as empty. Store `trackId` as 64-bit.
- Write tests with a fake Zibal (paid, cancelled, amount mismatch, timeout, customer never returns).
- Put the merchant id, callback URL and result URL in configuration, never in code.
