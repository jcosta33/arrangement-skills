---
name: panel
description: Manual only. Compare options independently.
disable-model-invocation: true
---

# Panel

Use only when the user explicitly invokes panel by name. Otherwise stop.

Recommend one option after independent analyses of real alternatives. Use only when the user asks which option to pick, X or Y, or what you recommend between approaches for a consequential technical, product, or operational choice. Do not use when evidence already decides it or the user has stated a decision.

List the options, always including keeping the current behaviour, and name each recorded decision
(ADR, agent rule, past commit) that already bears on the choice. An option that reverses a recorded
decision is the owner's call: flag it as historical context, never recommend it. If a new material
question is needed, first resolve what evidence and delegated judgment allow, then route it through active
participants to the highest one with evidence, alternatives, recommendation and consequences. Only that
participant asks through a native picker, with the recommended option first, meaningful alternatives and
consequences, and free text. Suppress duplicate pending questions. If unavailable, route to a capable
parent or retain it pending. Continue independent work. Silence is not approval.
Launch fresh subagents concurrently on the cheapest capable model; none sees another's analysis.
Answer in chat: recommendation first, a comparison table on shared criteria, the strongest surviving
dissent, and what would reverse the call. If the panel confirms an earlier recommendation, say so in
one line and stop.
