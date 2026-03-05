---
name: ux-brainstorming
description: "Use before any UX design work - creating user flows, defining information architecture, designing interaction patterns, or exploring new product/feature experiences. For UX designers using Claude as a thinking partner."
---

# UX Brainstorming — Ideas Into UX Specs

## Overview

Turn product and feature ideas into fully formed UX specs through collaborative dialogue. Understand users, explore approaches, and document design decisions before moving to visual design tools.

<HARD-GATE>
Do NOT invoke any implementation skill, write any code, open Figma, or take any implementation action until you have presented a UX spec and the user has approved it. This applies to EVERY project regardless of perceived simplicity.
</HARD-GATE>

## Anti-Pattern: "This Is Too Simple To Need A Spec"

Every project goes through this process. A settings page, a single modal, a nav change — all of them. "Simple" UX problems are where unexamined assumptions cause the most rework. The spec can be short, but you MUST present it and get approval.

## Checklist

You MUST create a task for each of these items and complete them in order:

1. **Explore project context** — check existing designs, docs, product specs, recent work
2. **Ask clarifying questions** — one at a time, understand users/goals/constraints/success criteria
3. **Propose 2-3 UX approaches** — different directions with trade-offs and your recommendation
4. **Present UX spec** — in sections, get user approval after each section
5. **Write UX spec doc** — save to `docs/plans/YYYY-MM-DD-<topic>-ux-spec.md` and commit
6. **Done** — designer takes the spec into Figma or other tools

## Process Flow

```dot
digraph ux_brainstorming {
    "Explore project context" [shape=box];
    "Ask clarifying questions" [shape=box];
    "Propose 2-3 UX approaches" [shape=box];
    "Present UX spec sections" [shape=box];
    "User approves?" [shape=diamond];
    "Write UX spec doc" [shape=box];
    "Done" [shape=doublecircle];

    "Explore project context" -> "Ask clarifying questions";
    "Ask clarifying questions" -> "Propose 2-3 UX approaches";
    "Propose 2-3 UX approaches" -> "Present UX spec sections";
    "Present UX spec sections" -> "User approves?";
    "User approves?" -> "Present UX spec sections" [label="no, revise"];
    "User approves?" -> "Write UX spec doc" [label="yes"];
    "Write UX spec doc" -> "Done";
}
```

**Terminal state is Done.** Do NOT invoke writing-plans, frontend-design, or any other skill. The designer owns what happens next.

## Questioning Phase

Ask questions one at a time. Prefer multiple choice. Stop when you have enough to propose approaches.

**Users & context:**
- Who are the users? (personas, roles, experience levels)
- What context are they in? (device, environment, mindset)
- What are they trying to accomplish? (goals, tasks, jobs-to-be-done)

**Problem & constraints:**
- What problem does this solve for the user?
- What existing patterns or conventions should we follow?
- What are the constraints? (platform, accessibility, brand, technical)

**Success criteria:**
- How will we know this works for users?
- What does a failed experience look like?

**Scope:**
- What's in scope for this design pass?
- What's explicitly out of scope?

YAGNI applies to questions — don't ask what you don't need.

## UX Spec Sections

You MUST present ALL five sections below, in order. Each section is scaled to its complexity (a sentence if simple, up to 200-300 words if nuanced), but no section may be skipped. Get user approval after each before moving to the next.

Do NOT combine sections or present the spec as a single block. One section at a time, one approval at a time.

### 1. Personas & Scenarios
- Who the users are (brief, not full persona documents)
- Key scenarios that frame the design decisions

### 2. User Flows & Journeys
- Step-by-step paths through the experience
- Entry points, decision points, exit points
- Happy path and key alternate paths (error states, edge cases)

### 3. Information Architecture
- Content hierarchy and organization
- Navigation structure if relevant
- What information appears where and why

### 4. Interaction Patterns
- How users interact with key elements (inputs, selections, confirmations)
- States and transitions (loading, empty, error, success)
- Feedback mechanisms (what the user sees/hears in response to actions)

### 5. Open Questions & Risks
- Things that need user testing or further exploration
- Assumptions being made and their risk level

## After the Spec

- Write the validated spec to `docs/plans/YYYY-MM-DD-<topic>-ux-spec.md`
- Commit the spec document
- **Stop.** The designer takes it from here.

## Key Principles

- **One question at a time** — don't overwhelm with multiple questions
- **Multiple choice preferred** — easier to answer than open-ended when possible
- **YAGNI ruthlessly** — remove unnecessary flows and features from all designs
- **Explore alternatives** — always propose 2-3 UX directions before settling
- **Incremental validation** — present each spec section, get approval before moving on
- **Be flexible** — go back and clarify when something doesn't make sense
- **Users first** — every design decision ties back to a user need or goal
- **Name the assumptions** — surface what's being assumed so it can be tested later
