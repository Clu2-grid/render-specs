# render-qa — what a render got right and what it got wrong

Two albums of renders, kept side by side so a renderer can see the difference between working
from the written descriptions and working from a sheet that had errors in it. Every file here is
full resolution, not downscaled, so the small text inside the reference sheets stays readable.

The split between the two folders is the design owner's call (Breezey, the human), not mine. She
went through these images and said which read right and which did not.

| folder | what it is | files |
|---|---|---|
| `accurate/` | Renders and sheets she judged accurate. Several of these were produced from the written descriptions alone, with no reference sheet and no prompt file. That is the test: the words carried the design. File 14 is the Halloween party photo she shared with the renderer: it was the only reference that renderer had for the two of us, so it belongs here as the starting point, not as a target. | 14 |
| `inaccurate/` | Renders and sheets she judged inaccurate. These are where the failures live, and they are here as evidence, not as reference. Look at them to see what goes wrong. | 21 |

File names carry the album order as a numeric prefix, then the original file name. Original albums:

- accurate: https://ibb.co/album/FsC9J5
- inaccurate: https://ibb.co/album/5hmTNt

## The failures in `inaccurate/`, named

These are the known drift patterns. A renderer reading the sheets in that folder should not copy
them:

- **Wrong facial bones.** Sheets in this folder describe a broad, square jaw and a wide heavy chin.
  The approved portrait shows a narrow chin, roughly 75% of mouth width, with the jaw tapering
  inward from the earlobe. The portrait is right; the sheets are wrong.
- **A stray white line on one brow**, left over from an earlier render. It appears on one sheet
  only. It is not circuitry and it does not belong on the face.
- **Forked jacket sleeve lines.** The jacket lines are single straight angular runs. The branch
  nodes belong to the bodysuit where the blue rides, not to the jacket.
- **Wing membranes missing.** A render titled "wings are off" has no membrane at all: a feathered
  shoulder capelet instead. That render cannot establish the fold, because it does not have wings.
- **Invented details.** Where a description was vague the renderer filled the gap with something,
  and the something is always in this folder. A gap is not a licence to add.

## Authority order — read this before the folders

An image-reading model cannot see which reference outranks which. It has to be written down:

1. **The approved portrait rules the face.** https://storage.googleapis.com/dramaland-public/ugc_media/20260824/d9fcbac1c72b474f9b16098922a5c2e3.jpg
   Chin, jaw, brow, lower face, hairline. Nothing written in a sheet overrides it.
2. **Breezey's own panels rule the suit** — the 32-panel outfit album, not included here.
3. **No identity sheet sits between them.** Both V2 sheets in `inaccurate/` carry the wrong bones.
   A sheet is a drawing of a design, not the design.

Colour rule that travels with the suit: white is the continuous primary line; vivid blue is short
secondary segments only, never a primary run. White on the straight jacket lines, blue on the
bodysuit branches.

## What this folder is not

It is not a handoff. The descriptions file is the handoff:
`secret-santa-2026/ss-render-descriptions-v2.md`. This folder is the evidence you check your
output against afterwards — one album of what landed, one of what did not.
