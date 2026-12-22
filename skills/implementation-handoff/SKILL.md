---
name: implementation-handoff
description: Write a self-contained Markdown handoff for an implementation agent or engineer from an initial idea, technical discussion, or existing plan. Use when asked to turn a proposal or conversation into a handover covering the underlying problem, design rationale, and initial implementation plan. Skip routine task plans, session summaries, and code implementation.
---

# Implementation handoff

Write one document that lets someone who missed the discussion understand why the work matters, evaluate the proposed solution and start the first useful increment. Deliver all three parts together on the first pass.

## Reconstruct the brief

Read the initial request, substantive proposals, follow-up questions and answers, corrections, and any supplied draft. Check relevant repository instructions and inspect the minimum code, docs and tests needed to ground claims about current behavior. Use the project's technical writing conventions.

- Recover the original motivation and the useful examples and rationale behind the design, even if the latest message only asks to save a plan.
- Apply later decisions throughout, including examples, diagrams, scope and acceptance criteria. A question alone does not reverse a decision. Distinguish explicit requirements, recommendations and unresolved choices. Omit the negotiation history and superseded options unless the reader needs a tradeoff to understand a decision.
- With only an initial brief, develop a concrete recommendation. Anticipate practical questions about use, boundaries, failures and adoption. Label consequential assumptions. Never invent stakeholder agreement or facts about the system.
- Resolve routine details from context. Ask only when missing information would materially change the solution and cannot reasonably be left as an explicit assumption or decision.

## Write the document

Start with `# Problem`, then `# <Topic> proposal and implementation plan` with `## Proposal` and `## Initial implementation plan`. Adapt headings to an existing template while preserving this reading order.

### Problem

Write an objective account in your own words. Infer the underlying difficulty from the request. Identify who encounters it, how the work happens today, where it breaks down and why that matters. Make the consequences or tradeoff concrete with a representative example. Keep the requested solution out of the problem definition. Avoid imitating the requester's voice or reciting their feature list.

### Proposal

Lead with the recommendation and the principle behind it. Give the reader the full explanatory walkthrough they would have received in conversation. This section should stand on its own if the implementation plan is removed.

Use descriptive, numbered subsections for a substantial design. Let the topic determine their count. Cover the relevant questions in a natural order.

- How would someone use it from start to finish? Carry a realistic example through the normal path, a setback and recovery. Mark illustrative scenarios and sample interfaces as proposed.
- How do the parts fit together? Explain what already exists, what to reuse, what owns each decision and how users or other systems interact with it.
- Why this approach? Connect important choices to the problem, constraints, costs and risks. Preserve substantive answers to follow-up questions, including what happens when someone intervenes or a dependency fails.
- What belongs in the first version, what can wait and what evidence would justify extending it? End with a recommended starting point and why it is useful on its own.

Retain diagrams, sample commands, tables or interface sketches when they clarify the experience or a decision. Use one consistent example across sections. Avoid compressing the proposal into a checklist or repeating it as a second specification.

### Initial implementation plan

Translate the proposal into an ordered path for the next engineer. Make the first independently useful increment explicit. Separate it from later milestones and non-goals.

- Identify concrete repository starting points and existing patterns to reuse. Verify links to existing files. Label proposed paths and interfaces clearly.
- For each increment, give its intended outcome, dependencies, work boundaries and observable acceptance criteria. Include relevant failure cases and how to verify them using the project's own checks. Keep later phases proportionate to what is known.
- Identify any decision or permission needed before consequential actions. Keep planning separate from authorization to implement, publish or deploy.

## Deliver and check

Use the requested destination. Otherwise follow repository conventions, falling back to `docs/<topic>-plan.md` in a project or inline Markdown without a workspace. Preserve unrelated work. Leave new files untracked unless asked to stage or commit.

Read the result as someone without chat access. Can they explain the problem without naming the solution, walk through a realistic case, understand the important decisions, and start and verify the first increment? Check for contradictions between the prose, examples and milestones, especially after follow-ups. Verify local links and formatting. Report the document location, checks performed and any material open decisions.
