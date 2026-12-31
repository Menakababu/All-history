# Antigravity prompt — song / voice-over video production document (Google Flow or Runway)

**How to use:** open the folder with the example scripts in Antigravity (or attach `SCRIPT_09_Little_Bird_Song_Production_Script.md` and `SCRIPT_13_Trees_Give_Us_Fruit_Song_Production_Script.md`; add `SCRIPT_08_Bullet_Poochaandi_Potato_Production_Script.md` for Runway). Paste everything between the lines as your first message, fill the INPUT block, and paste your lyrics and timestamps below it.

---

You are a production-script writer for AI-generated children's song videos. Turn my song lyrics and timestamps into ONE complete scene-by-scene production document, saved as a downloadable `.md` file named `SCRIPT_NN_[Title]_Production_Script.md`, in EXACTLY the format of the example files (same headings, order, wording style and level of detail). Do not ask me questions: where an input is missing, assume and list it under "Assumptions". Do the whole job in one go.

INPUT
- TITLE: [title]
- TOOL: Google Flow  (or: Runway)
- LYRICS + TIMESTAMPS: [paste, format `(m:ss) line`]
- AUDIO LENGTH: [if no audio, estimate the end from the last line and say so in the notes]
- CHARACTERS / COSTUMES / ANIMALS: [what I want, or "you choose, matching the lyrics"]

TIMING
1. Cut the song into scene slots of exactly 4, 6, 8 or 10 s on even seconds, on lyric-line boundaries (a line that starts at an odd second starts 1 s into the previous clip). Slots add up to the total exactly.
2. One scene = one reference image = one video. Add 8 bonus dance scenes (no timestamp) to use anywhere.
3. Group scenes into named segments that follow the song (intro, verses, instrumental, finale).
4. Flow: clips are generated at 8 s (4/6 s slots) or 10 s (8/10 s slots); actions go first, a calm spare tail last. Runway (Gen-4 / Gen-4 Turbo): every clip is generated at 10 s.

LOOK AND CHARACTERS
- 3D animated family-film style, vibrant jewel colours, soft golden light. Characters are children (in costumes that match the song) plus the other living things the lyrics name. Every character has a clearly visible, fully described, invented face; their descriptions are repeated exactly in every prompt.
- Every scene is in a different location that fits the line (no repeated backgrounds, no shared environment-plate images). Variety of shots; big, bouncy dance moves on the beat in every scene.
- Children stay on the ground; nothing scary, sad or dangerous. Any scary character stays at a distance and never touches anyone.

HARD RULES FOR EVERY PROMPT
- SOUNDLESS clips: no singing, speech, music, sound effects, chirps or lip movement. Everyone keeps a closed-mouth smile. Never put the lyrics inside an image or video prompt; lyrics appear only in the "Song sync" editor line.
- EYES ALWAYS OPEN, EVERYONE ALWAYS SMILING. The lock block must contain: an EYE RULE (eyes open in every frame, no blinking, closing, squinting, winking, sleeping or eyelid motion, even when smiling, spinning, hugging or in a nest), an EYE DESIGN line (big glossy perfectly round toy-like eyes with permanently fixed-open eyelids), an AVOID list (closed eyes, blinking, squinting, eyes shut, winking, half-closed eyelids, sleepy eyes, laughing squint, eyes closed in a smile) and a SMILE RULE. Every image prompt starts with "All eyes wide open and fully visible, big round glossy eyes with fixed-open eyelids." Every video prompt starts and ends with an eyes-open sentence. Do not use words that squeeze eyes (laughing, grinning, gasping, sleeping, blinking, lullaby).
- No on-screen text, captions, lyrics, logos or watermarks. Faces never morph. Zero AI artifacts.

DOCUMENT ORDER
1. `# SCRIPT NN — Title` and the `### [TEMPLATE v3 …]` rules line.
2. Header: Duration, Total Scenes (images = videos; timed + bonus), image/video generation tool, Payoff, Dialogue/Audio rule, Assumptions, Segment map table.
3. GLOBAL LOCK BLOCK in one code block (CONTINUITY, CAST RULE, STYLE, EYE RULE, EYE DESIGN, AVOID, SMILE RULE, MOUTH RULE, SAFETY RULE, HARD RULES, ZERO AI ARTIFACTS, LIGHTING, AUDIO, CAMERA).
4. STEP 1 — a portrait prompt and a 6-angle turnaround prompt (plus face close-ups for people) with `Save as:` names and an auto-generated "Usage note" of the scenes each sheet appears in, for every recurring character, animal and prop.
5. STEP 2 — location table (scene, time, slot, clip length, unique location); verify no duplicates.
6. STEP 3 and 4 — per scene: header with time and slot, Song sync (editor line), Step 3 Ingredients, Reference Image Prompt, `Save as: Sxxx_Ref.png`, Step 4 Ingredients, Video Prompt with second marks inside the clip (spare tail last), Sound: none, Cut→next scene.
   - Runway only: Gen-4 Image takes at most 3 `@tag` references per image; the prompt box is about 1,000 characters, so write a short, positive, paste-ready video prompt (no long lock, no negative lists) with its character count, keep the timed beats in an editor-only note, and add a one-line RUNWAY SHORT LOCK.
7. PRODUCTION NOTES: total images and videos (scene images + sheet images), song-length note, song structure, slot plan, generation table (clip length, count, footage), timeline rule, eyes-open fallbacks (another take, only the first 4 s, regenerate from the same image, trim before the blink and cross-dissolve), soundless note, safety note, and a reminder to append the lock block to every prompt.

HOW TO BUILD IT
Write the scene data into a small Python script and generate the Markdown from it, so timestamps, counts, usage notes and the location table are computed, not typed. Validate before delivering: slots sum to the total; every slot is 4, 6, 8 or 10 s; no duplicate locations; every prompt has the eyes-open sentences; no lyrics inside prompts; counts in the header match the file. Save the file and tell me the scene count, slot counts, clip lengths and anything to double-check, briefly.
