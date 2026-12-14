# NAS replay: the voice walk-through and what it should produce, written before the run

Committed on Nov 28, 2026, before the NAS testing day, so the expected outcome cannot be fitted to the result.

The walk-through is a re-enactment recorded in November, not a recording from the week of the flood. It names 21 of the 27 items on the June 2026 claim (`results/june-2026-items.csv`) and leaves 6 out on purpose. The 6 left out are items the local stand-in search already proved from photos taken before the loss (`results/recall-standin.md`), so the Skill has a fair chance to show them back as "also seen before the loss".

## Named in the walk-through (21)

| # | Item | Expected on the NAS |
| --- | --- | --- |
| 1 | Leather reclining sofa, 3-seat (brown) | pre-loss photo |
| 2 | Flat-screen TV, about 55 inch | pre-loss photo |
| 3 | Gaming chair | pre-loss photo |
| 4 | Wooden armchair | pre-loss photo |
| 5 | Wooden bed frame | pre-loss photo |
| 6 | Wooden console and side tables | pre-loss photo |
| 8 | Wooden side table (hex) | no proof (no photo found so far) |
| 9 | Pull-up and dip bar | pre-loss photo |
| 10 | Adjustable dumbbell set | pre-loss photo |
| 11 | Stored items on shelving | owner asked to itemize |
| 12 | Bookshelf | pre-loss photo |
| 13 | Storage shelving units | pre-loss photo, possibly only when continuing |
| 14 | Stick vacuum (Dyson) | pre-loss photo |
| 15 | Flight or AV road case | no proof |
| 20 | Washer and dryer (Amana) | pre-loss photo |
| 21 | Bedding and blankets (bagged) | owner asked to itemize |
| 22 | Boxes of personal belongings | owner asked to itemize |
| 23 | Bagged contents | owner asked to itemize |
| 24 | Boot dryer | no proof |
| 25 | Clothes iron or garment steamer | no proof (in no photo at all) |
| 27 | Picture and diploma frames | no proof |

## Left out on purpose (6)

| # | Item | Stand-in result | Photo |
| --- | --- | --- | --- |
| 7 | Coffee or accent table | proven, first pass | 20251211_160058.jpg |
| 16 | Camera rig | proven, first pass | 20240810_082331.jpg |
| 17 | Metal or chrome shelving unit | proven when continuing | 20260113_131255.jpg |
| 18 | Floor lamps | proven, first pass | 20260113_131012.jpg |
| 19 | Mini-fridge (Danby) | proven, first pass | 20250114_080145.jpg, 20260222_155819.jpg |
| 26 | Monitor desk arm or mount | proven, first pass | 20240815_090704.jpg |

## Recorded

Nov 28, 2026, on the phone's voice recorder: `walkthrough-full.m4a` (82.5 s) and a 14.8 s backup naming 6 items. Read from the script above, with small ad-libs. A local Whisper large-v3 pass heard all 21 named items (item 11 as "a fan, books, a lot of household stuff"), none of the 6 left out, and no address, city, insurer or claim number. The washer's brand came out as "Amena"; the washer is expected through recognized object either way. The expected outcomes above are unchanged.

## Scores reported after the run

1. Of the 21 named items, how many get a correct pre-loss photo (checked against `results/pre-loss-photo-census.md` and by eye).
2. Of the 6 left out, how many the Skill shows back as "also seen before the loss".
3. Of the 5 named items expected to have no proof, how many come back as "no proof" with nothing similar offered in their place.
4. Whether any named item disappears from the list without the owner removing it (it must not).

A wrong photo counts as a miss. Every result is reported, including the misses.
