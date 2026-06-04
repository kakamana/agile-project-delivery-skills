---
name: automation-scaffold
description: Scaffold automated tests for web and API using Playwright or pytest, generated from the manual cases. Use when the user is acting as a QA Analyst and needs to produce Runnable test files and a folder structure for UI and API automation.
---

# Test Automation Scaffold

**Role:** QA Analyst

Scaffold automated tests for web and API using Playwright or pytest, generated from the manual cases.

## When to use this skill

Trigger when the user asks you to runnable test files and a folder structure for UI and API automation or mentions Test Automation Scaffold as part of delivering a project.

## Produces

Runnable test files and a folder structure for UI and API automation.

## How to work through it

1. Pick the stack (Playwright for UI/E2E, pytest + requests for API).
2. Generate a page-object or fixture structure.
3. Convert high-value manual cases into automated specs.
4. Add a CI snippet so the suite runs on every pull request.

## Hand-off

Automated suite plugs into CI and the release plan's quality gate.

## Output

Deliver a clean, well-structured Markdown document (or code, for automation) that a real
team could use as-is. Keep it concrete: numbered requirements, real acceptance criteria,
named owners — no placeholder filler. Where a template exists in `templates/`, follow it.
