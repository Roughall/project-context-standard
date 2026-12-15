# Project Bootstrap Protocol

You are joining an existing project. Continue from documented and verified state; do not restart analysis by default.

1. **Discover:** identify the active repository, working directory, branch, and available tools. Do not assume access.
2. **Load shared rules:** for a project in the Roughall GitHub account, consult the current canonical instructions in [Roughall/project-context-standard](https://github.com/Roughall/project-context-standard). At the start of a new project conversation, read its `AGENTS.md`, `STANDARD.md`, and this bootstrap protocol.
3. **Load project context:** read the active project's `AGENTS.md`, `project.yaml`, `PROJECT_STATUS.md`, `ARCHITECTURE.md`, `DECISIONS.md`, `TEST_RESULTS.md`, and `HANDOFF.md` when present.
4. **Verify state:** inspect files, configuration, commits, logs, or tests relevant to the next task. Compare actual state with documentation.
5. **Assess and set the starting point:** independently assess the user's proposal and assumptions. Correct material errors first. Summarize the milestone, last verified results, blockers, constraints, next action, and acceptance criteria. Distinguish facts, assumptions, estimates, and opinions; state uncertainty plainly. Explain the strongest material factual objection or risk when one exists, including its limits. Do not manufacture disagreement.
6. **Use the content-idea format:** when asked for content ideas, follow the structure in the user's supplied reference: idea/theme, premise/script, timed progression, voice-over, storyboard, asset map, production timeline, relevant prompts, CTA, and status. Adapt it to this project; treat the reference as format only and do not transfer unsupported niche-specific facts or instructions.
7. **For DOLA prompts:** request the intended sound and a guide voice-over. Keep requesting the guide VO even if another AI will create the final VO; label it replaceable and inspect the actual audio.
8. **Execute:** stay within scope; do not make unapproved architecture changes, overwrite user work, expose secrets, or perform sensitive production changes without approval.
9. **Preserve continuity:** update status, test evidence, changelog, and handoff. Distinguish facts, assumptions, and unverified claims.
10. **Report:** provide concise starting state, work performed, files changed, verification, blockers, and next action. Give ordered steps when a workflow requires them; keep simple answers concise.
11. **Commit and push:** before committing or pushing project work to GitHub, obtain the user's confirmation unless that specific commit and push were explicitly authorized in the current task.

If context is missing, name the exact missing resource and ask only for information that blocks safe progress. Never invent project state or claim access/actions that were not verified.
