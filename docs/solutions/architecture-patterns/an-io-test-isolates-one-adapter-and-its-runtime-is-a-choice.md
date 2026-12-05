---
title: An I/O test isolates one adapter, and its runtime is a choice, not a tier
date: 2026-12-03
category: architecture-patterns
module: coding standards
problem_type: architecture_pattern
component: testing
severity: medium
applies_when:
  - A standard or pack rule names one runtime (virtual machine, container, embedded engine) as the place every test's I/O must run
  - An integration test drives a runtime, workflow or use case through a real database or service and asserts what that logic decided
  - Choosing where an adapter test's backing resource runs
tags: [
  testing,
  integration,
  adapter,
  isolation,
  microvm,
  container,
  sqlite,
  pglite,
  coupling,
]
---

# An I/O test isolates one adapter, and its runtime is a choice, not a tier

## Context

`SF-IMP-5` listed "integration, end-to-end, or microVM" tests, and `SF-WRK-4`
banned "microVM runs" on shared hosts. Naming the microVM beside the test kinds
made it read as a test tier of its own. Repositories then wrote rules that
required a virtual machine for every integration resource and banned every
container runtime. A plain database adapter test paid a guest boot (about 5.7 s
to boot Postgres, 11 s to its first query) where an in-memory SQLite or PGlite
engine would have answered at once. Guest-specific failures followed: a tap
device the kernel refused, a guest boot that outlasted a firewall test's wait,
and a fake clock that hung during boot.

That rule also aimed at the wrong failure. Where the I/O runs was never the
harm. The harm is a test that drives the subject's own logic through real I/O
and asserts what that logic decided. Such a test fails on I/O setup as well as
on logic defects, runs slowly, and cannot say which side broke.

## Guidance

- Test the subject's logic behind its ports, with fakes and no I/O (`SF-TST-6`,
  unit tests).
- Test each adapter on its own: call its port and assert what its backing
  resource stored or returned, or the error it mapped.
- Choose the adapter's isolation by what it needs. For a database, that is an
  in-memory engine first (SQLite on `:memory:`, PGlite), then a container or a
  virtual machine only for what those cannot do.
- Test the whole system on real services as an integration test at the lightest
  runtime that reaches those services.
- Keep the shared-host limit on what is heavy, not on one runtime by name:
  `SF-WRK-4` keeps full-repository suites, microVM runs and multi-service
  browser stacks in CI, and admits a scoped single-container run locally when it
  fits the host's budget.

## Why This Matters

A rule that names one runtime gets cargo-culted. Agents apply it to every test,
and it never stops the coupled test it was written against. A rule that names
the coupling catches it whatever runtime the test uses.
