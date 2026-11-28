# Expense submission and ordinary approval routing

- **Status:** Draft — incomplete
- **Spec owner:** Unassigned
- **Revision:** 0.1

## Outcome

An ordinary employee can submit an expense for approval, and the request is routed to that employee's manager without allowing that ordinary employee to approve it.

## Context

The original request asks for a complete expense approval workflow but supplies only two approval rules, and those rules conflict for expenses submitted by managers. This specification narrows the work to the smallest reviewable behavior that is not affected by that conflict.

## Story

As an ordinary employee, I want to submit an expense to my manager so that someone other than me can approve it.

## Representative scenario

Mina, a fictional ordinary employee, submits a client-lunch expense. The request goes to her manager, Rowan. Mina cannot approve the expense she submitted. The names are illustrative; they do not create product roles or policy.

## Scope

In scope:

- Submit an expense.
- Route an ordinary employee's submitted expense to that employee's manager.
- Prevent an ordinary employee requester from approving their own expense.

Out of scope:

- Approval routing for an expense submitted by a manager.
- The rest of the end-to-end expense workflow.
- Any behavior not supported by the stated rules.

## Rules and examples

### Ordinary employee requests go to the manager

An expense submitted by an ordinary employee is routed to that employee's manager for approval.

```gherkin
Given an ordinary employee has a manager
When the employee submits an expense
Then the expense is routed to that manager for approval
And the employee cannot approve the expense
```

### Ordinary employee requesters cannot approve their own expenses

An ordinary employee requester must not be able to approve the expense they submitted.

```gherkin
Given an ordinary employee has submitted an expense
When that employee attempts to approve the same expense
Then the approval is blocked
And the expense remains unapproved
```

## Edge cases and failure behavior

- An ordinary employee's self-approval attempt leaves the expense unapproved.
- Approval behavior and routing for manager-submitted expenses remain unspecified and must not be inferred from either conflicting rule.

## Verification map

| Critical behavior | Level | Expected evidence |
| --- | --- | --- |
| An ordinary employee's submitted expense is routed to that employee's manager and is not available for that ordinary employee's approval. | System | A complete user journey demonstrates the submission, manager routing, and ordinary employee requester restriction. |
| An ordinary employee requester cannot approve the expense they submitted. | Unit | A deterministic permission check rejects the ordinary employee's self-approval and leaves the expense unapproved. |

## Open questions

Who owns this specification? One accountable owner must be assigned before the draft can be approved or maintained.

The source contains both of these rules:

- "Requesters never approve their own expenses."
- "Managers approve every team request, including their own."

These rules conflict when a manager submits an expense. Approval behavior for manager-submitted expenses is blocked pending a decision from the policy owner. The decision must clarify which rule governs that case before manager-submitted routing can be specified.

How an ordinary employee's blocked self-approval attempt is communicated is unspecified and must not be inferred.
