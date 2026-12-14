# Core

Core is the **execution plane**: the software that relieves a client's pain. It is ready for any project or problem statement where a real need has to be solved with software.

It owns the code, tests, runtime configuration, prototypes and other executable artifacts, plus the proof that they work for the people who will use them.

## How Core builds

- **Understand the need before the solution.** Before writing code, be able to say who has the pain, what they do today, what gets in their way, and how they will know it is solved. If any of that is unclear, take it back to Headquarters as a question instead of filling it with a guess.
- **Build what will be used.** Every feature traces back to something a real user will actually do. Screens, settings, integrations or abstractions that nobody will use yet are not built yet.
- **Smallest usable slice first.** Deliver one end-to-end path the client can really use, put it in front of them, and let what they do with it decide the next step.
- **Choose the stack late.** Framework, database, providers and deployment are chosen when the accepted slice needs them, sized to how the software will really be used.
- **Proof means use.** A change is done when its intended user can complete the task it promised, shown by tests and, when it matters, a demo or observed use.

## Operating boundary

- **Headquarters** owns understanding the problem: client evidence, needs, decisions, task decomposition, integration state and coordination.
- **Core** owns implementation and the proof that it works.
- Do not duplicate Headquarters planning or evidence here; link to its natural owner.

## Start here

Until Headquarters has accepted a problem and the need behind it, keep this repository domain-neutral. The first product change establishes only the stack and structure the first usable slice needs, and documents here how to run and verify it.

## Integration

Headquarters mounts this repository as its `core/` submodule and pins the exact commit it accepts. Changes land here first; Headquarters advances the pin when it accepts them.
