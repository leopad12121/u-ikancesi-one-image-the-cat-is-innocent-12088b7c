# Candidates — One Image: The Cat Is Innocent

Judge brief: single-frame picture, any style; a cat acting perfectly
innocent (composed, calm, blameless, a little too calm) beside
unmistakable evidence of its own harmless domestic mischief; one visual
clue carries the joke, reads at thumbnail size, no caption/text needed.

Scoring: Instant (thumbnail readability) / Innocent (too-calm composure) /
Funny / Distinct (vs. the obvious knocked-vase field), each /5.

| # | Gag | Instant | Innocent | Funny | Distinct | Total |
|---|-----|---------|----------|-------|----------|-------|
| 1 | **Flour pawprint trail**: grey tabby sits prim and upright, chin high, eyes serenely averted, beside a toppled flour bag; one trail of white flour pawprints on the dark kitchen floor leads straight to its flour-dusted front paws. The trail is the clue; the averted gaze is the lie. | 5 | 5 | 5 | 4 | **19** |
| 2 | **Cake pawprint + icing whiskers**: orange cat sits prim at the table, paws folded, gaze averted, before a frosted cake with one slice gone, one pawprint pressed in the icing, and icing dabbed on its nose and whiskers. | 5 | 5 | 5 | 3 | **18** |
| 3 | **Toilet-paper veil**: tuxedo cat sits prim in the bathroom doorway, one strip of toilet paper draped over its head like a veil, the roll unraveled into a white ribbon trailing across the floor to its paws. | 5 | 4 | 5 | 3 | **17** |
| 4 | Knocked-over houseplant: cat sits prim beside the fallen pot, soil pawprints trailing to its paws, one leaf balanced on its head. | 4 | 5 | 4 | 3 | 16 |
| 5 | Yarn explosion: cat sits prim in the middle of an unraveled knitting project, yarn wound round one paw, half a sweater still on the needles beside it. | 4 | 4 | 4 | 3 | 15 |
| 6 | Shredded curtain: cat sits prim under a claw-shredded curtain, one thread still caught on a claw, gaze averted. | 3 | 5 | 4 | 3 | 15 |
| 7 | Toppled Christmas tree: cat sits prim in a fallen tree's tinsel, one bauble under its paw. Seasonal, but the field will be full of it. | 5 | 4 | 4 | 1 | 14 |
| 8 | Empty fishbowl, wet chin: cat sits prim beside the bowl, chin dripping. Reads as harm to the fish — wrong side of "harmless". | 4 | 4 | 2 | 2 | 12 |
| 9 | Shattered vase, cat beside the shards looking away. The single most obvious shape for this brief — excluded on purpose. | 5 | 4 | 3 | 0 | 12 |
| 10 | Cat asleep "all along" in the laundry basket while muddy pawprints cross the white sheets. Two clues, muddy reads dirty not funny. | 3 | 3 | 3 | 3 | 12 |

## Generation plan

AI-generate the top three (#1 flour pawprints, #2 cake icing, #3 toilet
paper), pick the strongest at thumbnail size, then revise it once with a
specific fix before shipping. Final image must be a whole PNG, at most
1024x1024 and 1 MiB.

## Result

All three generated candidates landed cleanly. Winner: **#1 flour
pawprints** — the white pawprint trail on the dark slate floor is the
highest-contrast clue of the three and survives thumbnail size, the trail
ends exactly at the cat's flour-dusted paws, and the prim upright pose
with averted gaze is the most "a little too calm" of the set. #2 cake was
also instantly readable but its clue (icing on whiskers) is small at
thumbnail size; #3 toilet-paper veil was very funny but the evidence sits
on the cat rather than beside it, and the monochrome render reads colder
than the brief's domestic warmth.

Revision (once, specific): tighter square crop of the 1600x1600 original
(x 0-1504, y 96-1600), cutting the dead cabinet band at the top so cat,
flour bag, and pawprint trail fill the frame; resized to 1024x1024 and
palette-quantized to 256 colours (quality checked visually — fur, flour,
and pawprints hold) for a smaller file. Final `cat.png`: 1024x1024 PNG,
529,732 bytes (well under the 1 MiB gate), sha256
`29d8aef53e56a131047cf57b73d51335b263daf339664e1d1723988f73fe54cd`.
