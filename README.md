# hn-brand-monitoring

Monitor brand or product sentiment on Hacker News using the public Algolia HN Search API.

---

## What it does

Given one or more brand keywords, this skill:

1. Searches HN **stories** and **comments** for direct brand mentions
2. Runs **negative-intent keyword combinations** (e.g. `brand avoid`, `brand downtime`) to surface complaints
3. **Deduplicates** hits across all search queries
4. **Classifies** each hit as Negative / Neutral / Promotional / Positive
5. Produces a **structured report** with a 72-hour alert window separating fresh signals from historical background

---

## Quick start

Invoke the skill from Claude Code and pass brand keywords:

```
/hn-brand-monitoring novita.ai
```

Multiple variants are supported and recommended:

```
/hn-brand-monitoring novita, novita.ai, Novita AI
```

---

## Input

| Input | Example |
|---|---|
| Company name | `Stripe`, `Vercel`, `Anthropic` |
| Product name | `Cursor`, `Supabase`, `Raycast` |
| Domain | `novita.ai`, `railway.app` |
| Multiple variants | `novita`, `novita.ai`, `Novita AI` |

If only one variant is given, the skill automatically derives obvious related forms (e.g. `stripe` → also tries `stripe.com`).

---

## Output format

The report always follows this fixed section order:

```
### Hacker News Sentiment Report: TARGET

Monitoring Info       — run time, matching strategy, alert window
72h Summary           — count of new negatives and notable mentions
New Alerts (72h)      — per-item details for recent negative hits
Other Notable (72h)   — up to 3 neutral/positive notable mentions
Historical Background — 1–2 most important older risks (compressed)
Noise Filter Notes    — false positives filtered; manual review flag
Conclusion            — 2–3 sentences + Verdict line
```

All HN links use the canonical item format: `https://news.ycombinator.com/item?id=...`

---

## Classification

| Label | Meaning |
|---|---|
| **Negative** | Complaint, warning, reliability issue, pricing concern, recommendation against use |
| **Neutral** | Brand mentioned without a clear positive or negative judgment |
| **Promotional** | Show HN / product launch / self-promotion |
| **Positive** | Explicit praise or recommendation |

When in doubt, the skill classifies as `Neutral` rather than forcing a negative alert.

---

## Alert window

- **Last 72 hours** — surfaced as "New Alerts"; counted in the 72h summary
- **Older than 72 hours** — compressed into "Historical Background"; not counted as fresh alerts

---

## Data source

Public Algolia HN Search API — no API key required:

```
# Stories
https://hn.algolia.com/api/v1/search?query=BRAND&tags=story

# Comments
https://hn.algolia.com/api/v1/search?query=BRAND&tags=comment

# Thread detail
https://hn.algolia.com/api/v1/items/POST_ID
```

---

## Common pitfalls

- **Loose matching** — Algolia may return loosely related results; the skill inspects snippets before labeling sentiment.
- **`recommend` is ambiguous** — appears in both positive and negative sentences; context is checked before classifying.
- **Show HN inflation** — launch posts inflate mention counts; these are labeled Promotional and excluded from negative counts.
- **Duplicate complaints** — the same issue may appear under multiple keyword combinations (`quality`, `degradation`, `timeout`); hits are deduplicated by HN item ID before counting.

---

## Skill file

Full specification: [`SKILL.md`](./SKILL.md)

---

## License

MIT © 2026 [freecodewu](https://github.com/freecodewu)

See [`LICENSE`](./LICENSE) for details.
