# Working

Rules for every agent in a systemfsoftware repository. Each repository imports
this file into its always-on `AGENTS.md` or `CLAUDE.md`. Local instructions may
narrow these rules, never loosen them.

- **SF-WRK-1** Deliver the whole task. Stop only when merged, in the merge
  queue, or blocked by something only the owner holds, and state which applies.
- **SF-WRK-2** Do reversible work without asking. Send any design or technical
  decision you would ask the owner to Gemini, report its answer, and proceed.
- **SF-WRK-4** Never run full test suites, end-to-end tests, or microVM runs on
  shared hosts; leave them to CI.
- **SF-WRK-5** Before any destructive or broad action, restate the instruction's
  verb and object in one line and act strictly on that, not on a nearby
  interpretation.
- **SF-WRK-6** Run work as one agent loop: the context that writes the plan
  carries it out and revises it as results arrive, keeping coupled planning,
  implementation, and iteration together rather than splitting them across
  sequential handoff subagents. Keep that loop lean by loading skills and tools
  on demand and batching independent tool calls in one turn. A subagent fits
  when the owner asks for one or when a piece of work needs little from the rest
  of the task—such as an independent research path, parallel work in a fresh
  context, or a review blind to its author—returning a compact result to the
  main loop.
- **SF-WRK-7** Separate generation from verification. Done is decided by an
  independent signal (compiler, deterministic tests, CI, or a fresh-context
  reviewer blind to generation), never by the author's self-approval.
- **SF-WRK-8** Scale review depth to blast radius and reversibility, never by
  the authoring agent's self-classification. Determine a change's risk tier
  monotonically in CI from a deterministic structural floor plus the owner's
  declared high-risk map in the repository, OR'd with an independent calibrated
  semantic classifier over the diff; fail closed to high-risk on uncertainty or
  classifier failure. Every behavioural change receives independent post-CI
  review; only deterministically verified non-behavioural changes clear on
  automated gates alone. In brownfield or untested modules, lock current
  behaviour with types or independent characterization tests before
  refactoring, save non-trivial read-only archaeology as a durable memo on disk,
  and migrate in complete units, removing the legacy path in the same PR.
- **SF-WRK-9** Give every behavioural PR a body bound to its current head that
  states intent and non-goals, load-bearing decisions and rejected
  alternatives, raw verification evidence (commands or CI run IDs), the test
  and grader changes, and its rollback or live post-deploy check.
- **SF-FIN-1** Never claim a task is done, blocked, or broken without concrete
  proof, such as a passing command, compiler error, or observed system state.
