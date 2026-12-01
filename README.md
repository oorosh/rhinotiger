# RhinoTiger（犀虎）

![RhinoTiger](app/docs/img/screen-logo.png)

A generative psytrance firmware for the M-VAVE FM-1, from dark psy to hi-tech. It plays by itself; you steer it.

A kick, a rolling FM bass, percussion, a repeating line, one-shot sounds and a held atmosphere play on a grid of
sixteenths, in twelve worlds: eight dark psy and four progressive, with chord stabs and pads, pluck hooks and a sidechain.
You steer with four macro knobs and a mix with mutes; the keys throw one-shot sounds into the
music, or play sixteen effects over it; the PATTERN page locks and edits the bass, the hook and the percussion on the
machine; AUTO PLAY plays a whole set by itself. The manual:
[app/docs/MANUAL.md](app/docs/MANUAL.md) (日本語: [app/docs/MANUAL.ja.md](app/docs/MANUAL.ja.md)); the site, to try it in
the browser and install it: https://hacha.github.io/rhinotiger/

It reads nothing another firmware saved (projects, presets, samples), and that may not be there when you go back to
it: back it up first.

## Controls

| Control | Does |
|---|---|
| SELECT | turns through the 16 pages, MAIN to GLOBAL |
| HOME | MAIN: the four macros Energy, Detail, Dark, Drift; again: GROOVE (Tempo, Root, Fills, Sit out) |
| SEQ | BREAK (Breaks, Length, Gap, Morph); again: BUILD (type, ending, length); again: AUTO (AUTO PLAY, Minutes, Seed, Perform) |
| SEL | KICK (Tune, Drive, Punch, Decay); again: BASS (Bite, Decay, Length, Drive) |
| ENV | PERC (Hats, Open, Clap, Tone); again: EVENTS (Density, Runs, Pitch, Spread) |
| LFO | LINE (Bite, Decay, Length, Drive); again: LINE SEQ (Density, Mutate, Range, Slide); again: ATMOS (Colour, Air, Motion, Depth). Held on LINE or LINE SEQ: the phrase is drawn anew |
| EDIT | MIX: a part's Level, Send and Mute; again: PATTERN (the step editor) |
| FX | ECHO (Feedback, Tone, Time, Level); the keys play the effects |
| GLO | GLOBAL (Lights, Theme, CPU); SAVE here keeps everything, held: the defaults |
| PRESETS | the world, from the next bar |
| ALGORITHM | the type of the page's part (on MAIN: the kit; on ECHO: the kind of echo; on PATTERN: lock the lane) |
| K1..K4 | the four knobs of the page shown |
| PLAY | plays or rests |
| SAVE | on GLOBAL: keeps everything; elsewhere: calls a break |
| ARP | calls a build, then the drop |
| REC | takes what the keys throw into a loop of up to four bars, from the next bar; held: clears it (on PATTERN: clears the lane) |
| OCT- / OCT+ | the octave of the keys' sounds, from one down to two up |
| Keys | the 16 white keys throw one sound each; a black key held with one turns it into a rhythm (eighths, triplets, gallop, scatter, climb, fall...) |
| Keys on ECHO | the white keys are sixteen effects while held (repeats, filters, wash, dub, freeze, reverse, tape, riser, stairs, gate); the black keys mute the six parts, fill, half time, gap, kick and bass out, all back |
| Keys on PATTERN | the white keys are the bar's sixteen steps; the black keys choose the lane (BASS, HAT, OPEN, CLAP, RIDE, LINE) |

Every button glows dim; the one whose page shows is lit.

The twelve worlds, picked with PRESETS:

- SWAMP RADIO (145): low and muffled, a soft stuttering bass, a loud atmosphere.
- UNDER THE ROOTS (148): deep and long, a thick low bass, a dark swell.
- COLD SIGNAL (152): cold dark psy, hard short sixteenths, a short line creeping in semitones. The one it starts in.
- RUBBER CIRCUS (156): bouncing, a talking line, gurgles, bars of triplets.
- BLACK UNDERTOW (160): heavy, a distorted bass, a long dragging line, big breaks.
- COPPER NERVE (168): tight, a short metallic repeat, staircases, a ride on the eighths.
- GLASS INSECTS (176): bright hi-tech, clean sixteenths, a bright metallic line, staircases flying left and right.
- CHROME SWARM (186): fast and fine, the densest world, almost no atmosphere in the groove, breaks of only four bars.

The progressive four, slower and smoother: a rolling bass with a filter pluck, a chord stab or pad, a sidechain, a
pluck hook, and a 16th shaker instead of the dark worlds' closed hats.

- SEA OF NIGHT (140, G): melodic, chord stabs and a pluck hook, a long intro and a long break.
- DEEP CURRENT (138, F): deep and minimal, the sub forward, few events, a deep pad and a pluck line.
- GLASS HORIZON (142, A): bright and euphoric, chord stabs, the hook higher, a ride, a shorter build.
- SLOW ORBIT (136, E): dark progressive, a longer bass, dark chord stabs, a pluck line, a slow orbit.

## Pattern editing

On the PATTERN page (EDIT, twice) the music stops being only generated:

| Control | Does |
|---|---|
| White keys | the sixteen steps of the bar: press to put a note in or take it out |
| Black keys | the lane: BASS, HAT, OPEN, CLAP, RIDE, LINE |
| OCT− / OCT+ | the bar (1 or 2) |
| K1 / K2 | the last step's note (bass and line) and its accent |
| K3 / K4 | the bar; seed the lane from the world's own pattern |
| ALGORITHM | lock or free the lane (a locked lane plays your pattern) |
| REC held | clear the lane |

A pattern is the world's; SAVE on GLOBAL keeps it. A lane that is free plays what the world generates, as before.

## Build

```sh
git submodule update --init --recursive
./build.sh --host                     # host simulator (a C compiler is enough)
./test.sh                             # the host simulator, every script in app/tests (or: ./test.sh basic)
./build.sh --web                      # browser emulator (Emscripten)
./serve.sh [port]                     # serve it on http://localhost:8000/
./site.sh X.Y PKG [--push]            # the site (app/build/site) from a release's package; --push: to gh-pages
./build.sh                            # device package (JieLi toolchain + AC79 SDK)
./install.sh                          # device package, then installed over USB-MIDI (--no-build: as built)
```

## Docs for maintainers

- [docs/autoplay-spec.ja.md](docs/autoplay-spec.ja.md): the AUTO PLAY specification (Japanese).
- [LICENSING.md](LICENSING.md): what is under which licence.

## Licence

GPL-3.0-only (see LICENSE). Built on [fm1-base](https://github.com/charlesvestal/fm1-base) (MPL-2.0) and
felucca-bsp. See LICENSING.md.
