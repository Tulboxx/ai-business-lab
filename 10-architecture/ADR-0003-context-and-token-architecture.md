# ADR-0003: Context and Token Architecture

**Date:** 2026-08-10
**Status:** Accepted
**Deciders:** Ryan Deemer (Founder), Chief Architect (ChatGPT), Lead Engineer (Claude Code)

---

## Context

As AI Business Lab grows, the cost and quality of AI sessions depends heavily on how context is structured. Sessions balloon in size as conversations accumulate. The same facts get re-derived repeatedly. Models spend tokens reasoning through things that could be looked up instantly. Sessions end and context evaporates.

The studio has been treating LLMs as the brain of every operation. That is the wrong architecture.

Three conversations (August 2026) surfaced a better model: AI-OS as the durable operating system, LLMs as stateless workers. This ADR encodes that model as organizational law.

---

## Decision

**AI-OS owns context. LLMs consume it.**

This means:

1. If an answer is deterministic, never ask an LLM.
2. Every LLM session receives exactly the context it needs -- nothing more.
3. AI-OS builds the context package before the session starts.
4. Every session produces a structured handoff artifact before it ends.
5. AI-OS decides which model runs each task, not Ryan.

The full decision has six layers, ordered by impact:

---

### Layer 1: Deterministic Before LLM (highest impact)

If something has one correct answer, AI-OS returns it instantly. No reasoning. No file reading. No tokens.

Examples of deterministic facts that must never route to an LLM:

- Business names, taglines, brand colors
- Schema field names, valid status values, API endpoints
- Approved SOP checklists and procedure steps
- Feature flags and configuration values
- Product IDs, pricing tiers, category lists

These live in AI-OS as structured data. They are served via local lookup, not LLM inference.

**Rule:** If removing the LLM from the answer path would produce the same answer, remove it.

---

### Layer 2: Durable Session Memory

AI-OS does not remember conversations. It remembers decisions.

What AI-OS stores:

| Type | Examples |
|------|---------|
| Decisions | Which approach was chosen and why |
| Architecture | Current schema, API contracts, file structure |
| Open TODOs | What is unfinished and who owns it |
| Assumptions | What we believe to be true and what will disprove it |
| Constraints | What cannot change and why |
| Approvals | What Ryan has explicitly authorized |

What AI-OS does not store:

- Conversation transcripts
- Intermediate reasoning steps
- Anything that expires when the session ends

This means a new Claude session reading the handoff document starts at full operational awareness -- not at zero.

---

### Layer 3: Session Lifecycle Architecture

Conversations are not sessions. Sessions are bounded work units.

**One task = one session.**

| Task Type | Session Boundary |
|-----------|-----------------|
| Research | Starts when question is defined. Ends when findings are committed. |
| Design | Starts with the problem statement. Ends with the ADR or design doc. |
| Planning | Starts with the goal. Ends with the task list in NEXT_ACTIONS.md. |
| Implementation | Starts with the spec. Ends when tests pass and handoff is written. |
| Review | Starts with the diff. Ends with the review artifact in 11-review/. |

When a session ends, it must produce:

1. **What changed** -- files touched, decisions made
2. **What is next** -- specific next action, not vague direction
3. **What was not done and why** -- explicit receipt of deferred work
4. **Assumptions in play** -- what would invalidate the work done

This is already the trail format in AGENTS.md. This ADR elevates it to an architectural principle.

---

### Layer 4: Context Injection

Before an LLM session starts, AI-OS assembles the context package. The model receives only what is required for the task.

Context injection rules:

- Include only files directly relevant to the current task
- Never include the full repository when a subset will do
- Stable facts (architecture, schema, constants) go first -- they benefit from prompt caching
- Variable state (current TODOs, recent decisions) goes last
- Estimated token count is logged with each context package

**Example context package for "Add recurring invoices to TULBOXX":**

```
[stable -- high cache value]
- Invoice module architecture
- Billing schema
- Existing recurring job patterns
- Relevant ADRs

[variable -- low cache value]
- Current open TODOs for billing
- Last decision made in this area
```

The model does not decide what to read. AI-OS decides what to inject.

---

### Layer 5: Local Knowledge Services (Mac Mini)

The Mac Mini runs a local knowledge service. This service is not an LLM. It is a fast lookup layer.

What it serves:

- Business facts (names, settings, configurations)
- Structured constants (status enums, valid values, feature flags)
- SOP checklists (step sequences that never change)
- Prompt templates (approved templates, not generated ones)
- Architecture metadata (current schema, API contracts)

How it works:

- Claude Code requests: "Get TULBOXX estimate statuses"
- Knowledge service returns: `["Draft","Sent","Viewed","Accepted","Expired"]`
- Cost: near zero. Latency: milliseconds.

This is not a vector database. It does not do semantic search. It is a dictionary. Speed and determinism are the design goals, not intelligence.

---

### Layer 6: Model Routing

AI-OS assigns models based on task type. Ryan does not choose models.

| Task Type | Model | Reasoning |
|-----------|-------|----------|
| Lookup / retrieval | Knowledge service (no LLM) | Deterministic |
| Summarize / extract | Haiku or equivalent fast model | High volume, low stakes |
| Write / draft | Sonnet or equivalent balanced model | Quality matters, not max reasoning |
| Architecture / design | Opus or equivalent reasoning model | Complex judgment required |
| Review / verify | Sonnet or Opus depending on stakes | Depends on what is being reviewed |

The routing logic lives in AI-OS. When Ryan says "Continue building TULBOXX," AI-OS classifies the task, selects the model, builds the context package, and starts the session.

**Current model pricing (August 2026):**

| Model | Input / MTok | Output / MTok | Context |
|-------|-------------|--------------|---------|
| Haiku 4.5 | $1 | $5 | 200k |
| Sonnet 4.6 | $3 | $15 | 1M |
| Opus 4.8 | $5 | $25 | 1M |

Cache reads are 0.1x input price on all models. Stable context blocks cached at the front of a session make repeated sessions dramatically cheaper.

**Prompt cache rules:**
- Minimum block: 1,024 tokens to be eligible for caching
- Cache TTL: 5 minutes (standard) -- keep sessions inside this window to stay warm
- Extended TTL: 1 hour (2x write cost) -- use for large stable blocks like full architecture context
- Invalidation: hierarchical. Changing tool definitions wipes the entire cache. Keep tools stable.
- Always put stable content (system prompt, architecture, schema) before variable content (current TODOs, recent decisions) -- variable content at the front destroys cache hit rate.

Ryan's job is to direct and approve -- not to manage model selection.

---

## Consequences

**What this enables:**

- Sessions start at full operational awareness because handoffs are structured
- Token costs drop because deterministic facts never hit LLMs
- Prompt cache stays warm because stable context is consistently at the front
- Model transitions are painless because context lives in AI-OS, not the model
- Ryan stops making micro-decisions about which model to use

**What this requires:**

- Every session must produce a handoff artifact before ending
- AI-OS must maintain a knowledge layer for deterministic facts per business
- Context packages must be assembled before sessions start, not during them
- Model routing rules must be maintained as task taxonomy grows

**What this rules out:**

- Carrying a conversation past its natural task boundary
- Asking an LLM to read 50 files to answer a question that has one correct answer
- Ryan manually managing prompt engineering, model selection, or context size
- Sessions that end without committing their outputs

---

## Implementation Plan

This ADR requires building things. The builds are sequenced by value, not complexity.

### Phase A: Session Handoff (build now -- zero infrastructure cost)

Extend the existing trail format in AGENTS.md to require:
- Structured handoff block at the end of every entry
- Context size estimate (rough token count for what was read)
- Next session primer (the first 3 things the next session should read)

This costs nothing to implement and immediately improves session startup quality.

### Phase B: Knowledge Service (Mac Mini -- first infrastructure build)

A local, file-backed knowledge service on the Mac Mini. Not a database. A structured YAML or JSON directory.

Structure:
```
knowledge/
  tulboxx/
    constants.yaml     -- status values, feature flags, config
    architecture.md    -- current schema, API contracts
    sops/              -- checklists and procedures
  throttled-up/
    constants.yaml
    architecture.md
  shared/
    brand.yaml         -- colors, fonts, taglines per brand
    models.yaml        -- current model IDs and routing rules
```

Served via a local MCP tool. Claude Code asks. Knowledge service answers. No tokens spent on reasoning.

### Phase C: Context Builder (Mac Mini -- after knowledge service)

A pre-session context assembly step. Given a task description, the context builder:

1. Classifies the task type
2. Identifies which knowledge files are relevant
3. Assembles an ordered context package (stable first, variable last)
4. Estimates token count
5. Logs the package to the session record

This prevents context bloat before it starts.

### Phase D: Model Router (Mac Mini -- after context builder)

A simple routing layer that maps task types to models. Ryan says what to do. AI-OS decides which model does it.

---

## Computer Architecture

This ADR implies a three-machine role split:

| Machine | Role | What it runs |
|---------|------|-------------|
| Mac Mini | Knowledge Server + Runtime | AI-OS, knowledge service, context builder, model router, background workers, LaunchAgents, private dashboard |
| Intel MacBook | Production Worker | Claude Code for heavy tasks handed off by AI-OS (content, code, batch processing) |
| M5 Pro | Operator Station | Interactive Claude Code sessions, OBS, approval interface, new session starts |

The Mac Mini is always on. It holds durable state. It does not do the reasoning -- it manages the reasoning.

**Adding tools to the Mac Mini:** Nothing gets added unless AI-OS plus Claude cannot reasonably do the job. The Mac Mini is not an experiment station.

---

## Engineering Rule

> Every token sent to an LLM must justify its existence.

If a question has one answer and that answer is already known, the LLM is not justified. If context can be summarized into a handoff document instead of a 600k-token conversation, the conversation is not justified. If a small model can do the job, the large model is not justified.

This rule does not reduce quality. It directs quality spending to the tasks that require it.

---

## Evidence

This ADR was sourced from:

- Three architectural discussions (August 2026) reviewing token optimization patterns in production AI systems
- The existing ADR-0001 principle: "Intelligence is replaceable. Organizational state is not."
- ADR-0002 principle: "Roles belong to the organization. AI models are the current implementation."
- The local MCP pattern from practitioners who found that fast, local, deterministic lookups outperform LLM reasoning for static facts
- Anthropic's verified prompt caching specs (August 2026):
  - Cache TTL: 5 minutes (standard) or 1 hour (extended, 2x write cost)
  - Cache reads cost 0.1x the base input price -- 90% savings vs. uncached
  - Cache writes cost 1.25x (5-min) or 2.0x (1-hour) -- pays back after 1-2 reads
  - Minimum cacheable block: 1,024 tokens for Haiku 4.5, Sonnet 4.6, Opus 4.8
  - Invalidation is hierarchical -- changing tool definitions wipes the full cache
  - Stable content (tools, system, architecture) must precede variable content to maximize cache hit rate
- Anthropic's warning about "context rot": accuracy degrades as context grows. More tokens does not mean better output.
- Anthropic's official guidance for multi-session agents: "design your state artifacts so that context recovery is fast when a new session starts" -- the repo-as-state pattern already follows this
- The /doctor command in Claude Code (v2.1.206+) audits CLAUDE.md bloat, unused context, and duplicated memory -- use it regularly. Anthropic removed 80%+ of Claude Code's own system prompt with no measured regression, confirming lean context outperforms large context.

**Review trigger:** If Phase B (knowledge service) is built and context packages do not measurably reduce session startup time or token spend, open a post-mortem. The evidence standard for revising this ADR is two operating sprints where structured handoffs created more overhead than they prevented.

---

## Related decisions

- ADR-0001: Repository as Organizational State
- ADR-0002: Roles Defined by Documents, Not Models
- Operating Principle 13: Build infrastructure only after a workflow has demonstrated repeatable value
