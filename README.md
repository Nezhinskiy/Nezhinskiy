# Mikhail Nezhinsky

**CTO at [Drama Buddy](https://dramabuddy.de). I move engineering teams to development with AI coding
agents, and I build the tools I need to run many agents at the same time.**

Valencia, Spain · Open to Remote · EU · Israel · [LinkedIn](https://www.linkedin.com/in/mikhail-nezhinsky) · [![Sponsor my open source](https://img.shields.io/badge/Sponsor-my_open_source-EA4AAA?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Nezhinskiy)

## What I'm looking for

Two kinds of work, remote, in the EU or in Israel:

- **A CTO or Head of AI role.**
- **AI integration, turnkey:** moving an engineering team to development with coding agents, with the
  harness, the methods, the pipelines and the training of the team.

This year, as a consultant, I moved several companies to development with coding agents. Their teams
had 3 to 8 developers. Every change passes an automatic chain of gates before production. Access is split
by levels, so every risky action still goes through a person. With this setup small fixes take
minutes. It works with any coding agent, open source ones included, because the tools share common
protocols such as MCP. Drama Buddy runs on the same setup: I wrote its new backend and app in about a week.

Write to me on [LinkedIn](https://www.linkedin.com/in/mikhail-nezhinsky).

## Now

**[Drama Buddy](https://dramabuddy.de)** · CTO
A theatre guide for Berlin and Warsaw. Professional critics choose the performances. Next is an AI
guide that suggests only what they recommend, quotes the critic instead of writing its own review,
and takes dates, prices and theatres from the catalogue, never from the model. I lead the engineering of the
mobile app, the API and the site. We are in NVIDIA Inception and AWS Activate.

## Tools for many coding agents

I often run ten or more agent sessions in parallel on a few machines. Each tool below started from
a real problem with that, and each one is open source.

**[Robosled](https://github.com/robosled/robosled)** · Rust · 1.0 · `brew install robosled/tap/robosled`
A memory-aware queue for the tests, builds and type checks that agents start at the same time, on
macOS and Linux. It learns from earlier runs how much memory each command needs and starts it when the
machine has that much; otherwise the command waits in one queue and says why. For the commands you allow,
a waiting run can also go to your other machines over your own `ssh`. No daemon, no server, no telemetry. On a 16 GiB Mac,
16 agents started real checks 2 seconds apart: 30 failed without Robosled and none with it,
not counting six timing tests it cannot help with, and the
sets finished more than twice as fast at the median, faster in 10 of 10 pairs. In WSL2 the kernel's
out-of-memory killer struck 15 times without it and never with it
([measured](https://github.com/robosled/robosled/blob/main/docs/measured.md)). A signed
[menu bar app](https://github.com/robosled/robosled-menubar) shows what runs on each machine, what
waits and why. Until 1.0 it was called coreslot.

**[snagbook](https://github.com/SnagBook/snagbook)** · Python · agent skills · new
Somewhere for your coding agent to put the findings it should not fix right now. Bugs and tech debt
live as plain Markdown files in your repository: the agent files what a review finds instead of
growing the pull request, and proposes the open entries when it plans the next change. On my own
ledgers, 0 of 344 fixed bugs came back, and agents went back to old entries 453 times in a month.

**[drybag](https://github.com/dry-bag/drybag)** · Python · [PyPI](https://pypi.org/project/drybag/)
Keeps your hooks, skills, rules and notes for coding agents in a private repository of your own and
brings them into every session. The project itself tracks none of it. Notes sync between machines,
with a secret scan before every push. A Claude Code plugin, no runtime dependencies.

**[shuntman](https://github.com/shuntman/shuntman)** · Go · Docker
GitHub Actions for private repositories run on the Macs and Linux machines you already own, and on
Windows through WSL2. Each job runs in a throwaway container. When no machine is awake, a fallback you
choose sends the job to GitHub's runners, makes it wait or skips it. No token is stored in the repository.

**[reask](https://github.com/Nezhinskiy/reask)** · [Agent Skill](https://agentskills.io) · 1.0 · [PyPI](https://pypi.org/project/reask/)
When your agent asks a question you cannot answer, type `/reask`. The question comes back written for
someone who just walked in: the context you lost, the pros and cons of every option, and a
recommendation that says how sure it is. One `SKILL.md` file for any agent that loads Agent Skills,
such as Claude Code, Codex, Cursor or Gemini CLI. `npx skills add Nezhinskiy/reask`

**[LiveBridge](https://github.com/getLiveBridge/LiveBridge)** · Swift · TypeScript · 1.0 · [getlivebridge.com](https://getlivebridge.com)
A free macOS menu bar app for talking to Claude Code by voice. GPT-Live holds the conversation on your
ChatGPT plan, answers what it can, and gives the real work to your open Claude Code session as a short
brief. You can cut in while it speaks. After a quiet pause the line closes, and it opens again when
you speak. A small Claude Code mod carries the briefs. No API key, no telemetry.
`brew install --cask getlivebridge/tap/livebridge`

**[figma-console-shared](https://github.com/Nezhinskiy/figma-console-shared)** · Node.js
One figma-console-mcp process shared by any number of agent sessions, so the eleventh session still
gets its Figma tools.

## Other projects

**[Outside Truth](https://github.com/outside-truth/outside-truth)** · Python · 0.0.1 · early prototype
When one coding agent writes both the code and its tests, passing tests show only that the two agree.
Outside Truth checks a data or analysis pipeline against reference answers that neither its author nor
a coding agent wrote. It shows how often the pipeline is wrong. I've applied to the
[Research Software Catalyst Fund](https://researchsoftwarecatalyst.fund/) for a grant to develop it.
I'm still waiting for a decision. Separately, I look for wrong formulas and reference values in open
source software and send corrections. Maintainers have merged more than 100 of them,
including in [CP2K](https://github.com/cp2k/cp2k/pull/7506) and [OpenMM](https://github.com/openmm/openmm/pull/5692).

**[ai-daybook](https://github.com/Nezhinskiy/ai-daybook-showcase)** · Python · Temporal · [live demo](https://ai-daybook.cc/app/demo.html)
My personal project, where I tried agent patterns such as splitting the work between agents. Eleven
LLM agents on Temporal turn one message like "run 5k, omelette, remind me about the dentist" into four
typed database writes. The model makes one decision per request, and plain code decides in advance
what it may touch. An LLM even writes SQL against production, behind an AST validator, a read-only
role and row-level security. Quality is held by 566 eval cases with 68 deterministic evaluators and
no judge model. 620 merged PRs in 163 days. The code is private. The case study shows the design.

**[genokeeper](https://github.com/genokeeper/genokeeper)** · Python · Docker · [HG002 demo](https://genokeeper.github.io/genokeeper/)
Analyses your own whole genome on your own Mac, from raw 30x reads to results with DeepVariant:
ClinVar findings, carrier status, drug response, polygenic scores, haplogroups, repeat expansions and
copy-number changes. Each genotype call shows how often this kind of call is wrong, measured on Genome
in a Bottle reference samples. `genokeeper refresh` grades your calls again on the newest ClinVar,
ClinGen, CPIC and GWAS Catalog releases. Nothing leaves your machine unless you ask. Research and
educational use only, not a medical device.

## How I work

- The model makes the decision. Retries, timers, permissions and data limits live in plain code and
  durable workflows.
- A release passes evals first. A flaky eval case is a bug, and I find its cause.
- When an agent says "tests pass", I look at what the test runner said.
- Most of my code is written by coding agents. They get specs, reviewed plans and checks they cannot
  skip, and I build the tools that make this safe.

## Before this

More than ten years in IT, since my first freelance web projects in 2015.
Independent consulting since 2025, about seven projects: moving teams to coding agents, DevOps on
GCP, AWS and Hetzner, agent systems and self-hosted models.
Tech Lead at Athena AI (London, Startups 100 UK 2024): I led the engineering team and took our own
LLM products to market.
Before that, from 2018 to 2022, I founded and ran a B2B equipment supply company and built its
internal systems.

<sub>Most of my production work is in private repositories, so the contribution graph shows more than
the repository list.</sub>
