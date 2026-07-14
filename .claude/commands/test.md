---
description: Run the test suite (pytest + temporal correctness + E2E)
allowed-tools: Bash(pytest:*), Bash(npx:*), Read, Grep, Glob
argument-hint: [optional pattern]
model: sonnet
---
Run tests matching: $ARGUMENTS (all if empty).

Use the test-engineer agent. Ensure temporal-correctness tests run against a real Postgres (Testcontainers), not mocks. Report failures with root cause and a proposed fix.
