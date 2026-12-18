# Craft guide: what makes a short film look professional

The research behind the film skills, condensed into rules. Every rule says **where it is applied** (skill, check or
human review). Sources are at the end. These are defaults to break on purpose, never by accident.

The one idea behind all of it: **professional means controlled**. Each shot is chosen for what it must communicate,
lit from a believable source, cut for a reason and finished consistently. Cinematic effects added on top do not fix a
plan that was never designed.

---

## §1 Idea, brief and script

Before pitching or revising a scenario, use the [story development guide](scenario-development.md). It distinguishes
a documentary investigation from a commercial demonstration or a work of fiction. The comedy pattern below is optional.

- **One idea, one message.** The brief states the message in one sentence and the idea (the situation that
  dramatises it) in another. Award-winning work is one strong idea carried by every department.
- **Specific beats generic.** Real, specific human detail is more convincing than generic heroic imagery
  (*Super. Human.*).
- **Setup → discovery → reaction.** Each beat must be understood before the next begins. Comedy lives in the
  reaction; give it time.
- **Works on mute.** Social video is often watched without sound: the picture carries the story, the sound
  enriches it.
- **Meaning comes from juxtaposition** (Kuleshov): a look, what is looked at, the reaction. Plan these triples instead
  of explaining with dialogue.
- **Decide the final language of the dialogue now.** Generated lips speak one language; dubbing later never matches.

### §1b Writing a funny spot

Humour sells (Kantar: the share of ads using humour fell from 53 % to 34 % since 2000 despite its proven
effectiveness; System1: 75 % of the 2024 US and UK Cannes Lions winners used it; Cannes Lions added a Humour category
in 2024). It is built, not improvised:

1. **Truth first.** One product truth (what it really does) and one human truth (a real, specific behaviour). For a
   cordless vacuum: light enough to grab for a single crumb, so the mess never builds up; and our habit of leaving
   crumbs until the weekend.
2. **Premise = base reality + one unusual thing** (UCB, *Comedy Improvisation Manual*). For a comedy brainstorm,
   explore several "What if…" premises before judging; increasing the count is not a remedy for a rejected direction.
3. **Find the game and heighten it.** The game is the pattern behind the unusual thing. Repeat it with variation, a
   step bigger each time; **rule of three**: two beats set the pattern, the third breaks it.
4. **Shape for 15–30 s:** hook (the unusual thing in the first frame, 0–3 s) → heighten ×2 → **reversal** (the twist;
   often big defeated by small) → product payoff → **button** (one last small laugh after the logo, often a callback).
5. **Timing is written, not hoped for:** a straight character against a comic one (deadpan), the reaction shot
   (Kuleshov), a beat of silence before the reveal. The laugh is in the reaction.
6. **Punch-up:** read it aloud at real speed, cut every line that explains, test it muted on three people.

**Filters every premise must pass**
- **The joke restates the benefit.** If the product can be removed and the joke still works, the humour is decoration
  and will not be remembered with the brand.
- **Benign violation** (McGraw & Warren): comedy is a threat made harmless. If the subject disgusts (insects, mould),
  make it a character, never a swarm; no gore, no cruelty to people.
- **Works on mute:** the gag is visual; words only add to it.
- **Producible:** short single-action shots that AI generates well; one hard effect at most.
- **Claims:** only what the brief allows.

**Techniques to pick from:** mock-epic (huge treatment of a tiny thing), status flip, deadpan, escalation,
misdirection and reversal, exaggerated consequence (Snickers' « You're not you when you're hungry »), specificity,
callback, sight gag, understatement.

*Applied in:* the `brief.md` and `script.md` templates and the `film` skill's script step (premise list before the
script).

## §2 Camera, angles and composition

- **Choose the angle for the information, not for variety.**

  | Shot | Use it to |
  | --- | --- |
  | Wide (WS) | establish who is where; show a physical joke whole |
  | Medium (MS) | expression and body together; the workhorse |
  | Close-up (CU), insert | isolate the one thing that matters: a look, a hand, the product |
  | Over the shoulder (OTS) | place two people in one relationship |
  | Eye level | natural, believable people (the default) |
  | Low / high / overhead | presence / vulnerability / pattern and layout; use deliberately |

- **Lens and distance.** Around 24–35 mm (full-frame equivalent) for environments, 35–50 mm for conversation,
  65–85 mm for faces. *Distance* sets perspective: a camera too close makes hands and noses huge. Measure lenses on
  the delivery frame: a vertical 9:16 frame is 20.25 × 36 mm in full-frame terms, so the horizontal field of view is
  2 × atan(20.25 / (2 × focal length)), narrower than the same lens in 16:9.
- **One point of attention per shot.** Brightness, contrast, focus and placement all point to it.
- **Depth in layers** (foreground, subject, background), without foreground clutter over the action.
- **Looking room and negative space** toward the gaze or the movement. Thirds create breathing room; symmetry
  creates order and deadpan. Choose one on purpose.
- **Vertical 9:16:** keep faces and products in the middle band; keep text and products clear of the platform's
  overlays, about the top 14 % (status bar) and the bottom 35 % (captions, buttons).
- **180-degree rule.** Cameras stay on one side of the line between two people, so screen direction holds. Cross
  only deliberately.
- **Continuity is geometry.** What a camera sees follows from where it stands: if the coffee pot is on the table and
  in the field of view, it is in the shot.

*Applied in:* the `film-board` skill. Its checks flag crossings of the 180-degree line and subjects outside a camera's
view, and each shot card lists what the camera must show ("In frame"), with frame side and size. Human review of the
sequence board.

## §3 Lighting and art direction

- **Motivated light.** The key light comes from a source that exists in the world (window, lamp, door) and stays
  on the same side of the room in every angle.
- **Lighting does three jobs:** model shape with shadow, separate the subject from the background, and set how deep
  the shadows go (mood).
- **Shape, don't flatten.** Some shadow gives volume; even light everywhere looks cheap. **Negative fill** (taking
  light away on the shadow side) is often better than adding light.
- **Soft is about size, not diffusion:** a source that is large relative to the subject gives soft edges.
- **Separation:** light against dark or dark against light, behind the subject.
- **Protect highlights** on skin, glass and metal; waxy skin and blown reflections read as fake.
- **A restrained palette:** wardrobe, walls, props and product coordinated; remove distracting objects rather than
  blurring them.
- **Depth of field serves the story:** a visual joke with several objects needs them readable.

*Applied in:* `film-board` (`set.light`; every shot card states the key-light side as the camera sees it, e.g. "side,
frame right"), then the `film-keyframes` look and keyframe steps (style frames; light state in every prompt).

## §4 Performance and motion (generation)

- **One action per shot.** Complex hand-object interactions and a moving camera at the same time multiply failures.
- **Move the camera only with a reason:** push in when attention tightens, pull back when new context changes the
  meaning. A locked camera is a valid, often better, choice.
- **Spell out contact and gaze** ("the tip touches the top of the dot", "she keeps her eyes on the book").
- **Direct the performance, not the words:** intention, attitude and intonation (see §6).
- **Compare models per shot** with the same picture and prompt, generate several takes, and judge at real speed on a
  phone. Choose by shot, not by brand.

**From experience**
- **An event that must happen during a take needs a start picture without it,** plus a prompt that times it ("first
  second calm, then a flash…"). With the event already in the start picture, the model only drifts it.
- **Organic motion is generated, not animated in code:** a crawling insect or a pushing hand animated by code reads
  as fake.
- **Generate a little longer than the shot** and re-time in the edit: 2× for a fast insert, slow motion with frame
  interpolation for a hero move.
- **Expect 3–5 takes for interaction shots.** Review takes as contact sheets beside the start picture, then in place
  in a rough cut; find in-points by measuring the action (a light change, an audio peak, the first lip movement)
  instead of guessing.
- **Models invent:** text on screens and displays, glows, extra objects, and speech in a take's own sound. Check every
  screen surface and transcribe the sound before keeping it. When the same invention appears in every take, pick the
  smallest and clean it in the edit.
- **Write comic aggression as play** ("lobs her slipper underhand… a light-hearted comic moment"); content filters
  refuse violent verbs and poses even in a comedy.

*Applied in:* the `film-board` checks warn when an action holds several beats ("then", ";", two sentences). Motion
step: several takes and models per shot, contact sheets, a real-speed review reel.

## §5 Editing and pace

- **Murch's Rule of Six** (in order): emotion, story, rhythm, eye trace, 2-D screen direction, 3-D continuity. When
  you must sacrifice, sacrifice from the bottom.
- **Pace is when information arrives, not how often you cut.** Cut to introduce information, shift attention or show
  a reaction.
- **Hold reactions:** try 0.3–0.8 s after a line or a reveal; a deadpan stare can hold longer. Test in frames, not
  seconds.
- **Match on action:** continue the same movement across the cut (position, speed, direction).
- **Eye trace:** put the next important thing where the eye already is.
- **J- and L-cuts:** the next sound before its picture, or the last sound over the next picture. Smoother than
  visual transitions.
- **Straight cuts by default;** dissolves, whips and speed ramps only with a purpose.
- **Readable text:** about 3 words a second plus half a second; end card at least 2.5 s.

*Applied in:* the animatic (`film-board`) is where pace is decided, before generation. Its checks flag lines that
overrun the cut (unless marked as a deliberate L-cut), less than 0.3 s after a line, short shots and unreadable text.
Edit step.

## §6 Sound

- **Dialogue first:** clear, natural, and in the right perspective (a wide shot sounds farther than a close-up).
- **Synchronised physical sound** (foley) sells realism more than music does; real recorded or generated-native
  sound beats synthetic.
- **Room tone everywhere:** no dead silence between lines; silence is a choice, as a beat.
- **Music has a place,** not a carpet: under the setup, out before the joke, back for the sign-off; ducked under
  speech.
- **Loudness:** social −14 LUFS integrated, true peak −1 dBTP; check on a phone speaker.

**From experience**
- **Never accept a neutral read.** Direct the situation, the attitude and the intonation, then measure each take
  against its slot and transcribe it before anyone listens.
- **Generated speech mispronounces names:** fix brand and technical words with SSML (a short break, an alias) or an
  approved recording of the name, and transcribe again.
- **Level each generated take's own sound shot by shot;** it varies by tens of decibels. When a generated line is
  muted, fill the hole with the shot's own quietest second, looped with crossfades.
- **Keep the voice about 10 dB above the music** in dense passages; duck further if a line still sinks.
- **Transcribe the final mix line by line,** not as one file: long silences confuse language detection.
- **License or compose the music.** Real songs need composition and master licences; never imitate a famous artist.

*Applied in:* the animatic (scratch voices on their shots, music ducked under speech); the voice and sound steps.

## §7 Finishing and delivery

- **Finish at delivery resolution** (1080×1920 for 9:16). Upscaling cannot restore detail thrown away earlier.
- **Match before you grade:** balance exposure, white balance, saturation and skin tones against one hero shot, then
  apply the look to everything at once.
- **Consistent texture:** one grain, one sharpness, one black level for all shots.
- **Check at real speed, on a phone, sound on and off;** sampled frames hide two-frame glitches.

**From experience**
- **Match shots with luma-only curves;** RGB curves that lift contrast also push colour.
- **Typeset titles properly:** apply the font's kerning (some image libraries ignore it), and put text over busy or
  dark footage on an opaque plate in a brand colour.
- **Check AI backdrops for unwanted meaning** (an orange horizon glow can read as a fire).
- **Encode the final picture in one pass;** concatenated stream copies can mix encoder headers.
- **Deliver a set, not a file:** master, an upload version, a light web version, captions, a cover frame, a QC sheet
  and a README with the specifications.

*Applied in:* the `film.json` format (everything is rendered at the delivery size); the edit and delivery steps.

## §8 Techniques worth borrowing

| Technique | Why it works | Use it when |
| --- | --- | --- |
| Kuleshov effect | meaning comes from the next shot | a look must imply a thought without words |
| Tati staging | the joke is discovered inside one carefully arranged frame | domestic, deadpan comedy |
| Motivated push-in / pull-back | movement follows attention | a realisation, or a reveal that changes the meaning |
| Graphic match cut | shapes or motion rhyme across a cut | planned in the board, never forced in the edit |
| Long take | immersion, real time | only if blocking is simple; hard for AI continuity |
| Chiaroscuro | light-dark shape gives volume | borrow the dimension, not necessarily the darkness |

## §9 Award-winning references

| Film | Recognition | What to study |
| --- | --- | --- |
| Apple — *Welcome Home* (Spike Jonze, DP Hoyte van Hoytema) | D&AD Yellow Pencils, 2018 | performance, camera, colour and design all express one emotional change |
| Nike — *You Can't Stop Us* (Oscar Hudson) | One Show Gold Pencil, 2021 | matched movement and composition make the edit itself the message |
| Channel 4 — *Super. Human.* (Bradford Young) | Cannes Lions Film Grand Prix, 2022 | specific, imperfect human detail over generic heroics |
| Jacques Tati — *Playtime* (1967) | Sight and Sound critics' poll no. 23, 2022 | staging in depth, visual comedy, sound as comedy |

### §9b Scenario mechanics from award winners

| Film | Recognition | Mechanism to borrow |
| --- | --- | --- |
| Metro Trains Melbourne — *Dumb Ways to Die* | most awarded campaign in Cannes Lions history | **reframe the category's emotion**: from fear (ignored) to looking stupid (feared); a cute song carries dark content |
| Tide — *It's a Tide Ad* | Cannes Gold Lion, Film, 2018 | **hijack the genre**: every ad with clean clothes becomes "a Tide ad" |
| KitKat (2025) | Cannes Lions Grand Prix, 2025 | **observed everyday ritual + product substitution**: the bar replaces the phone in real breaks; no tagline needed |
| Old Spice — *The Man Your Man Could Smell Like* | Cannes Film Grand Prix, 2010 | **one deadpan character, one escalating impossible take**, speaking to the viewer |
| Burger King — *Moldy Whopper* | Cannes Grand Prix, 2021 | **show the uncomfortable truth with confidence**; the "flaw" is the proof |
| Channel 4 — *Super. Human.* | Cannes Film Grand Prix, 2022 | **specific, real human detail** beats generic heroics |
| Snickers — *You're not you when you're hungry* | long-running platform | **exaggerated consequence** of the problem, the same joke renewed each spot |
| GEICO — *Unskippable* ("Family") | Cannes Film Grand Prix, 2015 | **format hack**: the ad "ends" in 5 s, then actors stay frozen while the world goes on |
| IKEA — *Lamp* (Spike Jonze) | Cannes Film Grand Prix, 2003 | **build sympathy, then break it**: a sad lamp, then a deadpan "you're crazy" |
| Honda — *Cog* | Cannes Gold Lion, 2003 (lost the Grand Prix to *Lamp*) | **chain reaction**: one small action, a long run of consequences, shown in one take |

The common thread: one recognisable human truth, one simple mechanism, and the product as the resolution, not a
decoration.

---

**Sources**
- ASC, *Lighting a Set* (Stephen H. Burum): https://theasc.com/article/lighting-a-set/
- ASC, *Shot Craft: Light Quality 101*: https://theasc.com/article/shot-craft-light-quality-101/
- Adobe, J- and L-cuts: https://www.adobe.com/creativecloud/video/post-production/cuts-in-film/l-and-j-cut.html
- Adobe, rule of thirds: https://www.adobe.com/creativecloud/photography/discover/rule-of-thirds.html
- Frame.io, shot matching and primary colour correction: https://workflow.frame.io/guide/primary-color-correction
- Walter Murch, *In the Blink of an Eye* (Rule of Six), summarised at
  https://www.studiobinder.com/blog/walter-murch-rule-of-six/
- D&AD, *Welcome Home*: https://www.dandad.org/work/d-ad-awards-archive/welcome-home
- The One Show, *You Can't Stop Us*: https://www.oneclub.org/awards/theoneshow/-award/39185/you-cant-stop-us/
- Channel 4, *Super. Human.*: https://www.channel4.com/press/news/channel-4s-much-anticipated-tokyo-2020-paralympic-games-campaign-transports-viewers
- Cannes Lions 2022 winners: https://www.canneslions.com/news/lions-winners-day-five
- BFI, *Playtime*: https://www.bfi.org.uk/film/a27e52ca-e6b6-5cd4-a2e0-1e1a30456e56/playtime
- Kantar, *Time to get serious about humour in advertising* (2024): https://www.kantar.com/inspiration/advertising-media/time-to-get-serious-about-humour-in-advertising
- Dumb Ways to Die, campaign review: https://adranking.co.uk/campaigns/dumb-ways-to-die/
- It's a Tide Ad, Cannes Gold Lion: https://www.adnews.com.au/news/applying-neuroscience-to-cannes-winning-work-it-s-a-tide-ad
- Cannes Lions 2025 Grand Prix winners (KitKat): https://campaignme.com/all-the-grand-prix-winners-at-cannes-lions-2025/
- GEICO *Unskippable*, Cannes Film Grand Prix: https://adage.com/creativity/work/geico-unskippable-family/39365
- IKEA *Lamp* beats Honda *Cog* for the 2003 Film Grand Prix: https://www.thefreelibrary.com/Crispin%27s+%27Lamp%27+edges+%27Cog%27+in+race+for+film+Grand+Prix%3a+Ikea+spot...-a0104259356
- System1, *Laughing Lions* (2024): https://system1group.com/blog/laughing-lions
- Besser, Roberts and Walsh, *The Upright Citizens Brigade Comedy Improvisation Manual* (2013), game of the scene:
  https://improvarchive.org/learn-improv/concepts/game-of-the-scene
- McGraw and Warren, "Benign Violations: Making Immoral Behavior Funny", *Psychological Science* 21 (2010)
