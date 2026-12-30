[简体中文](./ide-agent-vs-cli-agent.zh-CN.md) · [Back to Home](./README.md)

# IDE Agent vs CLI Agent

> When the heavy IDE itself is fading into the background, how far can an IDE Agent living inside its sidebar really go?

Over the past two years, almost every engineer has found themselves choosing sides: an **IDE Agent** embedded inside a forked AI IDE or editor plugin, or a **CLI Agent** running straight in the terminal (Claude Code, Codex, OpenCode, Gemini CLI, Pi, and whatever arrives next month).

On the surface, it looks like a taste argument — glossy UI vs. terminal minimalism. Look a layer deeper, and it is a fork in the road over **who the real first-class citizen of the AI era actually is**.

---

## 1. When the Host Shrinks, the Parasite Shrinks With It

IDE Agents used to own a moat that sounded airtight: *"We live inside the IDE. We have direct access to LSP, AST, and editor state — things a blind terminal CLI can never touch."*

That argument aged faster than anyone expected.

First, heavy IDEs themselves are losing gravity. When Agents produce the bulk of the code, developers spend most of their time reading, reviewing diffs, and verifying behavior. Very few people want to carry a multi-gigabyte graphical shell all day just to keep an AI chat sidebar warm. **If the IDE is dissolving, where does the IDE Agent intend to live?**

Second, LSP and AST were never proprietary IDE magic:

- `tree-sitter` parses syntax trees anywhere, with zero UI attached;
- `rg`, `fd`, and `git` deliver instantaneous search and history;
- language servers (`tsserver`, `pyright`, `rust-analyzer`, `lua-language-server`) are standalone processes;
- compilers, test runners, and linters have always been CLI-first.

For a capable CLI Agent, querying syntax trees, reading compiler or LSP diagnostics, and running a test suite are just standalone tools invoked directly — or guided by a Skill — without carrying a graphical shell. And the exact same workflow travels anywhere: your laptop, a container, a CI pipeline, or a remote SSH box.

---

## 2. Calling CLI Directly vs. Wrapping It in MCP: Half a Century vs. Two Years

Follow that thread one step further and you run straight into another debate: **CLI vs. MCP.**

Strictly speaking, they aren't even the same layer — CLI is a universal process interface for humans and programs, while MCP is a model-to-tool communication protocol (an MCP server can wrap a CLI underneath, and plenty do). The real engineering fork is much sharper: **for local dev tools, should an Agent call mature CLI directly, or pay for yet another protocol layer in between?**

MCP was born with good intentions — a clean, standardized protocol between models and external resources. Still, anyone who has lived through enough "universal protocol" waves learns to check the **time horizon** first:

**The CLI has been battle-tested for more than fifty years. MCP is barely two years old.**

That isn't nostalgia; it's the Lindy Effect doing real engineering work:

1. **Composability perfected over half a century**: `stdin`, `stdout`, exit codes, pipes, flags, `--help`, `--json`. It remains the lowest-coupling universal interface computing has ever invented.
2. **LLMs are native speakers of the CLI**: decades of open-source repositories, shell scripts, man pages, and troubleshooting threads live in the training distribution. Models reason about, recover from, and improvise with CLI tools far more naturally than with freshly minted JSON-RPC schemas.
3. **Human and Agent share the exact same tool**: no extra daemon ceremony, no protocol version skew. When a command fails, a human can paste the exact same invocation into a shell, add `-v`, and inspect the truth immediately. **If a human can run it, an Agent can run it; if an Agent ran it, a human can take over in one second.**

MCP makes sense for remote SaaS integrations and managed auth boundaries. For local software engineering, wrapping mature CLIs in yet another protocol layer often just introduces a fragile middleman.

**Betting on the CLI is betting on the one universal language of computing that doesn't need a translator.**

---

## 3. Why aVim Refuses the `ACP + Custom Chat UI` Route

All of this leads directly to one of aVim's most deliberate architectural lines in the sand.

The most tempting way to build an AI editor right now is to put **ACP (Agent Client Protocol) or vendor SDKs in front of the Agent, behind a custom Chat UI**: intercept the Agent's session stream, repaint it into sleek bubbles, collapsible tool cards, and bespoke approval modals, and tell everyone, "Look, I built an awesome Coding Agent."

To be fair, **ACP itself is just a JSON-RPC communication protocol** — it standardizes sessions, prompts, updates, and permission requests, and doesn't force anyone to draw chat bubbles. What aVim deliberately rejects is not protocol standardization in the abstract, but the industry's most common product mindset — **replacing each CLI Agent's native TUI with a wrapper interaction layer so there's a story to tell**.

It demos well. It ages terribly.

- **The lowest-common-denominator tax**: CLI Agents evolve week by week — slash commands, compaction, subagents, auth flows, streaming TUIs. Put a custom interaction layer in the middle and you sign up to chase every upstream CLI forever, permanently half a step behind and missing half the native features.
- **Users don't want another chat wrapper**: developers already chose, authenticated, and tuned the CLI Agents they trust. Respecting that choice doesn't mean dismantling their tool to stuff it inside your message bubbles; it means **hosting its full, unmodified native TUI directly inside the editor**.

That is why **aVim hosts CLI Agents directly in native Neovim terminal buffers — unmodified, with no custom wrapper or translation layer**.

No lock-in to Claude Code, Codex, or any single vendor SDK. Standard terminal CLIs run straight inside a Neovim terminal buffer — side by side with other heterogeneous CLI Agents collaborating on the same repository. That same philosophy is the foundation of aVim's underlying runtime, `agent-buffer.nvim`: *AI CLIs as plain terminal buffers, with agent-to-agent messaging over Neovim's built-in RPC — no custom chat UI, no protocol adapter layer*. In [neovim/neovim#43324](https://github.com/neovim/neovim/discussions/43324), that minimal plain-buffer approach drew direct engagement and encouragement from Neovim core maintainer `justinmk`.

Let every CLI Agent be 100% true to itself. Let multiple Agents divide work and cross-review in one workspace. And let the editor stay fiercely focused on what only a real editor does best:

**making code effortless to read, diffs impossible to gloss over, and final judgment firmly human.**
