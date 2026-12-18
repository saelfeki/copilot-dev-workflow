---
name: film
description: Develop or review a scenario for a documentary, commercial or fiction film made with AI image, video and voice models; start, resume or check a film project. Sets up the film folder from templates (manifest, brief, script), shows the next production step and records approvals at each gate. Use for film ideas, treatments, scripts, production status or approvals.
---

# Film — Story, Status and Approvals

A gated method for short films and commercials made with AI image, video and voice models. Each step is planned,
shown and approved before anything is generated for the next one. Three skills cover pre-production: `film` (this
one: story, brief, script, status), `film-board` (set, cameras, shots, animatic) and `film-keyframes` (look, cast,
start pictures). The craft guide covers the steps after them.

**Reference files** sit next to this SKILL.md; the other film skills point here too.

| File | What it holds |
| --- | --- |
| `craft-guide.md` | Craft rules from idea to delivery (§1–§7), techniques, award-winning references, sources |
| `scenario-development.md` | Developing, testing and revising a story before the script: documentary, commercial, fiction |
| `templates/brief.md`, `templates/script.md`, `templates/film.json` | Starting files for a new film |

**Project tooling comes first.** If the project has film instructions, a film toolkit (for example a CLI that checks
the plan, renders boards and records approvals) or film skills of its own, use its commands and file formats. The
gates and house rules below still apply.

## House rules (every film, every step)

1. **Explain the plan first**, then show intermediate results (boards, contact sheets, before/after images) for
   validation.
2. **Ask one question at a time** (`ask_user`, one field), with your recommendation as the default.
3. **Nothing is generated before its step is approved.** No keyframes before the board and animatic, no video before
   the keyframes. Estimate the cost of every paid batch before running it.
4. **Never overwrite a version:** write `_v1`, `_v2`…, and keep candidates until delivery.
5. **Finish at the delivery resolution** (1080×1920 for 9:16, 1920×1080 for 16:9) and review at real speed on a phone,
   sound on and off.
6. **Never print or copy API keys;** read them from the environment or a git-ignored `.env`.
7. Be concise and plain. Continuity is reviewed closely: props, hands, seating, light side, timing.

When the client delegates ("choose for me"), keep the gates: decide from measurements (contact sheets, transcripts,
timing, loudness), say why, and record the approval as self-approved. Keep showing the results.

## Ideas and scenario revisions (no film folder required)

Use `scenario-development.md` before presenting ideas, including on "try again" or a rejected pitch. Start from the
user's actual assignment, choose the documentary, commercial or fiction approach, and run the editorial read before
recommending anything. For comic spots, `craft-guide.md` §1b adds comedy techniques; it is not the documentary format.
For a separate editorial read, the user can select the `agent-smith:story-editor` agent (`/agent`); it applies the
same method and is not required. Stay at this stage while brainstorming: no title questionnaire, folder, render or
approval merely to explore an idea.

## Start a new film

1. Ask, one at a time: working title; the film's folder; format and length (e.g. 9:16, 20 s); the **final dialogue
   language(s)** (lips are generated in that language; dubbing later never matches).
2. Create the folder with the project's toolkit if it has one. Otherwise copy the three templates into it, fill in
   the title, format and languages in `film.json`, and create the subfolders listed under *Film folder*.
3. **Scenario:** carry forward the treatment the user chose. If there isn't one, use the ideas step above; don't
   promote your own recommendation to a client choice.
4. **Brief** (`brief.md`): fill it with the user one question at a time, applying `craft-guide.md` §1 (one message,
   one idea, works on mute, only the claims the brief allows). Show the completed brief; record the `brief` gate when
   the user explicitly approves.
5. **Script** (`script.md`): carry the treatment's cause-and-effect or evidence chain into visible beats. Use only the
   template prompts that fit the form. Picture first, one action per beat; for comedy, hook → heighten ×2 → reversal
   → payoff → button. Read every line aloud against its beat and cut lines that explain the joke. Every language
   needs a native-speaker check (ask the user who does it). Record the `script` gate the same way.
6. Continue with the `film-board` skill.

## Gates and approvals

In order: `brief`, `script`, `board`, `animatic`, `look`, `keyframes`, `motion`, `voice`, `edit`, `sound`, `delivery`.
Record a gate in `film.json` → `gates` only after the user explicitly approves it:

`"gates": {"brief": {"date": "2026-01-15", "note": "Claims checked against the label"}}`

Add `"self": true` when the client delegated the decision. If an approved step must change (for example the timing
after a motion test), say so, remove that gate, name the later approvals it affects, and approve again after review.

## Resume or check a film

Read `film.json` (gates, shots, picks) and the latest versions in `board/`, `keyframes/` and `edit/`. Tell the user
the last approved gate, the next decision and what it needs, then propose the next step.

## Steps and where they are covered

| Step | Covered by | Output |
| --- | --- | --- |
| brief, script | `film` (this skill) | `brief.md`, `script.md` |
| board, animatic | `film-board` | set, cameras and shots in `film.json`; floor plan, sequence board, shot cards; timed animatic |
| look, keyframes | `film-keyframes` | look in `film.json`; staging sketches, plates, character sheets, end card, start/end pictures |
| motion | `craft-guide.md` §4 | several takes per shot, contact sheets, picks with in-points in `film.json`, rough cut |
| voice | `craft-guide.md` §4, §6 | directed auditions, each measured against its slot and transcribed; picks |
| edit | `craft-guide.md` §5, §7 | picture lock, typeset titles, matched grade, one grain |
| sound | `craft-guide.md` §6 | dialogue first, synced effects, room tone, ducked music, −14 LUFS / −1 dBTP |
| delivery | `craft-guide.md` §7 | QC at real speed; master, upload and light versions; captions, cover, README |

For steps without a skill, follow those sections, keep versioned files and record the gates the same way. After
delivery, add the film's lessons (what cost a retake, what saved time) to the project's lessons file so the next film
starts from them.

## Film folder

`film.json` (single source of truth: format, gates, set, cameras, shots, look, picks) · `brief.md` · `script.md` ·
`refs/` (reference pictures, real product photos) · `board/` (plans, boards, animatics) · `keyframes/` (`approved/`
tracked in Git, `candidates/` local) · `takes/` · `audio/` · `edit/` · `exports/` · `review/`.
