# Agent entrypoint

This repository is the **execution plane**: it turns an understood client need into software people will actually use. Headquarters is the control plane.

## Before changing code

1. Read `README.md`.
2. Read the assigned issue/task and the Headquarters context it links to: who the client is, what pain they have, and how success will be observed.
3. Restate the need in the client's terms: who will use the change, what they are trying to do, and what gets in their way today. If you cannot, stop and ask Headquarters. Do not invent the product or the need; keep the repository domain-neutral until one is accepted.
4. Inspect the current tree and reuse existing owners, interfaces, and test machinery before adding new structure.

## Implementation loop

For each change:

1. State the observable behavior that must become true for the user, and the real use it serves.
2. Drop anything in the slice that no identified user will use.
3. Put that behavior with its natural owner; keep cross-owner and external coordination at an orchestration boundary.
4. Keep canonical state distinct from values that can be derived.
5. Expose the smallest public surface callers actually need.
6. Build the smallest usable vertical slice.
7. Prove the real claim with the owning-layer test and, when needed, an end-to-end check of the user's path.

## Change discipline

- Use issue → branch → pull request for persistent changes.
- Branches should follow `type/<issue>-<slug>`.
- Keep `main` runnable and understandable.
- Never commit credentials, API keys, tokens, client data, private datasets, or other secrets.
- Do not add a framework, provider, database, deployment system, abstraction, or service until the accepted need requires it.
- Prefer reversible moves and short feedback loops with the people who will use the software.
- Do not copy Headquarters planning/evidence into this repository; reference the natural owner instead.

## Completion

A code change is ready when its intended user can complete the task it promised, relevant tests or demo proof pass, material limitations remain visible, and a fresh contributor can discover how to run or verify the changed path.
