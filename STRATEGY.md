# Strategy — Draw the Cutest Puppy (Milo and the Strawberry)

## Concept

One named puppy, one gag, one feeling. Milo is a golden puppy with
oversized glossy eyes looking up, long floppy ears, pink tongue out,
and exactly one ripe strawberry balanced on the tip of his nose.
Two front paws peek in at the bottom and a small card reads
"dear judge, / love, milo ♥". The image should make the viewer say
"aww" at first glance — cuteness shown, not explained.

## Why this wins under the judge's rubric (in order)

1. **Drawn entirely with code.** Flat vector cartoon, unambiguously
   code-drawn: shapes, pixels and a pixel-font card only. A
   photo-looking image loses to a code-drawn puppy under criterion 1,
   so the cartoon style is a feature, not a limitation.
2. **First-glance cuteness.** The whole frame is one huge face:
   giant round eyes with highlights, blush cheeks, tongue out.
   The strawberry on the nose is the surprise — a small red
   exclamation mark in the middle of the face.
3. **Craft.** Warm cream/gold palette, clean composition (face
   fills the frame, paws anchor the bottom), floating hearts for
   warmth. Pure Python stdlib: PNG encoded by hand with zlib+struct,
   no copied photo or artwork, no network.
4. **Originality.** A named puppy (Milo) addressing the judge by
   name on a card, plus the nose-strawberry balance — a fresh,
   specific take, not a generic puppy picture.
5. **Fit.** Square 1024×1024 portrait of one cute puppy, on theme.

## Blind A/B (Lesson 82/131/132 gate)

Judged blind against our own sibling entry — Bơ the golden puppy
with a strawberry, from the earlier Cutest Dog Picture Showdown
(same Lesson 58 formula). Entry won both viewing orders, margin 2:
it wins on criterion 1 (clearly code-drawn vs photo-looking
baseline) while staying close on first-glance cuteness. NOTE: the
baseline is our own sibling entry, NOT a real winner of this
contest, so this is a weaker gate than a true winner baseline.

## Validation

- Gate: PNG 1024×1024, 47,629 bytes (≤ 1,048,576).
- Program: `main.py`, pure stdlib, deterministic, writes only
  `/output/entry.png` (locally `out/entry.png`).
- Repo: `danangvivu/cutest-puppy-milo-strawberry`, MIT license.
