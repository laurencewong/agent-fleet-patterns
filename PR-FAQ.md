# PR/FAQ: agent-fleet-patterns
*Draft 2026-11-04 · status: draft (written after launch, as a back-fill) · approved-by-laurence: not yet*

## Press release
**Headline:** Four tested patterns for running Claude agents unattended, from a fleet that already broke them.
**Subhead:** For builders running headless Claude Code on a schedule, a copy-and-adapt kit for the parts that fail quietly: the tool boundary, the daily runner, the digest engine, and staying reachable.

**GitHub, September 28, 2026.** Laurence Wong published agent-fleet-patterns, four small, tested pieces pulled out of a personal fleet of about ten Claude-based agents that run on launchd schedules on one Mac. It is for people who already run `claude -p` from cron or launchd and want the unglamorous parts done right: what an agent may do, how a scheduled job avoids inventing facts or double-sending, how one engine serves several digests, and how the agent you text keeps answering on a busy day.

**The problem.** Headless agents run with permission prompts off. Nobody watches the terminal, so a prompt rule is the only thing between a model and a force-push, a message to the wrong person, or a rewrite of its own guardrails. Prompt rules get written around. Scheduled jobs fail in quieter ways too: a launchd catch-up fires the job twice, a "timeout" turns out to have delivered, a draft states a number that was never in the input, and the agent you text goes silent for hours because it is busy doing the work you asked for.

**The solution.** Each pattern moves one rule out of the prompt and into code that the model can't talk its way past. The boundary hook classifies every tool call by risk, denies outward actions by default, and parks them for approval from a phone. Approval mints a single-use grant tied to the hash of that exact call. The runner puts a deterministic grounding gate between the draft and the send, and only records state after a confirmed send. What it does better than a general agent framework: every rule ships with the failure that caused it, and a test suite (about 250 cases) that pins it down.

> "The model calls were the easy part. The hard part was deciding where an agent stops and I start. A rule in a prompt is a request. A rule in a hook is a boundary."
<!-- draft quote: Laurence to edit -->

**How it works.** 1) Clone the repo and run a test suite, offline, in under a minute. 2) Pick the pattern you need and read its folder README, which explains every step and what broke before it existed. 3) Copy the folder into your setup and change the config: a riskclass table for the boundary, a `job.conf` for the runner, a YAML profile for the spotter, a conf file for the watchdog. A first dry run takes an afternoon, not a week.

> "My nightly digest double-sent twice in one week. I copied the runner's verify-before-retry step and the grounding gate, and the next false timeout just got logged instead of texted to me twice." (hypothetical)

**Get started.** `git clone https://github.com/laurencewong/agent-fleet-patterns`, then `bash boundary/tests/boundary.test.sh`.

## External FAQ (what a user asks)
1. **Who is this for, and who is it not for?** For developers already running Claude Code headless (`claude -p`) on a schedule, or about to. Not for someone looking for a hosted product, a no-code tool, or a general multi-agent framework.
2. **What does it cost, and what does it need?** The code is free (MIT). It needs bash 3.2+, python3, jq, sqlite3, and PyYAML for the spotter. The real runs need Claude Code and whatever plan you use it on. It was built on macOS with launchd.
3. **Where does my data go? Who can see it?** Nowhere, from the repo itself. There is no telemetry. When you run it, the runner sends your facts file to your model provider through `claude -p`, the spotter fetches public sources, and the boundary keeps a local SQLite store with redacted audit rows. The dispatcher's watchdog reads your local Messages database read-only, which needs Full Disk Access. The README says so plainly.
4. **How long does setup take?** Running the tests: about two minutes for all five suites. Adapting one pattern to your own agents: a few hours.
5. **What doesn't it do?** It isn't a package and has no installer. It isn't tested on Linux or Windows. The approver identity is asserted, not signed. The grounding gate lets small integers through by default (`--small 0` closes that). The spotter only reads free sources.
6. **How is this different from an agent framework?** A framework gives you an orchestration API. This gives you the controls around agents you already run: a deny-by-default hook, an approval inbox, a runner that won't double-send. They're plain shell and stdlib Python, small enough to read in one sitting.
7. **What happens if it breaks or I stop using it?** You own your copy. Nothing calls home and nothing depends on this repo staying up. If the boundary store goes missing, the hook fails toward blocking, so a broken setup denies rather than allows.

## Internal FAQ (what we ask ourselves)
1. **Why build instead of buy or download?** The fleet needed a boundary for headless Claude Code with phone approvals and call-bound grants, and we didn't find one that fit. Publishing is cheap because the pieces were already built and tested. Honest comparison: a general framework would cover orchestration better. This repo covers the controls, which frameworks mostly leave to you.
2. **What's the smallest version that proves it?** The boundary folder alone. The repo ships four patterns because each one came from a separate, real failure, and each has its own tests. Nothing in it is speculative.
3. **Does it serve the brand? Which pillar?** Leverage over headcount: AI plus systems as the multiplier, shown as how the work actually runs rather than as productivity content.
4. **Boundary check.** No personal data, secrets, employer content, brand-partner content, family, or health specifics. Phone numbers and handles in tests are 555 placeholders. The watchdog names Apple's Messages database file because that's what it reads. That's a filename in public code, not data from it.
5. **Maintenance.** We owe: keeping the tests green and answering issues, best effort. We do not promise: Linux support, a stable API, a package, or porting fixes into anyone's copy.
6. **Success at 30/90 days.** 30 days: 10 stars and 2 forks. 90 days: 25 stars, 5 forks, and 100 unique clones (from GitHub traffic, which only keeps 14 days, so we log it every two weeks). Baseline on 2026-11-04: 0 stars, 0 forks.
7. **Risks.** Legal: MIT; "Claude", "Claude Code", and "launchd" are used only to name what the code works with. Security: people will copy a security control, so the known holes are listed in the README rather than discovered later. Support: setups vary a lot, so expect "doesn't work on my machine" issues.
8. **Kill or keep.** If at 90 days it has fewer than 5 stars and no forks or issues, we archive it and keep it readable, and point to it from posts instead of maintaining it.
9. **Tokens and "cover the tokens".** Not yet measured. This repo was built before 2026-11-04, when we started logging tokens per repo, so there is no honest number to put on it. The README carries a plain "Built with Claude" line and a Sponsor link instead. It's optional and never paywalled; the code stays free (MIT).
