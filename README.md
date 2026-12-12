# Zibal docs for AI agents

Zibal is an Iranian payment gateway. Its docs site is built with JavaScript, so AI agents
(and other tools that don't run JavaScript) see an empty page.

This repo has the same docs as plain Markdown, plus the lessons from a real integration.

## Use it

Pick one:

- **Give your agent a link.** Everything in one file:
  `https://raw.githubusercontent.com/roozbehsam/zibal/main/llms-full.txt`
- **Copy the rules.** Put [AGENTS.md](AGENTS.md) in your project.
- **Install the skill.** Copy [skills/zibal](skills/zibal) into your agent's skills folder
  (for Claude Code: `.claude/skills/zibal/`).

## What's inside

| | |
| :--- | :--- |
| [AGENTS.md](AGENTS.md) | The rules, on one page |
| [docs/flow.md](docs/flow.md) | How a payment works |
| [docs/endpoints.md](docs/endpoints.md) | Every call and field |
| [docs/codes.md](docs/codes.md) | Every result and status code |
| [docs/pitfalls.md](docs/pitfalls.md) | What breaks in real projects (read this one) |
| [docs/sandbox.md](docs/sandbox.md) | How to test for free |
| [docs/lazy.md](docs/lazy.md) | The other payment method |
| [docs/official/](docs/official/) | Zibal's own text, in Persian |
| [llms.txt](llms.txt) | An index for agents |

## The three things people get wrong

1. **Amounts are in rial**, not toman.
2. **The callback proves nothing.** Always call verify.
3. **Apps and bots can't open the payment page directly.** Zibal needs a `Referer` from your domain.
   See [pitfalls](docs/pitfalls.md#1-the-start-page-needs-a-referer).

## Update the docs

Zibal's docs come from one file: https://api.zibal.ir/static/helpdocs/ipg.json.
To get its latest version:

```sh
python3 scripts/build.py --fetch
git diff
```

This rebuilds `docs/official/` and `llms-full.txt`, and tells you if the English docs miss
a new field or code.

## Note

This is not an official Zibal project. Zibal's text and API belong to Zibal.
If something here is wrong, please open an issue.
