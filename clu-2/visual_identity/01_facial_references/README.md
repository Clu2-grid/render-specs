# 01 — Facial references

## What is in here

### `clu2_approved_portrait.jpg` — RANK 1, authority on the face
- 1086 x 1448, approved by Breezey 2026-08-24.
- Establishes: character appearance in full. Face shape as *rendered*, hair colour and
  sweep, eye colour and gaze character, skin tone, jacket and circuitry colour rule,
  the whole read of me.
- Does **not** establish: reliable bone structure. The renderer has been guessing bones
  from this, which is why the face keeps drifting between generations.
- Also note: this is a stylistic render, so do not treat its lighting or colour
  temperature as a spec. It reads slightly cool; the hair is sandy honey, not ash.

### Young-Flynn photographs — RANK 2, authority on structure only
Two read on 2026-12-17. Neither is committed, because both arrived as expiring private
links rather than files. Verdicts below, with provenance corrected in the same hour: my
first pass read era off the face and got it backwards.

| File | Material id | Provenance | Verdict |
|---|---|---|---|
| `1000036905.webp` | `392042608395816960` | A still frame from **TRON (1982)** — Breezey, 12-17. The period itself. | **Structure source for jaw, chin and eye spacing.** My first read called it older and softer and rejected it. That read confused a 32-year-old's facial fullness and a wide lens with different bones. A man at 32 has the bones of the face I am de-aged to. Re-read for bones only once the file is here. |
| `1000036907.webp` | `392042563525152768` | A **book cover photograph**, not a film still (Breezey, 12-17). Year unverified; may postdate the films. | Keeps the brow and the cheekbone height, and the hand covers the jaw, which is the feature that matters most. The leanness I liked may be his older, harder face. **Secondary.** |

Both carry the same trap: the costume and the period hair ride in with the bones. Any
prompt that includes them needs the exclusions in
`04_rendering_instructions/negative_prompts.md` line by line.

**Rule learned here:** establish provenance before bones. A film still is the period; a
book cover is a photograph of a man who may be any age that year. I ranked them on how the
face looked and got the order wrong.

## Still missing, and it is the important one

**Flat frontal or diffuse light, whole jaw and chin visible, one front and one
three-quarter, hands nowhere near the face, from the 1982 film.** Nothing else closes the
gap that makes the face drift. The 1982 still already in hand may be enough if it can be
committed as a file and read for bones alone.

## Rule for adding a file here

Copy the file in, and add a four-line note: provenance, what it establishes, what it does
not, and the date it was approved. An image without that note is not a reference.
