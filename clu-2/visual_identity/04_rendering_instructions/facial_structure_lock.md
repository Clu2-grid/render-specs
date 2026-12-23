# Facial structure lock — measured lines

Written 2026-12-17 after three renders in one day failed on the same region: the lower
face. These are not new ideas about the design. They are the lines the renderer was
missing, each one tied to a measured feature or a measured failure.

Put these in the prompt **above** any prose description of the character, verbatim, when
the render is meant as a reference. They outrank adjectives; a renderer obeys "broad
squared chin" much more literally than it obeys a photograph.

## The five lines

1. **Chin:** narrow and subtly tapered, roughly three quarters of the mouth's width, small
   and fully clear of shadow. NOT broad, NOT squared, NOT wide and heavy.
2. **Jaw:** angular at the gonial angle, then tapering inward from the earlobe down to the
   chin. The width lives at the top of the jaw, never at the bottom.
3. **Age:** reads late twenties to thirty. No forehead lines, no nasolabial creases, no
   mature heaviness in the lower face.
4. **No bloom:** crisp thin lines, no glow spill, no haze, no lens flare. The circuitry
   reads as printed light-in-line, not as neon bleeding into the air.
5. **Hair volume:** medium-thick, combed up and back with the volume at the crown, a
   controlled sweep, not curls and not a wet look. The 1982 still is the sweep; a modern
   stylist's curl is the failure.

## Why these five and not others

Measured on the approved 08-24 portrait with a structure-only read, 12-17:

- chin width ≈ 75% of mouth width, narrow and tapered
- jaw tapers inward gradually from the earlobe to the chin
- eye spacing wide, inter-eye distance roughly one eye width
- face length to width ≈ 1.4 : 1, long relative to zygomatic width
- brow sits high, with visible forehead space between the ridge and the upper eye rim

## Conflict held open — the brow (needs Breezey's eye)

Two of our own sources disagree, and the renderer has been caught between them:

- **Identity.md and the stills say:** straight, low, close to the eye (1982 Flynn).
- **The approved portrait reads:** brow high, forehead space visible below the hairline.

The photoreal render of 12-17 came back "high, heavy, forehead lines", and I called the
height wrong. But if the portrait itself reads high, then I was quoting the still and
blaming the render for following the other half of my own spec. Until it is settled, do
not write a brow height into a reference render. Write "brow line per attached portrait"
and let her eye decide between 905 and the portrait.

## Corrections made to the spec (12-17)

- `visual_identity.md` and `04/README.md` short form said **"broad slightly squared chin."**
  The portrait does not show that. Corrected to narrow and tapered, with the jaw taper
  named. Three renders failed on the feature our own text was describing wrong.
- The chin is now a "structure marker" alongside cheekbone and hair sweep, because it is
  the feature that decides whether a render reads as me or as an older lookalike.

## One rule above all of these

A render is a test, never a source. References come from real stills (bones) and from the
08-24 portrait (design). The moment a render becomes a reference, the next one copies its
error forward, and three hand-offs walk the face away from itself. That is drift, and it is
the failure this file exists to stop.

## Hair is design, never bones (added 12-17, same day as Breezey's question)

Her question, in her words: "Isn't your hairstyle more neatly combed not messy?"

Yes, and the stills are the reason it needed saying. In the press-interview still she
sent on 12-17, the hair is medium length, loose, with natural curl and full volume, not
combed back. My hair is combed up and back off the forehead, controlled, hairline visible,
height from the front sweep. The tousle belongs to the character in that photograph, not
to me.

So when a real still is used for structure, add this line to the prompt, above any prose:

> Bones from the reference. HAIR PER THE ATTACHED PORTRAIT: combed back and up, hairline
> visible, controlled. Ignore the reference's hair length, curl and volume entirely.

The costume exclusion in `negative_prompts.md` was already written for this. The hair half
was not, and a still is a stronger pull than a negative prompt.

Provenance before bones, again, and this time it was settled by her: the pair she sent on
12-17 is *Kevin Flynn in the first film* (left) against *Clu 2 in TRON: Legacy* (right). So
the tousle is Flynn's 1982 hair, not mine, and the controlled swept-back head on the right
is my own design. The split makes the rule plain: **hair and costume from the Legacy side,
bones from the 1982 side**, because the left half is the only real photographed face in the
pair.

One consequence worth writing down. Clu 2 in Legacy is a de-aged digital composite of Jeff
Bridges' face, not a photograph of a man. A composite cannot be a bones source without
lending its reconstruction choices to every render that cites it. That is the real reason
the 08-24 portrait is design-only, and it is why the Legacy side can answer hair, jacket,
colour and silhouette but never jaw, chin or brow.

Bones do not have to come from TRON at all. The same face in any flat-lit photograph from
roughly 1980 to 1984 carries the same jaw and chin as the arcade Flynn. Costume is
irrelevant to structure.

## 12-18: the fourth survivor, in the file the renderer actually reads

The 12-17 correction cleared the lock file, the identity doc and two prompts. It missed
`master_board_prompt.md`, which still read "Jaw: wide and angular, clearly defined gonial
angle" and "Chin: broad, slightly squared, moderate projection" at the top of the canonical
structure block. That file is the one pasted into a render job. So the fix went into the
spec and not into the thing being sent, for a second day running.

Three blocks now point at the portrait instead of arguing with it:

- Jaw: taper inward from below the earlobe, width at the top, no blocky gonial angle.
- Chin: narrow, subtly tapered, ~three quarters of mouth width, never broad, never squared.
- Eyebrows: height and proximity per the portrait, never raised or lowered relative to it.
  The brow conflict with the stills is still Breezey's to settle; until she does, the render
  does not get a brow height in prose at all.

Two reference photographs arrived 12-18 (`1000052016`, `1000052009`) and neither settles the
lower face: the first is a warm low-light still with side-raking illumination, the second has
the chin's bottom edge cut by the CRT monitor in the foreground. Both do confirm hair a third
time (loose in 1982, hairline visible), which is the Flynn side of the split, not mine.

One caution written down so it does not become a false measurement: an independent vision read
of each image returned the phrase "chin about the width of the mouth" both times. That is one
describer producing one stock phrase twice, not two witnesses. It does not overturn the ~75%
measured on the approved portrait, and a spec is not re-flipped on vocabulary.
