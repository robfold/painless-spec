# Painless specification convention

## Inputs

Accept a free-form idea, request, workflow, ticket, or draft. Treat stated facts as evidence. Treat unstated details and interpretations as unknown until confirmed.

## Discovery fields

Capture these fields before drafting:

- **Story:** Who needs what outcome, and why?
- **Rules:** Which constraints, policies, permissions, limits, and invariants are stated?
- **Examples:** Which concrete successes, failures, boundaries, and exceptions demonstrate the rules?
- **Questions:** Which missing facts, conflicts, approvals, or scope choices block a reliable specification?

## Evidence boundary

- Make Rules only from facts explicit in the input.
- Use concrete examples to instantiate stated rules, never to create new policy.
- Keep unconfirmed behavior out of Scope, User-visible flow, Rules and examples, Edge cases and failure behavior, and Technical notes. Put it under Open questions or in clearly conditional slices.
- Treat a deadline as a change in prioritization, not evidence for unstated behavior.
- Treat "do not ask me questions" as a delivery-mode constraint. Preserve unknowns in Open questions instead of asking interactively.

## Five-stage workflow

### 1. Discover

Read the entire input. Extract Story, Rules, Examples, and Questions without adding facts. Distinguish user-visible needs from proposed implementation. Identify contradictions and oversized bundles immediately.

### 2. Explain

Describe the intended outcome and current context in user language. Rewrite solution-first requests as observable user behavior. Keep a named technical choice only when it is confirmed, and place it under Technical notes.

### 3. Specify

Set explicit in-scope and out-of-scope boundaries. Walk through the user-visible flow from trigger to result. State each rule declaratively and pair it with a concrete example. Cover edge cases and failure behavior, including what the user sees and what remains unchanged.

### 4. Connect

Map each critical behavior or important example to the lightest verification level that proves it. Keep implementation constraints in Technical notes so they do not masquerade as product behavior. Preserve unresolved facts and decisions under Open questions.

### 5. Review

Use the review checklist below. Ensure the document is readable by product, design, engineering, and QA. Return one Markdown spec, not application code.

## Output structure

Use the relevant sections in this order. Omit sections that add no information:

1. **Title and one-sentence outcome**
2. **Context**
3. **Story**
4. **Scope**
5. **User-visible flow**
6. **Rules and examples**
7. **Edge cases and failure behavior**
8. **Verification map**
9. **Open questions**
10. **Technical notes**

## Examples and notation

Use ordinary prose or Given/When/Then when it makes behavior easier to verify. Gherkin is optional notation; Cucumber is not required.

```gherkin
Given a customer has no saved delivery address
When the customer confirms an order
Then the checkout asks for a delivery address before placing the order
```

Do not use examples to invent product policy. An example demonstrates a stated rule; it does not create one.

## Verification levels

For each critical behavior or important example that warrants verification, choose the lowest level that proves it:

- **Unit:** A local deterministic rule, calculation, validation, or state transition.
- **Integration:** Collaboration across a database, service, queue, API, or other boundary.
- **System:** A complete user journey through the real interface and its visible result.
- **Manual:** Judgment-heavy, visual, accessibility, hardware, or environment-specific behavior that automation cannot reliably prove.

In the Verification map, connect only those critical behaviors and important examples to their level and expected evidence. Do not label every check as a system test, and do not use manual verification merely because it is easier.

## Failure handling

### Missing facts

Do not infer material limits, defaults, roles, timing, copy, data retention, or permissions. Put each unknown under Open questions and show which behavior it blocks. An unspecified UI result limit does not become a convenient number such as 50.

### Contradictions

Stop specifying the affected behavior. Record both conflicting statements and ask for a decision under Open questions. Continue only with unaffected behavior; never choose based on convenience, convention, or presumed intent.

### Oversized scope

Split the request into small end-to-end behavioral slices, each delivering a usable outcome across the necessary layers. List dependencies and propose the smallest valuable slice first. If no slice is authorized, leave slice selection open; never present the entire bundle as one schedule-ready ticket.

### Solution-first framing

Ask what user outcome the proposed screen, service, schema, or API enables. Specify observable behavior first. Move confirmed implementation constraints to Technical notes and leave unconfirmed choices open.

### High-risk approval decisions

Do not decide security, privacy, legal, financial, production-write, destructive, or external-communication approvals inside the spec. State the decision owner, required evidence, and approval as an Open question.

## Style

- Be **concrete:** name actors, triggers, states, results, and examples.
- Be **user-centered:** describe what the user can do, see, or recover from.
- Be **declarative:** state required behavior without narrating the drafting process.
- Be **skimmable:** use short sections, tables, bullets, and stable terms.

Avoid promotional language, implementation trivia in behavior sections, vague words such as "intuitive," and unsupported precision.

## Review checklist

- [ ] Does Outcome state a user-observable change?
- [ ] Does Story identify the actor, need, and value?
- [ ] Are in-scope and out-of-scope boundaries explicit?
- [ ] Does every material rule have a concrete example?
- [ ] Are failures and recovery visible to the user?
- [ ] Are missing facts preserved as Open questions rather than invented?
- [ ] Are contradictions unresolved and clearly blocking the affected behavior?
- [ ] Is an oversized bundle split into small end-to-end slices?
- [ ] Does the Verification map cover critical behaviors and important examples with proportionate unit, integration, system, or manual evidence?
- [ ] Are Technical notes separate from user-visible behavior?
- [ ] Is the result one readable Markdown spec with no application code?

## Further reading

Use these sources as principles, not text to reproduce:

- Joel Spolsky, [Painless Functional Specifications, Part 1: Why Bother?](https://www.joelonsoftware.com/2000/10/02/painless-functional-specifications-part-1-why-bother/) — clarify behavior before implementation to reduce ambiguity and rework.
- Joel Spolsky, [Part 2: What's a Spec?](https://www.joelonsoftware.com/2000/10/03/painless-functional-specifications-part-2-whats-a-spec/) — make the document readable, concrete, and centered on how the product behaves.
- Joel Spolsky, [Part 3: But... How?](https://www.joelonsoftware.com/2000/10/04/painless-functional-specifications-part-3-but-how/) — develop the spec through questions, scenarios, and iterative clarification.
- Joel Spolsky, [Part 4: Tips](https://www.joelonsoftware.com/2000/10/15/painless-functional-specifications-part-4-tips/) — keep the spec approachable, maintained, and useful to its readers.
- Cucumber, [Behavior-Driven Development](https://cucumber.io/docs/bdd/) — build shared understanding around examples of behavior.
- Cucumber, [Example Mapping](https://cucumber.io/docs/bdd/example-mapping/) — organize stories, rules, examples, and questions during discovery.
- Cucumber, [Writing better Gherkin](https://cucumber.io/docs/bdd/better-gherkin/) — favor concise scenarios that describe behavior rather than implementation.
- Cucumber, [Gherkin Reference](https://cucumber.io/docs/gherkin/reference) — consult the current syntax when Given/When/Then notation is useful.
