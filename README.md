# Indic AI Scorecard

**Which AI model should you pick for an Indian-language feature, at what cost?**

An open, reproducible scorecard that tests AI models on the messy things real Indian users send:
code-mixed Hinglish, Hindi typed in English letters, WhatsApp-style questions about government
schemes and bills. Quality, cost per 1,000 answers and response time, side by side. Runs at ₹0 on
free tiers.

**Leaderboard:** https://scorecard.adityabal.com · **Method:** [docs/METHOD.md](docs/METHOD.md)

Status: **pilot published, full test set drafted.** The live leaderboard shows the 30-case Hinglish
pilot on 6 models from Cloudflare Workers AI. All 300 cases (Hindi, Marathi, Tamil, Bengali, Hinglish;
240 public + 60 encrypted hidden) are drafted and awaiting native-speaker review before the first full run.

## How it works

```
cases/*.jsonl ──► harness/run.py ──► results/<month>/answers.jsonl   (also the cache: runs resume)
                      │  same prompt, temperature 0, one OpenAI-compatible client per provider
                      ▼
               scoring/checks.py  (code checks)  ──┐
               scoring/judge.py   (blind AI judge) ─┼─► scoring/aggregate.py ──► results/latest.json ──► site/
               scoring/calibrate.py (judge vs people)┘
```

<!-- how-i-built-it:start -->
## How I built it

The questions I'd expect with the laptop closed, answered. Also on [adityabal.com](https://adityabal.com/projects/indic-ai-scorecard#how-i-built-it).

### How does it work, end to end?

1. Test cases live as JSONL files with a schema. A validator in CI fails on duplicates, missing data or a hidden-set case leaking into results.
2. At the start of each month a scheduled GitHub Actions run sends every case to every enabled model through one OpenAI-compatible client, with pacing, retries, a neuron budget and a resumable answer cache.
3. Code checks score half the tasks: exact JSON fields, the right label, the key fact, no invented numbers, and a reply in the user's own script.
4. A separate judge model grades open answers 1 to 5, blind to which model wrote them and in random order.
5. Scores roll up with every task weighted equally, with 95% bootstrap ranges. Overlapping ranges are reported as ties.
6. Results are committed to the repo, the static leaderboard is rebuilt, and Wrangler deploys it to scorecard.adityabal.com.

### Why this stack?

- **Harness: Python with one OpenAI-compatible client for Groq, Google AI Studio, Sarvam, OpenRouter and Workers AI.** Every provider I wanted offers an OpenAI-compatible endpoint, so one client with a base URL per provider gives one code path for pacing, retries and token counts. Adding a model is a line in models.yaml, not new code, which matters when models are deprecated mid-pilot.
- **Pilot models: Workers AI only.** Workers AI works through my existing Cloudflare login; the other providers need keys I didn't have yet.
- **Judge: Gemma 4 26B on Workers AI, shown but never ranked.** It's cheap in neurons and multilingual. Judges favour their own answers, so it is never ranked.
- **Leaderboard hosting: A Worker with static assets, not Pages.** Cloudflare now routes Pages into Workers and project creation failed; static assets on Workers are the same free hosting.

### Which database, and why?

- **Git, as JSONL and JSON files** holds the test cases, every model's answers and each month's scores. The data is small and read by a static page. Files in git make every monthly run versioned, diffable and reproducible, which is the point of a public benchmark, and there's no database to run or pay for.
- **An encrypted hidden set** holds cases 006 and 010 of every task and language, encrypted with age, key kept outside git. It is the held-out 20%, chosen from cases never sent to any model, so results can't be tuned to it.
- **A resumable answer cache** holds every answer already paid for. A run that hits a free-tier daily limit carries on the next night without paying for any call twice.

### Why these design decisions?

- **Allow 1,500 output tokens, not 600.** Reasoning models spend hidden tokens first. At 600, Gemma returned empty answers.
- **An empty answer scores 0 and goes to the failure gallery.** Running out of tokens before answering is a real product failure, not missing data.
- **Check 'same script' on free-text replies only.** JSON and intent labels are Latin by design; checking them would penalise every non-Latin language.
- **Cost is measured neurons times $0.011 per 1,000.** It's the exact billing basis, returned with every call, so no estimate is needed.
- **Run models in parallel, one thread each.** Free-tier latency is spiky, up to 30 to 40 seconds an answer; a sequential pilot would take over an hour.

### What AI did, and what I decided

Claude Code wrote the harness, scoring and site, and every commit is co-authored with it. My part was the product question, which six tasks stand for real Indian products, the fairness rules (code checks first, a blind judge that's never ranked, ties when ranges overlap), and reading every flagged answer, which is how five wrong checker rules and one wrong test case of mine were caught.

### What I'd change

- Check the judge against hand-scored answers before trusting the top scores.
- Add Groq, Google and Sarvam results once keys exist.
<!-- how-i-built-it:end -->

## Run it

```bash
python -m venv .venv
```

```bash
.venv/Scripts/python -m pip install -r requirements.txt
```

Set any provider keys you have (`GROQ_API_KEY`, `GEMINI_API_KEY`, `SARVAM_API_KEY`, `OPENROUTER_API_KEY`,
or `CF_API_TOKEN` + `CF_ACCOUNT_ID` for Workers AI). Models whose provider has no key are skipped.
From a laptop you can use Workers AI with your own `wrangler login` instead: run `npx wrangler dev` in
`tools/ai-proxy` and set `AI_PROXY_URL=http://127.0.0.1:8798`.

```bash
.venv/Scripts/python -m harness.run --models enabled --cases public --neuron-budget 4000
```

```bash
.venv/Scripts/python -m scoring.judge && .venv/Scripts/python -m scoring.aggregate
```

Tests and case validation:

```bash
.venv/Scripts/python -m pytest -q
```

```bash
.venv/Scripts/python tools/validate_cases.py
```

Bring your own key for paid models: add the model to `config/models.yaml` with its provider and run
`python -m harness.run --models <id>`.

## Site

```bash
.venv/Scripts/python tools/prepare_site.py
```

```bash
npx wrangler deploy
```

## Staying at ₹0

Never add a card to Groq, Google AI Studio, OpenRouter or Cloudflare (over a limit they return errors,
not bills). Workers AI's 10,000 free neurons a day are shared with other demos on the account, so every
run has a neuron budget. Keep the repo public for free Actions minutes. Keys live only in GitHub Secrets.
Never send the hidden set to a provider whose free tier trains on prompts.

## Licence

Test cases in `cases/` are CC BY 4.0. Contributions welcome: see [CONTRIBUTING.md](CONTRIBUTING.md).
