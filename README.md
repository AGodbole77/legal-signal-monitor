# Legal Signal Monitor

> Turns public legal and regulatory activity into prioritized, CRM-ready outreach — surfacing companies with an urgent payroll-records problem the moment it becomes one.

**[▶ Live demo](https://agodbole77.github.io/legal-signal-monitor)** — sandboxed build on representative sample data. See [Demo vs. production](#demo-vs-production) for what's live and what's simulated.

---

## What it does

A workforce-data-continuity platform archives historical payroll, tax, I-9, and benefits records and makes them retrievable in a legally defensible format. The buying trigger is almost always an *event*: an ICE I-9 inspection, an IRS ERC examination, a DOL wage-and-hour investigation, a court records-production order. Those events are public.

The Legal Signal Monitor scans public legal and regulatory sources for exactly those events, scores each one by how acute the records need is, and hands the rep a drafted email and a set of CRM tasks in a single pass. It compresses *find the signal → qualify it → write the outreach → log the follow-up* from an afternoon into one click.

## Two modes

- **Auto-Discover** — no input required. Sweeps active signal categories across legal and regulatory databases and surfaces the highest-urgency accounts.
- **Target List** — upload a CSV/XLSX or paste an account list; the scanner cross-references your named accounts against the same sources and returns only the matches.

## How it works (production architecture)

Built on the Anthropic Messages API with tool use. No backend — the client calls the model directly, the model handles retrieval and reasoning, and results stream back as structured JSON.

```js
// 1) Signal discovery — model + live web search
await fetch("https://api.anthropic.com/v1/messages", {
  method: "POST",
  headers: { "content-type": "application/json" },
  body: JSON.stringify({
    model: "claude-sonnet-4-6",
    max_tokens: 1000,
    tools:    [{ type: "web_search_20250305", name: "web_search" }],
    messages: [{ role: "user", content: scanPrompt(categories, dateRange) }]
  })
});

// 2) CRM write-back — model + HubSpot MCP server
// mcp_servers: [{ type: "url", url: "https://mcp.hubspot.com/anthropic", name: "hubspot" }]
// → finds or creates the company record, then logs a CALL and an EMAIL task with due dates
```

- **Signal discovery** — `claude-sonnet-4-6` with the `web_search` tool, prompted as a legal-intelligence analyst against CourtListener, DOL Wage & Hour, ICE worksite enforcement, IRS, Justia, NLRB, and state labor boards. Returns structured JSON only — real cases or nothing, no fabrication.
- **Relevance scoring** — every signal is scored 0–100 on how directly it forces historical payroll-record production: 80–100 immediate, 60–79 clear recordkeeping gap, 40–59 near-term pressure.
- **AI outreach drafting** — generates a signal-specific cold email that opens on the prospect's actual situation, carries one 15-minute-call CTA, and skips the boilerplate.
- **CRM write-back** — the model plus the HubSpot MCP server finds or creates the company record and writes two prioritized tasks (call + email) with due dates.

## Demo vs. production

The hosted demo runs entirely client-side on representative sample data, so it loads for anyone with no keys and no auth. It's the same interface and the same scoring, drafting, and export logic — only the network layer is swapped out.

| | Hosted demo | Production |
|---|---|---|
| Signal scan | Representative sample data | Live `web_search` across legal/regulatory sources |
| Relevance scoring | Identical logic | Identical logic |
| Email drafting | Templated, signal-aware | AI-generated per signal |
| CRM tasks | Simulated confirmation | Live write via HubSpot MCP |
| CSV export | Yes | Yes |

> Sample companies and cases are illustrative, not real legal matters.

## Signal categories

I-9 / ICE enforcement · ERC audit exposure · wage & hour litigation · DOL enforcement · worker misclassification · pay equity · ERISA / benefits · payroll records disputes · state labor board · WARN Act · UI / unemployment audits · ACA employer mandate · FMLA / ADA · M&A due diligence · HCM provider changes.

## Stack

Vanilla HTML / CSS / JS, zero framework · Anthropic Messages API · `web_search` tool · HubSpot MCP server · SheetJS and PapaParse for file ingest · client-side CSV export.

## Why I built it

Most "intent data" is noisy and generic — it tells you a company looked at a category, not that they need you. Legal and regulatory events are different: they're public, unambiguous, and time-boxed. An ICE Notice of Inspection comes with a three-day clock. An ERC examination demands specific payroll substantiation. For a workforce-data-continuity product, those events *are* the buying signal.

This is a GTM-engineering answer to a RevOps question — *how do we find the accounts that need us this week, and put them in front of a rep already qualified and ready to action.* It pairs signal intelligence, relevance scoring, AI copywriting, and CRM automation into a single workflow a rep actually uses.

---

Built by Ameet Godbole · [LinkedIn](https://linkedin.com/in/not-a-vegetable) · [GitHub](https://github.com/AGodbole77)
