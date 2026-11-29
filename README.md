# Mikhail Nezhinsky

**CTO at [Drama Buddy](https://dramabuddy.de). I design LLM agent systems for real users, and I build
the tools I need to run many coding agents at the same time.**

Valencia, Spain · [LinkedIn](https://www.linkedin.com/in/mikhail-nezhinsky)

## Now

**[Drama Buddy](https://dramabuddy.de)** · CTO
A theatre guide for Berlin and Warsaw. Professional critics choose the performances. Our AI guide
suggests only what they recommend, quotes the critic instead of writing its own review, and takes
dates, prices and theatres from the catalogue, never from the model. I lead the engineering of the
mobile app, the API and the site. We are in NVIDIA Inception and AWS Activate.

## Agent systems

**[ai-daybook](https://github.com/Nezhinskiy/ai-daybook-showcase)** · Python · Temporal · [live demo](https://ai-daybook.cc/app/demo.html)
A life-logging assistant that ran in production on eleven LLM agents and Temporal. One message like
"run 5k, omelette, remind me about the dentist" becomes four typed database writes. The model makes
one decision per request, and plain code decides in advance what it may touch. An LLM even writes SQL
against production, behind an AST validator, a read-only role and row-level security. Quality is held
by 566 eval cases with 68 deterministic evaluators and no judge model. 620 merged PRs in 163 days.
The code is private. The case study shows the design with evidence.

**[LiveBridge](https://github.com/getLiveBridge/LiveBridge)** · Swift · TypeScript · [getlivebridge.com](https://getlivebridge.com)
Talk to an open Claude Code session by voice. GPT-Live talks with you, answers what it can from the
conversation, and gives the real work to Claude Code as a short brief. You can cut in while it
speaks. After 20 seconds of quiet the line closes, and it opens again when you speak. A macOS menu
bar app plus a small Claude Code mod, no API key.
`brew install --cask getlivebridge/tap/livebridge`

**[genokeeper](https://github.com/genokeeper/genokeeper)** · Python · Docker · [HG002 demo](https://genokeeper.github.io/genokeeper/)
Analyses your own whole genome on your own Mac, from raw reads to graded results with DeepVariant.
Each genotype call shows how often this kind of call is wrong, measured on Genome in a Bottle
reference samples, and each finding shows how strong its evidence is (ClinVar, ClinGen, CPIC).
`genokeeper refresh` grades your calls again on new database releases and shows what changed.
Nothing leaves your machine unless you ask. A research tool, not medical advice.

## Tools for many coding agents

I often run ten or more agent sessions in parallel on one or two Macs. Each tool below started from
a real problem with that.

**[coreslot](https://github.com/core-slot/coreslot)** · Go · `brew install core-slot/tap/coreslot`
A memory guard for the heavy commands (tests, builds, type checks) that agents start at the same
time. A command starts when the machine has the memory it needed on its earlier runs, otherwise it
waits in a queue. If the machine is really in danger, the newest commands stop and restart later.
No daemon and no root. A signed [menu bar app](https://github.com/core-slot/coreslot-menubar) shows
what runs, what waits and why.

**[drybag](https://github.com/dry-bag/drybag)** · Python · [PyPI](https://pypi.org/project/drybag/)
Keeps your hooks, skills, rules and notes for coding agents in a private repository of your own and
brings them into every session. The project itself tracks none of it. Notes sync between machines,
with a secret scan before every push. One plugin for Claude Code and Codex, no runtime dependencies.

**[local-ci-pool](https://github.com/Nezhinskiy/local-ci-pool)** · Go · Docker
GitHub Actions for private repositories run on the Macs you already own, each job in a throwaway
container. When no Mac is awake, GitHub's runners take the job. No token is stored in the repository.

**[reask](https://github.com/Nezhinskiy/reask)** · agent skill · [PyPI](https://pypi.org/project/reask/)
When your agent asks a question you cannot answer, type `/reask`. The question comes back written for
someone who just walked in, with the pros and cons of every option and a recommendation. Works in
Claude Code, Codex, Cursor and Gemini CLI.

**[figma-console-shared](https://github.com/Nezhinskiy/figma-console-shared)** · Node.js
One figma-console-mcp process shared by any number of agent sessions, so the eleventh session still
gets its Figma tools.

## How I work

- The model makes the decision. Retries, timers, permissions and data limits live in plain code and
  durable workflows.
- A release passes evals first. A flaky eval case is a bug, and I find its cause.
- When an agent says "tests pass", I look at what the test runner said.
- Most of my code is written by coding agents. They get specs, reviewed plans and checks they cannot
  skip, and I build the tools that make this safe.

## Before this

Independent consulting: audits of how teams develop with coding agents, and design of agent systems.
Tech Lead at Athena AI (London, Startups 100 UK 2024): LLM products from MVP to production.
Earlier I founded and ran a B2B equipment supply company and built its internal systems.

<sub>Most of my production work is in private repositories, so the contribution graph shows more than
the repository list.</sub>
