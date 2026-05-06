# Transcript Intelligence

Analysis of 100 call transcripts from AegisCloud, a B2B cybersecurity SaaS company.
Covers topic categorization, sentiment analysis, churn risk scoring, and stakeholder-specific insights.

---

## Files

| File | What it is |
|------|-----------|
| `analysis.ipynb` | Main notebook — run this to reproduce all analysis and charts |
| `transcript_intelligence_deck.pptx` | 20-slide presentation for product & engineering leadership |

---

## How to Run

**Prerequisites**
```bash
pip install anthropic pandas matplotlib seaborn scikit-learn jupyter python-pptx
```

**Set your API key**

Open `analysis.ipynb` and update the `API_KEY` constant in cell 1 (Setup).

**Run the notebook**
```bash
jupyter notebook analysis.ipynb
```

Run all cells top to bottom (`Kernel → Restart & Run All`).
Expected runtime: ~2 minutes (one Claude API call for the VoC and executive summary cells).
All 15 charts are generated and saved automatically when the notebook runs.

---

## Dataset

```
~/Downloads/interview-assignment/dataset/
  <meeting_id>/
    meeting-info.json   # title, attendees, duration, timestamps
    summary.json        # topics, sentiment score/label, action items, key moments
    transcript.json     # sentence-level transcript with per-sentence sentiment
    speakers.json       # speaker turn timestamps
    speaker-meta.json   # speaker ID → name mapping
    events.json         # join/leave events
```

100 transcripts. All emails are `@aegiscloud.com` (internal) or external customer domains.
Date range: February – April 2026.

---

## Pipeline Overview

### 1. Call Type Classification — Rule-based
```
Support Case #XXXX  →  Support
All emails @aegiscloud.com  →  Internal
Has ≥1 external email  →  External
```
Deterministic — no LLM needed. Results: 43 External, 30 Internal, 27 Support.

### 2. Topic Categorization — Hybrid (title rules → keyword scoring → call-type fallback)

Three layers applied in priority order:

**Layer 1 — Title-priority rules** (15 regex patterns, highest confidence)
```python
r"Support Case #\d+"          → Customer Support & Technical Issues
r"INCIDENT:|War Room"         → Incident Response & Outage
r"SOC 2|HIPAA|PCI DSS"        → Compliance & Audit
# ... etc
```

**Layer 2 — Topic-tag keyword scoring**
Each transcript's `summary.json` contains a `topics` array (LLM-generated at ingestion).
We score each transcript against 10 category keyword lists and pick the highest match.
Key design decision: the word "compliance" is excluded as a keyword because AegisCloud
is a compliance product — it appears in nearly every transcript and would collapse
everything into one bucket.

**Layer 3 — Call-type fallback**
Any remaining unclassified Support call → `Customer Support & Technical Issues`.
Any remaining unclassified Internal call → `Engineering & Product Planning`.

Result: 0 uncategorized calls across 100 transcripts.

**Categories identified:**

| Category | Count |
|----------|-------|
| Customer Support & Technical Issues | 27 |
| Incident Response & Outage | 16 |
| Renewal & Account Management | 13 |
| Compliance & Audit | 11 |
| Engineering & Product Planning | 10 |
| Competitive Intelligence | 6 |
| Product: Comply v2 | 6 |
| Product: Identity & Access | 5 |
| Product: Detect | 3 |
| Customer Onboarding & Deployment | 3 |

### 3. Sentiment Analysis — Pre-computed + Cross-cut Views

`summary.json` already contains:
- `overallSentiment` — categorical label (very-negative → very-positive)
- `sentimentScore` — numeric 1–5 scale

`transcript.json` contains per-sentence `sentimentType` (positive / neutral / negative).

We build on top of these with:
- Distribution by call type and topic category
- Trend over time (daily average)
- Call arc analysis (opening 20% vs. closing 20% of sentences)

### 4. Bonus Insights

| Insight | Approach | Stakeholder |
|---------|----------|-------------|
| Churn Risk Scoring | Rule-based formula (sentiment + escalation flags) | Sales, CSM |
| Detect Outage Arc | Filter + chronological sort + key moment extraction | Eng, CS Leadership |
| Customer 360 Health | Pivot table: customer × call type → avg sentiment | CSM, AMs |
| Talk-Time Balance | Compute speaker duration share per call | Sales managers, coaching |
| Key Moment Signals | Count signal types (churn, pivot, gap) by call type | Product, CS |
| Call Arc Analysis | Opening vs. closing sentence sentiment | Coaching, enablement |
| Voice of Customer | Claude clusters 97 feature gaps + concerns into themes | Product managers |
| Support Ticket Taxonomy | Regex issue classification → volume + sentiment matrix | Support leads, eng triage |
| Action Item Load | Regex parse assignees → concentration analysis | Ops, eng leads |

---

## Key Findings

- **Mean sentiment: 3.42 / 5.0** — cautiously mixed; 39% of calls below neutral
- **Support avg 2.94 vs External avg 3.71** — support team absorbing downstream outage anger
- **Detect outage spans 15 calls** across 7 weeks (March 10 – late April)
- **Top churn risk:** Northstar Pharma (69.5), Cobalt Software (59.0), Nova Retail (55.3)
- **375 action items, 58 assignees** — top person carries 31 items alone
- **57% of calls recover** in sentiment arc (start negative, end positive)
- **Comply v2 avg 4.5** — strongest product sentiment; the team's counter-narrative to the outage

---

## Design Decisions

**Why not use an LLM for call type classification?**
The signal is unambiguous (email domains + title prefix). Using an LLM here adds latency,
cost, and a failure mode with no accuracy benefit.

**Why not cluster topic tags with embeddings?**
The dataset already has LLM-generated topic tags per transcript. Clustering 351 unique tags
would add complexity with no accuracy gain over keyword matching on clean structured data.
We use embeddings/clustering when structure is absent — here it isn't.

**Why exclude "compliance" from the Compliance & Audit keyword list?**
AegisCloud makes compliance software. The word "compliance" appears in ~80% of transcripts
across all categories. Using it as a signal would collapse Renewal, Support, and Onboarding
calls into the Compliance bucket incorrectly. Specific framework names (SOC 2, HIPAA, PCI DSS,
ISO 27001) are far higher-signal.

**Where is LLM used?**
Two places only:
1. Voice of Customer synthesis — 97 feature gap + concern signals clustered into themes
2. Executive summary — structured corpus stats → stakeholder narrative

Both cases involve synthesis across many inputs where pattern matching falls short.
