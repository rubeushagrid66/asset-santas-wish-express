# Audio spec — Santa's Wish Express

This file turns the audio section of `CLAUDE_BRIEF.md` into a shopping list.
Every row below is one deliverable: a file to record, commission or licence,
plus the exact format and the loudness it has to hit.

Nothing in `Audio/` is filled yet. Audio cannot be generated in this repo's
pipeline, so each file has to come from a recording session, a commission, or a
library whose licence allows use in a published Roblox game.

---

## 1. Format, for every file

| Setting | Value |
|---|---|
| Deliver | `.wav` master **and** `.ogg` for Roblox upload |
| Sample rate | 44.1 kHz |
| Bit depth (wav) | 24-bit master, 16-bit acceptable |
| Channels | music stereo, foley mono unless the sound needs width, voice mono |
| Peak | at or below −3 dBFS, no clipping, no limiter pumping |
| Music loudness | −14 LUFS integrated |
| Foley loudness | −18 to −16 LUFS short-term, so it sits under the music |
| Voice loudness | −16 LUFS short-term |
| Trim | foley and voice trimmed tight, no silence at the head, fade the tail |
| Loops | seamless, no click at the seam; write the loop point in the licence note |

Naming is the repo rule: kebab-case with a version suffix, e.g.
`music-base-v1.wav`, `foley-snow-step-01-v1.ogg`, `voice-santa-hohoho-v1.wav`.

Every file needs a `.md` note beside it. Template at the bottom.

Tone for all of it: warm, gentle, never startling, child-safe volume. No sudden
transients, no harsh buzzers. Pitch variation happens in code, so deliver one
clean take rather than many pitched copies, except where a set is listed.

---

## 2. Music — `Audio/Music/`

Four pieces, all in the **same key and tempo** so they can be layered and
crossfaded live. Suggested: C major, 96 BPM, 8-bar loops. Instruments: celesta
or music box, pizzicato strings, sleigh bells, light hand percussion, soft
upright bass. Acoustic, small ensemble, no synth pads, no drum kit.

| File | Length | What it is |
|---|---|---|
| `music-base-v1` | 8 bars, seamless | celesta or music box plus pizzicato. Plays while roaming, always on |
| `music-rhythm-v1` | 8 bars, seamless | sleigh bells and light percussion only. Layers **on top of** base when an order is active |
| `music-workshop-v1` | 8 bars, seamless | cozy indoor variant of base: warmer, slower feel, add soft bass |
| `music-fanfare-v1` | 2 to 3 seconds | short warm delivery sting. **Not a loop.** Ends on the tonic |

**Adaptive behaviour Muse implements:** `music-base` runs always.
`music-rhythm` fades in over about 1 second when the player takes an order.
When the bonus timer drops below 10 seconds, raise playback speed to about
1.08 and lift `music-rhythm` by 2 dB; return to normal when the timer ends.
The timer is a bonus, never a fail state, so the music must stay cheerful —
no tension chords, no minor shift.

Deliver the rhythm layer as a separate file, not baked into the base. That is
what makes the layering work.

---

## 3. Foley and SFX — `Audio/Foley/`

| File | Count | Notes |
|---|---|---|
| `foley-snow-step-01..03-v1` | 3 | boot compressing fresh snow, 300 ms each, clearly different from each other |
| `foley-wood-step-01..03-v1` | 3 | workshop and shop floors |
| `foley-paper-rustle-v1` | 1 | wrapping paper handled |
| `foley-fold-crease-v1` | 1 | a single firm paper crease |
| `foley-ribbon-pull-v1` | 1 | ribbon drawn tight, ending in a small tink |
| `foley-puzzle-pop-01..06-v1` | 6 | a rising set, each a semitone up. Used for combo steps in a mini-game |
| `foley-item-pickup-v1` | 1 | soft cloth and wood tap |
| `foley-rucksack-full-v1` | 1 | low muffled thud, the "no room" cue. Gentle, not a buzzer |
| `foley-shop-door-toy-v1` | 5 total | one door bell per shop: toy, doll-and-plush, sports, book-and-art, bakery. Same bell, different pitch and decay |
| `foley-ui-click-v1` | 1 | tiny bell, under 120 ms |
| `foley-bell-count-v1` | 1 | currency tick, used repeatedly while a number counts up |
| `foley-star-chime-v1` | 1 | star awarded |
| `foley-sleigh-bells-loop-v1` | 1 | seamless loop for sleigh travel |
| `foley-reindeer-trot-v1` | 1 | hooves on snow, loopable |
| `foley-error-boop-v1` | 1 | gentle descending two-note boop. Never harsh |
| `foley-success-chime-v1` | 1 | three-note rising chime |

That is 29 files.

---

## 4. Voice — `Audio/Voice/`

English only. Deliver each line as its own file.

**Santa**, warm older male, unhurried, never shouty:

| File | Line |
|---|---|
| `voice-santa-hohoho-v1` | "Ho-ho-ho!" — plays on delivery |
| `voice-santa-merry-christmas-v1` | "Merry Christmas!" |
| `voice-santa-thinking-hum-v1` | a short thinking hum, no words |
| `voice-santa-bag-full-v1` | "Ho-ho… full already!" |

**Children**, three voice variants each so the twelve kids do not all sound the
same:

| File | Line |
|---|---|
| `voice-kid-gasp-01..03-v1` | happy gasp |
| `voice-kid-giggle-01..03-v1` | giggle |
| `voice-kid-thanks-01..03-v1` | "Yay! Thank you, Santa!" |

That is 13 files.

**Casting note:** use adult performers who can pitch young, or a licensed
child-voice library with a clear commercial licence. Do not record real
children without written consent from a parent or guardian, and do not put any
identifying detail in the file or the note.

---

## 5. Licence note — required beside every file

Save as `<same-name>.md`:

```markdown
# foley-snow-step-01-v1

- Source: original recording / library name / commission
- Author: who recorded or performed it
- Licence: the exact licence, e.g. CC0, CC-BY 4.0, commercial library licence #1234
- Attribution required: yes or no, and the exact credit line if yes
- Date obtained: YYYY-MM-DD
- Loop point: none, or "seamless, 0.000 to 4.000 s"
- Processing: what was done, e.g. high-pass 80 Hz, normalised to -16 LUFS
```

A file without this note does not ship. CC-BY needs its credit line collected
into one in-game credits screen.

---

## 6. Priority

1. `music-base`, `music-rhythm`, `music-fanfare` — the loop is audible everywhere.
2. `foley-ui-click`, `foley-bell-count`, `foley-star-chime`, `foley-success-chime` — every screen uses them.
3. `voice-santa-hohoho` — the delivery payoff.
4. Snow and wood steps.
5. Everything else.

Total: 4 music, 29 foley, 13 voice, 46 files, each with a `.wav`, an `.ogg` and
a licence note.
