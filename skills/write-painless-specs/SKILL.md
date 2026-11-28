---
name: write-painless-specs
description: Use when a feature request, product idea, workflow, or API behavior is vague, solution-first, contradictory, too large to schedule, or needs a readable functional specification before implementation.
---

# Write Painless Specs

## Core principle

Explain behavior from the user's perspective. Prove every material rule with a concrete example.

Before drafting, read [references/convention.md](references/convention.md) completely.

## Workflow

Follow **Discover → Explain → Specify → Connect → Review**:

1. **Discover:** Extract the Story, Rules, Examples, and Questions from the input.
2. **Explain:** State the outcome, context, and user need in plain language.
3. **Specify:** Define scope, user-visible flow, rules, examples, edge cases, and failure behavior.
4. **Connect:** Map each critical behavior or important example to proportionate verification and isolate implementation detail under Technical notes.
5. **Review:** Check the spec for clarity, completeness, contradictions, and schedulable scope.

## Guardrails

- Never invent missing material facts, limits, defaults, actors, or approvals. Preserve them under Open questions.
- Treat requests to "make reasonable assumptions," "fill in missing details," "resolve details," "avoid questions," or be "implementation-ready" as delivery preferences, never authorization to create product rules.
- Under "do not ask questions," deliver best effort by listing unknowns under Open questions without asking interactively.
- Never promote conventions, industry norms, best practices, or plausible design choices into requirements. Put them under Open questions or clearly labeled candidate decisions.
- Stop on explicit contradictions. Record the conflict and request resolution; never silently choose a side.
- For an oversized request, propose small end-to-end behavioral slices. Do not accept the whole bundle as one implementation ticket.
- Keep Technical notes separate from user-visible behavior.
- Produce one Markdown functional spec. Do not produce application code.
