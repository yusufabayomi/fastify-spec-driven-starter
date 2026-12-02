# Fastify Spec-Driven Starter

A starting point for building a TypeScript API with Claude Code, where specs come first and tests come before code.

Coding agents are quick, but left alone they guess at missing requirements, add things nobody asked for, and sometimes tweak a test until it passes. This repo is my attempt to keep that in check: every feature starts as a written spec, every acceptance criterion becomes a failing test first, and the agent has to stop and ask before making big decisions.

The stack is Fastify, Zod, SQLite and Drizzle, on Node 24.

> **Heads up:** right now this is the workflow only (specs, agent rules and slash commands). The application code hasn't been scaffolded yet.

## What's in here

- `specs/project-foundation.md`: the architecture and technical standards.
- `specs/features/`: a template for feature specs, plus a worked example (`001-user-registration.md`).
- `CLAUDE.md`: the rules Claude Code follows in every session.
- `.claude/commands/`: slash commands for each step of building a feature.

## Getting started

Clone the repo, open it in Claude Code and ask it to scaffold the foundation:

```text
Read specs/project-foundation.md and CLAUDE.md. Follow section 15 of the
foundation spec: propose the structure, dependencies and wiring, and wait for
my approval before scaffolding. Build the example module from
specs/features/001-user-registration.md test-first.
```

## Building a feature

1. Copy `specs/features/_template.md`, write the spec and number the acceptance criteria.
2. `/review-spec 002`: Claude points out gaps and ambiguities. You fix them and approve the spec.
3. `/explore-feature`: Claude works out what code the feature touches.
4. `/plan-feature`: Claude maps every criterion to a test and waits for your OK.
5. `/tdd AC-1`: one criterion at a time. Failing test first, then the code to pass it.
6. `/commit`: runs the checks and commits once you approve. It never pushes.
   Run steps 2–4 in plan mode (Shift+Tab) so nothing gets edited, and start each new feature with `/clear`.

## Using a different stack

The workflow doesn't depend on Fastify. Swap out the foundation spec and the stack-specific parts of `CLAUDE.md`, and the rest still works.
