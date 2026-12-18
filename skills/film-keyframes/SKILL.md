---
name: film-keyframes
description: Look development and keyframes for an AI-generated film or commercial, after the animatic is approved. Decides the visual style and cast, writes the look into film.json, renders camera-accurate staging sketches, generates empty set plates, character sheets and per-shot start/end pictures with an image model (for example GPT-Image or FLUX) using the sketches as composition references, and reviews them as a sequence. Use for style frames, look, character sheets, empty plates, keyframes, start frames or end frames.
---

# Film Keyframes — Look, Plates, Characters and Start Pictures

Prerequisites: the `animatic` gate is approved in `film.json`; otherwise go back to the `film-board` skill. Follow the
`film` house rules: plan first, one question at a time, show every result before the next stage, never overwrite a
version. Craft rules: `craft-guide.md` §2–§4 and §7 in the `film` skill's folder (`../film/` from this SKILL.md).

**Generator.** Use the project's image generator if it has one. Otherwise call the image model the project has access
to (for example GPT-Image, which accepts several reference images, or FLUX with seeds), reading the key from the
environment. Either way:

- Write each request to `keyframes/keyframes.json`: `id`, `prompt`, `refs` (in order), `size`, number of variants.
- Write each result to `keyframes/candidates/<ID>_g<n>.png` with a sidecar `.json` (prompt, refs, model, size, cost),
  and skip finished candidates on a re-run.
- **Estimate every batch before running it** (pictures × the provider's current price) and say it.
- Generate 2–3 variants per request, at the delivery aspect and as large as the model allows.
- Copy approved pictures to `keyframes/approved/` (tracked in Git); candidates stay local.

## 1. Look decisions (one question each)

1. **Visual style** (e.g. photoreal blockbuster, natural photoreal, stylised 3D). Recommend the style that serves the
   idea; photoreal pairs best with real product photos.
2. **Cast**: new characters or a returning family. Check story continuity before reusing anyone.
3. Write the answers into `film.json` → `look`: `style`, `set` (one paragraph describing the whole location: all
   rooms, materials, which way the windows face) and one entry per lighting state (e.g. `night`, `morning`). Every
   prompt is assembled from these texts, so the whole film shares one description.

## 2. Staging sketches

Render, through the exact camera of `film.json` (position, height, lens, tilt), a perspective sketch of walls,
openings, furniture and figures into `board/sketches/`. Use the project's toolkit if it does this; otherwise write a
short pinhole-projection script in the film's `tools/` folder (props as boxes from `at`, `size`, `z` and `h`; figures
as simple bodies with heads at `z`). An empty version keeps only permanent set dressing.

**Look at every sketch before generating:** it shows what the camera will really frame and reveals staging problems the
floor plan hides (a character hidden behind others, guests too close to the lens, a prop that should not exist yet, a
prop without a height drawn as a block from the floor). Fix positions in `film.json`, re-check, re-sketch.

## 3. Empty plates (style frames)

- One plate per location and lighting state, from the cameras that matter; add a plate-only camera when an important
  wall is never seen (e.g. a reverse angle).
- Request: the empty sketch as the only reference; prompt = *"Image 1 is ONLY a staging sketch: copy its camera
  position, height, lens perspective and where the walls, doorways, windows and furniture are. Do NOT copy its flat
  colours, labels, grid lines or drawing style."* + `look.style` + "empty of people" + `look.set` + **THIS VIEW** (what
  is where: foreground, left, right, far wall) + the lighting state, with the key light's side as the shot cards give
  it.
- Review sheet: the sketch beside the variants (`review/plates_vN.jpg`). **Check continuity against the plan, not just
  beauty:** models widen the view and add rooms or furniture the camera cannot see (a kitchen through a doorway that is
  behind the camera, a fridge on the wrong wall). Recommend the variant that obeys the plan. Later pictures of the same
  room use the chosen plate as their location reference.

## 4. Character sheets

- One sheet per character (and per wardrobe state, e.g. pyjamas / work clothes): full body front, three-quarter and a
  head close-up on a plain mid-grey background, even soft light, the same face across views. Describe age, build,
  face, hair, wardrobe and attitude in words; no celebrity likenesses.
- Groups that must match (three identical guards) come from one design.
- Review and approve each sheet; it becomes the identity reference for every shot of that character.
- Record crops of each sheet in `look.characters` (`front`, `head`; find the panel borders first).

## 5. Product and real assets

- **Products are real photos**, never redrawn by a model: no generated label, pack or logo. Close-ups are composited
  (real cut-out + generated detail); end cards are built from layers and typeset.
- **Software products: record the real app** at the delivery size and composite or cut it in. If waits make dead air,
  record the real responses once and replay them at production speed. Never mock the numbers: the screen writes the
  copy, so on-screen text and narration follow what the app really showed.
- When the film shows the product reacting to a picture (a scan, a recognition), run the candidate pictures through
  the real product before choosing one.

## 6. Keyframes per shot

- Give each shot a `keyframe` spec in `film.json`: `light` (a lighting state), `plate` (+ `plate_crop`), `cast`
  (+ `count` for identical copies), extra `refs` each with a stated `role` (e.g. the product), `describe` (what the
  first frame shows) and, if needed, `rules`.
- Assemble each request (the project's toolkit may do it): refs in order = latest sketch, plate, two crops per
  character, extras. The prompt states each image's single role, then `look.style` and `look.set`, then the shot card
  (size, angle, lens, height, tilt, first-frame action, what is in frame and where, light and key-light side). **Read
  one full prompt before generating:** "partly in frame" on a speaking character means the staging needs a fix.
- **Describe physics, not appearance from the camera:** "we see only the back of the phone" makes a model aim the lens
  at the viewer; "the phone is tilted down over the plate, its lens facing the food" works.
- **Text on screen or in the set** (calendars, labels, buttons, displays) is typeset and composited afterwards; ask the
  model for a blank surface.
- Check every variant: identities match the sheets, props on their marks, light from the stated side, no invented text
  or brands, hands and contact points plausible (small details touch a surface), devices facing the right way.
- After 2–3 failed attempts, stop rewriting the prompt: simplify the shot, split it, or composite it.
- Record each pick in `film.json` → `shots[].image`. Re-render the sequence board and the animatic with the real
  pictures and review the sequence, not shots one by one.

## 7. Approvals

- `look` when plates, character sheets and product assets are approved.
- `keyframes` when every shot has an approved start picture (and an end picture where the exact last frame matters),
  reviewed in the sequence board and the picture animatic.
- Next: motion (`craft-guide.md` §4). One generation per shot from its start picture, the prompt describing the motion
  only; several takes and models per shot; contact sheets; picks with in-points recorded in `film.json`.
