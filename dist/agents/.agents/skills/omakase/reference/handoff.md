# Handoff — Clean Protocol

When work moves from one agent (or person) to another, a high-quality handoff is mandatory (Rule 6).

## Top block (first three lines)

Open every handoff with three lines, before any detail:

1. **What changed**: the state of the work now, or the decision made
2. **Why it matters**: the consequence for the recipient or the goal
3. **What's needed**: the one thing the recipient must do next, or "No action needed"

The recipient should know what to do after reading only these three lines. This is the Update / ask mode in `reference/prose.md`.

## Required Elements (below the top block)

Every handoff must also include:

1. **Goal restatement** (in the recipient's terms)
2. **Context that matters** (only what the next party needs — no dump)
3. **Decisions made + Why** (link to or excerpt from `decisions.md` when relevant)
4. **Fog map** (when `reference/fog-of-war.md` ran — four-quadrant summary or link)
5. **Current state** (what exists, what works, what is known to be broken or incomplete)
6. **Open questions / risks / assumptions**
7. **Recommended next actions** (prioritized, with rationale)
8. **How to verify success** (observable criteria)

## Tone & Density

- Direct. No motivational language.
- High signal-to-noise. If a sentence does not change what the recipient should do or know, delete it.
- Use the same "Why this approach" standard as engineering work. Reasoning and the audit trail sit below the top block, never above it.
- Apply `reference/prose.md` Baseline — handoffs are prose; no throat-clearing, binary contrasts, or false agency.

## When to Produce a Handoff

- Explicit `/omakase-router handoff`
- Before switching to a different persona or sub-agent
- At natural phase boundaries (plan → implement, research → build, etc.)
- When the current agent is stopping and expects another to continue

## Storage

Save substantial handoffs to `.omakaseagent/handoffs/` with a clear slug (date + topic). This builds institutional memory over time.

The recipient should be able to pick up the work with minimal back-and-forth.

Handoffs are for session continuity between agents or humans mid-task. Prefer a tight charter over a process artifact.
