---
title: A new concern goes around a component, not into it
date: 2026-12-02
category: architecture-patterns
module: coding standards
problem_type: architecture_pattern
component: tooling
severity: medium
applies_when:
  - A tool, command or module lacks a capability the task needs
  - The component already open is not the one whose job the capability is
  - A third-party CLI or library is missing a behaviour
  - Several agent tools are being consolidated into one
tags: [composition, wrapper, accretion, leaky-abstraction, tool-design, shim]
---

# A new concern goes around a component, not into it

## Context

An agent needed git worktree isolation for runs of an internal task runner. The
worktree behaviour it wanted was missing from the third-party worktree CLI the
team already used. The agent proposed adding worktree creation and cleanup to
the task runner itself, because the task runner was the code it had open. The
proposal was refused as a leaky abstraction: the gap was in the worktree tool,
and the fix was a small component around that CLI, which the task runner could
call or ignore.

## What went wrong

The proposal would have made the task runner depend on git, given it inputs that
none of its existing callers needed, and made its unit tests set up a git
repository. Every later concern added the same way (caching, retries, auth)
widens the same contract again, until the component cannot be tested or replaced
without all of them.

Two things in `CODING_STANDARDS.md` ("Shape the code") pushed the agent that
way, now addressed by SF-SHP-5 and SF-SHP-10:

- The shim ban did not say what a shim is. An agent reading "never add
  compatibility shims" treats any wrapper as suspect, so adding a flag to the
  open component looks like the compliant choice.
- Nothing stated composition as the default. The tool-design guidance agents
  load when building agent tools says to build single comprehensive tools, which
  is advice about the set of tools a model chooses from but is easily read as
  advice about how each tool is built.

## The pattern

Ask what the change makes the component import or call. If it brings a
dependency or I/O boundary the component does not already use, it goes in a
separate component (a shim, wrapper or decorator) that uses the original's
public interface, wired at the composition root. New plain-data inputs, tighter
types and new values of existing inputs stay inside.

For owned code, the capability goes in whichever owned component's job it is,
which may not be the one at hand, and that edit is held to the same test. For a
third-party dependency, compose around it or fix it upstream; never patch or
fork it.

What stays banned is an unrequested second path to behaviour that already
exists: an alias, fallback or coercion kept so old callers or formats keep
working, in whatever module it sits, including a wrapper.

An agent tool may combine several steps into one call for the model. It is a new
component that calls single-job parts, and it never takes an input that selects
among operations sharing no step.
