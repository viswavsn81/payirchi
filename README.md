# Payirchi (பயிற்சி)

Practice sessions for Carnatic mandolin. Each session plays the swaras on a General MIDI instrument at your tempo and sruthi, counts the tala alongside, and shows where you are on a tala grid.

Open `index.html` for the navigator. It links to each session.

| Session | Folder | What it practises |
|---|---|---|
| Khanda Triputa Pallavi | [`rtp-pallavi/`](rtp-pallavi/) | RTP pallavi permutations through 2nd, 1st and 3rd kalam |
| Korvai Practice | [`korvai/`](korvai/) | Free-style avartanams, then a gopuccham and srotovaha leading into a korvai, for any saved song |
| Chakkani Raja Korvai | [`chakkani-raja/`](chakkani-raja/) | The 70-swara Kharaharapriya korvai in Adi 2-kalai, landing on the eduppu 6 swaras after samam |

All sessions offer all 72 melakarta ragas.

## Running

Open `index.html` in a browser, or serve the folder with any static server or GitHub Pages. The pages load the MIDI synth ([webaudio-tinysynth](https://www.npmjs.com/package/webaudio-tinysynth)) from jsDelivr and fonts from Google Fonts.

Opened from the repo, saved patterns, arrangements and songs stay in that browser's local storage. The claude.ai versions of these pages sync them across devices.

## Notation (all sessions)

| Write | Meaning |
|---|---|
| `s r g m p d n` | swaras |
| `'` after a swara | upper octave (`s'` = ṡ) |
| `.` after a swara | lower octave (`n.` = ṇ) |
| `,` | one unit of karvai |
| `;` | two units of karvai |
| spaces and `\|` | phrase groups only (no timing) |
