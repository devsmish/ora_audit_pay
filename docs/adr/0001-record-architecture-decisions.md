# ADR-0001: Documenting Architectural Decisions in the Repository

- Status: Accepted
- Date: 2026-11-23
- Related tasks: #1

## Context

This is a long-term educational project where decisions are made incrementally. Without documenting the rationale, it becomes unclear after a few weeks why a particular option was chosen. Furthermore, the project is intended for a portfolio.

## Options

1. Do not document, keep it in mind: fast, but the context is lost.
2. Document in the README: the file grows too large, too quickly.
3. Use ADRs (Architectural Decision Records) in `docs/adr/`: small files based on a template, with history tracked in Git.

## Decision

We will use the ADR (option 3) approach, following the `0000-template.md` template.

## Consequences

Every significant decision (database image, migration tool, service programming language, encryption scheme, etc.) will be documented via an ADR. This entails a small amount of additional work for each decision.
