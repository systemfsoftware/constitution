---
title: Composition Over Accretion - Plan
type: feat
date: 2026-12-02
topic: composition-over-accretion
artifact_contract: ce-unified-plan/v1
product_contract_source: ce-brainstorm
execution: code
---

# Composition Over Accretion - Plan

## Goal Capsule

- **Objective:** An agent in any repository that vendors the constitution needs a concern a tool, command or module does not have (another input source, isolation, retries, caching, auth, logging). It adds the concern by composing around the component, not by growing it, and a reviewer can cite one rule, keyed on what the diff shows, when it does not.
- **Means:** Amend the shared coding standards so composition (shims, wrappers, decorators) is the stated default, and narrow the shim ban to the unrequested compatibility paths it was meant to stop.
- **Product authority:** The owner's request in the invoking conversation, a red-team verdict, and one requirements review, both of which shaped this revision. A rule edit still needs green deterministic checks before it merges.
- **Open blockers:** None.

## Product Contract

### Summary

The shared standards gain one rule: a component does one job behind its public interface, and a concern that would add a dependency, I/O boundary or input it does not already have arrives as a separate component that uses that interface. The shim ban is narrowed to unrequested compatibility paths and fallbacks, so shims and decorators that compose become the encouraged pattern. A tool offered to an agent may combine steps, as a new component composed of single-job parts.

### Problem Frame

Agents keep adding features to whatever component is already open. A missing feature in a third-party worktree CLI was about to be built into an unrelated internal task runner, rather than into a small wrapper around the CLI. Each such addition widens every caller's contract, pulls a new dependency into every caller's import graph, and forces the component's tests to carry the new concern.

Two things in the current standards push agents that way. The shim rule bans "compatibility shims" without defining them, so an agent treats any shim or wrapper as suspect and growing the component looks like the compliant choice. And nothing in the standards states composition as the default. Tool-design guidance agents load when building agent tools adds to the pull: it says to build "single comprehensive tools" that handle "the full workflow internally", and to "prefer primitive, general-purpose tools over specialized wrappers". Both lines are about the set of tools a model chooses from, but agents apply them to how each tool is built.

### Key Decisions

- **Key the rule on what the diff shows, never on judgement of a component's purpose.** Whether a concern is "part of the component's job" can be argued either way; whether the diff adds a dependency, I/O boundary or input is visible. Governs R1, R2.
- **Shims and decorators are the encouraged pattern; only unrequested compatibility paths stay banned.** This follows the owner's words, "encourage building shims or decorators". Governs R6.
- **The existing dependency rule is cited, not rewritten.** It already says to fix owned code in place, and to change the design or fix a dependency upstream rather than patch it. Governs R4, R5.
- **A composed tool is a new component.** Combining steps for a model is a new component whose one job is the combination; the rule applies to the parts it calls and to the tool itself. Governs R7.
- **The standards outrank skill guidance and never name a skill.** Review already cites only the standards; coupling them to one third-party skill's wording would age badly. Governs R8.

### Requirements

**What counts as growing a component**

- R1. A change grows a component, and is a violation, when it adds to the component a dependency, I/O boundary, or input that the component did not already have.
- R2. A change that needs none of those (a new value of an existing input, a bug fix, or a merged duplicate path) stays inside the component and is not wrapped.
- R3. A concern that would grow a component is added as a separate component, in its own module, that uses only the original's public interface. It is wired where the caller assembles its parts: the composition root of an application, or the factory of a composed tool or library.

**Dependencies and owned code**

- R4. For code the organization owns, an agent adds a missing capability to the owned component whose job it is, which may not be the component at hand. That edit is itself held to R1 to R3.
- R5. For a third-party dependency, an agent adds a missing capability by composing a separate component around it or by fixing it upstream, and never patches, forks or overrides it, as the existing dependency rule already requires.

**Shims**

- R6. A shim, wrapper or decorator that composes around an interface is encouraged under R3. What stays banned is an unrequested second path to behaviour that already exists, such as an alias, a fallback, or a coercion kept so old callers, formats or failure cases keep working, in whatever module it sits. A compatibility path the owner or the task asks for is allowed.

**Agent-facing tools**

- R7. A tool offered to a model may combine several steps into one call. The tool is a new component that calls single-job parts, and it exposes one operation; operations that share no step stay separate tools rather than being selected by an input.
- R8. The rule applies to agent tools exactly as to any other code. Where tool-design guidance an agent has loaded conflicts with the standards, the standards govern.

**Review and evidence**

- R9. A violation of R1, R3, R6 or R7 is a citable finding at the standards' existing blocking severity, with no new severity tier.
- R10. A solution record of the motivating incident lands under `docs/solutions/` in the same change, written without private names, so the rule meets the standards' condition for adding a rule.
- R11. The change to the shared standards is one rule added and one rule amended, with no rule removed.

### Acceptance Examples

- AE1. **Covers R1, R3.** Given a task runner, and a request to run tasks in an isolated git worktree, when an agent implements it, then a separate worktree component prepares the worktree and calls the unchanged runner, and the runner gains no git dependency or worktree input.
- AE2. **Covers R5, R6.** Given a third-party CLI that lacks a behaviour the team needs, when an agent adds it, then a shim around the CLI supplies it, or the fix goes upstream, and the dependency is neither patched nor forked.
- AE3. **Covers R6.** Given a renamed function, when an agent keeps the old name as an alias "for compatibility" with no request for it, then a reviewer cites the narrowed shim ban, whether the alias sits in the original module or in its own compatibility module.
- AE4. **Covers R2.** Given a fetch command with a `method` input and a request to support one more HTTP method through the client it already uses, when an agent implements it, then the change goes inside the fetch command with no wrapper.
- AE5. **Covers R7.** Given five overlapping agent tools that serve one workflow, when an agent consolidates them, then the model sees one tool, the tool is a new component calling single-job parts, and each cross-cutting concern is its own component. Two operations that share no step stay two tools.
- AE6. **Covers R1, R9.** Given a pull request that adds a caching options object inside a fetch command, so the command now imports a cache store, when it is reviewed, then the reviewer files one blocking finding citing the new rule, even though no flag was added.
- AE7. **Covers R4.** Given an owned task runner and a missing worktree capability that belongs to an owned worktree tool, when an agent adds it, then the capability lands in the worktree tool, and that tool's change is itself checked against R1.

### Success Criteria

- Behaviour probes use realistic existing code (a component that already accepts options), not blank-slate prompts, because the failure happens when a component is already open.
- The probe classes are: a third-party CLI gap, retries on an agent tool, caching on a command, consolidating agent tools, and a capability belonging to a different owned component. Each class fails on both of two runs against the current standards before the change; a class that passes on the current standards is replaced.
- After the change, each class passes on two consecutive fresh-agent runs. The agent-tool classes run with tool-design guidance loaded.
- Negative controls also pass on two consecutive runs: an unrequested compatibility alias is still refused, a requested compatibility path is allowed, a change within a component's existing inputs is not wrapped, and two operations that share no step stay two tools.
- A fresh-context grader, not the author, grades every probe against a rubric fixed before the first run.

### Scope Boundaries

- Editing or forking third-party tool-design guidance, or naming it in the standards.
- A new grader, lint rule or hook for composition: the standards allow a grader only for a recorded recurring mistake, and existing import boundaries and test-isolation rules already catch part of this.
- Changes to the review policy or the agent working rules; the review policy already blocks on any standards violation and already escalates repeated findings on one block to its design.
- A local skill above tool-design guidance. This is the next step only if the loaded-guidance probes fail after this lands.

### Outstanding Questions

**Deferred to Planning**

- The exact wording of the new rule and its wrong and right examples, within the length limits `CONTRIBUTING.md` sets.
- The probe rubric and fixtures.

### Sources / Research

- `CODING_STANDARDS.md`: the side-effects and composition-root rule (SF-SHP-1), the shim ban (SF-SHP-5), the liability rule (SF-SHP-7), the helper and dependency rule (SF-SHP-8), the unit-test isolation rule (SF-TST-6), the grader-admission rule (SF-GATE-2), and the conditions for adding a rule.
- `REVIEW.md`: the severity table and the Accretion clause.
- `CONTRIBUTING.md`: rule shape and ID assignment.
- `docs/solutions/architecture-patterns/a-new-concern-goes-around-a-component-not-into-it.md`: the motivating incident.
