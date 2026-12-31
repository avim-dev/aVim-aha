[简体中文](./editor-among-bots.zh-CN.md) · [Back to Home](./README.md)

# Not a Bot in an IDE, but an Editor Among Bots

> We used to stuff one bot inside an IDE to help a human type. Now the center of gravity has flipped: the editor belongs in the middle of a team of Agents running in parallel.

Just last year, I was quietly thanking my luck for missing the civil engineering cutoff by a few points on the college entrance exam — spared from baking on a construction site watching crews pour concrete, and landing in computer science instead to ride the AI wave.

This year, it finally dawned on me that I never escaped becoming a site foreman after all. The only difference is that **the crew pouring concrete, drafting blueprints, running field surveys, and signing off on inspections are all Agents now**.

Jokes aside, that quiet shift in what the human actually does points to a very real architectural inversion in developer tools. For the past two years, the default mental model was **a bot inside an IDE** — tucking an AI assistant into a heavyweight IDE sidebar. Look at how work actually unfolds today, and the center of gravity has flipped to **an editor among bots**: a lean, sharp editor standing squarely in the middle of a team of collaborating Agents.

---

## 1. From Patching Lines to Orchestrating a Site

Early coding bots were fundamentally **cursor-centric patch engines**.

Their main job was completing the next line, rewriting a function, filling in a unit test, or adding and removing a handful of lines around a compiler error. At that granularity, living inside a monolithic IDE made complete sense: the IDE held the AST, live LSP diagnostics, open tabs, and cursor context right beside the bot. The human was still the bricklayer holding the trowel; the bot was simply an apprentice handing over bricks faster.

Today, Agents have long outgrown adding and deleting a few lines around your cursor.

A modern coding Agent takes ownership of an entire unit of work: understanding the specification and its boundaries, tracing call chains across dozens of files, proposing a plan, editing across modules, running builds and test suites, diagnosing stack traces, and iterating until it delivers a reviewable `git diff`. The atomic unit of work has moved from **a span of text near the cursor** to **an end-to-end engineering deliverable**.

Once the work leaves the cursor and spans planning, implementation, verification, and review, trapping the Agent inside an IDE sidebar feels backward — like trying to run an entire construction site from inside a drafting ruler.

---

## 2. Not One Omnipotent Assistant, but a Heterogeneous Crew

An even bigger shift has happened right beside it: **there is no longer just one bot on the job.**

No single model or single Agent is simultaneously the deepest planner, the fastest implementer, the cheapest researcher, and the most objective reviewer. Once real projects scale up, you naturally split the work across different models and different Agents:

- **Planning & architecture ("drafting blueprints")**: assign a model with strong reasoning and engineering taste to nail down specs, boundaries, and trade-offs first;
- **Execution & implementation ("pouring concrete")**: assign a fast, steady, tool-savvy CLI Agent to execute against the blueprint and push changes through cleanly;
- **Exploration & research ("field survey")**: send a wide-context, responsive Agent to map unfamiliar subsystems, verify docs, or synthesize context;
- **Independent review ("inspection & audit")**: deliberately bring in a **different model with a fresh, unbiased context** to inspect the real diff, run checks, and hunt for regressions — because you never let the crew that poured the concrete sign its own inspection sheet.

Without noticing the exact day it happened, the developer's role transformed: **the human became the foreman and project manager.**

Your highest leverage is no longer hand-typing boilerplate. It is defining blueprints and boundaries, assigning roles across specialized Agents, resolving ambiguity when Agents stall or disagree, and making the final call before anything ships.

Most IDE-embedded bots are still built on the old assumption of *one vendor, one chat drawer, one agent loop*. The moment you run Claude Code, Codex, Gemini CLI, and other model-backed Agents side by side, a heavy IDE trying to force everything into its own sidebar stops helping and starts getting in the way.

---

## 3. Why You Still Need an Editor Among Bots

At this point, a fair question comes up: if Agents can read files, run commands, and open PRs while humans act as project managers, why not just live inside a Kanban board, a chat dashboard, or a few `tmux` panes? Why keep an editor at the center at all?

Because **a competent foreman never signs off on structural work from a status summary alone** — you still walk the site, compare the work against the blueprints, and inspect the steel with your own eyes.

Software is no different. Agent control planes and task boards are great for dispatching prompts and watching progress bars, yet the instant a subtle regression appears, a boundary condition feels off, or two Agents disagree on architecture, every dashboard sends you straight back to a real editor. Trust in software is still earned on **real source code, real call chains, and real diffs**.

That is what **Not a Bot in an IDE, but an Editor Among Bots** actually means:

- **Then (Bot in an IDE)**: a massive IDE sat at the center of the universe, hosting a single bot in a side drawer to assist a human typing code line by line;
- **Now (Editor Among Bots)**: multiple heterogeneous CLI Agents operate as first-class peers — unmodified, each running the model and harness it does best — while **a lightweight, restrained, reading-and-review-first editor** (the exact reason aVim builds multi-CLI collaboration natively on Neovim) sits calmly in the middle as the shared ground-truth workbench. You trace code effortlessly, dissect side-by-side diffs, hand exact selections, diagnostics, or review notes straight to whichever Agent owns the next step, and fix the critical last 10% yourself whenever needed.

The editor no longer pretends to be an all-encompassing cathedral, nor shrinks into a shallow preview pane. It simply makes seeing the ground truth, coordinating handoffs, and verifying delivery effortless.

---

## Closing Thought

I used to think writing software and raising buildings belonged to completely different worlds.

Come full circle, and once scale and automation cross a threshold, every kind of engineering settles into the same bones: someone drafts the plans, someone pours the concrete, someone scouts the supplies, someone runs inspection — and right in the middle of the site stands someone who can read the blueprints, verify the rebar, and sign the acceptance sheet.

We no longer need a heavy IDE with a lone bot tucked into its sidebar to help us lay bricks one by one.

When the site is already staffed with specialized Agents, what you really need is a fast, sharp editor where code and diffs unfold on demand — standing quietly, firmly, right in the middle of them.
