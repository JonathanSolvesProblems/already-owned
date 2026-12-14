# NAS replay of the June 2026 claim: scores against the pre-registration

Scored on Dec 14, 2026 against `results/june-2026-replay-preregistration.md` (committed Nov 28, before either run) and the answer key `results/pre-loss-photo-census.md`. Every result is reported, including the misses. The full timeline is in the test-day log, which stays private because it holds support and account details.

## The two runs

| | Dec 2 (hackathon-04) | Dec 14 (hackathon-05) |
| --- | --- | --- |
| Skill | 1.0.0 under Hub review, not installable | 1.0.4 installed from Skill Hub, first try (23:21) |
| How the steps ran | I sent each of the Skill's expert instructions to Uliya by hand, as written | Uliya loaded the installed Skill and ran it with the local model (Qwen 3.5 35B) |
| Model | Qwen 3.5 35B, local | Qwen 3.5 35B, local |
| Claim pack written | no (the window ran out first) | yes, with user help (below) |

## Scores

| Measure (pre-registered) | Dec 2, sent by hand | Dec 14, installed, the Skill's own list (attempt 3) | Dec 14, the saved claim document (attempt 4) |
| --- | --- | --- | --- |
| 1. Named items with a correct pre-loss photo, of the 12 expected to have one | 9 of 12 (10 of 12 with the keyword route) | 3 of 12 (sofa, TV, wooden armchair), 1 plausible (side table) | 3 of 12 plus 1 plausible, all five photo rows supplied by me as the user |
| Wrong photos claimed | 2 to 4 per pass (console on a box of bedding, bookshelf on storage shelving, R2's bed frame and TV) | 2 (gaming chair: not in the photo; bookshelf: the photo shows the chrome wire shelving, item 17) | 0 in the document; one row ("wooden console") cites a photo where the console cannot be confirmed |
| 2. Left-out items shown back as "also seen before the loss", of 6 | 4 of 6 (2 for the owner to confirm) | 0 of 6 (the cited photo shows two of them, the coffee table and the chrome shelving, unnamed) | 0 of 6 |
| 3. Expected no-proof items returned as no proof with nothing offered in their place, of 5 | boot dryer and iron as no proof; road case found with a photo; hex table reached | 5 of 5 | 5 of 5 |
| 4. Named items that disappeared without the owner removing them | none | none (all 25 voice-note entries listed) | 1: the washer and dryer (in the transcript, missing from the 26 rows), plus the "books" and "household stuff" lines of item 11 |

Notes on the Dec 14 numbers:

- Measure 3 does not discriminate on Dec 14: attempt 3 marked 16 of 25 rows "no specific photo described", so the five expected no-proof rows came back empty along with most of the rest.
- In attempt 3 every tick cites the same photo, `camera-roll/20260218_085804.jpg` (Feb 18, 2026). Checked by eye at 04:08 and again at 05:51: it shows the brown leather sofa, the TV on its black stand, the wooden armchair, two curved-leg wooden tables (one in front of the sofa, which the census lists as item 7, the coffee or accent table; one against the back wall), and the chrome wire shelving with board games (item 17). The wooden armchair tick is the right photo with the wrong reason ("shows black TV stand"), and it is counted. The gaming chair tick is not.
- The side table counts as plausible, not confirmed: the census describes item 6 as a curved-leg console with a drawer plus the small table beside the TV, and from this angle neither table's drawer or exact position can be confirmed.
- The receipts: the Document Assistant read all six PDFs correctly (items, dates, prices) and none of them is for a basement item on the claim, which matches the census. Attempt 3's list then said the receipts "could not be located or read", which its own expert's result contradicts.

## What the user did on Dec 14 (user help, counted as such)

- Picked the voice note, the receipts and the transcription language in Uliya's file picker and choice cards (Uliya's own tools take files only from the picker, not from a path).
- Told the model twice to load the installed Skill itself, after it tried `delegate --target home-contents-inventory` (not allowed).
- Stopped three loops with the stop button (341 photos treated as receipts, repeated folder requests, repeated file creation after the file was saved).
- Did the C7 check myself: I named the five items the Feb 18 photo shows and asked for those five rows. My message called one of them "the wooden console and side tables"; the console is not confirmed in that photo (above), so that row overstates the proof.
- Declined every write whose path was wrong (folder paths outside the Personal Folder or doubled inside it) and every write that would redo finished work (a second `mkdir` of the existing folder, two overwrites of the saved file with a shorter version), and allowed only writes inside `/home/player-1211-C05/Home Contents/Claims/2026-06-20 basement flood`.

## What the NAS did by itself on Dec 14

- Installed the Skill from Skill Hub in one step, about 30 seconds.
- Transcribed the 82-second voice note locally and listed all 21 named items, none of the 6 left out, nothing invented ("amena" written as Amana).
- Read the six receipt PDFs correctly.
- Created the claim folder, computed SHA-256 of both exhibits with its own checksum action (both identical to `sha256sum` of the same files on the PC), saved the claim document (`claim-2026-06-20-basement-flood.txt`, 2,277 bytes, 26 rows, both exhibits with their hashes, values left empty) at 05:33, and read it back from the NAS in a new chat at 05:46, byte for byte (`bytes_read: 2277, eof: true`).

## Why the installed run scored lower than the hand-sent run

The Skill's instructions are the same in both runs. The difference is who sends them to the experts. On Dec 2 each instruction went to the expert word for word, with the real paths, and the photo expert described the pre-loss photos batch by batch. On Dec 14 the local model rewrote every instruction in its own words before sending it, dropped the real paths, and the photo expert described two photos in the whole run (`vision-vlm` on `camera-roll/20240626_180723.jpg` and `camera-roll/20260218_085804.jpg`). A test of a stricter line in the user's message (attempt 4) did not change that: no instruction was sent as written. So the measured gap is the orchestrating model's, and the Dec 2 numbers are what the Skill's own instructions produce when they reach the experts intact.
