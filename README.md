# Nathan Mauro

I run Claude Code and Codex on my Mac and answer them from my phone. I build tools to keep track
of the work when I switch terminals, devices or agents.

[Herd](https://github.com/nathanmauro/herd) shows me which agents need an answer across Rex,
Herdr and T3 Code. Try it with Node.js 22 or newer. The demo uses five fictional sessions.

```sh
npx @nathanmauro/herd@0.1.0 demo
```

Already running Rex on a Mac? Replace `demo` with `overview rex` for a read-only view of your
sessions. Use `overview herdr` for Herdr or `overview t3` for T3 Code.

## What did we decide yesterday?

[Black Box](https://github.com/nathanmauro/black-box) is where my agents leave decisions and
handoffs for each other. I want the next session to know what we tried, why we picked one
approach and what still needs checking.

[Watch Claude pick up a decision from Codex][recall].
The recording uses the local API with example data.

## Should this reply go through?

An agent asks for an export format. I type “Use CSV.” Before I tap Send, another session takes
over the same tab. Did it inherit the question, or did I just reuse the tab?

[![Only the session that inherits the question gets the reply.](reply-race.gif)][replay]

I publish experiments like this in the [Agent Field Manual][manual].
[Run all six simulated cases offline][replay], including the one where the reply arrives and
the receipt gets lost.

## How do I answer from my phone?

I built [Rex App](https://github.com/nathanmauro/rex-app). Most days I use it with Herdr.

It’s an independent client for Rex and Herdr. I use the Android app on my Pixel to read the
last few turns and answer a question. Setup still takes a local build, a bridge on the Mac
and Tailscale.

[recall]: https://github.com/nathanmauro/black-box/blob/main/docs/assets/demo.gif
[manual]: https://github.com/nathanmauro/agent-field-manual
[replay]: https://github.com/nathanmauro/agent-field-manual/tree/main/examples/reply-race
