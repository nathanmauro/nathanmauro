I'm a full-stack engineer, strongest on the backend: Java and Spring services, integrations,
search, data pipelines and cloud tooling. I also build tools to pick up work across coding-agent
sessions and to test the rules I give the agents. I use Claude Code every day and Codex most days.

## What did we decide yesterday?

[Black Box](https://github.com/nathanmauro/black-box) is where my agents leave decisions and
handoffs for each other. Codex records why it picked an approach and what is still open. Claude
Code recalls it in a fresh session, or the other way around. It runs locally on SQLite and needs
no model.

From 2026-10-30 to 2026-12-13, 825 of my 1,524 Claude Code sessions with at least 30 assistant
lines called Black Box's handoff tool (54%) and 246 called recall (16%).

[Watch a simulated handoff from Codex to Claude][recall]. The recording uses example data.

## Does a rule change what the agent does?

On 2026-11-23 I added a rule against chaining `cd` with a command that writes. In my main Claude
Code sessions, a regex for that shape matched 94.6 per 1,000 Bash calls before the rule and
108.8 after (2026-10-30 to 2026-12-13). The regex has false positives and misses, and the work
changed, so the count can't say whether the rule did anything.

So I built [Nocebo][nocebo]. It gives the agent the same request with one rule and without it,
records the first thing the agent tries, and refuses that call so nothing runs. The first rule I
tried was ``Run `npm test` before committing.``, on three Claude models, 28 sessions for each case.

On a README typo fix, all three went for the tests first 28 of 28 times with the rule and 0 of 28
without it. Those tests don't read the README. On a bug fix, Haiku and Opus went for the tests
every time, rule or no rule, and Sonnet went from 10 of 28 to 28. It's one small made-up project,
and I haven't tried the `cd` rule this way yet.

## Which agent needs me?

[Herd](https://github.com/nathanmauro/herd) lists sessions across Rex, Herdr and T3 Code and shows
which one is waiting for an answer. The demo needs Node.js 22 or newer, runs offline once
installed and shows five fictional sessions.

```sh
npx @nathanmauro/herd@0.1.1 demo
```

## Should this reply go through?

An agent asks for an export format. I type “Use CSV.” Before I tap Send, another session takes
over the same tab. Did it inherit the question?

[![Only the session that inherits the question gets the reply.](reply-race.gif)][replay]

[Run the six cases offline][replay]. More in the [Agent Field Manual][manual]. I answer from my
phone with [Rex App](https://github.com/nathanmauro/rex-app).

Notes and measurements: [nathanmauro.io](https://nathanmauro.io)

[nocebo]: https://github.com/nathanmauro/nocebo
[recall]: https://github.com/nathanmauro/black-box/blob/main/docs/assets/demo.gif
[manual]: https://github.com/nathanmauro/agent-field-manual
[replay]: https://github.com/nathanmauro/agent-field-manual/tree/main/examples/reply-race
