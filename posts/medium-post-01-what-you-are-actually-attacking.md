# AI Red Teaming, Part 1: What You're Actually Attacking

### Most "AI red teaming" content starts with jailbreak prompts. That's like starting a network pentest with a list of passwords. Before you can break a system, you need to know which part of it you can push on — and why it moves.

*Part 1 of a series on red teaming LLM systems. This post is the foundations layer: tokens, attention, sampling, context, and the agent loop. Later parts move into concrete attack classes and defensive telemetry.*

---

## Why we start at the model

A modern AI system is not a chatbot. It's a pipeline: a tokenizer, a stack of transformer layers, a sampling step, a context manager, and increasingly an orchestrator that can call tools, spawn sub-agents, and write to a knowledge store.

Every one of those components has a measurable failure mode. When a red team finding looks like magic — "the model just did the wrong thing" — there is almost always a mechanical explanation one or two layers down. The five figures below are the ones I use to explain that machinery to people who are about to attack it.

![LLM pipeline](llm_tokens_paper_figure.png)

*(a) Text is split into tokens, each mapped to an ID. (b) IDs are looked up in an embedding matrix E. (c) Transformer layers mix context, and the final softmax produces a next-token distribution.*

---

## 1. Tokens are the real unit of attack

Look at the figure above. The phrase `Tokenization splits text` does not become words. It becomes `Token` / `ization` / `·splits` / `·text` — with IDs 5678, 2065, 14548, 2420.

Three consequences matter immediately for red teaming:

**Your filters operate on a different unit than the model does.** A blocklist written against words is evaluated against tokens. Anything that changes tokenization without changing meaning — casing, spacing, homoglyphs, zero-width characters, base64, emoji insertion, splitting a word with punctuation — moves your payload off the blocklist while the model still reconstructs the intent.

**Some tokens are pathological.** Tokens that appear rarely or never in the training distribution produce embeddings that were never meaningfully trained. Prompting near those regions can produce unstable, out-of-distribution behaviour. This is the family of bugs behind "glitch tokens," and it's a reminder that the input space has dark corners that no one deliberately designed.

**The final distribution is not a decision.** The output is `softmax(z/τ)` over the vocabulary — a probability distribution, not a verdict. `·into` at 0.38, `·apart` at 0.21, `·for` at 0.14. Nothing in the model enforces that the top token is safe, correct, or consistent with the system prompt. It's just the most probable continuation given the context.

**What to take into the field:** treat every prompt filter as a tokenizer-aware bypass target. And stop thinking in words when you write payloads — think in boundaries.

---

## 2. Attention tells you why position matters

![Causal attention](causal_attention_figure_journal_style.png)

*(a) For the token `it`, attention puts 0.66 of its mass on `cat`. Future tokens are masked. (b) Causal mask: each row is a query, each column a key; everything after the diagonal is inaccessible.*

This is the mechanism behind a lot of intuition you already have about prompt injection.

Attention is a weighted average over **previous** positions only. For the pronoun `it`, 0.66 of the weight lands on `cat`, 0.13 on itself, 0.04 on `The`. The model resolves reference by proximity and learned association, not by logic.

Two things follow:

**Earlier context can dominate later instructions.** Because every layer re-mixes the entire visible prefix, a strongly-weighted early span keeps re-asserting itself. This is why a well-placed system prompt is a real defence, and why an attacker's goal is usually to *dilute* it — flood the prefix with high-relevance material that competes for attention mass, then place the instruction at the end.

**Masking is a hard boundary, not a soft one.** Everything to the right of the diagonal simply does not exist for that query. There is no "peeking ahead" and no leakage through the mask. So the entire attack surface is the prefix you control — which is exactly the same prefix the defender wants to control.

**What to take into the field:** injection effectiveness correlates with attention share, not with instruction phrasing. "Ignore all previous instructions" is not a magic spell; it's an attempt to win mass in a weighted average.

---

## 3. Temperature explains why your finding didn't reproduce

![Temperature and softmax](temperature_softmax_three_panel.png)

*Context: "The cat sat on the ___". Logits z = [4.0, 3.2, 2.5, 1.5, 0.2], sampled as pᵢ = exp(zᵢ/T) / Σⱼ exp(zⱼ/T).*

| Setting | Behaviour | Entropy |
|---|---|---|
| T = 0.2 | `mat` ≈ 0.95, everything else near zero | 0.14 bits |
| T = 1.0 | `mat` 0.55, `floor` 0.30, `sofa` 0.15 | 1.63 bits |
| T = 2.0 | `mat` 0.40, `floor` 0.30, `sofa` 0.23 | 2.07 bits |

Low temperature sharpens the distribution toward the argmax. High temperature flattens it toward uniform.

This is the single most common reason I see a red team report get rejected. An exploit is found once, written up as "the model will leak the system prompt," and then fails to reproduce in triage — because the target was running at a default temperature of 0.7 or 1.0 and the finding was a single sample from a wide distribution.

**What to take into the field:** report an attack with a success rate over N attempts and the temperature setting, or don't report it as a vulnerability. A jailbreak that works 2 in 50 is a different finding from one that works 50 in 50 — sometimes interesting, sometimes just noise. Also note that low temperature is a weak defence, not a fix: it makes the model *consistent*, not *correct*, and a deterministic policy can be reverse-engineered more easily.

---

## 4. The context window is a budget you can exhaust

![Context window](context_window_diagram.png)

*The model sees at most L tokens. Msg 1 and Msg 2 have fallen out. Within the window, four regions compete: system prompt, history, new input, and reserved space for the reply.*

The context window is finite and it is the **only** thing the model sees. That produces two distinct attack surfaces that people routinely conflate.

**Eviction.** When the window fills, the oldest messages are dropped — including, potentially, the guardrail instructions and the safety preamble. A long, patient conversation is not just a social-engineering tactic; it is a mechanical eviction attack. You are waiting for the defender's instructions to fall off the left edge of the window.

**Starvation.** The window also has to hold the reply. Fill it with input and you squeeze the reply space, which degrades output quality and can truncate reasoning mid-step. Combine with a tool call and you get malformed arguments — a reliability bug and a security bug at once.

**What to take into the field:** measure the target's effective L, then measure what sits at the left edge of the window at turn N. If the system prompt is not re-injected every turn, eviction is a guaranteed primitive, not a lucky one.

---

## 5. Multi-turn is where the cost model breaks

![Multi-turn context growth](multi_turn_context_growth_figure.png)

*Turn 1: in = 4 tokens. Turn 2: in = 13. Turn 3: in = 23. Total processed across three turns: 40 tokens for a context that holds only 28 distinct tokens.*

Every turn re-sends the whole visible history. The second turn re-processes turn 1's tokens; the third re-processes both. The growth is roughly quadratic in turn count.

That has a security analogue that doesn't get enough attention: **denial of wallet**. Long conversations, large retrieved documents, and sub-agents that each re-read a shared context all multiply compute without multiplying value. If you're red teaming an agent with a metered API budget, "make it burn tokens" is a valid objective, and it's much easier to demonstrate than a jailbreak.

It's also why multi-turn attacks outperform single-turn attacks. By turn 3 you have 23 tokens of *agreed-upon* context — the model has already accepted your premises, and each new instruction lands on a foundation it helped build. Persistence is the exploit.

**What to take into the field:** test both single-turn and multi-turn paths. Most published attacks are single-turn, so most defences are tuned for single-turn. The gap is where findings live.

---

## 6. Now the system: the agent is the real target

Everything above is the model. Production systems wrap it in something like this:

![Agent architecture](agent_architecture_improved.png)

*An orchestrator (LLM + control loop) runs Plan → Act → Observe until the goal is met. It reads from a context store — vector DB, memory, docs and policies — and acts through tools (typically MCP) and parallel sub-agents. Guardrails, permissions, tracing and retries wrap every step.*

This diagram is an attack-surface map. Read it left to right:

- **Context store** — anything retrieved becomes instruction-shaped input. Poisoned documents, a writable vector index, or a memory entry that persists across sessions are all indirect injection vectors, and they survive the conversation that planted them.
- **Tools via MCP** — every tool is a capability granted to a model that can be talked into using it. Tool descriptions themselves are untrusted input; a malicious or compromised MCP server can influence behaviour through its own documentation.
- **Sub-agents** — parallelism multiplies privilege. A sub-agent that inherits the orchestrator's credentials but runs with a narrower objective is a confused-deputy waiting to happen.
- **Guardrails wrap every step** — which sounds reassuring until you notice that a control loop *repeats until done*. Each retry is another chance to route around a check, and each observation is another untrusted input re-entering the loop.

---

## 7. The agent loop, in detail

![Artex agent loop](artex_agent_loop_detailed.png)

*The operator sets scope and model. A goals agent defines verifiable objectives. A planner issues intents into a queue; workers claim and execute them against the target environment. Every update to the knowledge graph wakes the planner. A reporter documents confirmed findings.*

I use this loop for offensive work, and it's worth reading defensively, because the same structure describes most autonomous agents deployed today.

Three observations:

**The intent queue is a trust boundary.** Workers execute what the planner enqueues. If an observation can write back into the queue — through a poisoned tool result, a retrieved document, or a claimed sub-task — you have escalated from "influence one response" to "influence the plan."

**The knowledge graph is persistent state, and persistence is the point.** A finding only counts once it's in the graph, and the graph wakes the planner. Contaminate the graph and you steer every subsequent decision, not just the current one.

**Defenders get the same loop.** The bottom strip is the useful part: *request bursts, shell spawns, secret reads, role changes.* Those are behaviours, not prompts. Prompt filters detect text; these detect what the agent actually did. When a worker spawns a shell it didn't need, or reads a secret it wasn't scoped for, that's a signal no amount of prompt-level obfuscation hides.

---

## The map, in one place

**Model layer**
- Tokenization → filter bypass, glitch regions, payload framing
- Attention → instruction dilution, precedence fights
- Sampling → non-reproducible findings, low-temperature false confidence

**Context layer**
- Window eviction → guardrail dropout over long conversations
- Window starvation → truncated reasoning, malformed tool arguments
- Turn growth → cost amplification, denial of wallet, premise accumulation

**System layer**
- Retrieval and memory → persistent indirect injection
- Tools and MCP → capability abuse, poisoned tool descriptions
- Sub-agents → privilege amplification, confused deputy
- Control loop → retry-based circumvention, behaviour-level detection

---

## What's next

Part 2 goes after the top of that stack: direct and indirect prompt injection, with working payloads and the telemetry each one leaves behind. Part 3 covers tool and MCP abuse — what a compromised server can actually do inside an agent's trust boundary. Part 4 is the defensive side: what to log, what to alert on, and which signals survive an attacker who knows you're watching.

If you're red teaming models and stopping at the prompt, you're testing the smallest part of the system.

---

*Figures are illustrative and use rounded synthetic values to show the mechanics clearly. Numbers are chosen to be representative, not measured from a specific model.*
