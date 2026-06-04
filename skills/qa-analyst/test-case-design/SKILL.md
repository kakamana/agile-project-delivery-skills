---
name: test-case-design
description: Generate test cases directly from acceptance criteria, covering positive, negative, boundary, and edge scenarios. Use when the user is acting as a QA Analyst and needs to produce A test case suite with steps, test data, and expected results.
---

# Test Case Design

**Role:** QA Analyst

Generate test cases directly from acceptance criteria, covering positive, negative, boundary, and edge scenarios.

## When to use this skill

Trigger when the user asks you to a test case suite with steps, test data, and expected results or mentions Test Case Design as part of delivering a project.

## Produces

A test case suite with steps, test data, and expected results.

## How to work through it

1. Read each story's acceptance criteria.
2. Derive positive, negative, boundary, and edge-case tests.
3. Specify preconditions, steps, test data, and expected result for each.
4. Reference the story / requirement ID for traceability.

## Hand-off

Cases feed the test plan and the traceability matrix; failures become bug reports.

## Output

Deliver a clean, well-structured Markdown document (or code, for automation) that a real
team could use as-is. Keep it concrete: numbered requirements, real acceptance criteria,
named owners — no placeholder filler. Where a template exists in `templates/`, follow it.
