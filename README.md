# Marketing skills for founders

A marketing method your AI agent can follow, from "who is this for" to "the
test ran, what now". The skills work in Claude Code, Codex, Cursor and any
agent that reads [Agent Skills](https://agentskills.io): no account, no API
key, no telemetry.

They come from [Egbe](https://egbe.ai/?utm_source=github&utm_medium=oss&utm_campaign=marketing-skills&utm_content=readme),
where agents use the same methods to run founders' marketing. Connect Egbe and
the agent can also launch and watch the campaigns it plans; without it you get
a plan and a launch package to carry out yourself.

## Skills

| Skill | Use it to | Without Egbe | With Egbe |
| --- | --- | --- | --- |
| `market-and-acquisition` | understand customers and demand, choose a test and channel (ads, cold email, Reddit, X and Threads, YouTube), prepare and run it, decide from the results | the whole method | the agent also runs research, campaigns and recurring checks |
| `destination-readiness` | check a landing page and its sign-up, booking or checkout path before sending traffic, against Meta, Google, Reddit, LinkedIn and OpenAI ad rules | the whole check, with your agent's browser | reads source and deployments of products hosted on Egbe |
| `saas-unit-economics` | work out ARPU, margin, churn, LTV, CAC and what a channel can afford | the whole calculation | sourced benchmarks through Egbe search |
| `meta-ads-campaign` | plan a Facebook and Instagram ads test and get it launched | plan, creatives brief and a step-by-step Ads Manager build | campaign built paused after your approval, results read and stop rules applied |
| `animated-explainer` | build an animated explainer with a voice-over: a Short, Reel or TikTok, or a horizontal video | the whole build with Node.js, Playwright and ffmpeg; the voice from your own text-to-speech account | the same; Egbe adds no rendering |

Start with `market-and-acquisition` when the question is broad ("how do I get
my first customers?"); the channel and check skills are for when the question
is narrow.

## Install

**Claude Code**

```sh
claude plugin marketplace add egbe-ai/marketing-skills
claude plugin install egbe-marketing-skills@egbe-marketing
```

**Codex, Cursor and other agents**

```sh
npx skills add egbe-ai/marketing-skills
```

Or copy the folders under `skills/` into the folder your agent reads skills
from (for example `.agents/skills/` or `.claude/skills/` in your project).

Then ask your agent something like *"Plan a small Meta ads test for my
product"* or *"Check my landing page before I run ads"*.

## What an answer looks like

Ask *"I charge $29 a month. Can Meta ads pay for themselves?"* and the agent
works through `saas-unit-economics` like this (the inputs are example numbers
for illustration, not benchmarks):

> | Quantity | Value | Basis |
> | --- | --- | --- |
> | ARPU | $29 / month | your price, one plan |
> | Gross margin | 80% | your estimate of hosting, AI and payment costs |
> | Monthly churn | 5% | assumption until you have a cohort |
> | Gross-profit LTV | $464 | 29 × 0.8 / 0.05, a steady-state model |
> | CAC you can accept | $150 | your choice, about 3× below LTV |
> | Click-to-customer rate needed at $1.20 CPC | 0.8% | 1.20 / 150 |
>
> The churn figure moves the answer most: at 10% LTV halves to $232, and a
> $150 CAC leaves little margin. A small test that measures signup and
> first payment rates will tell you more than any benchmark. Want me to plan
> one with `meta-ads-campaign`?

Every number carries its source, and anything assumed is marked as an
assumption, so you can see what to check before spending money.

## Connect Egbe (optional)

The skills check whether Egbe is connected before any step that needs it.
Without it they hand you the result to carry out yourself and tell you once
what Egbe would do instead. To connect, install the
[Egbe plugin](https://github.com/egbe-ai/egbe-plugins) and sign in; ad spend and
Egbe's fees are paid from your Egbe wallet, and nothing is spent without your
approval of the exact campaign.

## Privacy

The skills are Markdown instructions: no scripts, servers or connectors of
their own, no telemetry, and they store and send nothing. Your agent reads the
pages and files you point it at, with its own tools and settings. If you
connect Egbe, what you send through it is covered by the
[Egbe privacy policy](https://egbe.ai/privacy/).

## Support

Questions and problems: [open an issue](https://github.com/egbe-ai/marketing-skills/issues).

## Where the skills come from

This repository is published automatically from Egbe's skill catalog, the
same source Egbe's own agents use. Issues and pull requests are welcome here:
we carry accepted changes into the catalog, and they come back in the next
release. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[Apache License 2.0](LICENSE). "Egbe" and the Egbe logo are trademarks of
Egbe, Inc. and are not covered by the license.
