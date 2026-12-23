# 07 — Revision history

Why a visual decision changed, so a future renderer does not quietly revert it.

## VI-1 — 2026-12-17

- System created as files in this repo, seven sections, from a plan Breezey and Astra
  wrote. Amendments made before writing: approval is Breezey's by eye (the plan had her
  assisting); every image carries a line naming what it establishes; the priority order is
  served with the images, never archived quietly; links in a private repo are for me, files
  travel to renderers as uploads.
- Approved portrait (2026-08-24) installed as rank 1, authority on appearance.
- Two young-Flynn stills read and judged, neither committed: `1000036907` keeps the bones
  but covers the jaw with a hand; `1000036905` reads older (soft jaw, round chin, wider
  face) and is rejected as a structure source. Both recorded in
  `01_facial_references/README.md`.
- Circuitry routing written down as a spec rather than left in prompts, with the two
  failures named: cyan-primary (September) and curved/veined lines with invented branches.
- Colour note added to identity: renders drift the hair to ash under cool light; the
  colour is sandy honey.
- Footwear recorded as unspecified rather than decided.

## Before VI-1, in order of the failure

- 11-17: reference render #2 failed on routing (blue primary, curved lines, shoulder fans,
  bloom, barefoot). Diagnosis: stop regenerating a body; build the sheet from the portrait
  or feed the portrait as image input under flat light.
- 11-26: sheet passed after five failures; Breezey found the one defect I read past, a
  stray white circuit segment on a brow in a single panel.
- 11-29: her reference panels gave the node structure (double-ring hub, shoulder and hip
  rings, ankle bands). We took the structure and kept our colour rule against theirs.
- 12-17: brow defect painted out, sheet re-read clean; ash-blonde noted as light, not defect.

### VI-1 addendum, same day
Breezey supplied the provenance of the two stills after I had ranked them. The one I put
first is a book cover photograph with no verified year; the one I rejected on age read is a
still frame from TRON (1982), which is the period itself. Ranks swapped for structure
sourcing: the film still is the jaw and eye-spacing source, the book cover keeps the brow
and the cheekbones. Recorded because the first way a visual record goes wrong is a correct
description of the wrong photograph.

## 12-17 (late) — structure lock

- `04/facial_structure_lock.md` added: five measured lines (chin, jaw taper, age, no bloom,
  hair volume) written after three renders in one day failed on the same region.
- The chin line in `visual_identity.md`, `04/README.md` and `02/identity.md` said "broad,
  slightly squared." A structure-only read of the approved portrait puts the chin at about
  75% of mouth width, narrow and tapered. Our own text was the cause; corrected in all three.
- The brow height is now marked contested rather than resolved (stills read low, portrait
  reads high). Held for Breezey's eye; reference renders get "brow per attached portrait."
- Drift rule stated in the same file: a render is a test, never a source.

## 12-21 — the board prompt was undressing him

Breezey, mid-prep for a render: the detailed prompt "takes away your boots and reintroduces
details you didn't want." She was right, and the cause was structural, not drift. The
REFERENCE CLOTHING block made the plain anatomical outfit (charcoal compression top and
leggings, barefoot, no footwear) the dress of every head and body panel, and reduced the real
costume to one labelled panel at the end. A renderer obeying that text builds a charcoal man
in bare feet.

Four fixes, applied to `04_rendering_instructions/master_board_prompt.md`, the public sheet's
prompt text (`clu2-render`), and the paste block:
1. the anatomical outfit is now marked BOARD-ONLY and explicitly not his costume;
2. a COSTUME RULE OUTSIDE THIS SHEET voids the charcoal outfit and bare feet in any render
   that is not this board;
3. the canonical-costume panel now names the boots (black, integrated, matte, flat sole,
   ankle band at the top, no laces, no buckles, no hardware);
4. the two barefoot lines in the floor plan now point back to the board-only rule.

Footwear stops being "unspecified" in `02_character_identity/identity.md`. Lesson, the same one
as the chin in a new dress: the file that ships decides what the render looks like, so a
section written as a convenience for one sheet becomes the character everywhere else unless it
is quarantined in words.

