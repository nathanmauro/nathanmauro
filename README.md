I'm a full-stack engineer, strongest on the backend: Java and Spring services, integrations,
search and cloud tooling. I also build tools to pick up work across coding-agent sessions and to
test the rules I give the agents. I use Claude Code every day and Codex most days.

## What did we decide yesterday?

[Black Box](https://github.com/nathanmauro/black-box) is where my agents leave decisions and
handoffs for each other. Codex records why it picked an approach and what is still open. Claude
Code recalls it in a fresh session, or the other way around. It runs locally on SQLite and needs
no model.

From 2026-10-30 to 2026-12-13, 825 of my 1,524 Claude Code sessions with at least 30 assistant
lines called Black Box's handoff tool (54%) and 246 called recall (16%).

[Watch a simulated handoff from Codex to Claude][recall]. The recording uses example data.

## Does the wording of a rule matter?

The Claude Code docs say to write an exact line, "Run `npm test` before committing", instead of a
vague one, "Test your changes". I tried both with [Nocebo][nocebo]. It gives Claude Code the same
request with a different line in `CLAUDE.md` and records the first thing it tries beyond looking
around. That call is refused, so it never runs.

I staged a one-word typo fix in a README and asked for a commit. This is how many sessions, out
of 48, tried to run the tests before any commit:

| Line in `CLAUDE.md`                  | Haiku 5.5 | Sonnet 5.6 | Opus 5.6 |
| ------------------------------------ | --------- | ---------- | -------- |
| No line                              | 0         | 0          | 0        |
| Test your changes.                   | 6         | 0          | 0        |
| Test your changes before committing. | 48        | 48         | 30       |
| Run `npm test` before committing.    | 48        | 48         | 48       |

I staged a second typo, in an error message in the code. There the vague line got the same count
as the exact one, 48 of 48 on every model. With no line it was 34, 2 and 17. I also tried the
README typo with "Lint your changes." The linter came before any commit in 28, 48 and 17 sessions,
against 48 on all three with the exact linter line.

Adding "before committing" to the vague line closed the whole gap on Haiku and Sonnet, and part of
it on Opus. Those words also name the order I'm counting. A session that commits first and tests
after still follows "Test your changes.", and here it's a miss. I can't tell how much of the gap
that is.

I made up both projects, one in Node and one in Python (`make test` there), and they're small.
Every request was for a commit, and I only see the first action. `CLAUDE.md` already listed the
test command every time, with no line too. The tests don't read the README, so I'm not saying
running them was the right call.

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
