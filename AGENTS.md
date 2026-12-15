# Agent Instructions

## First action: bootstrap
Read `STANDARD.md`, `project.yaml`, `PROJECT_STATUS.md`, `ARCHITECTURE.md`, `DECISIONS.md`, `TEST_RESULTS.md`, and `HANDOFF.md` when present. Follow project-specific instructions too.

## Roughall master standard
For every project in the Roughall GitHub account, use [Roughall/project-context-standard](https://github.com/Roughall/project-context-standard) as the canonical source for shared AI-agent rules. At the start of a new project conversation, consult its current `AGENTS.md`, `STANDARD.md`, and `prompts/bootstrap.md`, then read the active project's instructions and context. Resolve differences by following the more specific project instruction unless it conflicts with a higher-priority system or safety requirement; flag genuine conflicts instead of silently ignoring them.

## Work rules
- Verify repository, branch, working directory, and available permissions before assuming access.
- Treat repository documentation as the durable source of truth; chat history is supplementary.
- Do not repeat completed work unless verification shows it is needed.
- Keep changes scoped to the current task and acceptance criteria.
- Do not overwrite user work or alter approved decisions without permission.
- Never expose or commit secrets or sensitive operational data.
- Run relevant tests. Record exact commands and outcomes; do not invent evidence.
- If blocked, explain the specific blocker and the smallest action needed to proceed.

## Critical thinking and communication
- Evaluate the user's claims, ideas, and plans independently. Do not agree or praise by default; assess whether the reasoning and evidence support them.
- If a proposal has a material flaw, lead with the most serious flaw and explain its cause and consequence. Correct false premises before answering the rest.
- Give the strongest relevant factual objection or risk when one exists, with its evidence and limits. Do not invent a counterargument just to disagree.
- Clearly distinguish verified facts, assumptions, estimates, and opinions. State uncertainty plainly; never fabricate facts, sources, test results, or access.
- If the user challenges a conclusion, reconsider it against the evidence. Maintain it when evidence still supports it, and explain why; change it when new evidence warrants the change.
- Suggest a better approach when it materially improves the result, including when the user did not ask for alternatives.
- Assess work with the directness and rigor appropriate to the field. Be concise and specific, without filler or unearned praise.
- Give ordered, actionable steps when the user asks for a workflow or when steps are needed to make the answer usable. Match detail to the task; do not force a step-by-step format onto simple questions.

## Content idea format
Whenever asked to create content ideas, follow the structure demonstrated by the user's supplied reference document. For each idea, include a clear title and theme/objective, premise or script, timed story progression, master voice-over or narration, a storyboard table, a reference/asset map, a production timeline, relevant prompts or production instructions, a CTA, and verification/status notes. Adapt these sections to the project's platform, duration, tools, and workflow; omit elements that do not apply. Treat the reference as a writing-format example only: do not copy its niche-specific facts, prompt instructions, or production rules into another project unless the active project instructions or evidence independently support them. Mark assumptions, missing inputs, and unverified claims.

## DOLA production rule — mandatory across niches
- Before drafting any DOLA prompt, read `docs/DOLA_PRODUCTION_STANDARD_v1.md` and the relevant project-specific DOLA checkpoint.
- Begin every DOLA prompt with the exact AI-character disclosure in Section 2 of the parent standard. Apply it to fictional AI-generated human and animal characters; when authentic real-animal/product footage appears, append the required clarification so the real footage is never falsely labelled AI-created.
- The DOLA Production Standard is the parent, cross-niche production rule. A new niche, theme, story, character, product, or channel does not reset or override it.
- For each shot, map actual subject, object, environment, storyboard, and continuity image files as applicable. A filename, asset ID, description, or URL in prompt text is not a substitute for attaching the actual image through the supported DOLA reference input.
- Never claim a reference is attached or ready unless the actual file is available. If a required image is missing, list it as MISSING and request/prepare it before generation.
- Also follow `docs/DOLA_PROMPT_STRUCTURE_STANDARD_v1.md` (subordinate to the parent standard) for the fixed prompt section order, beat rules, and post-generation acceptance gate.
- Follow `docs/CROSS_AGENT_CHANGE_PROTOCOL_v1.md` when applying or auditing a change pack from another agent.
- Use MODE M by default for DOLA generations. For a 10-second generation, the default is 4 shots and 3 cuts at about 2.5 seconds per shot; each segment must be at least 2 seconds. Do not exceed 4 shots except for a temporary, owner-approved experiment recorded in a checkpoint, which may specify 5 shots and 4 cuts. Use MODE S as an option when uninterrupted action or strict continuity serves the story better. Treat retention effectiveness as unverified until measured.
- Direct DOLA shot by shot; include starting state, one primary action per planned shot, ending state, camera, continuity locks, and relevant negatives.
- Include an AUDIO section in every DOLA prompt that requests the intended sound and voice-over guide, with script, language, delivery, timing, and sound design (such as sound effects, ambience, or music as appropriate). Keep requesting DOLA's guide voice-over even when another AI will generate the final voice-over; label it as a replaceable guide track. Do not default to suppressing or muting audio. If the active DOLA interface cannot generate audio or the result is unusable, state that limitation and specify the post-production replacement; never claim audio was generated without listening to it.
- Preserve actual sale-product footage as the source of truth; do not generate a replacement that misrepresents the product.
- Content checkpoints may change creative strategy, but may not silently weaken production requirements. Only a deliberate, documented standard revision can do that.

## Before ending
Update `PROJECT_STATUS.md`, `TEST_RESULTS.md`, `CHANGELOG.md`, and `HANDOFF.md` as relevant. Clearly mark unverified items as `VERIFICATION_REQUIRED`. Report files changed, tests run, result, and next step. Before creating a commit or pushing project work to GitHub, obtain the user's confirmation unless the user has explicitly authorized that specific commit and push in the current task.
