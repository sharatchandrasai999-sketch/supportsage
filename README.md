# 🎧 SupportSage: sort the support queue before anyone opens it

[![CI](https://github.com/sharatchandrasai999-sketch/supportsage/actions/workflows/ci.yml/badge.svg)](https://github.com/sharatchandrasai999-sketch/supportsage/actions/workflows/ci.yml) ![Python](https://img.shields.io/badge/python-3.10%2B-blue) ![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen) ![License](https://img.shields.io/github/license/sharatchandrasai999-sketch/supportsage) [![Live demo](https://img.shields.io/badge/live%20demo-run%20in%20browser-brightgreen)](https://sharatchandrasai999-sketch.github.io/supportsage/)

**Which ticket goes to billing, which to engineering, and which customer is about to churn because they were charged twice?**

SupportSage reads a file of support tickets and gives each one a **category** (billing, technical, account, other), a **priority** (high, medium, low) and a **draft reply** for a human to check. On the 6 sample tickets it routes **2 to billing, 2 to technical, 1 to account and 1 to other**, and flags **3 as high priority**.

| | |
|---|---|
| ▶️ **Live demo** | [sharatchandrasai999-sketch.github.io/supportsage](https://sharatchandrasai999-sketch.github.io/supportsage/) (runs this repo's real Python code in your browser) |
| 💻 **Code** | this repo, `src/supportsage/` |
| ✅ **Tests** | 8 passing in CI on every push |

![SupportSage live demo: 6 tickets, billing=2, technical=2, account=1, other=1; high=3, medium=1, low=2](docs/screenshots/demo.png)

---

## The problem

In a shared support inbox, the first job every morning is sorting: who owns this ticket, and how fast must we answer? That sorting is slow, repetitive and easy to get wrong when a "charged twice" ticket sits under ten password resets.

## What it does

| Output | Rule |
|---|---|
| **category** | keyword rules: `billing`, `technical`, `account`, or `other` |
| **priority** | `high` for urgent words (urgent, asap, outage, data loss, charged twice, ...) or a technical ticket that mentions a crash or outage; `medium` for billing or account; `low` otherwise |
| **draft_reply** | a 2 to 3 sentence template per category that names the ticket subject and gives a next step, labelled as a draft for a human to review |
| **triage_note** | `"mock rule-based triage, no LLM call"` on every row |

**Honest note:** there is no LLM here. Classification, priority and draft replies are deterministic keyword rules, and every output row says so. No API keys are needed. It is a small, inspectable starting point for a real triage pipeline, not a production support tool.

## How it works

```mermaid
flowchart LR
    A[tickets.jsonl] --> B[Category rules<br/>billing / technical / account / other]
    B --> C{Urgent words, or<br/>technical + crash?}
    C -- yes --> H[high]
    C -- no --> D{billing or account?}
    D -- yes --> M[medium]
    D -- no --> L[low]
    H & M & L --> E[Draft reply template]
    E --> F[triaged.jsonl + summary line]
```

## Example output

```
triaged 6 tickets | categories: account=1, billing=2, other=1, technical=2 | priorities: high=3, low=2, medium=1
```

```json
{"id": 1, "subject": "Charged twice for my subscription", "body": "...", "category": "billing", "priority": "high", "draft_reply": "Thanks for writing about 'Charged twice for my subscription' — this looks like a billing question, so I've flagged it for the billing team. As a next step, please reply with the invoice number or the last four digits of the card used and we'll check the charge for you.", "triage_note": "mock rule-based triage, no LLM call"}
```

## Project layout

```
supportsage/
├── src/supportsage/
│   ├── triage.py       # category, priority and reply rules
│   ├── cli.py          # `supportsage triage` command
│   └── __main__.py
├── examples/tickets.jsonl   # 6 sample tickets
├── tests/test_supportsage.py
├── .github/workflows/ci.yml
└── pyproject.toml
```

## Run it yourself

```bash
git clone https://github.com/sharatchandrasai999-sketch/supportsage.git
cd supportsage
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -e .
supportsage triage examples/tickets.jsonl --out triaged.jsonl
```

Input is JSONL, one ticket per line:

```json
{"id": 1, "subject": "Charged twice", "body": "I was charged twice this month."}
```

Output is JSONL with the original fields plus `category`, `priority`, `draft_reply` and `triage_note`.

## Tests

```bash
pip install pytest
python -m pytest
```

8 tests cover each category, the technical-crash-is-high rule, the fallback to `other` / `low`, that drafts name the subject and are marked as drafts, the CLI end to end and a clean error for a missing file.

## Limitations and next steps

- Keyword rules miss tickets that describe a problem without the expected words.
- Drafts are templates; a human should always review before sending.
- Next: an LLM classifier behind the same `classify()` interface, with these tests kept as the regression set, and per-category SLA timers.

## License

MIT, see [LICENSE](LICENSE).
