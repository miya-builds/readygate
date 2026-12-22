# ReadyGate for Jira

**Know what is ready, find what is blocking, fix what matters first.**

ReadyGate scores any Jira issue 0–100 across 11 transparent, three-valued checks, so a team can see before sprint commitment whether the work is actually executable — and exactly what to fix to make it so.

No LLM calls and no external services: the scoring engine is deterministic, so every score can be explained line by line.

## Surfaces
Issue panel (jira:issuePanel), Project page (jira:projectPage), Admin page (jira:adminPage), Workflow validator (jira:workflowValidator).

## The 11 checks
Summary quality, description depth, acceptance criteria, assignee, priority, estimate, open blockers (hard gate capped default 49), subtask progress, freshness (14-day stale), due date, labels/components. Three-valued PASS/FAIL/UNKNOWN, unknowns excluded. Projected scores simulated. Evidence: below 60 rolled over/blocked 83.3% vs 16.7% at 80+ (5x), 7.4 more days.

## Develop
npm install; npm test; forge register; forge deploy; forge install

## License
MIT — see LICENSE.
