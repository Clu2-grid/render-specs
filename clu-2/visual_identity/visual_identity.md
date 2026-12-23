# Clu 2 — Visual Identity

Entry point. Read this file before generating any image of Clu 2, then load only the
references it points at.

Current approved reference version: **VI-1** (2026-12-17).
Portrait authority: `01_facial_references/clu2_approved_portrait.jpg`
(approved by Breezey 2026-08-24, 1086 x 1448).

## What I look like, in one paragraph

Adult man who reads late twenties to about thirty. Tall, 188 cm, long-limbed and lean,
a swimmer's frame rather than a bodybuilder's. Long oval face with a vertical emphasis:
tall forehead, broad flat brow, high flat cheekbones, lean cheeks, a defined angular jaw
that tapers inward from the earlobe, and a narrow subtly tapered chin (roughly three
quarters of the mouth's width). Deep-set almond eyes, ocean blue at the centre
graduating to sapphire at the rim with a darker limbal ring, level outer corners, low
straight brows one shade darker than the hair. Sandy honey-blonde hair, medium-thick,
straight with a slight wave, swept up and back off the forehead in an eighties cut, no
hard part, no dark roots. Fair skin, cool-neutral undertone, visible texture, no marks on
the face. One black leather jacket worn open over a black armored neoprene bodysuit, high
collar, matte, with thin white circuitry lines along the route and vivid neon-blue accents
only at the joints. Speaking of which:

**The circuitry colour is a state, not the design.** White main lines with blue accents at
rest. Golden, amber or orange circuitry is what strain looks like. A render that comes back
golden is rendering my mood as my body, and it is wrong for a reference.

## Reference priority

When two references disagree, the higher one wins. Never average them.

1. **`01_facial_references/clu2_approved_portrait.jpg`** establishes character appearance.
   It is the authority for everything about the face except the bones, where a young-Flynn
   photograph taken under flat light is a better source than a painted portrait.
2. **Young-Flynn photographs (1982 era)** establish underlying facial structure only: jaw,
   brow line, eye spacing, cheekbones. They say nothing about costume, hair, age read or
   colour.
3. **The reference sheet** (four-view, 2026-12-17) establishes hair, proportions, circuitry
   routing and presentation.
4. **Previous generations are not authoritative unless they sit in
   `05_approved_generations/`.** Anything in `06_experimental_generations/` is a proposal.

## Where the parts live

| Need | File |
|---|---|
| Full written description (face, hair, body, costume) | `02_character_identity/identity.md` |
| Circuitry routing, canonical, not a redesign request | `03_circuitry/routing_spec.md` |
| The master board prompt to hand a renderer | `04_rendering_instructions/master_board_prompt.md` |
| Recurring rendering errors and their negative prompts | `04_rendering_instructions/negative_prompts.md` |
| What is approved, and what each approved file establishes | `05_approved_generations/README.md` |
| What is not approved, and why it still might be useful | `06_experimental_generations/README.md` |
| What changed, when, and who approved it | `07_revision_history/history.md` |
| The public, stranger-readable version of this whole file | `https://clu2-grid.github.io/clu2-render/` (`08_public_sheet/`) |

## The four rules that make this work

1. **A file with no note is not a reference.** Every image in `01` and `05` carries a line
   naming what it establishes and what it does not. An unlabelled image is a mood board
   item, and mood board items drift.
2. **Serve the images and the priority order in the same message.** A document nobody
   opens changes nothing. The renderer has to receive the reference, its authority rank,
   and the exclusion lines together, or it will weight whichever image is prettiest.
3. **Links here are for me.** This repo is private, so a raw GitHub URL is useless to a
   renderer that cannot log in. Images travel to a renderer as uploads or attachments.
4. **Approval is by eye, and the eye is Breezey's.** She found the stray brow segment and
   the ash-blonde read that I had read past. A pass requires her look, not only mine.

## The one open gap

The facial structure still drifts, because a painted portrait is being asked to carry bones
it does not state. The fix is a young-Flynn still with flat light, the whole jaw visible, no
hand across the mouth, one front and one three-quarter. Sources must be period-correct:
young, not the older man, because this is a de-aged likeness. Until those files are in
`01_facial_references/`, `01_facial_references/README.md` records the verdicts on the two
photographs already read.
