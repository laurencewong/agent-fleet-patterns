# agent-fleet-patterns

Working patterns from a personal fleet of about ten Claude-based agents that
run unattended on one Mac: a chief of staff, a content/brand agent, an intel
spotter, a QA agent, a designer, a teacher, and a few others. They run as
headless Claude Code sessions (`claude -p`) on launchd schedules, use MCP
servers for tools, and talk to me over iMessage.

The model calls were the easy part. The hard parts were getting agents the
right context, keeping what they said true, and deciding where an agent stops
and a human has to approve. This repo pulls out the three pieces I'd reuse,
sanitized, with tests, plus a fourth I added after the fleet's own front desk
went quiet for four hours.

## Architecture

```mermaid
flowchart TD
    H["Human (iMessage)"] <--> COS["Chief-of-staff agent<br/>(interactive session)"]
    COS --> SP["Specialist agents<br/>content · spotter · QA · designer · teacher · ..."]
    L["launchd crons"] --> R["headless-runner<br/>claude -p per job"]
    R --> SP
    R -- "deterministic send" --> H
    R -- "tee every send" --> OB[("outbox file")]
    OB -. "read when the human reacts" .-> COS
    SP -- "every tool call" --> B{"boundary hook<br/>(PreToolUse)"}
    COS -- "every tool call" --> B
    B -- "allow" --> T["tools: shell, files, MCP"]
    B -- "deny + park" --> IN[("boundary inbox<br/>SQLite, outside agent write zones")]
    IN -- "page" --> H
    H -- "allow 107" --> IN
```

Every agent has its own directory, charter, and PreToolUse hook. Scheduled
jobs never send from inside a model session. They draft, and a shell step
sends. Anything outward-facing that isn't pre-approved is denied and parked
for me to approve from my phone.

## The patterns

### [`boundary/`](boundary): the governed-agent boundary

**Problem.** Headless agents run with permission prompts off, so a hook is the
only control on what they can do. Regex tripwires on shell commands work until
an agent writes around them.

**Design.** A PreToolUse hook classifies each call by riskclass (READ /
WRITE_LOCAL / EXEC / EXTERNAL) and path zone, and denies outward actions by
default. Denied calls go to an idempotent SQLite inbox (dedupe per exact call,
first responder wins). My approval mints a single-use grant bound to the hash of
that exact call, with a TTL. Audit rows are redacted. The store sits outside
every agent's write zone.

**Lesson.** An agent can rewrite its own guardrail with
`python3 -c 'open(".claude/hooks/escalate.sh","w")...'`, because the write
target is hidden in a code string that no hook can parse. The fix is to fail
closed: inline interpreter code is denied as `opaque-write`. The same audit
found that the approval CLI was itself reachable as a plain `python3 script`
call.

### [`headless-runner/`](headless-runner): reliable cron-driven `claude -p`

**Problem.** A daily job has to run exactly once, never make things up, never
double-send, and never lose an item when something fails.

**Design.** Lock and same-day guard, then a deterministic fetch, then the model
(facts only, no tools, with a timeout), then a deterministic grounding gate,
then a deterministic send. State is promoted only after a confirmed send.
Every send is teed to an outbox.

**Lessons.** "Sent" doesn't mean delivered. The messaging transport returned
timeouts on messages that had actually arrived, so a blind retry meant a
double-send. Now a failed send is checked against the source of truth before
anything is retried. Drafts occasionally stated numbers that weren't in the
input, hence the gate. And crons message me without the live session knowing,
so every send is teed to an outbox file that the chief-of-staff agent reads
when I reply to something it didn't send.

### [`spotter/`](spotter): profile-driven intel engine

**Problem.** Several recipients want daily intel on different topics, and I
didn't want a separate codebase for each.

**Design.** One engine, one YAML profile per recipient. Items are routed into
weighted beats (co-occurrence groups, word-boundary terms), scored on
relevance, engagement, and recency, with an optional negativity lean that can
read app-review star ratings. Seen-state handles dedup, and each source gets a
trust multiplier learned from what the human actually acts on.

**Lesson.** Freshness belongs in the score, not in a filter. Filtering on it
dropped good items on slow days. And dedup has to key on canonical identity,
because tracking parameters made the same item look new every day.

### [`dispatcher/`](dispatcher): keep the live agent answering

**Problem.** The agent I text also did the work I texted it about. On a busy
day it went about four hours without replying while it worked through long
jobs one at a time, and the usage window ran out twice.

**Design.** The live session sends a receipt, answers inline only if it can
do so in about two minutes, and hands everything else to background workers
tracked on a markdown dispatch board. A capacity check reads the current
usage window before each dispatch and pushes non-urgent work to an overnight
backlog when it's tight. A launchd watchdog outside the model alerts me if
my newest message has gone 15 minutes without a reply.

**Lesson.** "Stay responsive" can't be enforced by the thing that stopped
responding. The rule lives in the prompt, but the check that it held has to
run somewhere a stuck or rate-limited session can't block.

## Rules that became code

- **No autonomous publishing.** Content agents draft and a human approves. The
  hook denies publish, send, and push tools, plus browser interaction tools
  (typing, clicking, uploading), for any agent that only drafts. The approval
  gate is enforced in code, not written in a charter and hoped for.
- **Verify before claiming something is broken.** Agents carried forward
  beliefs like "the X integration is down" from an earlier session and told me
  to go fix something that had already recovered. Now an agent runs a live
  check before telling me a dependency is broken or asking me to act on it.
- **Store the approval state where agents can't write.** If an agent can edit
  the file that says what it's allowed to do, you don't have a boundary.

## What I'd do differently

- **Start with the deny-by-default riskclass table,** not regex tripwires.
  I built tripwires first and kept patching false positives in both
  directions: `git checkout` read as a payment, `python3 --version` read as
  inline code.
- **Put the grounding check in code from day one.** I relied on prompt rules
  for too long.
- **Build one runner, not N forks.** Each cron started as a copy of the last
  one's shell script, and fixes (the locale bug, the stale lock) had to be
  ported by hand. A shared template with per-job config would have prevented
  that.
- **Authenticate the approver.** `--by owner` is an asserted identity, and
  what protects it is that agents can't reach the tool. A signed token from
  the phone relay would be stronger.
- **Make everything observable early.** The async audit logger silently
  recorded about 1,700 blank rows before anyone looked. An audit trail nobody
  queries is an audit trail that's broken.

## Running the tests

```sh
bash boundary/tests/boundary.test.sh         # 96 cases
bash boundary/tests/hook.test.sh             # 59 cases
bash headless-runner/tests/runner.test.sh    # 48 cases
python3 -m unittest discover -s spotter/tests   # 18 cases
bash dispatcher/tests/dispatcher.test.sh     # 25 cases
```

Requirements: bash 3.2+, python3, jq, sqlite3, PyYAML (spotter only). The tests
use temp directories and fakes, need no network, and don't call a real model.

MIT licensed.

## Quickstart

```sh
git clone https://github.com/laurencewong/agent-fleet-patterns
cd agent-fleet-patterns
bash boundary/tests/boundary.test.sh
```

That runs offline in under a minute and shows the boundary deciding real calls.
All five suites (see "Running the tests") take about two minutes on a laptop.
Then pick the one pattern you need and follow its folder README: `boundary/`
to put a hook in front of headless agents, `headless-runner/` for a daily
`claude -p` job (`DRYRUN=1` first), `spotter/` for a ranked digest,
`dispatcher/` to keep a live agent answering. Each one is a copy-and-adapt
starting point, not a package you install.

## Limitations

- **Patterns, not a framework.** There is no installer and no versioned API.
  You copy a folder and change it. Fixes here won't reach your copy.
- **Built on one Mac.** The scripts assume macOS, bash 3.2, and launchd. They
  should port to Linux with cron, but that isn't tested.
- **Claude Code specific in places.** The boundary hook speaks Claude Code's
  PreToolUse format, and `capacity.sh` reads Claude usage through ccusage.
- **Known holes, stated in the folder READMEs.** The approver identity is
  asserted, not signed. The grounding gate lets small integers (10 or less)
  through by default. The spotter only uses free public sources.
- **No support promise.** Issues are welcome. Answers are best effort.

## Privacy and data

Nothing here phones home, and there is no telemetry. The tests use temp
directories and fakes, need no network, and never call a real model.

When you run the patterns for real:

- **boundary** keeps its inbox, grants, and audit log in a local SQLite file
  you choose. Audit rows are redacted before they're written.
- **headless-runner** sends the facts file and prompt to your model provider
  through `claude -p`, and the finished message to whatever `SEND_CMD` you set.
- **spotter** fetches public sources (Hacker News, GitHub, RSS) and keeps
  seen-state and source-trust files locally.
- **dispatcher**'s watchdog reads your local Messages database, read-only, and
  needs Full Disk Access to do it. That is a powerful grant. Give it to the
  one process that runs the watchdog, and nothing else. Only the alert you
  configure leaves the machine.

## License

MIT. See [LICENSE](LICENSE).

---
<sub>Built with Claude. If it saved you time, you can help cover the tokens (see [Sponsor](https://github.com/sponsors/laurencewong)).</sub>
