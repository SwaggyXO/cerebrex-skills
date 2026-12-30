---
name: task-contract
description: Agree on the scope and evidence for one change before editing code. Use when planning a feature or fix.
---

# Task contract

Read the request and inspect the smallest relevant part of the project. Write this short agreement in the conversation, using the project's own task file when one is required.

- Outcome — what will a person be able to do?
- Boundaries — which parts may change, what behaviour must survive and what stays out?
- Proof — give a concrete starting state, action and observable result. Add a failure case. Name the check for each.
- Decisions — distinguish what the user decided from your assumptions. Identify any choice that still needs the user's judgment.

Resolve material ambiguity before implementation. If asked only for a plan, stop after writing it. Implement only when requested. Revisit the agreement if new evidence changes the outcome or risk. On completion, match each promised result to evidence and identify any missing check.
