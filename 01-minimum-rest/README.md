# 01 — Minimum rest between shifts

![results](results.png)

## The setup

- **Codebase:** a clean copy of a production Next.js app — 943 TypeScript files, 173 modules in
  `lib/`, no test framework. Three identical copies, one per agent. Nothing ran against production.
- **The task, identical for all three:** create `lib/riposo.ts`, a pure module that answers whether
  a new shift breaks the **legal minimum rest** (11 hours) against the shifts a guard already has.
  Fixed signature, no new dependencies, must pass `tsc --noEmit` under `strict`, and must respect
  the conventions already in the codebase (shifts crossing midnight, minutes-from-midnight, Italian
  identifiers).
- **The judge:** 15 cases written before the agents started and never shown to them — night shifts,
  rest exactly at the limit, overlaps, identical shifts, list in random order, custom minimum,
  a 24-hour shift.

## The result

| | Claude Code | Grok | Codex |
|---|---|---|---|
| Hidden tests passed | **15/15** | **15/15** | **15/15** |
| Time | ~5m 30s | 4m 36s | ~3m |
| Lines | 116 | 86 | 64 |
| Comment lines | 42 | 10 | 1 |
| Typecheck | clean | clean | clean |
| Files touched | only its own | only its own | only its own |

A toy benchmark stops here and reports a tie.

## Where they actually differ

**1. The rule already existed.** Buried in an actions file there was already an 11-hour rest check
with the two warning bands the UI uses. **Claude found it** and mirrored its logic and its wording,
including the phrase the office already uses for it. Grok and Codex rewrote it from scratch — two
duplicates that will drift from the real rule.

**2. The error messages.** Same case, two shifts back to back:

- Claude: *"Doppio turno consecutivo: solo 0 min di riposo dal turno di lun 05/10 09:00–17:00 (minimo 11h)."*
- Grok: *"Riposo insufficiente: 0 minuti tra i turni (minimo 660 minuti)."*
- Codex: *"Riposo insufficiente: 0 minuti; il minimo richiesto è 660 minuti."*

Only the first says **which** shift is the problem, and speaks in hours rather than in minutes.

**3. The contract.** The spec said: when there are no existing shifts, leave `minutiRiposo` absent.
Claude omits it. Grok and Codex return `null`, which is not the same thing to a caller.

## The friction, which is half of the real work

- **Grok** ran on the first try.
- **Codex** refused four times before working: two command-line flags that cannot be combined,
  a refusal to run outside a git repository, reading stdin in non-interactive mode (it just sat
  there), and a default model that needed a newer CLI than the one installed. It ran on the fifth
  attempt with the model named explicitly.
- **Claude Code**'s CLI had an expired login, so its run happened inside an already-open session
  with a clean context that had only read the task. **That is a difference in method and it is
  declared here** rather than buried.

## What it says

On a small, well-specified task the three are equivalent: they all pass. The difference is not the
code they write, it is **how much of the project they read before writing it**. In a real codebase,
the agent that finds the existing rule saves you a duplicate; the others hand you a debt you will
discover in six months, when the two rules disagree.
