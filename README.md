
# Fintelo Dashboard — CX Analytics Portfolio Project

A Power BI dashboard simulating customer experience (CX) operations analytics
for **Fintelo**, a fictional payment service provider. Built to demonstrate
end-to-end BI work: data modeling, DAX, and operational storytelling — the
kind of analysis I've done professionally in BPO/CX analytics environments,
applied here to a fintech-flavored, non-NDA dataset.

## Why this project exists

Real CX/BPO ticketing data is almost always covered by an NDA. This project
recreates that same analytical environment — ticket volume, handle time,
CSAT, escalation, workforce capacity — using a synthetic star-schema dataset
built specifically to be shareable, so the modeling and analysis decisions
can be shown openly.

## What's in the dashboard

- **Executive Insight page** — KPI strip (volume, AHT, CSAT, escalation,
  at-risk tickets, IQS), quality-pillar breakdown (internal quality score vs.
  merchant-perceived CSAT), regional distribution, manager performance, and a
  ticket-quality-vs-operational-load quadrant chart.
- **Speed & Efficiency page** — Avg / Median / P90 breakdown for Queue Wait,
  Handling, and Resolution time. The Avg/Median/P90 split is deliberate: a
  single average hides the long tail — see screenshot below.
- **Workforce capacity simulator** — a "what-if" tool: set shift hours,
  shrinkage %, headcount, and expected volume, and it calculates utilization,
  coverage %, FTE gap, and projected backlog. Built to answer "is this
  staffing plan actually enough?" before it becomes a real problem.

## A finding worth calling out

On the Speed & Efficiency page, Median resolution time (36 min) and P90
(68 min) are nearly 2x apart — meaning 1 in 10 tickets take roughly double
the "typical" time. That's the kind of gap an average alone completely
hides, and it's the reason this dashboard reports Median and P90 as
first-class numbers, not an afterthought.



On the capacity simulator, aggregate coverage can read as "healthy" (107%)
while a 188-ticket backlog still shows up underneath — because volume
swings day to day and an average hides that too. The takeaway: staff to
your peak day, not your average day.



## Data model

Star schema, built in Power BI (Import mode):
- `fact_tickets` — grain: one row per ticket
- `dim_customers`, `dim_employees`, `dim_tickets`, `dim_date`
- `dim_survey` — intentionally disconnected, drives a quality-pillar toggle
- Field parameters for dynamic breakdown switching (ticket type, customer
  segment) without duplicating visuals

## Notable DAX / modeling techniques

- Dynamic KPI dispatch measures (`SWITCH` on a field-parameter selection) so
  one card visual can represent any of several metrics
- Min-max normalized composite scoring (Performance Index) with configurable
  weights across speed, productivity, backlog, CSAT, and quality
- Grain-aware narrative measures using `ISINSCOPE()` — the same insight
  measure automatically adapts its output whether it's viewed at Manager or
  Agent grain
- SVG-based sparkline measures generated directly in DAX
- Percentile-based (P90) outlier-aware metrics alongside standard averages

## Tech stack

Power BI Desktop · DAX · Power Query · star-schema data modeling

---

*This is a portfolio project built on synthetic data. "Fintelo" is a
fictional company; any resemblance to real products or companies is
coincidental.*
