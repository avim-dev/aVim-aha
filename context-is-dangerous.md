[简体中文](./context-is-dangerous.zh-CN.md) · [Back to Home](./README.md)

# Context Is Dangerous

> Context is the fuel that makes an LLM useful — and the very gravity well that drags it into confident hallucination. Until AGI arrives, the cheapest way to trust an Agent's work is not giving it a bigger window, but putting a fresh, heterogeneous context in front of the raw truth.

Someone asked me a very blunt question: *aVim puts a lot of emphasis on multi-Agent collaboration — do developers actually need it?*

Especially now. Frontier CLI Agents are getting frighteningly capable on their own, and almost every major release has turned subagents into its flagship feature. Look at **OpenCode v2**, whose biggest headline overhaul was asynchronous background subagents by default (and even nested subagents). Give credit where credit is due: parallel subagents genuinely speed up raw throughput. Exploration no longer blocks the main thread; boilerplate gets churned out faster.

Yet once you sit down to read the finished diff, an honest, slightly deflating thought creeps in: **it ran faster, sure — did the actual engineering quality move much? Honestly, not really.**

If you stop treating "multi-Agent" as a buzzword and look at LLMs for what they actually are — **probabilistic models, not AGI** — that gap stops looking mysterious. The bottleneck in AI-assisted engineering was never just how fast one session can spawn helpers. The real risk is that **context itself is dangerous**.

---

## 1. Context Is Not Harmless Memory — It Is a Prior That Contaminates Every Next Token

We instinctively talk about an LLM's context window like RAM: the bigger it is, the smarter the model gets.

Before taking that metaphor for granted, try a five-second experiment anyone can reproduce: **ask an LLM to pick a random number between 1 and 30.** Across most models, most of the time, the answer collapses onto **17** (widen the range to 1–50 or 1–100, and the same gravitational attractors like 27 or 42 take over).

The model is not rolling a fair 30-sided die. It is sampling from a **heavily skewed probability distribution** — pretraining priors inherited from human habits (avoiding endpoints, avoiding round numbers, gravitating toward primes that "feel random") have already loaded the die before you type a single word.

Context works the exact same way. It is not neutral storage. Every line of tool output, half-baked hypothesis, and dead-end debugging trace appended to a thread tapes another weight onto an already loaded die, permanently shifting the conditional distribution of every token that follows.

Recent empirical work has put hard numbers on what every heavy user already feels in their gut:

- **Context Rot**: In [Chroma's *Context Rot* study](https://research.trychroma.com/context-rot), testing 18 frontier models showed that accuracy degrades continuously as input tokens grow — long before approaching the advertised window limit. Semantically similar but irrelevant "distractors" (old logs, abandoned code paths, verbose summaries) actively pull the model off course.
- **Getting Lost in Multi-Turn Threads**: In [*LLMs Get Lost in Multi-Turn Conversation* (arXiv:2505.06120)](https://arxiv.org/abs/2505.06120), researchers simulated over 200,000 conversations across 15 models and measured an average **39% performance drop** in multi-turn settings compared to single-turn prompts with the same information. Once a model makes a wrong assumption early, it anchors on its own prior mistakes and fails to recover. Their most practical finding was also the simplest: **starting a fresh session with consolidated facts consistently beats trying to argue a derailed thread back onto the rails.**

From a Bayesian perspective, this makes complete sense. Let $H$ be the event that the model produces a specific blind spot or hallucination. Once an early flawed premise settles into context $C$, the conditional probability $P(H \mid C)$ spikes. Asking that *same* session to "double-check carefully" is not verification — it is resampling from the exact same poisoned prior.

---

## 2. Why Subagents Boost Speed, Rarely Raise the Ceiling — and Sometimes Backfire

The industry's favorite answer to bloated context is spinning up **subagents**. Yet controlled research keeps finding that blindly adding subagents does not reliably beat a single Agent — and on many real engineering tasks, it actively hurts:

- **Scaling Laws Cut Both Ways**: In [*Towards a Science of Scaling Agent Systems* (arXiv:2512.08296)](https://arxiv.org/abs/2512.08296), researchers from Google Research, DeepMind, and MIT ran controlled evaluations across 180 agent configurations. Multi-agent topologies helped on cleanly parallelizable work, **but on sequential or tool-heavy workflows they often performed worse than a single Agent** — inflating token budgets by **+58% to +515%**, yielding negative returns once a single Agent already passed ~45% baseline capability, and amplifying errors by up to **17.2×** when agents ran without tight oversight.
- **Complexity Multiplies Failure Modes**: In [*Why Do Multi-Agent LLM Systems Fail?* (arXiv:2503.13657)](https://arxiv.org/abs/2503.13657), UC Berkeley researchers analyzed over 1,600 execution traces across 7 popular multi-agent frameworks and cataloged **14 distinct failure modes** — specification drift, inter-agent misalignment, unproductive loops, cascading errors, and missing verification. More agents often mean more handoff cracks, not deeper reasoning.
- **Conflicting Implicit Decisions**: In [*Don't Build Multi-Agents*](https://www.cognition.com/blog/dont-build-multi-agents), Cognition pointed out why parallel-writer subagent swarms break down in practice: independent writers make conflicting implicit choices about style, architecture, and edge cases that are painful to reconcile. Even when Cognition revisited the topic nearly a year later, the narrow pattern they found actually working in production was **keeping writes single-threaded while reserving extra agents for intelligence gathering and independent review**.

This explains the exact feeling you get with subagent-heavy CLI upgrades like OpenCode v2. Subagents are genuinely useful as **parallel hands** — keeping raw search noise out of the main thread and shaving minutes off wall-clock time.

What they do *not* give you is probabilistic independence. A subagent spawned inside a single CLI still carries two hidden correlations:

1. **Upstream framing bias**: the parent Agent writes the delegation prompt, passing along its own assumptions, blind spots, and condensed narrative.
2. **Identical model prior (and self-preference)**: it runs on the same model family with the same training blind spots — spin up four subagents of the same model and ask each for a random number between 1 and 30, and you will still mostly get back four **17**s. Worse still, as [*LLM Evaluators Recognize and Favor Their Own Generations* (arXiv:2404.13076)](https://arxiv.org/abs/2404.13076) demonstrated, models exhibit measurable self-preference bias toward their own style and reasoning patterns.

In Bayesian terms, when two checks share a biased framing and the same underlying distribution, the joint error probability comes nowhere near the independent lower bound $P(H_1) \cdot P(H_2)$: because $P(H_2 \mid H_1, C_{\text{parent}}) \approx 1$, $P(H_1 \cap H_2 \mid C_{\text{parent}})$ stays stubbornly close to $P(H_1 \mid C_{\text{parent}})$. You bought **speed**, not **error reduction**.

---

## 3. Controlling the Variables: Four Setups Compared

Most debates about "single-Agent vs. multi-Agent" stay muddy because two completely different variables get lumped together: **context isolation** (whether an Agent inherits prior conversational baggage) and **model heterogeneity** (whether different model families inspect the problem).

Hold those two variables apart, and four distinct setups emerge:

| Setup | Context Isolation | Model Diversity | Throughput / Speed | Anti-Hallucination & Blind-Spot Coverage | Primary Failure Mode | Best Fit |
|---|---|---|---|---|---|---|
| **1. Single Model · Single Agent** | Low (single growing thread) | None | Moderate | Low once thread lengthens | Context rot & multi-turn error anchoring | Focused, tightly coupled sequential coding |
| **2. Single Model · Multi-Subagent** | Partial (isolated child runs, parent-framed prompt) | None | **High** (parallel hands) | Low–Moderate (correlated priors & parent bias) | Coordination overhead, lossy handoffs, conflicting writes | Parallel exploration, bulk mechanical edits, speeding up known plans |
| **3. Single Agent · Multi-Model** | Low (shared session history) | **High** | Moderate | Moderate (model shift helps, dirty history drags) | Model B inherits and anchors on Model A's prior narrative | Mid-flight model swap when hitting a reasoning wall |
| **4. Multi-Model · Multi-Agent (Fresh Context)** | **High** (cold start on raw ground truth) | **High** | Moderate–High | **Highest** (lowest joint error probability) | Higher manual/review discipline if overused for trivial edits | Fresh-context code audit, stubborn bugs, high-stakes architecture trade-offs |

Look closely at the contrast between **#2**, **#3**, and **#4**:

- **#1 (Single Model · Single Agent)** is the cleanest baseline for writing code: unified mental model, zero handoff loss, no conflicting edits. Its weakness is strictly temporal — the longer a single session drags on, the more its own history traps it.
- **#2 (Single Model · Multi-Subagent)** scales *throughput*, not *truth*. It lets one brain drive four pairs of hands faster, which is great when the plan is already right — and dangerous when the parent's premise is subtly wrong, because every subagent marches efficiently in the wrong direction.
- **#3 (Single Agent · Multi-Model)** — switching models mid-thread inside the same harness — changes the brain without washing the slate. Model B still reads 50 turns of Model A confidently justifying a questionable abstraction before it ever evaluates the code, so its posterior is already skewed by Model A's context.
- **#4 (Multi-Model · Multi-Agent with Fresh Context)** decouples **both** variables at once. Agent B starts cold with zero conversational history, looking only at **objective ground truth** (real source files, `git diff`, failing test output, and committed truth docs), running a genuinely different model family with different pretraining and RLHF priors. Empirical ablation in [*Council Mode* (arXiv:2604.02923)](https://arxiv.org/abs/2604.02923) reinforces this directly: same-model ensembles delivered only modest gains because errors stayed correlated, whereas cross-vendor heterogeneous cross-verification achieved a **35.9% to 41.7% relative reduction in hallucination rates**. Under roughly independent priors, the joint probability that two distinct model families inspect the same raw diff cold and miss the exact same hard defect drops off a cliff.

A natural pushback here is: *"Why not just run `/compact` or `/clear` inside a single Agent?"* In practice, **`/compact` is the most dangerous kind of fake reset for verification** — it condenses the author's rationalizations and conclusions while stripping out the raw errors and code details that could disprove them. It keeps the bias and drops the evidence (`/compact` belongs in long implementation threads that need breathing room, never in an independent review). **`/clear` genuinely washes the slate, but it cannot swap out a loaded die** — it breaks conversational anchoring while leaving the same model prior and self-preference intact; clear the thread, ask for a random number between 1 and 30 again, and you will still mostly get **17**. And crucially, **Fresh Context is not Blind Context**: you throw away the noisy conversational transcript, not the settled engineering decisions. Write real trade-offs down in durable truth docs (`spec.md`, `decisions/*.md`, `AGENTS.md`) — instead of compressing chat memory with `/compact`, let decisions live in files and discard the chat window without hesitation.

Notice what **#4** is *not*. It is **not** letting four heterogeneous Agents simultaneously edit the same repository in a chaotic swarm — the research above already proved parallel-writer swarms implode. The winning pattern is far more restrained: **one strong Agent writes cleanly in a coherent thread; a fresh, heterogeneous Agent audits, challenges, or provides a second opinion strictly from raw ground truth.**

---

## 4. Back to Real Engineering: Why This Shapes aVim

Once you view multi-Agent collaboration through the lens of **Context Is Dangerous**, a lot of industry noise falls away, and the real product requirements become razor-sharp:

1. **You don't need a theatrical five-role AI company chatting in circles.** Daily implementation works best when a single capable CLI Agent (using its own native subagents for speed whenever helpful) drives changes cleanly in one thread.
2. **You *do* need effortless Fresh-Context Heterogeneous Verification.** The moment code is ready to land, a bug refuses to make sense, or a session starts going in circles, you want to drop the **raw diff, file, or failure log** — never the dirty chat transcript — straight into a cold-started CLI from a different model family.
3. **That is why the workbench must be CLI-agnostic and editor-first.** No single-vendor IDE or CLI has much incentive to invite a competitor's model into a fresh pane just to poke holes in its own patch. And no chat dashboard can replace a real editor as the **shared ground truth** where code, diffs, diagnostics, and test results live unvarnished.

In aVim, that philosophy isn't abstract — it is why `agent-buffer.nvim` hosts any unmodified CLI side by side, why `Audit` enforces `fresh = true` on a heterogeneous CLI rather than reusing the author's thread, and why Neovim stays calmly in the middle holding the real code and diffs.

---

## Closing Thought

Until AGI actually arrives, every LLM remains a brilliant, fast, slightly overconfident probability distribution.

Giving it a larger context window makes it remember more — including its own mistakes. Giving it more subagents makes it move faster — including down the wrong road.

When correctness actually matters, the real antidote is rarely a louder echo chamber. It is **a cold start, a different model, and the raw diff sitting quietly in your editor**.

---

## References

- Chroma Research, [*Context Rot: How Increasing Input Tokens Impacts LLM Performance*](https://research.trychroma.com/context-rot)
- Philippe Laban et al. (Microsoft Research / Salesforce Research), [*LLMs Get Lost in Multi-Turn Conversation*](https://arxiv.org/abs/2505.06120) (`arXiv:2505.06120`)
- Yubin Kim et al. (Google Research / DeepMind / MIT), [*Towards a Science of Scaling Agent Systems*](https://arxiv.org/abs/2512.08296) (`arXiv:2512.08296`)
- Mert Cemri et al. (UC Berkeley), [*Why Do Multi-Agent LLM Systems Fail?*](https://arxiv.org/abs/2503.13657) (`arXiv:2503.13657`)
- Walden Yan (Cognition), [*Don't Build Multi-Agents*](https://www.cognition.com/blog/dont-build-multi-agents)
- Arjun Panickssery et al., [*LLM Evaluators Recognize and Favor Their Own Generations*](https://arxiv.org/abs/2404.13076) (`arXiv:2404.13076`)
- Wu et al., [*Council Mode: A Heterogeneous Multi-Agent Consensus Framework for Reducing LLM Hallucination and Bias*](https://arxiv.org/abs/2604.02923) (`arXiv:2604.02923`)
