# agile-project-delivery-skills

> One AI **delivery squad** for your projects: Business Analyst + QA Analyst + Scrum Master skills that **chain together** from idea to closure. Works with Claude Code, Cursor, Codex CLI, and Gemini CLI.

Most skill packs are a loose pile of prompts. This one is a *workflow*. The roles hand off
to each other so one coherent loop takes a project from a rough idea all the way to a
lessons-learned report.

## The flow

```
Business Analyst        QA Analyst              Scrum Master / Delivery
----------------        ----------              -----------------------
Feasibility study  -->  Test cases (from   -->  Epics & backlog
BRS / FRS               acceptance criteria)    Project & sprint plan
User stories +    -->   Test plan +        -->  Risk register + mitigation
acceptance criteria     traceability matrix     Release plan
                        Automation scaffold      Closure + lessons learned
                        Bug reports
```

The BA writes requirements → QA derives test cases from the acceptance criteria →
the Scrum Master rolls everything into epics, a plan, risks, and a release. Close the
loop, capture lessons, feed the next project.

## Quickstart (Claude Code)

```bash
git clone https://github.com/<you>/agile-project-delivery-skills.git
cp -r agile-project-delivery-skills/skills/* ~/.claude/skills/
```

Then: *"Write a feasibility study for a citizen-services portal"* → *"Now derive test cases from these acceptance criteria"* → *"Build the backlog, project plan, and risk register."*

## Use it with other tools
Plain Markdown, so it ports anywhere — see [`USAGE.md`](USAGE.md) for Cursor, Codex CLI, and Gemini CLI.

## Skills

### Business Analyst
| Skill | Produces |
|-------|----------|
| [`feasibility-study`](skills/business-analyst/feasibility-study/SKILL.md) | Feasibility Study |
| [`brs-frs`](skills/business-analyst/brs-frs/SKILL.md) | Business & Functional Requirements (BRS/FRS) |
| [`user-stories`](skills/business-analyst/user-stories/SKILL.md) | User Stories & Acceptance Criteria |

### QA Analyst
| Skill | Produces |
|-------|----------|
| [`test-case-design`](skills/qa-analyst/test-case-design/SKILL.md) | Test Case Design |
| [`test-plan-and-traceability`](skills/qa-analyst/test-plan-and-traceability/SKILL.md) | Test Plan & Traceability Matrix |
| [`automation-scaffold`](skills/qa-analyst/automation-scaffold/SKILL.md) | Test Automation Scaffold |
| [`bug-report`](skills/qa-analyst/bug-report/SKILL.md) | Defect / Bug Report |

### Scrum Master / Delivery
| Skill | Produces |
|-------|----------|
| [`epic-backlog-grooming`](skills/scrum-master/epic-backlog-grooming/SKILL.md) | Epic & Backlog Grooming |
| [`project-plan-and-sprint`](skills/scrum-master/project-plan-and-sprint/SKILL.md) | Project Plan & Sprint Planning |
| [`risk-register`](skills/scrum-master/risk-register/SKILL.md) | Risk Register & Mitigation Plan |
| [`release-and-closure`](skills/scrum-master/release-and-closure/SKILL.md) | Release Plan, Closure & Lessons Learned |

## Templates
Ready-to-fill Markdown in [`templates/`](templates/): BRS, test cases, risk register, release plan.

## License
MIT — see [LICENSE](LICENSE).
