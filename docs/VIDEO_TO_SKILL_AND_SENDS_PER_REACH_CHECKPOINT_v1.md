# Video-to-Skill and Sends-per-Reach Checkpoint v1.0

- **Date:** 2026-12-31
- **Status:** INTERIM checkpoint. Two Muse custom skills installed and discovery-verified; audience performance and repeatability on long material remain `VERIFICATION_REQUIRED`
- **Source folder:** Box folder `452187375869`
- **Parent rules:** This checkpoint does not override `docs/DOLA_PRODUCTION_STANDARD_v1.md` or the reference-first constraint in `docs/CUPANG_HIDDEN_SACRIFICE_STORY_CHECKPOINT_v1.md`.

## 1. What was studied

Two short reference videos uploaded by the owner on 2026-12-31 were examined frame by frame with their burned-in captions:

- `skill.mp4` (26 s, 720x1280): any YouTube video can become an agent skill. Grab the free video-to-skill repo, paste a video link, the agent reads the transcript and writes a reusable `SKILL.md`, later work follows the learned framework, and podcasts and long courses work too.
- `hits.mp4` (41 s, 720x1280, seo.bros clip): going viral depends on sends per reach, not follower count. One hundred viewers with ten senders is a really good video. Before posting, know who would send the video and who they would send it to.

A third upload in the same folder, `Lizard king anim.mp4`, has not been studied yet; its purpose is unstated.

## 2. Skill installed: video_to_skill

Installed as a Muse custom skill at `~/workspace/custom-skills/video_to_skill/` (`SKILL.md`, `skill.yaml`, `references/sources.md` with timestamped citations from `skill.mp4`). Discovery verified: skill search returns it first for video-to-skill queries.

Method recorded in the skill:

1. Inventory every accessible item first; record missing or failed items instead of dropping them silently. Stop at paywalls, DRM, or logins the owner has not provided.
2. Extract evidence: captions or transcript first, chunked transcription when absent, contact-sheet frames scaled to duration, denser frames around demonstrations and on-screen text, all aligned on one timeline.
3. Distil the framework, not the transcript: principles, ordered steps, decision rules, examples, mistakes, checks. Separate demonstrated method from opinion and promotion; mark unproven claims as unproven.
4. Author and install into `~/workspace/custom-skills/<skill_name>/` with a `skill.yaml` descriptor and `references/sources.md` timestamp citations for every load-bearing instruction. Adaptations by the agent are labelled as adaptations.
5. Review against the evidence timeline, verify discovery with skill search, and report concrete coverage numbers and gaps before calling a skill installed.

Adaptation note: the reference video targets Claude Code and its `.claude/skills/` folder, using the Lum1104/video-to-skill repo. That repo's code was not run or copied; the method was authored from the video itself and adapted to Muse custom skills. Running the original engine remains an owner decision.

## 3. Skill installed: viral_sends_per_reach

Produced by applying `video_to_skill` to `hits.mp4` (41 frames at one frame per second plus captions). Installed at `~/workspace/custom-skills/viral_sends_per_reach/` with timestamped sources; discovery verified first for sends-per-reach and viral-without-followers queries.

Framework recorded in the skill:

- Judge viral potential by sends per reach (viewers who send the video to a friend, divided by viewers), not by follower count. Followers are the light side of the seesaw; the content is the heavy side.
- Pre-post test: write down who would send this video, who they would send it to, and what problem or moment makes the send feel necessary. A concept that cannot name a specific sender and recipient gets revised or rejected.
- Design the hook and scenes around the recipient's problem, with an explicit in-story send moment. A send-to-a-friend CTA outranks like and follow CTAs for this metric.
- Cupang adaptation: every script carries a concrete sender/recipient pair (for example, a beginner whose betta is lethargic sending to a friend who just bought one), one video solves one recipient's one problem, and the closing names who must receive it and why now.
- Measure sends per reach per posted video, compare against the owner's own videos, repeat the sender/recipient patterns with the highest ratio, and change one variable per iteration.

Claim limits recorded in the skill: the source asserts sends per reach is a key factor without showing platform data, so it is a working hypothesis to test against the owner's own account data. The 100-viewer / 10-sender figure is the source's example of a really good video, not an official platform threshold. The skill raises send probability; it does not promise distribution.

## 4. Verification state

- PASS: both skills installed and returned first by skill search for their trigger queries on 2026-12-31.
- PASS: `viral_sends_per_reach` is itself the first end-to-end run of `video_to_skill` on a 41-second source.
- `VERIFICATION_REQUIRED`: applying the sender/recipient test to existing cupang scripts (09, 20, 01 are the pending candidates), any sends-per-reach measurement on published videos, `video_to_skill` on long material such as a podcast or course, and the purpose and study of `Lizard king anim.mp4`.

## 5. Next steps

1. Audit cupang scripts 09, 20, and 01 against the sender/recipient test before final generation, or revise their hooks and send moments where the pair is vague.
2. Decide whether `Lizard king anim.mp4` becomes the next video-to-skill source.
3. Record sends and reach for the first published videos so the sends-per-reach hypothesis is tested on the owner's own data.
