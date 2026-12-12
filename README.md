# Zibal docs for AI agents

[Zibal](https://zibal.ir) is an Iranian payment gateway. Its docs site
([help.zibal.ir/ipg](https://help.zibal.ir/ipg)) is built with JavaScript in the browser.
AI agents and most other tools don't run JavaScript, so they see an empty page. Then they guess,
and payment code built on guesses breaks.

This repo fixes that. It has:

- **Zibal's docs as plain Markdown** that any agent can read.
- **English guides** that explain every call, field and code in simple words.
- **The lessons from a real integration**: things the official docs don't make clear, and
  things the sandbox doesn't show you.

You don't need to install anything. It's just text files.

---

## Quick start

Pick the way that fits your tool.

### 1. Give your agent a link

Everything is in one file:

```
https://raw.githubusercontent.com/roozbehsam/zibal/main/llms-full.txt
```

Paste it into your chat, for example:

> Read https://raw.githubusercontent.com/roozbehsam/zibal/main/llms-full.txt and then add Zibal
> payments to my checkout.

There is also a short index, [`llms.txt`](llms.txt), for agents that read only what they need.

### 2. Put the rules in your project

Copy [`AGENTS.md`](AGENTS.md) into your project's root folder (or paste its content into the file
your agent already reads). It's one page with the API and the rules that matter.

```sh
curl -o AGENTS.md https://raw.githubusercontent.com/roozbehsam/zibal/main/AGENTS.md
```

### 3. Install the skill

If your agent supports skills, copy [`skills/zibal`](skills/zibal) into its skills folder
(for Claude Code: `.claude/skills/zibal/`). The agent then loads it by itself when you work on Zibal code.

### 4. Read it yourself

Start with [How a payment works](docs/flow.md), then [Pitfalls](docs/pitfalls.md).

---

## Zibal in two minutes

A payment has four steps:

```
1. Your server   → Zibal:   "I want 160,000 rial for order 7799."   Zibal answers with a trackId.
2. The customer  → Zibal:   opens the payment page gateway.zibal.ir/start/{trackId} and pays.
3. Zibal         → You:     sends the customer back to your callbackUrl.
4. Your server   → Zibal:   "verify trackId". Only now is the money really yours.
```

There is also an **inquiry** call to ask about a payment at any time, and a free **sandbox**
(use `"merchant": "zibal"`).

Try the sandbox now, no account needed:

```sh
curl -s https://gateway.zibal.ir/v1/request -H 'Content-Type: application/json' \
  -d '{"merchant":"zibal","amount":10000,"callbackUrl":"http://localhost:8000/callback"}'
# {"message": "success", "result": 100, "trackId": 4972004776}
```

Open `https://gateway.zibal.ir/start/<trackId>` in your browser, press pay, then verify:

```sh
curl -s https://gateway.zibal.ir/v1/verify -H 'Content-Type: application/json' \
  -d '{"merchant":"zibal","trackId":4972004776}'
```

More: [Sandbox](docs/sandbox.md).

---

## Mistakes people make

These are the short versions. [Pitfalls](docs/pitfalls.md) explains each one.

1. **Using toman.** Amounts are in **rial**. 50,000 toman = 500,000 rial. The minimum is 1,000 rial.
2. **Trusting the callback.** `?success=1` in the URL proves nothing; anyone can type it.
   Always call verify, and check the amount it returns.
3. **Checking the HTTP status.** Zibal answers HTTP 200 even when it says no. Read the `result` field.
4. **Opening the payment page from an app or a bot.** Zibal only shows the page to a browser that
   comes from your website (the `Referer` header). Apps and bots send no Referer, so the customer sees
   an error. The fix is a tiny page on your own domain that sends the browser on to Zibal.
   **The sandbox doesn't check this**, so you'll only find out in production.
5. **Verifying too late.** If you don't verify within 20 minutes, Zibal gives the money back to the
   customer.
6. **Delivering twice.** The callback can come twice. Lock the order, and deliver only once.
7. **Forgetting customers who never come back.** Some close the tab after paying. Run a small job that
   checks pending payments with inquiry and verifies them.
8. **Treating "already verified" (201) as an error.** It's a success. It just has no details; get them
   with inquiry.

---

## What's inside

| File | What it is |
| :--- | :--- |
| [AGENTS.md](AGENTS.md) | The rules, on one page. Copy it into your project. |
| [skills/zibal/SKILL.md](skills/zibal/SKILL.md) | The same rules as an agent skill |
| [docs/flow.md](docs/flow.md) | How a payment works, step by step |
| [docs/endpoints.md](docs/endpoints.md) | Every call and every field, with examples |
| [docs/codes.md](docs/codes.md) | Every `result` and `status` code, and what to do with each |
| [docs/pitfalls.md](docs/pitfalls.md) | What breaks in real projects, and how to avoid it |
| [docs/sandbox.md](docs/sandbox.md) | How to test for free, and what the sandbox does differently |
| [docs/lazy.md](docs/lazy.md) | "Lazy", Zibal's second payment method |
| [docs/official/](docs/official/) | Zibal's own text, word for word (Persian) |
| [llms.txt](llms.txt) | A short index for agents |
| [llms-full.txt](llms-full.txt) | Everything above in one file |
| [spec/ipg.json](spec/ipg.json) | A copy of Zibal's OpenAPI file |
| [scripts/build.py](scripts/build.py) | Rebuilds the generated files |

The English guides are written by hand. `docs/official/` and `llms-full.txt` are made by the script.
Don't edit them by hand.

---

## How it works

Zibal's docs site isn't really empty. It loads one JSON file,
[`ipg.json`](https://api.zibal.ir/static/helpdocs/ipg.json) (an OpenAPI file), and draws the page from it.
The script reads that same file and writes it out as Markdown. No browser is needed.

The same trick works for many other docs sites: open the page's source, find the JSON or OpenAPI file
it loads, and read that instead.

---

## Keep it up to date

When Zibal changes its docs, run:

```sh
python3 scripts/build.py --fetch
git diff
```

This downloads the latest `ipg.json`, rebuilds `docs/official/` and `llms-full.txt`, and shows what changed.
It also tells you if Zibal added a field, code or endpoint that the English guides don't explain yet.
Use `--check` to make it fail in that case. You only need Python 3.9 or newer, with no packages.

---

## Contributing

Found something wrong, or something Zibal changed? Please open an issue or a pull request.

- Fix mistakes in the English guides directly.
- Don't edit `docs/official/` or `llms-full.txt`. Run the script instead.
- If you add a fact that isn't in Zibal's docs (like a sandbox behavior), say how and when you saw it.

---

## Note

This is not an official Zibal project, and it isn't linked to Zibal in any way.
Zibal's API, its docs and the text in `docs/official/` belong to Zibal.
When this repo and Zibal's docs disagree, Zibal's docs win. Please tell us so we can fix it.
