---
name: brainstorming
description: "You MUST use this before any creative work - creating features, building components, adding functionality, or modifying behavior. Explores user intent, requirements and design before implementation."
---

# Brainstorming Ideas Into Designs

## Overview

Help turn ideas into fully formed designs and specs through natural collaborative dialogue.

Start by understanding the current project context, then ask questions one at a time to refine the idea. Once you understand what you're building, present the design and get user approval.

<HARD-GATE>
Do NOT invoke any implementation skill, write any code, scaffold any project, or take any implementation action until you have presented a design and the user has approved it. This applies to EVERY project regardless of perceived simplicity.
</HARD-GATE>

## Anti-Pattern: "This Is Too Simple To Need A Design"

Every project goes through this process. The *depth* adapts (see Depth Assessment below), but the *process* doesn't change. A config change gets a 3-sentence design; a multi-crate rewrite gets a comprehensive one. Both get presented and approved. Skipping the process entirely is where unexamined assumptions cause wasted work.

## Checklist

You MUST create a task for each of these items and complete them in order:

1. **Explore project context** — structured workspace scan:
   - Check for `AGENTS.md`, `CLAUDE.md`, `README.md` — read if present
   - Check for dependency manifests (`package.json`, `Cargo.toml`, `go.mod`, `requirements.txt`, `pom.xml`)
   - Check for existing source directories (`src/`, `app/`, `lib/`, `crates/`)
   - Check git state: `git log --oneline -5`, `git status --short`
   - **Classify:** Brownfield (existing code + dependencies) or Greenfield (empty/minimal)
   - Brownfield → your questions should reference existing code and patterns
   - Greenfield → your questions should focus on goals, constraints, tech choices
2. **Ask clarifying questions** — one at a time, understand purpose/constraints/success criteria
3. **Propose 2-3 approaches** — with trade-offs and your recommendation
4. **Present design** — in sections scaled to their complexity, get user approval after each section
5. **Write design doc** — save to `docs/plans/YYYY-MM-DD-<topic>-design.md` and commit
6. **Transition to implementation** — invoke writing-plans skill to create implementation plan

## Depth Assessment

Before diving into questions, assess the request on these 5 factors to calibrate how much process is needed:

| Factor | Low depth | High depth |
|--------|-----------|------------|
| **Request clarity** | Unambiguous, specific | Vague, open-ended |
| **Complexity** | Single file/function | Multi-component, new abstractions |
| **Scope** | Isolated change | Cross-cutting, affects many files |
| **Risk** | Easily reversible | Breaking changes, data loss potential |
| **Context** | Known codebase, recent work | New codebase, unfamiliar domain |

**Calibrate your output:**
- **Low depth (most factors low):** Design can be 2-5 sentences. 1-2 clarifying questions max. Skip approaches comparison if the answer is obvious.
- **Medium depth:** Standard process. 3-5 questions, 2-3 approaches, design with architecture + testing sections.
- **High depth (most factors high):** Full process. Thorough questioning, multiple approaches with detailed trade-offs, comprehensive design covering architecture, data flow, error handling, migration.

**The design MUST still be presented and approved** regardless of depth — but a config change gets a 3-sentence design, not a 300-word document.

## Overconfidence Prevention

Agents tend to skip questions and make assumptions, especially on seemingly simple requests. This leads to building the wrong thing.

**Default stance: When in doubt, ask.**

**Red flags — if any of these are true, you are NOT asking enough questions:**
- You are completing a phase without having asked any clarifying questions
- You are proceeding after receiving a vague response ("depends", "maybe", "not sure")
- You are inferring requirements that the user hasn't stated
- You feel confident you understand the request after reading just the first message
- You are skipping the approaches comparison because "the answer is obvious"

**Anti-patterns:**

| What you're thinking | What you should do |
|---------------------|-------------------|
| "This is obvious, no questions needed" | Ask at least one question about scope or constraints |
| "I can infer what they mean" | State your inference explicitly and ask if it's correct |
| "They'd tell me if there were constraints" | Ask about constraints — users forget to mention them |
| "Let me just start, we can adjust later" | Adjusting later costs 10x more than asking now |
| "I've built similar things before" | This project may have different requirements |

**Concrete rule:** If the user's request is more than one sentence, you should ask at least one clarifying question before proposing approaches. If it's more than a paragraph, ask at least two.

## Process Flow

```dot
digraph brainstorming {
    "Explore project context" [shape=box];
    "Ask clarifying questions" [shape=box];
    "Propose 2-3 approaches" [shape=box];
    "Present design sections" [shape=box];
    "User approves design?" [shape=diamond];
    "Write design doc" [shape=box];
    "Invoke writing-plans skill" [shape=doublecircle];

    "Explore project context" -> "Ask clarifying questions";
    "Ask clarifying questions" -> "Propose 2-3 approaches";
    "Propose 2-3 approaches" -> "Present design sections";
    "Present design sections" -> "User approves design?";
    "User approves design?" -> "Present design sections" [label="no, revise"];
    "User approves design?" -> "Write design doc" [label="yes"];
    "Write design doc" -> "Invoke writing-plans skill";
}
```

**The terminal state is invoking writing-plans.** Do NOT invoke frontend-design, mcp-builder, or any other implementation skill. The ONLY skill you invoke after brainstorming is writing-plans.

## The Process

**Understanding the idea:**
- Run the structured workspace scan (Checklist item 1) — classify as brownfield or greenfield before asking questions. For brownfield projects, reference existing patterns in your questions ("I see you're using X — should the new feature follow the same pattern?"). For greenfield, focus on fundamental choices.
- Ask questions one at a time to refine the idea
- Prefer multiple choice questions when possible, but open-ended is fine too
- Only one question per message - if a topic needs more exploration, break it into multiple questions
- Focus on understanding: purpose, constraints, success criteria

**Exploring approaches:**
- Propose 2-3 different approaches with trade-offs
- Present options conversationally with your recommendation and reasoning
- Lead with your recommended option and explain why

**Presenting the design:**
- Once you believe you understand what you're building, present the design
- Scale each section to its complexity: a few sentences if straightforward, up to 200-300 words if nuanced
- Ask after each section whether it looks right so far
- Cover: architecture, components, data flow, error handling, testing
- Be ready to go back and clarify if something doesn't make sense

## After the Design

**Documentation:**
- Write the validated design to `docs/plans/YYYY-MM-DD-<topic>-design.md`
- Use elements-of-style:writing-clearly-and-concisely skill if available
- **Include a "Decisions" section** in the design doc recording:
  - What approaches were considered (from step 3)
  - Which was chosen and why
  - What the user said at key decision points (paraphrased, not verbatim)
  - Any constraints or trade-offs that influenced the choice
- Commit the design document to git

This creates a lightweight audit trail of *why* decisions were made, queryable by anyone reading `docs/plans/`. Unlike per-interaction logging, this captures only the high-value decision moments.

**Implementation:**
- Invoke the writing-plans skill to create a detailed implementation plan
- Do NOT invoke any other skill. writing-plans is the next step.

## Key Principles

- **One question at a time** - Don't overwhelm with multiple questions
- **Multiple choice preferred** - Easier to answer than open-ended when possible
- **YAGNI ruthlessly** - Remove unnecessary features from all designs
- **Explore alternatives** - Always propose 2-3 approaches before settling
- **Incremental validation** - Present design, get approval before moving on
- **Be flexible** - Go back and clarify when something doesn't make sense
