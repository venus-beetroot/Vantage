# Vantage Research Edition

Vantage Research Edition combines a transparent technical dashboard with a disciplined investment-research ledger. It remains a single HTML file with no build step or server requirement.

For complete step-by-step instructions, see [`USER-GUIDE.md`](USER-GUIDE.md).

## Run locally

Open `index.html` in a modern browser, create a local profile, and start in Demo mode. To use market data, open Settings and activate a personal Twelve Data or Massive API key.

API keys, profiles, favourites, research theses, saved versions and reviews stay in that browser's local storage. The PIN is convenience-level separation, not strong security.

## What this edition adds

### Investment thesis cards

Each thesis records:

- ticker, horizon and confidence;
- core thesis;
- key assumptions;
- explicit falsification conditions;
- evidence notes and source citations;
- Bull, Base and Bear scenarios;
- status and next review date.

### Three research depths

- **Quick:** thesis, at least one falsifier, and a review date.
- **Standard:** at least two assumptions, two falsifiers, two evidence notes, and three scenarios.
- **Deep:** at least three assumptions, three falsifiers, three evidence notes, three scenarios, and two source citations.

The mechanical self-review gate blocks saving when mandatory fields are missing. Warnings remain visible for issues such as missing citations, overdue reviews, or maximum confidence.

### Four independent lenses

- **Business analyst:** exposes assumptions that still require validation.
- **Valuation analyst:** checks scenario completeness and whether numeric anchors exist.
- **Risk analyst:** foregrounds falsifiers and confidence.
- **Market analyst:** reports the current technical context and its data source.

These lenses organise recorded evidence. They do not impersonate famous investors, call an LLM, invent fundamentals, or make trade recommendations.

### Versioning, drift and reviews

Every thesis edit preserves the prior version. Vantage highlights changes to the thesis, confidence, status, assumptions, falsifiers and scenarios. Reviews record what changed, which evidence caused it, revised confidence, outcome, and the next review date.

A profile-level audit trail records thesis creation, updates, reviews and deletion events.

## Data trust controls

- Twelve Data and Massive are supported.
- Keys are saved only after a successful validation request.
- Real-data failures never fall back silently to simulated prices.
- Detail views show provider, latest bar, freshness, split adjustment and dividend-adjustment status.
- Demo and real data are never mixed after provider activation.
- Flat price series correctly produce RSI 50 rather than RSI 100.

## Deliberate limitations

- The research lenses do not fetch company fundamentals yet.
- Source citations are stored as text and are not automatically verified.
- There is no cloud sync, export or encrypted backup yet.
- There is no backtesting, paper portfolio or broker execution.
- Daily price series are split adjusted but not dividend adjusted.
- Provider licensing may restrict commercial display or redistribution.

The composite score describes historical price behaviour. It does not forecast returns, and nothing in Vantage is financial advice.

## Design references

The research workflow was informed at a conceptual level by the following open-source projects:

- [ai-berkshire](https://github.com/xbtlin/ai-berkshire) — structured, evidence-led investment research;
- [UZI-Skill](https://github.com/wbh604/UZI-Skill) — staged analysis and report assembly;
- [QuantDinger](https://github.com/OpenByteInc/QuantDinger) — market-data reliability and risk-oriented tooling.

No source code or bundled assets from these projects are incorporated in this edition. The implementation is an original extension of Vantage and retains Vantage's MIT licence and copyright notice.
