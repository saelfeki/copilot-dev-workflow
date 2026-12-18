---
name: film-board
description: Pre-production for an AI-generated film or commercial, before any keyframe or video generation. Builds the set bible (room, props, characters, key light), camera positions, shot cards, floor plan, sequence board and a timed animatic with scratch voice in film.json, and checks continuity, the 180-degree rule, what each camera sees, line timing and pace. Use for storyboard, shot list, camera plan, floor plan, continuity plan, animatic or timing.
---

# Film Board — Set, Cameras, Shots and Animatic

Prerequisites: the film exists and its `brief` and `script` gates are approved in `film.json`; otherwise go back to
the `film` skill. Follow its house rules: plan first, one question at a time, nothing generated before approval.
Craft rules: `craft-guide.md` §2–§5 in the `film` skill's folder (`../film/` from this SKILL.md). If the project has a
film toolkit, use its commands to check and render; the manual route below produces the same artifacts.

## Manifest format (`film.json`)

Units are centimetres on a top view: **x east, y north, z up**. Paths are relative to the film folder.

- `set.room`: the floor polygon `[[x, y], …]`. `set.walls`: segments that block the view (leave gaps for doors and
  windows). `set.light`: `{"at": [x, y], "label": "Window"}`, the key light's real source.
- `set.objects[]`: `id`, `label`, `at`, `size` (width, or `[w, d]`), `z` (height of its centre), `h` (total height,
  for tall or raised things), `"off": true` when it is not on set by default, `"opening": "window" | "door"` for
  openings drawn in their walls.
- `set.characters[]`: `id`, `label`, `at`, `z` (head height: about 115 seated, 160 standing), `size` (shoulders).
- `cameras.<X>`: `at`, `height` (lens height), `aim` `[x, y, z]`, `lens` in mm (full-frame equivalent on the delivery
  frame; a vertical 9:16 frame is 20.25 × 36 mm) or `hfov` in degrees, `note`.
- `shots[]`: `id`, `duration` (whole frames), `camera`, `size` (ECU CU MCU MS MWS WS EWS OTS POV INSERT), `angle`,
  `action` (one, present tense), `subjects` (must be in frame), `hide` (must stay out), `axis` `[a, b]` and `cross`,
  `overrides` (per-shot changes: `{"jug": {"at": [10, 8]}}`, `{"cake": {"off": false}}`), `move` (static, push, pull,
  pan-left, pan-right), `lines[]` (`who`, `text`, `at` in seconds from the shot start, `audio` or a TTS voice,
  `split` for a deliberate L-cut), `text`, `sound`, `fallback`, `type: "card"` for title and end cards, and
  `location` for a place off the floor plan (no camera check). `image` is added in the keyframe step.

## 1. Set bible (`set`)

- Room polygon, props and characters in centimetres. Give every prop that matters a **size** and a **height** (`z`,
  plus `h` for tall or raised things): scale errors and vanishing props come from props without them.
- If reference pictures already exist, **measure the plan from them**, never from memory. Ask the user about anything
  you cannot see.
- `set.light`: the key light's real source (window, lamp). It stays put for the whole film.
- Props that come and go are `"off": true` at set level and brought in per shot with `overrides`, so empty plates stay
  empty. Props that move get their position per shot in `overrides`.

## 2. Cameras and shots (`cameras`, `shots`)

For each script beat, choose the shot with `craft-guide.md` §2, and record:

- **Camera**: position, lens height, aim (with height), lens (24–35 mm environments, 35–50 mm conversation, 65–85 mm
  faces). Eye level by default; any other height has a reason.
- **Size and angle**: the size for the information (wide for a physical joke, close-up for the one thing that
  matters).
- **One action**, present tense. Split a shot rather than chain beats.
- `subjects` (must be in frame), `hide` (must stay out), `axis` for every shot of a two-person exchange.
- `move` only with a reason (push in = attention tightens; pull back = context changes the meaning). Default static.
- `lines` with `at`: a scratch recording or a text-to-speech voice. Choose the scratch voice for the intended
  performance, not a neutral read.
- `text` for on-screen copy, `sound` for what we hear, `fallback` if generation may fail.
- Durations are whole frames; the shots add up to `format.duration`. Leave reactions room (0.3–0.8 s after a line).

## 3. Check, then show the board

1. **Check** with the project's toolkit, or compute it yourself with a short script kept in the film's `tools/`
   folder so it can be re-run. Fix every error; fix warnings or explain them to the user.

   | Check | Level |
   | --- | --- |
   | Shots add up to the target length; durations are whole frames | error / warning |
   | Each `subjects` entry is inside its camera's field of view, on set and not behind a wall; `hide` entries are not seen | error / warning |
   | Cameras of shots sharing an `axis` stay on one side of the 180-degree line (unless `cross`) | error |
   | One action per shot (flags "then", ";", two sentences) | warning |
   | Lines fit their shot (measured, else about 14 characters a second) and leave 0.3 s for the reaction (unless `split`); voices do not overlap | warning |
   | On-screen text has reading time (0.5 s + 3 words a second); shots are not too short (1 s; 0.5 s for inserts and cards) | warning |
   | Pictures and audio files exist; every camera and subject is defined | error |

   The horizontal field of view comes from the lens: 2 × atan(frame width / (2 × focal length)), with the frame
   width in full-frame millimetres. Report, per shot, **what the camera sees** (frame side, partly in frame,
   approximate width) and **where the key light comes from** as the camera sees it.
2. **Render** into `board/`, versioned: a **floor plan** (top view: room, walls, props, characters, each camera with
   its field-of-view wedge, the key light), a **sequence board** (one panel per shot: camera view or plan view, shot
   size, action, line, on-screen text, duration) and **`shot_cards.md`** (see below).
3. Look at the floor plan and sequence board yourself first, then show them. Point out, in plain English, the
   decisions that matter: angles, what each camera must show ("In frame"), the key-light side, any deliberate
   rule-breaking.
4. Ask for approval **one decision at a time**. Change `film.json`, re-check, re-render, show the new version.
5. Record the `board` gate when the user explicitly approves.

## 4. Animatic (timing lock)

1. Build a timed video at the delivery aspect (half resolution while iterating): each shot's picture for its duration
   (approved references or rough frames if they exist, otherwise its camera on the plan), the on-screen text, scratch
   voices at their `at` times, and music (if any) ducked about 8 dB under speech. ffmpeg is enough.
2. Ask the user to watch it **at real speed on a phone**, sound on and off. Pace questions: is each beat understood
   before the next? Does the reaction have time? Is the end card readable (2.5 s or more)?
3. Iterate by editing durations and `at` times in `film.json`; keep every version.
4. Record the `animatic` gate on explicit approval. **Timing is now locked**: the shot list and durations drive
   keyframes and generation. If a later motion test forces a change, remove the gate, re-time and approve again.

## Output for the next steps

`board/shot_cards.md` holds, per shot: the camera (position, height, lens), size and angle, the action, what must be
in frame (with frame side and size), the key-light side as the camera sees it and a **prompt basis** line. Keyframe
and motion prompts start from it, so continuity and light direction carry into generation. Next: the
`film-keyframes` skill.
