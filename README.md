# UNSAID Studio

A free, GitHub-native documentary video engine. Script in, 1080p video out, no paid APIs.
Narration is the master clock: scene and cut timing come from word timestamps, never from guesses.

## Quick start (about 10 minutes)
1. Create a new **public** GitHub repository (public repos get free Actions minutes on standard runners).
2. Upload the contents of this folder, including the hidden `.github/workflows` folder.
3. Open **Actions**. The `CI` run should go green (Python tests, TypeScript check, Remotion bundle).
4. Open **Actions > Produce episode > Run workflow**, keep `ep001`, run it.
5. When it finishes, download the `ep001-final` artifact: `ep001.mp4` plus `description.txt` (sources and credits).

## Pipeline
| Stage | Script | Free tool |
|---|---|---|
| Validate (schema, narration lock, claims, rights) | `pipeline/validate.py` | jsonschema |
| Narration + word timings | `pipeline/tts.py` | edge-tts (no key) |
| Timing fallback | `pipeline/align.py` | faster-whisper, CPU |
| Lock scenes to the word clock | `pipeline/sync_scenes.py` | difflib sequence alignment |
| Sound effects | `pipeline/gen_sfx.py` | synthesized, no samples |
| Visual assets | `pipeline/fetch_assets.py` | Wikimedia Commons, human-approved |
| Render | `remotion/` via `.github/workflows/produce.yml` | Remotion + Chrome on Actions |
| QA gate | `pipeline/qa.py` | ffprobe, ffmpeg |
| Description, sources, credits | `pipeline/credits.py` | none |

## An episode
`content/episodes/<id>/` holds `script.md` (the narration, one sentence per line), `scenes.json` (direction),
`claims.json` (every factual claim with status and source) and `rights.json` (every media asset with license).

Each scene has a `style` (cinematic, news, kinetic, montage, explainer) and `beats`. A beat is one visual
that holds for a share (`weight`) of the scene's spoken time, so cuts land every 1 to 3 seconds. The validator
warns when a scene has too few beats. Layers: `kinetic`, `counter`, `share`, `headline`, `stamp`, `media`, `lowerthird`.
Transitions: `cut`, `wipe`, `flash`, `zoom`. SFX: `whoosh`, `impact`, `tick`, `riser`, `stamp`.

Claim statuses: `documented`, `estimate`, `disputed`, `needs_primary_source`.
Estimates and disputed claims force an on-screen attribution. Run the **Produce episode** workflow with
`strict` on to refuse to render while any claim still needs a primary source.

## Rules the validator enforces
- Scene text equals `script.md` word for word.
- Every claim id exists and has a source URL.
- Every `media` layer appears in `rights.json` with an author and an allowed license (public domain, CC0, CC BY, CC BY-SA).
- NC and ND licenses are rejected. CC BY-SA triggers a warning because share-alike may reach the video.

## Verified vs not yet verified
Verified in development: 20 Python tests (validator, narration lock, word-clock sync with mangled transcripts,
license filter, QA gate on real ffmpeg videos), TypeScript strict type-check, Remotion webpack bundle.
**Not yet run:** a real Chrome render, live edge-tts and Wikimedia calls, and the chunked-render workflow.
The sandbox this was built in had no browser and no access to those services. Expect the first Actions run to need a fix or two.
Check the `prepare` job first (TTS), then `render`.

## Known gaps and risks
- No animated map layer yet. Next layer to add; Natural Earth data is public domain.
- edge-tts is an unofficial Microsoft endpoint. It can change or throttle. Piper (offline) is the planned fallback.
- Film grain uses an SVG turbulence filter, which may render slowly at 1080p. If so, lower `grain` in `remotion/theme.ts`.
- Remotion is free for individuals and small companies; check its current license terms before monetizing.
- YouTube can demonetize repetitive mass-produced content. Keep your own script, analysis and a human review before every upload.
- Opinion is fine, factual claims must be sourced. Treat every `needs_primary_source` claim as a publish blocker.
