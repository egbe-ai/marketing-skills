---
# One Meta campaign with one ad set. To compare audiences or budgets, write one plan per audience.
plan: meta-2027-01-example        # also the utm_campaign value and the campaign name
status: draft                     # draft | approved | launched | stopped | evaluated
question: "Will founders who run a live SaaS click through to a free landing-page check?"
outcome: "visits that start the check (product event: scan_started)"
objective: OUTCOME_TRAFFIC        # OUTCOME_TRAFFIC | OUTCOME_LEADS | OUTCOME_SALES
optimization_goal: LANDING_PAGE_VIEWS   # needs the Meta pixel; LINK_CLICKS works without it; OFFSITE_CONVERSIONS needs a verified pixel event
budget_level: adset               # campaign | adset: where the daily budget sits
daily_budget_usd: 15
media_cap_usd: 105                # campaign spending limit set in Ads Manager
loss_limit_usd: 125               # everything this test may cost, fees and tools included
start: 2027-01-12
checkpoints:
  - when: "day 2"
    check: "ads approved and delivering; landing page views recorded in product analytics"
    action: "if not delivering or no visits recorded, pause and find the cause"
  - when: "day 7 or media cap reached"
    check: "visits, scan_started and cost per scan_started against the question"
    action: "evaluate and decide: stop, change one thing, or continue to an agreed cap"
stop_rules:
  - "spend reaches media_cap_usd"
  - "60 USD spent with no scan_started in product analytics"
checked_by: "founder, each morning"   # or Egbe on a schedule, or the agent at agreed times
targeting:
  countries: [US, GB]
  age_min: 25
  age_max: 54
  languages: [en]
  interests: [Software as a service, Indie Hackers]   # detailed targeting, OR-combined; keep the ones Ads Manager offers
  advantage_audience: false
  placements: [facebook_feed, instagram_feed, instagram_stories, instagram_reels]
special_ad_category: none        # set when the offer is credit, employment, housing, social issues or politics
destination_url: https://example.com/check
utm: "utm_source=meta&utm_medium=paid_social&utm_campaign=meta-2027-01-example&utm_content={{ad.name}}"
destination_check: "audits/2027-01-10-destination/report.md (ready within inspected scope)"
creatives:
  - name: pain-slow-signups
    format: image
    files: [creatives/pain-1x1.png, creatives/pain-4x5.png, creatives/pain-9x16.png]
    primary_text: "Your landing page gets visits but no sign-ups? Paste the URL and see what a first-time visitor misses."
    headline: "Free landing page check"
    description: ""
    cta: LEARN_MORE
approval:
  by: ""                          # who approved these exact values
  date: ""
---

# <Plan title>

## Why this test

The hypothesis in a few sentences: who should stop scrolling, why the offer
matters to them now, and the evidence or assumption behind it.

## What would change the decision

What result means stop, change one thing, or continue; decided before launch.

## Results

Launch record (IDs, publish time, review status), each checkpoint's numbers with
their date range and source, and the final decision with its reason.
