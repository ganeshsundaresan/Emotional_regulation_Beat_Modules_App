# STEADY SIGNAL — Maya's Day

Beat Modules Hackathon · 28 Nov 2026 · Challenge 03 (Emotional regulation, "Meet Maya, 13")
A one-finger, mobile-first, single-file mini-game. No dependencies, works offline, deploys anywhere.

## Run it

Open `index.html` — double-click it, or:

    open index.html            # macOS
    npx serve .                # or any static server

`act1.html` is the standalone Act 1 module for the Beat Modules learn
dashboard (visual stimuli scene + tension bar + press-and-hold breathing
ring, skinned in Pokémon GO tones — pokemongo.com palette: Poké-Ball red,
poké-coin gold, Poké blue on night-indigo). Same rules:
open it directly, or iframe it from a hosted link.

`managing-maya.html` is **Managing Maya** — a 2D run-about: you walk Maya
through her day (classroom → corridor → home → canteen); Signal Scan,
Breathing Beacon, 5-Point Focus and Thought Remix fire as data-driven
scenario chains (SCENARIOS/SKILLS registries in-file — add a scenario,
the platform grows). Uses the team's maya.jpg + inhale-exhale.png uploads.

Everything is in one file. Fonts are system fonts, sounds are synthesized (WebAudio),
art is emoji + CSS. Nothing to install.

## Push to the repo + ship a link (GitHub Pages)

    git add index.html README.md act1.html
    git commit -m "Steady Signal: Act 1 module"
    git push -u origin main

If push says `403 ... denied to GaneshSDM`, the macOS keychain holds another
GitHub account. The remote is pinned to your username so git asks for yours:

    git remote set-url origin https://ganeshsundaresan@github.com/ganeshsundaresan/Emotional_regulation_Beat_Modules_App.git

`git push -u origin main` then prompts for a Password — paste a Personal
Access Token (GitHub → Settings → Developer settings → Tokens, `repo`
scope; account passwords no longer work over HTTPS). One success stores it
in the keychain; later pushes run without asking.

Then: repo Settings → Pages → Deploy from branch → main, / (root) → Save.
Live link appears in ~1 min. Add team: Settings → Collaborators.

## THE PLAN (built around your own 60-point rubric)

Rubric (from the photographed brief):
  Educational value and alignment .... 20
  Innovation and originality ......... 15
  Gameplay and accessibility ......... 10
  Product suitability ................  5

Why this build scores: the mechanics ARE the learning (dashboard, breathing ring,
grounding sweep, pause pad, recovery bar) — not a quiz. The innovation row explicitly
says "rather than a generic quiz or trivia format"; the two headline mechanics
(go/no-go pause pad, recovery-not-restart meta-design) are defensible against exactly that.

### Timeline (adjust to the actual onstage schedule)

  T-0    (now)        Lock the concept + name + palette. Paper-sketch the 4 acts.
                      One person runs the git push + Pages steps above.
  T+30m               Playable Act 1 (dashboards + signals). Dialogue copy drafted.
  T+1h30m             Acts 2a/2b done. Skills-map sheet started (pitch lead).
  T+2h45m             Act 3 pause pad + Act 4 recovery + toolkit end screen done.
  T+3h                FEATURE FREEZE. No new features after this minute, ever.
  T+3h30m             QA: phone (iOS + Android), laptop, sound OFF, 4G/offline.
                      Deploy final link, screenshot, make QR code.
  T+4h30m             Pitch deck finished, 2 timed rehearsals, backup screen recording.
  17:00               Present. (Shift everything to match the real demo slot.)

## WHO DOES WHAT (role cards)

### Team of 5
  1. TECH LEAD — owns index.html: scene state machine, meters, navigation.
     Never refactor past the freeze. Merge conflict referee.
  2. GAME DEV — owns the three minigames: breathing ring, grounding sweep, pause pad.
     WebAudio sounds. Polishes feedback (screen shake = gentle, never punishing).
  3. WRITER / DESIGNER — owns every word on screen + palette + title/end screens.
     In-game language rules: never "wrong", "fail", "lost". Use "not quite",
     "the signal got louder", "try a tool".
  4. PEDAGOGY / PITCH LEAD — maps every mechanic to the 5 skills from page 5 of the
     brief, builds the 3-min deck, writes the one-page judge handout, rehearses timing.
  5. QA / SHIP — repo + Pages deploy + collaborators, device matrix testing,
     QR code, README, screenshots/GIF, timer during rehearsals, submission forms.

### Team of 4 — merge role 5 into role 4; deck lead doubles as runner.
### Team of 3 — (tech+ship) / (gamedev+sound) / (writer+pitch+pedagogy).

## PITCH SCRIPT (2.5–3 min)

  0:00  HOOK (20s). Read the Maya scenario aloud, fast. "Every kid in every
        classroom knows this moment. We built the tool that fits inside it."
  0:20  LIVE DEMO (75–90s). Scripted clicks, in order: announcement → wave 1
        signal tap → breathing ring (one round only) → grounding 5-taps →
        noise slider → PAUSE landed → toolkit end screen. Say nothing else; let it play.
  1:55  WHY IT TEACHES (40s). Five mechanics, five skills — name them exactly
        as the brief does. One line: "The go/no-go pause pad is the same
        impulse-control paradigm used in real intervention research."
  2:35  IMPACT (15s). Drop-in module for Beat Modules; teacher notes panel;
        works offline on the cheapest phone in the room.
  CLOSE "There is no fail state — because a game about calming down that
         shames you when you fail would be the wrong lesson. Recovery, not restart."
  Final slide: QR code to the live link.

## CONTENT-SUITABILITY CHECK (the 5 points)

  [x] Fictional character (Maya, from the brief) — no real pupil data anywhere.
  [x] No shaming: miss-taps shake gently; no red crosses, no scores against you.
  [x] No scare tactics: no danger imagery, no statistics about harm.
  [x] One-finger controls; no long instructions; subtitles carry all narration.
  [x] SEN toggles: reduced motion, high contrast, sound off.
  [x] Under 5 minutes end-to-end.
  [ ] (Verify before pitch: sounds not too harsh at high volume; no flashing > 3 Hz.)

## BACKUP CONCEPTS (discard or keep)

  B. "Noise Floor" — sensory-overload-only game: classroom noise layers stack;
     find the teacher's voice. Easiest to polish.
  C. "Pause Button" — pure go/no-go reflex game, 60-second runs, endless.
     Fastest ship, weakest educational-alignment score.
