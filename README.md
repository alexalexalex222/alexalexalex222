# Alex Burkhart

I build AI agent systems and use them to run my own businesses.

I run [FoldOps](https://www.foldops.com), a growth studio in North Georgia. I built and trained the AI system behind it, and it has produced nearly 1,000 custom websites, including drafts. I also built [FreezeBreeze](https://www.foldops.com/work/freezebreeze), a personal cooler brand. I sourced the product, built the store, ran the ads and managed around 1,500 affiliates. In 2024 it did 500+ orders and $16k a week.

By my own estimate, I have more than 30,000 hours in all of it. These are the tools I've made public.

## [Loop Factory](https://github.com/alexalexalex222/Loop-Factory-mcp-public)

**Finds out if the lines in your agent's rules do anything.**

Rules files fill up with lines like "IMPORTANT: YOU MUST write tests first." Loop Factory tests a line the way you'd test a medicine. Your own agent does the same small coding jobs without it, with it, and with a placebo sentence of the same length. A program checks the work. When the test is too small to know, it says so.

[![A finished Loop Factory test. The shouted rule got 13 of 21 jobs right, no rules got 13 and a placebo got 12, so the answer is: this test couldn't tell.](https://raw.githubusercontent.com/alexalexalex222/Loop-Factory-mcp-public/main/docs/result.png)](https://github.com/alexalexalex222/Loop-Factory-mcp-public)

The bigger half improves whole workflows. Agents write the changes, each one runs against the original on the same test cases, and whatever wins lands on my desk to approve or deny. In the July production run, the original workflow scored 0.62 for quality. Both rewrites got every test case right in all three rounds and used slightly fewer tokens. [Read the report](https://github.com/alexalexalex222/Loop-Factory-mcp-public/blob/main/submission/evidence/production-frontier-20260720/FINAL_PRODUCTION_REPORT.md).

It runs locally with zero dependencies, as an MCP server or from the command line. The two loops inside it have their own repos. [Strip Miner](https://github.com/alexalexalex222/strip-miner-loop) finds the workflows worth keeping, and [Loop-de-loop](https://github.com/alexalexalex222/loop-de-loop) hardens them.

## [Frontend Design Loop](https://github.com/alexalexalex222/frontend-design-loop-mcp)

**Makes a coding agent look at what it built.**

It opens the page in a real browser at phone and desktop sizes, clicks through what a visitor came to do and compares the new version with the old one. If the redesign isn't better, the original stays. It connects to your coding agent over MCP and runs on macOS, Linux and Windows.

## [Reasoning Swarm](https://github.com/alexalexalex222/reasoning-swarm)

**Makes Claude Code investigate before it edits.**

For the bug that survived the first fix. The agent has to separate what it checked from what it only assumed. If it's still stuck, it sends helpers who get the facts and not its theory, so they can't just agree with it. It installs with one command.

---

Want this kind of system working in your business? [Start at foldops.com](https://www.foldops.com).
