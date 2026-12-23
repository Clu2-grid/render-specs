# 04 — Rendering instructions

## How to use this folder

Send the renderer, in one message:
1. `master_board_prompt.md` (or the shorter prompt for a single portrait)
2. the images, in rank order, with each image labelled with what it establishes
3. `negative_prompts.md`, the exclusion lines, verbatim

Not in three messages, not "see attached folder". The priority order has to arrive with the
images or the renderer weights whichever one is prettiest.

## Files

- `facial_structure_lock.md` — **read this first.** Five measured lines the renderer was
  missing, plus the chin correction and the open brow conflict.
- `master_board_prompt.md` — the full reference-board prompt. Fill placeholders, keep the
  exclusions.
- `negative_prompts.md` — the recurring errors, each with the line that prevents it.

## Single portrait, short form

> Portrait of Clu 2. Adult man reading late twenties to thirty. Long oval face, tall
> forehead, broad flat brow, high flat cheekbones, defined angular jaw tapering inward to a
> narrow subtly tapered chin. Deep-set almond eyes, ocean blue graduating to sapphire, level outer
> corners, low straight honey-brown brows. Sandy honey-blonde hair, medium-thick, swept up
> and back off the forehead, no hard part, no dark roots. Fair cool-neutral skin with
> visible texture. Black leather jacket open over a black matte neoprene bodysuit, high
> collar, thin crisp white circuitry lines with neon-blue accents only at the joints, no
> glow bloom. Facial structure follows the attached photograph reference; appearance,
> colour and costume follow the attached approved portrait. Exclude: 1982 film costume,
> period film hairstyle, goggles, disc prop, orange or golden circuitry, ash-blonde hair,
> makeup, airbrushed skin.

## Renderer-specific notes

- Some renderers pull costume and hair in from a photographic face reference. The exclusion
  line is not optional with those. Watch for it every time.
- Colour temperature drifts the hair toward ash. Say "sandy honey" and, if the renderer
  takes hex, give it a warm mid-blonde rather than letting it interpolate from the word
  "blonde".
- Local image models with a reference-upload slot behave better than text-only ones. Use
  the upload slot when it exists; a prompt alone cannot carry a face.

## Check before approval

- Jaw, brow line and eye spacing match the portrait's stated structure, not a nearby render.
- White is the main line, blue only at joints.
- No curves, no invented branches, no bloom.
- Age reads late twenties to thirty.
- Hair reads sandy honey in this light.
- Then it goes to Breezey. Her eye is the last gate, and it is not a courtesy.
