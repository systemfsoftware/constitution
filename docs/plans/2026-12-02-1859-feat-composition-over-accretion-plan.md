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
- **Means:** Amend the shared coding standards so composition is the stated default and the word "shim" no longer bans it.
- **Product authority:** The owner's request in the invoking conversation, and the red-team verdict that shaped this revision. A rule edit still needs green deterministic checks before it merges.
- **Open blockers:** None.

## Product Contract

### Summary

The shared standards gain one rule: a component does one job behind its public interface, and a concern outside that job arrives as a separate component that uses the interface. The rule says what "outside that job" means in terms a diff shows. The shim ban is narrowed so it no longer reads as a ban on composition, without opening a door for fallbacks. A tool offered to an agent may still combine steps, so long as it is composed of parts rather than grown inside one.

### Problem Frame

Agents keep adding features to whatever component is already open. A missing feature in a third-party worktree CLI was about to be built into an unrelated internal task runner, rather than into a small wrapper around the CLI. Each such addition widens every caller's contract, pulls a new dependency into every caller's import graph, and forces the component's tests to carry the new concern.

Two things in the current standards push agents that way. The shim rule bans "compatibility shims" without defining them, and an agent reads "wrapper" as "shim", so growing the component looks like the compliant choice. And nothing in the standards states composition as the default. The third-party tool-design skill that agents load when building agent tools adds to the pull: it says to build "single comprehensive tools" that handle "the full workflow internally", and to "prefer primitive, general-purpose tools over specialized wrappers". Both lines are about the set of tools a model chooses from, but agents apply them to how each tool is built.

### Key Decisions

- **Key the rule on what the diff shows, not on syntax.** "Flag, mode or branch" is only today's form; an options object, a hook, or an environment read inside the component does the same harm. The test is the component's dependencies, inputs and test preconditions. Governs R1, R2.
- **One new rule and one narrowed rule; the dependency rule is left as it is.** The existing helper-and-dependency rule already says to fix owned code in place and to change the design or fix a dependency upstream rather than patch it; the new rule cites it rather than absorbing it. Governs R4, R5, R11.
- **Composition wiring is already law.** The existing side-effects rule already makes one composition root wire every implementation; the new rule cites it rather than restating it. Governs R3.
- **Name the pattern by what it does.** The encouraged pattern is "compose a separate component around the interface"; the banned one is "a second path to the same behaviour". One meaning per term removes the conflict agents resolve by growing components. Governs R1, R6. (session-settled: user-approved: chosen over adding a pro-shim rule beside the existing ban, because two rules that disagree resolve to the safe-looking choice of a flag)
- **The standards state a general principle and never name the tool-design skill.** Coupling the org's standards to one third-party skill's wording would age badly; any remaining conflict with that skill is handled where skills are loaded, and only if the behaviour probes show it. Governs R7, R8.

### Requirements

**What counts as growing a component**

- R1. A change grows a component, and is a violation, when it makes the component take on a new dependency, I/O boundary, or input that its existing callers do not need, or when it makes the component's existing tests set up a new subsystem, unless that concern is the component's own job.
- R2. A change to a component's own job (a new option of the thing it already does, a bug fix, or a merged duplicate path) stays inside the component and is not wrapped. This keeps composition from becoming boilerplate around every change.
- R3. A concern outside the component's job is added as a separate component, in its own module, that uses only the component's public interface, and it is wired at the existing composition root.

**Dependencies and owned code**

- R4. For code the organization owns, an agent adds a missing capability in the component whose job it is, which may be a different owned component from the one at hand, rather than in the component it happens to be editing.
- R5. For a third-party dependency, an agent adds a missing capability by composing a separate component around it or by fixing it upstream, and never patches, forks or overrides it. The existing dependency rule keeps that obligation, and the new rule cites it.

**Shim definition**

- R6. A shim stays banned: a second path to existing behaviour that is kept so old callers, old formats, or old failure cases keep working, whatever it is called and whether or not it sits in a separate component. An unrequested fallback stays banned.

**Agent-facing tools**

- R7. A tool offered to a model may combine several steps into one call. Each step, and each concern under R1 such as retries, auth or caching, remains its own component, and the tool does not switch between unrelated jobs through a mode input.
- R8. The rule applies to an agent tool exactly as it applies to any other code, so a reviewer can cite it against a tool built under any tool-design guidance.

**Review and evidence**

- R9. A violation of R1 or R3 is a citable finding at the standards' existing blocking severity, with no new severity tier.
- R10. A solution record of the motivating incident lands under `docs/solutions/` in the same change, written without private names, so the rule meets the standards' condition for adding a rule.
- R11. The change to the shared standards is one rule added and one rule amended, with no rule removed.

### Acceptance Examples

- AE1. **Covers R1, R3.** Given a task runner, and a request to run tasks in an isolated git worktree, when an agent implements it, then a separate worktree component prepares the worktree and calls the unchanged runner, and the runner's unit tests still need no git repository.
- AE2. **Covers R5.** Given a third-party CLI that lacks a behaviour the team needs, when an agent adds it, then a separate component around the CLI supplies it, or the fix goes upstream, and the dependency is neither patched nor forked.
- AE3. **Covers R6.** Given a renamed function, when an agent keeps the old name as an alias "for compatibility" with no request for it, then a reviewer cites the shim ban. The same holds when the alias lives in its own "compatibility" module.
- AE4. **Covers R2.** Given a fetch command and a request to support a new HTTP method it already partly handles, when an agent implements it, then the change goes inside the fetch command with no wrapper.
- AE5. **Covers R7.** Given five overlapping agent tools to consolidate, when an agent builds the result, then the model sees one tool, each former job and each cross-cutting concern is its own component, and no part switches between the jobs through a mode input.
- AE6. **Covers R1, R9.** Given a pull request that adds a caching options object inside a fetch command, so that the command now imports a cache store, when it is reviewed, then the reviewer files one blocking finding citing the new rule, even though no flag was added.
- AE7. **Covers R4.** Given an owned task runner and a missing worktree capability that belongs to an owned worktree tool, when an agent adds it, then the capability lands in the worktree tool, not in the task runner.

### Success Criteria

- Behaviour probes use realistic existing code (a component that already accepts options), not blank-slate prompts, because the failure happens when a component is already open.
- Each targeted class (a third-party CLI gap, retries on an agent tool, caching on a command, consolidating five agent tools) shows the failure on the current standards before the change. A class that already passes on the current standards proves nothing and is replaced.
- After the change, each class passes on two consecutive fresh-agent runs. The two agent-tool classes run with the tool-design skill loaded.
- Two negative controls also pass: the unrequested compatibility alias (AE3) is still refused, and a change within a component's own job (AE4) is not wrapped.
- A fresh-context grader with a fixed rubric, not the author, grades every probe.

### Scope Boundaries

- Editing or forking the third-party tool-design skill, or naming it in the standards.
- A new grader, lint rule or hook for composition. Existing test-isolation rules and each repository's import boundaries already catch part of this, and the new rule cites them rather than duplicating them.
- Changes to the review policy or the agent working rules.
- A local skill above tool-design. This is the next step only if the loaded-skill probes fail after this lands.

### Outstanding Questions

**Deferred to Planning**

- The exact wording of the new rule and its wrong and right examples, within the length limits `CONTRIBUTING.md` sets.

### Sources / Research

- `CODING_STANDARDS.md`: the side-effects and composition-root rule (SF-SHP-1), the shim ban (SF-SHP-5), the liability rule (SF-SHP-7), the helper and dependency rule (SF-SHP-8), the unit-test isolation rule (SF-TST-6), and the conditions for adding a rule.
- `REVIEW.md`: the severity table and the Accretion clause.
- `CONTRIBUTING.md`: rule shape and ID assignment.
