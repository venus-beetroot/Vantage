# Vantage Research Edition — User Guide

This guide explains how to use Vantage as a market-research and investment-decision journal. Vantage does not provide investment advice or predict future returns.

## 1. Open Vantage

Open `index.html` in a modern browser. No installation or build step is required.

If live-data requests are blocked when the file is opened directly, serve the folder locally:

```bash
cd /path/to/Vantage-research-edition
python3 -m http.server 8080
```

Then open `http://127.0.0.1:8080`.

## 2. Create a local profile

Enter a display name and choose a four-to-eight-digit PIN.

Your profile contains:

- favourites;
- API-provider settings;
- research theses;
- saved thesis versions;
- review history;
- the decision audit trail.

This information is stored in the current browser's local storage. It does not automatically sync between browsers or devices. The PIN provides convenience-level separation on a shared device; it is not strong encryption.

Do not clear this browser's site data if the research records matter to you. Export and cloud backup are not yet available, so important research should also be copied to a separate document.

## 3. Start in Demo mode

Demo mode generates deterministic simulated market data on the device. It is useful for learning the interface without an API key.

Demo data is always labelled `SIMULATED`. It must not be used for real investment decisions.

From Home or Discover, select a stock to see:

- the composite technical score;
- Trend, Momentum and Stretch pillars;
- RSI, MACD, moving averages and Bollinger Bands;
- detected technical events;
- source, latest bar date and data status.

The composite is descriptive. A bullish or bearish label describes the current historical-price setup; it is not a forecast or trading instruction.

## 4. Connect a market-data provider

Open `Settings → Market data`.

Vantage supports personal API keys from Twelve Data and Massive. A key is saved only after the provider successfully returns and validates an AAPL daily series.

### Massive

Choose `Massive — US end-of-day` for US end-of-day research.

1. Create a Massive account.
2. Copy your personal API key.
3. Select Massive in Vantage.
4. Paste the key.
5. Select `Test and activate`.

The app limits itself to five requests per minute. Loading the complete 32-stock universe therefore takes several minutes on the free plan.

### Twelve Data

Choose `Twelve Data — daily bars` for general daily chart research.

1. Create a Twelve Data account.
2. Copy your personal API key.
3. Select Twelve Data in Vantage.
4. Paste the key.
5. Select `Test and activate`.

The app limits itself to seven requests per minute. The default US feed can represent partial-market activity, so provider-reported volume should not be interpreted as consolidated US market volume.

### Data-status meanings

- `MASSIVE EOD`: validated end-of-day data from Massive.
- `TWELVE DATA`: validated daily bars from Twelve Data.
- `STALE`: previously loaded real data retained after a refresh failure.
- `SIMULATED`: locally generated Demo data.
- No series: the request failed before any valid data was available.

Vantage never replaces a failed real-data request with simulated prices. It also clears incompatible session data when a different provider is activated, preventing mixed-provider rankings.

Daily series are adjusted for stock splits but not dividends. They are not total-return series.

## 5. Create an investment thesis

There are two ways to start:

- open a stock and select `Start thesis`; or
- open `Research` and select `New thesis`.

A useful thesis should answer:

1. What does the market appear to misunderstand?
2. Which assumptions must remain true?
3. What evidence would prove the thesis wrong?
4. Over what time horizon should it be judged?

Avoid vague statements such as "this is a great company" or "the stock will rise."

### Example

**Core thesis**

> Over the next three years, growth in high-margin services can offset slower hardware growth, while ecosystem retention protects pricing power.

**Key assumptions**

- Services revenue continues to grow above 10%.
- Ecosystem retention remains stable.
- Returns on incremental AI investment do not materially deteriorate.

**Falsification conditions**

- Services growth remains below 5% for two consecutive reporting periods.
- Gross margin declines persistently without a clear investment payoff.
- Ecosystem retention or active-device growth deteriorates materially.

The falsification conditions are especially important. They define in advance what would make the thesis wrong, reducing the temptation to explain away unfavourable evidence later.

## 6. Choose the research depth

The selected depth controls the mechanical self-review gate.

### Quick

Use Quick for an initial research candidate. It requires:

- a meaningful core thesis;
- at least one falsification condition;
- a next-review date.

### Standard

Use Standard for normal company research. It requires:

- at least two key assumptions;
- at least two falsification conditions;
- at least two evidence notes;
- Bull, Base and Bear scenarios;
- a next-review date.

### Deep

Use Deep before a high-importance decision. It requires:

- at least three key assumptions;
- at least three falsification conditions;
- at least three evidence notes;
- Bull, Base and Bear scenarios;
- at least two source URLs or citations;
- a next-review date.

Select `Run gate and save`. If mandatory evidence is missing, the gate blocks the save and lists what must be completed. Warnings, such as missing citations or excessive confidence, remain visible even when the mandatory gate passes.

## 7. Write Bull, Base and Bear scenarios

Each scenario should contain assumptions, not merely a target price.

### Bull

What must go unusually well? Include operating assumptions, duration and a valuation anchor.

### Base

What is the most defensible central case based on current evidence?

### Bear

What can go wrong without requiring an extreme disaster?

Where possible, include numeric anchors such as revenue growth, margins, free cash flow, valuation multiples or estimated value ranges. Verify currencies, units and dates against primary sources.

## 8. Use the four research lenses

After a thesis is saved, Vantage shows four independent lenses.

### Business analyst

Surfaces the business assumptions that still require validation. It does not invent revenue, margins or competitive facts.

### Valuation analyst

Checks whether all three scenarios are present and whether a numeric anchor appears in the scenario narratives. It does not calculate a DCF automatically.

### Risk analyst

Foregrounds falsification conditions and the selected confidence level. This lens is designed to make contrary evidence difficult to ignore.

### Market analyst

Shows the current technical score, Trend, Momentum and Stretch values, together with the exact market-data source.

These are structured analytical roles, not simulated versions of famous investors. They organise user-recorded evidence and verified market statistics; they do not call an LLM or create missing facts.

## 9. Record evidence and sources

Use one line per evidence item or source.

Prefer primary sources:

- regulatory filings;
- annual and quarterly reports;
- official earnings releases;
- investor presentations;
- earnings-call transcripts;
- exchange announcements;
- official economic data.

Separate facts from inference. For example:

```text
Fact: Services revenue grew 12% year over year in the latest filing.
Inference: Continued services growth may offset slower hardware growth.
Unknown: Whether current AI capital expenditure will earn an acceptable return.
```

Vantage currently stores citations as text. It does not automatically open, verify or archive the cited source.

## 10. Review a thesis

Theses due within seven days appear in the Home page's `Research due` section.

Open the thesis and select `Record review`.

Record:

- the review outcome;
- what changed;
- the evidence responsible for the change;
- confidence after the review;
- the next review date.

Available outcomes include:

- No material change;
- Thesis strengthened;
- Thesis weakened;
- Thesis falsified;
- Research closed.

Do not change a thesis merely because the stock price moved. State whether the underlying facts, assumptions or valuation changed.

## 11. Understand thesis drift

Every thesis edit and review preserves the previous version. Vantage compares the latest record with the preceding saved version and highlights changes to:

- the core thesis;
- confidence;
- status;
- assumptions;
- falsification conditions;
- Bull, Base and Bear scenarios.

This makes gradual narrative rewriting visible. A changing thesis is not automatically bad, but the reason for the change should be recorded explicitly.

## 12. Use the decision audit trail

The Research page records recent events such as:

- thesis creation;
- thesis updates;
- recorded reviews;
- thesis deletion.

The audit trail helps distinguish what was known before an outcome from explanations added afterwards.

## 13. Suggested routine

### Weekly

- Check `Research due`.
- Check whether real market data is stale.
- Review new evidence against existing falsifiers.
- Avoid rewriting a thesis in response to an isolated price movement.

### Quarterly

- Read the primary filing.
- Update the scenario assumptions.
- Reassess the falsification conditions.
- Record any confidence change and its evidence.
- Schedule the next review.

### Before a high-importance decision

- Upgrade the thesis to Deep.
- Require source citations.
- Complete all three scenarios.
- Identify the strongest contrary case.
- Confirm that price data and source dates are current.

## 14. Troubleshooting

### The provider key is not saved

Vantage saves a key only after a successful AAPL validation request. Check the key, provider selection, network connection and free-plan quota.

### The page shows STALE

A previously valid series is being shown because the latest refresh failed. Check the displayed latest-bar date before relying on the analysis.

### Loading the universe is slow

Free-provider rate limits are enforced deliberately. Massive is limited to five requests per minute in the app; Twelve Data is limited to seven.

### Research disappeared

Research is local to the browser and profile. Confirm that you are using the same browser, browser profile and Vantage URL, and that site data has not been cleared.

### A gate will not pass

Read the blocker list in the thesis editor. Requirements increase from Quick to Standard to Deep. Warnings do not block a save; missing mandatory fields do.

## 15. Current limitations

Vantage does not currently provide:

- automatic SEC or other fundamental-data ingestion;
- automatic source verification;
- LLM-generated research;
- DCF calculation;
- backtesting;
- a paper portfolio;
- broker execution;
- cloud sync or automatic backup.

These boundaries are deliberate. The present version is a research-discipline and decision-journaling tool built around explicit evidence, uncertainty and review.
