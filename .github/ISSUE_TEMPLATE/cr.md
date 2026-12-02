---
name: Change request
about: A change to core (see CLAUDE.md) or to an approved plan's scope.
labels: cr
---

From: #<issue> Touches: \<core path | ADR-NNNN | plan scope>

**<What is wrong, and what it costs: who or what it blocks, in the project's words.>**

## What

The exact change, in one or two sentences. Type names and file paths.

## Why

What is wrong or impossible without it, and what it costs, in the project's words. Name each cited `#n`.

## Invariant touched

Quote the line from the `CLAUDE.md` invariants or the ADR, or write "none". Plan scope, or an invariant other than "none", is decided by the user.

## Proof

The test that fails today and passes after.

## Cost

Work items it adds. The smaller alternative that was considered.
