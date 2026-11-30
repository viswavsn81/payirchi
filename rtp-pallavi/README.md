# Khanda Triputa Pallavi practice player

A single-page practice tool for an RTP pallavi in Shanmukhapriya, set in khanda jati triputa talam (5 + 2 + 2 = 9 aksharas).

The raga can be switched to any of the 72 melakartas; Shanmukhapriya is the default.

The pallavi is 72 swara units: a 40-unit first half and a 32-unit second half.

## What it does

- **Patterns:** lists the first-half (F) and second-half (S) permutations. Each one can be edited, added or deleted, and a pattern only saves when its units fit the tala (40 or 32).
- **Arrangement:** builds a practice sequence of Full pallavis (Fx + Sy), played in this order:
  - 2nd kalam: any number of Fulls. Add a row with + on any row or with Add Full at the end.
  - 1st kalam: one Full.
  - 3rd kalam: one Full.

  The tala speed stays the same in every kalam (1 : 2 : 4 speeds):

  | Kalam | Swaras per count | Āvartanams per Full (2-kalai) |
  |---|---|---|
  | 1st | 2 | 2 |
  | 2nd | 4 | 1 |
  | 3rd | 8 | 1, with the Full played twice to fill it |

  Arrangements can be named, saved and loaded again.
- **Tala kalai:** 2-kalai (18 counts per āvartanam, the default) or 1-kalai (9 counts). Any Full shorter than one cycle repeats to fill it.
- **Colour schemes:** colour the tala grid by halves, kalams, each pattern, laghu and drutams, or swaras (Sa to Ni).
- **Print sheet:** downloads an HTML file of the whole arrangement, with each Full's notation and coloured tala grid plus a pattern reference. Open it in a browser and print it.
- **Playback:**
  - Sound: a General MIDI instrument ([webaudio-tinysynth](https://www.npmjs.com/package/webaudio-tinysynth)), with Violin as the default.
  - Tempo and pitch: tempo in aksharas per minute, and sruthi in kattai with octave and fine tune.
  - Tala: clicks, an optional count-in, and an optional tanpura.
  - Looping and navigation: loop off, loop this permutation, or loop the whole sequence; repeat each permutation 1–4×; move with ‹ › or the arrow keys.
- **Tala grid:** shows the current Full pallavi and highlights the swara and beat being played.

## Live script

A **Live player** button opens a full-screen view of the whole RTP run as one continuous script. It plays at your tempo, shows every āvartanam on the tala grid, and auto-scrolls to follow the playhead. The script, in 2-kalai:

| Step | What plays | Āvartanams |
|---|---|---|
| 1 | Your arrangement's Fulls in 2nd kalam | one each |
| 2 | 3rd kalam Full (played twice to fill the cycle) | 1 |
| 3 | 1st kalam Full | 2 |
| 4 | Fx twice in 3rd kalam in the laghu; drutham free for your 3rd-kalam kalpanaswaram | 1 |
| 5 | Fx, then your kalpanaswaram for the drutham and one more āvartanam | 2 |
| 6, 8, 10, 12 | Fx in the current raga, then the drutham free for your raga chayal of the next raga (Mohanam → Abheri → Kalyani → Madhyamavathi) | 1 each |
| 7, 9, 11, 13 | Fx recomposed in that raga, then a composed kalpanaswaram: drutham (4+4+4+5+5+5+5 = 32) and one āvartanam (15+18+21+18 = 72) | 2 each |
| 14 | Ragamalika laghu (two counts each of Mohanam, Abheri, Kalyani, Madhyamavathi, Shanmukhapriya) and a gopuccham in the drutham | 1 |
| 15 | Srotovaha going up | 1 |
| 16 | Korvai (54 + 27 + 54 + 27 + 54 = 216 units) | 3 |

Every note plays in its own raga's swaras. Free parts sound only the tala and tanpura. Each raga chayal has a suggested guide phrase on screen; it plays only when **Play chayal guides** is on.

The **Live script** panel lets you:
- switch steps on or off,
- choose which Fx the script uses,
- edit every composed part. Each part is checked for its unit count and flags swaras outside its raga.

The script is saved separately from patterns and arrangements.

## Running it

Open `index.html` in a browser. It loads the synth from jsDelivr and fonts from Google Fonts.

Saved patterns and arrangements are synced across devices only when the page runs as a claude.ai artifact. Opened as a local file, it saves them in the browser's local storage.

## Notation

| Write | Meaning |
|---|---|
| `s r g m p d n` | swaras |
| `'` after a swara | upper octave (`s'` = ṡ) |
| `.` after a swara | lower octave (`n.` = ṇ) |
| `,` | one unit of karvai |
| `;` | two units of karvai |
| spaces and `\|` | phrase groups only (no timing) |
