[简体中文](./why-neovim.zh-CN.md) · [Back to Home](./README.md)

# Why Neovim

> When a tool is reduced to nostalgia — something people remember with fondness and a touch of romance — it usually means its era is over. We romanticize things once they've fully become the past.

For a long time, that was exactly how I looked at the terminal and Vim.

Like film cameras, vinyl records, or the blinking green cursor in an old hacker movie: admirable, restrained, carrying the quiet dignity of computing's early pioneers — yet seemingly little more than geek sentimentality in a world of modern IDEs, gleaming UI panels, autocomplete popups, and one-click refactoring wizards.

Then the AI era actually hit, and I realized I had read the room completely backward.

The oldest artifacts in computing weren't swept away. They woke up first — and with more vitality than any graphical shell built in the last twenty years.

---

## 1. Heavy IDEs Are Losing Their Reason to Exist

Traditional IDEs grew heavy for a very specific architectural assumption: they were engineered around a **human-first coding loop built around hand-writing every line**.

Gigabytes of RAM, always-on whole-project indexers, autocomplete engines, visual refactoring wizards, integrated debuggers, and build tooling were all welded into one giant graphical runtime so a human hand could write, navigate, and steer every line inside a single cathedral.

In the age of vibe coding and agentic engineering, the bottleneck has quietly moved.

When coding Agents write most of the boilerplate and first drafts, a developer's real leverage is no longer typing speed. It is:

- **Defining boundaries and specifications** (what should be built, and what must not be)
- **Reading unfamiliar code and tracing call chains rapidly**
- **Reviewing diffs and catching subtle regressions**
- **Running tests, reproducing failures, and verifying trust**

Keeping a multi-gigabyte Electron or JVM cathedral running all day just to read, review, and steer feels like wheeling a printing press onto your desk so you can proofread a contract.

And what about the classic defense of heavy IDEs — LSP, AST, static analysis? Those were never the exclusive property of monolithic IDEs. LSP is an open protocol backed by standalone language servers; Tree-sitter and AST tools are lightweight libraries and CLIs. Increasingly, **those underlying capabilities are wired up on demand — invoked by Agents through commands, clients, or Skills, and consumed read-only by a lightweight editor**. You no longer need a bloated IDE shell just to host them.

---

## 2. Living Inside the Terminal

Looking at my own workflow today, nearly everything has migrated back into the terminal.

Architecture discussions and implementation happen in CLI Agents inside the terminal. Reading code, jumping definitions, and reviewing side-by-side diffs happen in Neovim inside the terminal. `git`, `rg`, test suites, logs, and remote server debugging all flow through the exact same text-native space.

What emerges is a rare kind of **continuity of thought**.

No constant `Alt-Tab` whiplash between a chat app, a browser, a desktop IDE, and a shell. Everything speaks plain text; everything streams cleanly; every tool composes without asking permission from a vendor.

Once you truly live inside the terminal, anything that tries to drag you out into a heavy graphical wrapper feels immediately abrasive. You stop wanting a grand control plane. You want a **fast, quiet, keyboard-native canvas**.

---

## 3. Why Neovim, Specifically

If the goal were only to put a few CLI Agents side by side in a terminal, `tmux` would be enough. Yet engineering doesn't stop at watching Agent output — you still have to read unfamiliar code deeply, audit real diffs, and step in by hand with surgical precision. When you need a canvas where **code editing itself remains a first-class citizen**, every road still leads back to **Neovim**:

- **A world-class code reading and editing environment first**: decades of modal editing, Vim motions, and text objects turn reading, jumping, selecting, and surgical edits into muscle memory. `Buffers`, `Windows`, `Quickfix`, Git diffs, Tree-sitter syntax awareness, and read-only LSP navigation fuse into one seamless loop — so when an Agent writes 90% of a change, you can trace call chains, dissect the diff, hand off exact selections, or fix the last 10% yourself without ever leaving the same surface.
- **Terminal-native, not terminal-bolted**: a Neovim terminal buffer isn't a cramped drawer — it is a first-class buffer. Standard CLI Agents live directly beside your source files, side-by-side Git diffs, and Quickfix list under one unified window and keymap model, backed by Neovim 0.13+'s filewatcher-driven `autoread` and built-in RPC.
- **Featherweight yet endlessly composable**: millisecond cold starts, minimal footprint, and you can open ten projects without your machine breaking a sweat — paired with Neovim 0.13+'s Lua runtime, built-in Tree-sitter integration, and native LSP APIs. Restrained out of the box, yet capable of growing into any engineering workbench you actually need.
- **True cross-platform permanence**: Windows, macOS, Linux, or an SSH session into a headless machine at 2 AM — the same muscle memory, the same plain-text config, feeling instantly at home everywhere.

---

## Closing Thought

Software history has a quiet irony: the louder a new wave gets, the more reliably it pushes bedrock abstractions back to center stage.

Plain text, pipes, terminals, and modal editing didn't come back because engineers suddenly turned sentimental. They came back because **LLMs are native citizens of plain text and symbols**.

The oldest tools were never obsolete. They simply waited patiently until a partner arrived that finally spoke their native language.
