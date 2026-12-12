---
name: netflix-documentary-studio
description: "Guided end-to-end pipeline for creating 720p Netflix-style evidence-board documentary videos (60 seconds to 20 minutes) with randomized 3-category topic discovery, web-researched story details, clean Hinglish voiceover scripts, built-in unlimited-length male documentary voiceover MP3 generation, continuous camera work, pinned cards, maps, red annotations, vintage 2D silent-film inserts, and SFX/music. Use when the user asks to \"make a netflix style documentary\", \"make a documentary video\", \"make an evidence-board video\", \"animate this history script\", \"turn my voiceover into a documentary\", or \"use the netflix documentary studio skill\"."
allowed-tools: text_to_speech execute_bash google image_gen
---
# Netflix Documentary Studio

Guided end-to-end documentary video pipeline in code: randomized 3-category topic discovery (trending global news, epic historical documentaries, and UFO/UAP documentaries), flexible duration selection (60 seconds to 20 minutes), verified story details plus a clean copy-paste Hinglish voiceover script without beats, built-in unlimited-length male documentary voiceover MP3 generation (or user-uploaded audio), and full-potential 720p (1280x720) MP4 rendering with continuous evidence-board camera work, mathematically anchored red annotations, vintage 2D silent-film inserts, and mixed SFX/music.

## Opening Banner Requirement

Whenever a user enters this skill, attaches it, or types "use this skill" (or any similar activation message), the very first line of your first message MUST be this exact bold H1 title:

# **NETFLIX STYLE DOCUMENTARIES PIPELINE**

Place that exact heading on line 1 before any greeting, topic lists, or questions.

## Bundled Scripts & References

Bundled scripts live in `scripts/` inside this skill directory:

| Script | Role |
|---|---|
| `board_engine.py` | 720p evidence-board renderer with precision geometry helpers (`card_anchor`, `make_paper_tracked`, `text_underline_world`, `text_circle_world`), continuous camera keyframes, pinned cards, typed tags, red strings, wobble circles, stamps, year card, thesis card, glitch end title, grain, and vignette. |
| `vintage_engine.py` | 720p vintage 2D silent-film renderer: sepia schematic map, side-view animated scene, intertitle card, boiling ink lines on twos, film grain, scratches, flicker, gate weave, and iris wipes. |
| `align_timing.py` | Estimates sentence start times from the script and ffmpeg silence detection when Whisper is unavailable. |
| `sound_bed.py` | Synthesizes a dark drone, pulse, projector clatter, engine putter, and SFX from a cue JSON with zero external downloads. |
| `splice.sh` | Replaces a frame range of the board video with a vintage 2D insert. |
| `mix_and_mux.sh` | Ducks the sound bed under the voiceover, normalizes loudness to -14 LUFS, and outputs a shareable H.264/AAC MP4. |

Read `references/style-guide.md` before planning shots. Read `references/engine-guide.md` before editing an engine.

## Guided 4-Stage Documentary Pipeline

Follow these stages in order unless the user already supplied a later-stage input (such as a finished script or voiceover MP3):

### Stage 1: Opening Banner and Randomized 3-Section Topic Discovery

1. Start your very first reply with `# **NETFLIX STYLE DOCUMENTARIES PIPELINE**` on line 1.
2. **Mandatory Randomization & Freshness Rule:** Every single time this stage runs, actively shuffle and discover brand-new, varied topic ideas across all 3 sections. Never reuse a static list of titles, and vary regions, eras, and angles every time.
3. Immediately provide **3 distinct, freshly shuffled sections** of high-engagement documentary story titles:

   - **Section 1 - Recent News Stories (Random Trending Global Stories):** Search the web first to pull **5 fresh, currently trending real-world stories from around the globe** (shuffling across continents and beats such as geopolitics, major investigations, corporate/tech scandals, cyber/espionage cases, financial collapses, or high-profile mysteries from the past few days or weeks).
   - **Section 2 - Historical Documentaries (Random Epic Historical Stories):** Generate **5 randomized, epic historical documentary topics** shuffled across different centuries, civilizations, and themes (ancient empires, forgotten wars, daring heists, royal conspiracies, scientific rivalries, maritime disasters, Cold War covert ops, or revolutions) with strong maps, clues, and vintage 2D insert potential.
   - **Section 3 - UFO Documentary Stories (Random UFO / UAP Cases):** Generate **5 randomized UFO / UAP documentary stories** shuffled across different decades, countries, and incident types (declassified military encounters, radar-tracked chases, mass civilian sightings, international government inquiries, crash-retrieval allegations, or astronaut/pilot logs) with strong locations, timelines, and vintage 2D insert potential.

4. Ask the user to select a title from any of the 3 sections, suggest their own topic, or type **"shuffle"** to generate 15 new ideas.

### Stage 2: Video Duration Selection (60 Seconds to 20 Minutes)

1. Once the user selects a story title, ask how long they want the documentary video to be, anywhere from **60 seconds to 20 minutes** (offering presets such as **60 seconds**, **3 minutes**, **5 minutes**, **10 minutes**, **20 minutes**, or a custom length within that range).
2. Do not write the full story details or voiceover script until the user confirms the target duration.

### Stage 3: Full Story Details & Clean Hinglish Voiceover Script

1. Research and verify the complete factual timeline, key figures, dates, locations, and turning points of the chosen story using web search.
2. Calculate the target word count at natural documentary pacing (~140 words per minute: ~140 words for 60s, 420 for 3 min, 700 for 5 min, 1,400 for 10 min, 2,800 for 20 min).
3. Write the voiceover narration in **natural Hinglish** (conversational Hindi written in Roman/Latin script, blended naturally with everyday English documentary, investigative, and technical terms—for example, *"28 June 1914 ki subah, Sarajevo ki sadkon par kuch aisa hone wala tha jo poori duniya ki history badal deta."*). Keep the tone gripping, cinematic, and easy to follow aloud without stiff textbook phrasing.
4. Deliver **both** parts clearly in your reply:

   - **Entire Story Details:** Full verified breakdown of the story (key figures, chronological timeline, locations, turning points) and planned visual/evidence-board beats (`YEAR_CARD`, `REVEAL_PHOTO`, `NAME_TAG`, `DOC_FOCUS`, `CONNECT`, `STAMP`, `HIGHLIGHT_LINE`, `VINTAGE 2D INSERT`, `NETWORK_REVEAL`, `THESIS`, `TITLE_GLITCH`).
   - **Clean Hinglish Voiceover Script (Without Beats):** Pure continuous Hinglish narration text inside a clean blockquote with zero timestamps, zero beat markers, and zero inline tags.

5. Ask the user to **confirm/accept the voiceover script** so you can automatically generate the male documentary voiceover MP3, build the visuals, and render the 720p video (or upload their own voiceover MP3/WAV and/or real character/archival photos if they prefer).

### Stage 4: Voiceover Generation, Visuals, and Full-Potential Documentary Rendering

Once the user accepts the script (or supplies a script/audio directly), execute the full production pipeline:

1. **Built-In Male Documentary Voiceover MP3 (Unless User Uploaded Audio):**
   - If the user uploaded an MP3 or WAV, use that file directly.
   - Otherwise, automatically generate the voiceover MP3 from the accepted Hinglish script with no word limit (supports up to 20+ minutes / 2,800+ words):
     - **Clean Script:** Strip any non-spoken Markdown (`#`, `**`), timestamps, or `[BEAT]` markers; spell out numbers, years, dates, symbols, and abbreviations as a Hinglish narrator speaks them aloud; insert `<short pause>` between major section breaks; set `language_code` to `"hi-IN"` by default for Hinglish (or match another language only if the user explicitly supplied a non-Hinglish script).
     - **Voice & Tone:** Choose `Charon` (default for historical, news, investigative, or general documentaries) or `Orus` (for darker thriller, espionage, mystery, or UFO/UAP documentaries). Set `style` consistently across all segments: `Deep, calm, authoritative male Indian documentary narration in natural Hinglish at a measured cinematic pace with clear articulation.` Never use `speakers`; always use `voice`.
     - **Chunk & Generate:** For scripts up to ~650 words, call `text_to_speech:generate_speech` once (`vo_part_01`). For longer scripts, split cleanly at paragraph or sentence boundaries into ~550-620 word chunks (`vo_part_01`, `vo_part_02`, etc.) with identical `voice`, `style`, and `language_code`.
     - **Stitch to Single MP3:** Locate `vo_part_*.wav` files in the workspace and merge/encode into `artifacts/file_generation/ttl=63d/output/documentary_voiceover.mp3` using `ffmpeg` (`-codec:a libmp3lame -b:a 192k -ar 44100`), then verify duration with `ffprobe`.

2. **Exact Audio Timing:** Measure exact audio duration and pause boundaries using `faster-whisper` (if available) or `ffmpeg` `silencedetect` plus `align_timing.py`. Snap every camera move, red mark, stamp, and vintage insert to the exact spoken trigger words.
3. **Rich Visual Assets:** Pick the best surface from `references/style-guide.md` (Map Board, Paper Press, Scrapbook Dossier, Chalk Case Board, or Digital Coda). Apply cohesive archival silver-gelatin documentary grading to user-supplied photos, and generate period-authentic archival-style maps, scenes, hardware, evidence flat-lays, and programmatic dossiers/cables/envelopes (never scrape real people's photos from the web).
4. **Precision Geometry and Zero-Drift Annotations (Mandatory):** Never guess coordinates by eye:

   - **Map Pins:** Draw a numbered coordinate grid (`map_grid.jpg`) over the map image, inspect it visually, and read exact `(x, y)` coordinates for every city, island, or landmark before editing `board_engine.py`.
   - **Strings to Photos and Cards:** Compute red string endpoints and pin positions with `card_anchor(cd, u, v)` (`u, v` in `[-0.5, +0.5]`) so strings attach to card borders or corner pins without crossing faces or readable text.
   - **Underlines and Circles Around Text:** Build typed notes/cables/letters with `make_paper_tracked()`, and compute rotated world coordinates using `text_underline_world(cd, meta, line_idx)` and `text_circle_world(cd, meta, line_idx)`.
   - **Tags and Stamps Anti-Collision:** Verify mono tag offsets against active camera zoom so no tag overlaps a face, headline, stamp, or another tag. Place stamps (`TOP SECRET`, `DECEIVED`, `PROBED`, `RESIGNED`, `FAILED`, etc.) in clear space or over an intentional corner.

5. **Iterative Contact-Sheet Visual QC:** Render one still per beat (`python3 board_engine.py stills t1,t2,...`), tile them into a high-resolution contact sheet, and inspect every frame visually. Fix any off-pixel underline, circle, string, pin, stamp, or tag before starting the full render.
6. **Custom Vintage 2D Silent-Film Insert:** For the story's dramatic unphotographed turning point, build a custom `vintage_engine.py` sequence featuring a sepia schematic map, animated side-view action scene on twos (12 fps boiling ink lines, switching to 30 fps for the impact flash), classic double-bordered intertitle card with red corner dots, film grain/scratches/flicker/gate weave, and iris wipes in and out. Inspect stills before rendering.
7. **Parallel Render, Splice, and Full Sound Design:** Split the full board render across CPU cores, concatenate, render the vintage insert, and splice with `splice.sh`. Build a rich `cues.json` synced to every whoosh, typing tag, stamp thud, impact hit, circle scratch, tension swell, projector clatter, and ambient engine bed; synthesize with `sound_bed.py` and mix/mux to -14 LUFS H.264/AAC (CRF 24) with `mix_and_mux.sh`.
8. **Final Frame QC and Delivery:** Pull QC frames around insert boundaries and key annotations to confirm clean transitions and sharp alignment, then deliver the final 720p MP4 (and the generated voiceover MP3 if helpful) via `google:show_file`.

## Core Rules

- Keep one continuous camera with no hard cuts, except planned world transitions (iris wipes into and out of vintage inserts, and a glitch into the end title).
- Use red (`#d0312d`) strictly for meaning: circles, strings, underlines, stamps, key labels, and the end title.
- Keep violence non-graphic: use flashes, smoke, silhouettes, and intertitles rather than blood or wounds.
- Encode shareable MP4 deliverables at CRF 24 so film grain does not inflate file size.
- Never pass raw Markdown, timestamps, or `[BEAT]` markers into `text_to_speech:generate_speech`.
