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
- **Print sheet:** the whole arrangement, with each Full's notation and coloured tala grid plus a pattern reference. **View print sheet** opens it inside the page (handy on an iPad); **Download print sheet** saves it as an HTML file to print.
- **Playback:**
  - Sound: a General MIDI instrument ([webaudio-tinysynth](https://www.npmjs.com/package/webaudio-tinysynth)), with Violin as the default.
  - Tempo and pitch: tempo in aksharas per minute, and sruthi in kattai with octave and fine tune.
  - Tala: clicks, an optional count-in, and an optional tanpura.
  - Looping and navigation: loop off, loop this permutation, or loop the whole sequence; repeat each permutation 1–4×; move with ‹ › or the arrow keys.
- **Tala grid:** shows the current Full pallavi and highlights the swara and beat being played.

## Live script

A **Live player** button opens a full-screen view of the whole RTP run as one continuous script. It plays at your tempo, shows every āvartanam on the tala grid, and auto-scrolls to follow the playhead. The composed script, in 2-kalai:

| Section | What plays | Āvartanams |
|---|---|---|
| 1 | Your arrangement's Fulls in 2nd kalam | one each |
| 2 | The arrangement's 1st-kalam Full | 2 |
| 3 | The arrangement's 3rd-kalam Full (played twice to fill the cycle) | 1 |
| 4 | Fx in 2nd kalam in the laghu; drutham free for your kalpanaswaram | 1 |
| 5 | One āvartanam free style (you play; tala and tanpura only) | 1 |
| 6 | A Shanmukhapriya sequence (20 + 24 + 28 = 72) | 1 |
| 7–26 | For Mohanam, Abheri, Kalyani and Madhyamavathi in turn: F1 + S0 in the previous raga; raga chayal of the new raga for one āvartanam; one āvartanam free style in that raga (you play; tala and tanpura only); the melakarta pattern adapted to the raga (14 + 14 + 14 + 10 + 10 + 10 = 72); then the 72-unit sequence (20 + 24 + 28) | 5 per raga |
| 27 | Laghu phrases in Shanmukhapriya (`srgprgpd gmpnmpnṡ srgmrgmp rmpnmpnṡ srgmpdnṡ`) and a gopuccham in the drutham | 1 |
| 28 | Srotovaha going up, in Shanmukhapriya | 1 |
| 29 | Korvai (54 + 27 + 54 + 27 + 54 = 216 units) | 3 |

Every note plays in its own raga's swaras. Free parts and raga chayals sound only the tala and tanpura by default. While one is playing, the status reads **Your turn · free style** (or the raga chayal), so it isn't mistaken for a count-in. Switch on **Play reference passages** (live player or cheat sheet) to hear a suggested passage in each of them: the raga chayal guides, a drutham kalpanaswaram and a free-style āvartanam in each raga. Each reference can be edited in the Live script panel, and the cheat sheet shows them while the option is on.

The **Live script** panel lets you:
- **Arrange sections:** move them up and down, duplicate, delete, or switch them off.
- **Choose the kalam:** play any section in 1st, 2nd or 3rd kalam. A section shorter than an āvartanam repeats to fill the cycle.
- **Add sections:**
  - a Full (Fx + Sx)
  - Fx followed by kalpanaswaram or raga chayal
  - free style
  - a 72-unit sequence
  - your arrangement's Fulls
  - ragamalika, srotovaha or korvai
- **Edit parts:** change any part's raga, second half, free length or notation. Each part is checked for its unit count and flags swaras outside its raga, and a section only saves when it fills whole āvartanams.
- **Choose the Fx:** pick which Fx the script uses.

The script is saved separately from patterns and arrangements.

### Cheat sheet

The **Cheat sheet** button shows the whole live script on one landscape screen:
- **Layout:** two columns per screen. A **Screens: 1 · 2 · 3** selector spreads the script over one, two or three full screens, and the text size adjusts so it fills them (about 13 px on one iPad screen, 21 px on two, 25 px on three). Swipe, use ‹ ›, or press the arrow keys to move between screens; during playback the sheet turns to the screen with the current part.
- **Colours:** each permutation and each section gets its own colour. In each Full, ‖ marks where the first half ends and the second half begins.
- **Free parts:** marked *you play*.
- **Playback with the MIDI instrument:** the sheet's top bar is a compact player that stays on one row, so the sheet keeps its space:
  - Play and Stop, and ⏮ ⏭ to move between parts.
  - The MIDI instrument and the tempo.
  - A metronome strip that steps 1 to 9 with the tala; in 2-kalai, the second count of each akshara lights more faintly.
  - **Mute** silences the instrument, tala clicks and tanpura while playback and the highlighting keep going. Closing the full-screen views turns the sound back on.
  - **Count-in** toggle (Count-in: On / Off): one āvartanam before Play starts, sounding only the 9 aksharas (clap, fingers, wave) while the metronome steps 1 to 9 and the bar shows "Count-in n of 9". With it off, the music starts immediately.
  - **Loop** toggle (Loop: On / Off): repeats the part that's playing (a Full or any section) until you switch it off. The bar shows the pass number. This is the same setting as the page's Loop · This permutation.
  - A ⋯ menu for reference passages, tanpura, tala clicks and Download for print.
  - Tap any coloured block to play from that part, or to jump there while playing.
  - The part that's playing is outlined, and the sheet turns to its screen.
- **Printing:** **Download for print** saves the same number of A4 landscape pages as the screens chosen.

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
