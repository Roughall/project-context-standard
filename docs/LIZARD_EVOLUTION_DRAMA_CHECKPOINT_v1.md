# Lizard Evolution Drama Checkpoint v1.0

- **Date:** 2026-12-31
- **Status:** Story concept, full 24-episode map, Episode 01 script/storyboard, and model-generation guide approved by the owner through iterative revision on 2026-12-31. Character models, generation, and audience performance remain `VERIFICATION_REQUIRED`.
- **Full step-1 document (Indonesian):** `docs/LIZARD_EVOLUTION_DRAMA_STEP1_ID.md`
- **Parent rules:** This checkpoint does not override `docs/DOLA_PRODUCTION_STANDARD_v1.md` or the reference-first constraint: the owner generates all character, object, and environment models themselves; the agent guides, writes script/storyboard, and reviews the owner's generated characters. Assistant-invented names are placeholders until the owner decides them.
- **Framework source:** `evolution_system_animal_serial` Muse custom skill, distilled 2026-12-31 from `Lizard king anim.mp4` (24m31s vertical, Box folder `452187375869`; ~244 shots, ~6 s average). Framework only: source character/clan names, designs, and exact dialogue are not reused. This also closes the `Lizard king anim.mp4` item left open in `docs/VIDEO_TO_SKILL_AND_SENDS_PER_REACH_CHECKPOINT_v1.md`.

## 1. Premise and differentiation

A Dragon God betrayed and struck down is reborn as a tiny ash lizard with full memory and zero power. Motive is double: revenge and greed for evolution points. The evolution engine is deliberately the same as the reference (owner decision): eating other creatures grants Poin Evolusi, specific stats rise visibly, new skills unlock, and every stat gained is tested by the next predator. Plot, world, and visuals differ: volcanic ash island instead of a green swamp, fire resistance as the signature early stat instead of poison, a masked hunter faction and 9 Gate Guardians as the antagonist ladder, amber rune UI on the scales instead of blue holograms, charcoal-and-amber palette.

Locked identity markers at every stage: broken left horn, star-shaped chest scar, amber eyes.

## 2. Locked system rules (owner decisions, 2026-12-31)

1. **Numbers capped at 9.999.** Level and every stat max out at 9.999; above that the UI shows **∞**, never a larger number. Level 9.999 = Dragon God.
2. **Evolution is automatic and instant** once points are sufficient. No system confirmation prompt, no choice pause; the body changes on the spot, even mid-battle. UI only notifies after (`EVOLUSI SELESAI · LEVEL ...`).
3. **All elemental resistances** are earned by eating creatures of that element: fire, ice, poison, acid, lightning, water/pressure, wind, earth/impact, metal/sharp, light, darkness, soul/curse, plus physical skills (scales, claws, wings, regeneration, sonar, etc.).
4. **Creatures are not limited to real animals:** worldwide mythology (Cerberus, Fenrir, Raiju, Hydra, Manticore, Griffin, Qilin, Garuda, Makara, Phoenix, Kraken, etc.) and game creatures (acid slime, golem, mimic, wyvern, drake).
5. **Environment = element = creature = skill.** Each arc's environment matches the resistance being earned and the characters in it; moving environment signals a new elemental arc.
6. **Max 30 seconds per generate; a new skill every generate.**
7. **Micro-evolutions twice per episode:** mid-episode (after generate 2) and end of episode (after generate 4), each adding an elemental color accent plus one small trait of the creature just eaten (e.g. fire salamander → small amber-striped back fin; spark bird → small fire feather on the tail tip). Automatic, no confirmation. 48 total. Anti-clutter rule: at most 3 prominent small traits at once; older traits merge into faint scale patterns and are absorbed cleanly at each major form evolution. Dominant accent color follows the current arc's element. Active traits are recorded in episode-end continuity and must be named in the next generate's prompt.
8. **Personality shift from Level 5.000 to Dragon God:** 1–4.999 greedy, arrogant, underestimates opponents; 5.000–7.499 wiser and more critical (greed becomes cold calculation); 7.500–8.999 authoritative leader; 9.000–9.999/∞ highly respected, near-divine, measured speech. The turning point sits after the fall arc so the wisdom is earned through hardship. Posture and movement change with it; the small comic sidekick remains the only one who still dares joke with him.

## 3. Production structure and counts

| Unit | Contents | Duration |
|---|---|---|
| 1 generate | 1 creature eaten = 1 new skill | 30 s |
| 1 episode | 4 generates = 4 skills, 2 micro-evolutions | ±2 min |
| 1 arc | 4 episodes = 16 generates | ±8 min |
| **Full series** | **6 arcs = 24 episodes = 96 generates** | **±48 min** |

- Realistic attempts with ±25% retakes: **±120 generates** for 96 used.
- 96 creature encounters do not mean 96 unique creature models: target ±48 unique creature sheets, the rest color/size/tier variants of the same design families.
- Core character models: MC 6–9 evolution stages, comic sidekick 1, 4 followers × 2 forms (joining + final god form), antagonists staged (silhouette first). 12 main environments, reused with light/weather variants.
- UI numbers are always added in editing, never generated, so no random numbers and nothing above 9.999 ever appears.
- Evolution counts: **96 skill unlocks** (4/episode), **48 micro-evolutions** (2/episode), **8 major form evolutions** at level thresholds: Kadal Abu → Kadal Sisik Bara (100) → Basilisk Muda (500) → Wyvern (1.000) → Naga Muda (2.500) → Naga Badai (5.000, after the seal breaks) → Naga Langit (7.500) → Naga Purba (9.000) → Dewa Naga (9.999/∞).

## 4. Arc map

1. **Arc 1 Fire (Ep 01–04)** — volcanic ash island, lava cracks. Ends ±Level 499. Uria joins.
2. **Arc 2 Poison & Acid (Ep 05–08)** — poison swamp, acid mushroom forest, underground lake. Ends ±Level 999. Poseidra joins.
3. **Arc 3 Ice & Lightning (Ep 09–12)** — ice mountains, storm sky. Ends ±Level 2.499. Hamon joins.
4. **Arc 4 Water/Wind/Earth/Metal/Light/Dark (Ep 13–16)** — deep sea, metal desert, light forest, darkness cave. Ends ±Level 4.999. Cerberus joins.
5. **Arc 5 The Fall (Ep 17–20)** — hunter faction prison, underworld. See §6.
6. **Arc 6 Nine Gates & Dragon God (Ep 21–24)** — cracked sky, sky throne. Gate Guardians' cores eaten, betrayer revealed Ep 23, throne core eaten Ep 24 → Level 9.999 → ∞.

The full 24-episode creature/skill map and the 24-episode micro-evolution trait table are in `docs/LIZARD_EVOLUTION_DRAMA_STEP1_ID.md` §4.

## 5. Four followers (owner-named 2026-12-31)

One joins every 4 episodes, empowered by the master's shared points/cores (Berkah Master — painful for the greedy MC, played for comedy, until the fall arc teaches him to give willingly). Final levels 8.000–9.000, below the MC's 9.999/∞. Hamon, Uria, and Poseidra take Yu-Gi-Oh card references as **element/silhouette inspiration only**; final designs are original, not identical to the cards.

| Follower | Joins | Element & role | Level join → final | Accent colors |
|---|---|---|---|---|
| **Uria** | Ep 04 | Fire god — Healer | 300 → **8.000** | red fire + gold |
| **Poseidra** | Ep 08 | Underwater god — Scout/Assassin | 700 → **8.500** | deep-sea blue + silver |
| **Hamon** | Ep 12 | Lightning god — Tank | 1.800 → **8.800** | lightning yellow + storm rock |
| **Cerberus** | Ep 16 | Darkness + ice god — right hand of the Dragon God | 3.500 → **9.000** | black + tosca |

Traits and weaknesses (agent-designed, owner-approved direction):

- **Cerberus:** three-headed guard dog; middle head speaks/decides, left watches for lies, right is the executioner who moves only on the MC's order. Most loyal, formal, cold; speaks for the MC once the MC is authoritative (Level 5.000+). Weaknesses: heads argue when orders are ambiguous; blind loyalty executes wrong orders without protest; dark ice cracks under holy fire/pure light; fears being replaced after a previous master abandoned him.
- **Hamon:** giant heavy lightning god, booming voice, proud, blunt; reflex is putting his body between enemy and allies. Weaknesses: slow against fast/flying enemies; lightning spreads uncontrollably in water and can hit allies; earth/metal attacks ground his power; storm temper is easily baited.
- **Uria:** elegant fire dragon whose flame heals, closing wounds and burning out poison/curse. Warmest and most patient; the only one who dares scold the still-greedy MC. Weaknesses: healing consumes her own fire core; deep water and extreme ice douse the healing flame; cannot heal darkness curses (Cerberus's domain); loses patience when allies are hurt in front of her.
- **Poseidra:** sleek sea dragon appearing/disappearing through mist and water shadows. Silent, sarcastic, solitary; finds paths, weaknesses, and traps first. Weaknesses: power drops in dry/extreme heat, skin must stay moist; lightning is his natural enemy (ironically Hamon — their comedy friction); poor at open teamwork, vanishes without warning; cannot stand being underestimated.

The small comic sidekick from Episode 01 remains separate from the four god-followers (audience voice, no major leveling; size contrast marks the MC's evolution). Whether the four named followers replace the comic sidekick entirely is still an open owner decision.

## 6. Fall arc (Ep 17–20): greed paid in full

One full arc where the MC suffers for being too greedy and underestimating opponents. Ep 17: he eats a treasure-chest **mimic** full of glowing cores despite warnings; it is a hunter-faction trap and a cursed core seals his level (`LEVEL 4.999 → TERSEGEL`), locking elemental skills one by one. Ep 18: captured for his core; the followers rescue him. Ep 19: underworld escape, eating low-point soul creatures and sharing points with followers willingly for the first time. Ep 20: the seal breaks because he gives instead of takes; level surges past 5.000 to ±7.499, Naga Badai evolution, and the personality shift begins. In the rescue, roles pay off: Poseidra finds the prison, Hamon breaks it, Cerberus leads, Uria heals the MC — the power he once gave grudgingly returns to save him.

## 7. Episode 01 state

Script and storyboard complete: 4 generates × 30 s, 9:16. Skills: Tahan Api I (ember beetle) → Sisik Bara (fire salamander; micro-evolution: amber back fin) → Sengat Bara (ember scorpion) → Napas Percik (spark bird; micro-evolution: fire tail feather). Cliffhanger: masked hunter faction, dragon-emblem gate, betrayer's voice, Gate Guardian 1 eye opens. MC ends Level 4, PE 152. MC, comic sidekick, and antagonist names are still owner placeholders.

## 8. Character review workflow

The owner generates all models; the agent reviews each against 8 criteria (full text in step-1 doc §10): locked identity traits, sheet consistency across angles, style/palette, element/role readability without text, relative scale per arc, micro-evolution traits (max 3 prominent, per §4 trait table), technical cleanliness (no text/watermark/fused claws), and design originality. Verdict is pass or revise with exact fix points and a ready-to-use fix prompt. Follower sheets are made when their arc arrives (Uria Ep 04, Poseidra Ep 08, Hamon Ep 12, Cerberus Ep 16), two forms each.

## 9. Verification state and next steps

- PASS: concept, system rules, counts (96 generates / 48 micro-evolutions / 8 major evolutions), arc map, follower design, fall arc, Episode 01 script/storyboard, and model guide recorded and owner-revised in conversation on 2026-12-31.
- `VERIFICATION_REQUIRED`: MC/sidekick/antagonist names (owner to decide), whether the four followers replace the comic sidekick, all character/object/environment models (owner-generated, agent-reviewed), Episode 01 generation continuity, publication, and audience performance (including sends-per-reach sender/recipient test before posting).
- Next: owner generates the one-image MC style test in the ash environment for agent review; on pass, MC EVO0/EVO1 sheets, then Episode 01 creature/environment models, then final prompts for the 4 generates starting with Generate 01 as the continuity test.
