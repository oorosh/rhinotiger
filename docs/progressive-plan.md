# Progressive Psytrance Groove Box — plan

Status: implemented · 2026-12
Decisions taken: add a progressive world pack (keep dark psy / hi-tech) · pattern editing on the machine is the
groove-box feature · first milestone is one progressive world end to end.

## 0. What shipped

- Twelve worlds: the original eight, then SEA OF NIGHT (140), DEEP CURRENT (138), GLASS HORIZON (142) and
  SLOW ORBIT (136). Each progressive world has a chord progression for the atmosphere, a hook for the line, a
  sidechain, layer entry bars, and the PROG kick / ROLL bass / PAD / SHAKE types.
- The PATTERN page (EDIT twice): two bars of sixteenths a lane, per world; the white keys are the steps, the black
  keys the lanes (BASS, HAT, OPEN, CLAP, RIDE, LINE), OCT the bar, K1/K2 the note and accent, K3 the bar, K4 the
  seed, ALGORITHM the lock, REC held the clear. Editing is live; SAVE keeps the patterns with the settings.
- v2: a world chooses its line, percussion and atmosphere types too; the progressive worlds use PLUCK, SHAKE and
  a gated STAB chord (or PAD with no sway and no detune beating), so they no longer inherit ACID/HISS/MIST from the
  dark worlds. SEA/GLASS/SLOW use STAB; DEEP keeps the static PAD.
- v3: a 16th shaker and no closed hats in the progressive worlds; a low-pass pluck on the bass; a rounder PROG kick.
- v4, reference-driven: measured against an Ektoplazm CC progressive track, the Function Loops *Progressive Psytrance
  Movement* demo and a Splice/Zenhiser progressive demo. The pad moved above the low-mid and was high-passed; the bass
  gained a second harmonic so it sits in 60-120 Hz; the shaker/ride were softened; events dropped. The mix now sits in
  the packs' band range (sub 38%, bass 31%, lowmid 13%, mid 9%, high 4%, air 3%).
- `app/tests/pattern.txt`, `progressive.txt`, `progressive-pack.txt`; the full host suite passes.
- Docs: both manuals, README, `firmware.json`, `fmhub.json` and `fm1.toml`.
- Deliberate: AUTO PLAY still draws its sets from the first eight worlds (the progressive four are played by hand;
  adding them to its plan is a later spec, because it changes every AUTO test). No hall reverb and no arrangement
  mode were added; M4's new types were.
- Not verified here: the device build and an install (the JieLi toolchain and AC79 SDK are not on this machine).
  The host render is 1–2 % of real time, and the device budget has ~325 KB of app flash free.

---

## 1. Where the firmware is now

- Engine: `app/dsp/psy.c` (+ `line.c`, `events.c`, `fx.c`, `hands.c`). One kick, one rolling 2-op FM bass on the
  sixteenths, hats/open hat/clap/ride, one monophonic FM line, one-shot events, one held 3-voice atmosphere.
- Eight `world_t` rows, 145–186 BPM, dark psy to hi-tech. All parts are generated; the player steers with four macros
  and mutes. 15 pages, 4 knobs, 16 white + 11 black keys.
- Sections: groove / break / build / drop, kit turns, AUTO PLAY.
- Host simulator + scripted tests (`./test.sh`), web build, device build.
- Budgets: device CPU already sheds voices at its limit (events capped at 5); flash is an 856 KB part. Anything added
  has to be cheap and measured on the host.

**Not in it:** progressive psytrance (136–142, sparse groove, lush chord pads, melodic hooks), and any way to author
a pattern.

---

## 2. What "progressive" means in this engine

Progressive psytrance is not dark psy at a slower tempo. The differences that matter here:

| Element | Now (dark / hi-tech) | Progressive target |
|---|---|---|
| Tempo | 145–186 | 136–142 |
| Kick | hard, clicky, driven | tight, round, sub-forward, little click |
| Bass | distorted sixteenth roll | deep rolling sixteenths, filter pluck, more space between notes |
| Percussion | busy hats, rides, dense | sparse: offbeat open hat, 16th shaker, clap on 2 & 4 |
| Harmony | single held atmosphere, fifths | slow 4–8 bar chord progression, minor 7/9 colours, wide pad |
| Lead | random Phrygian walk, textural | repeating melodic motif / hook, transposed with the chords, delay |
| Space | echo, smear | long delay + reverb-like tail, sidechain pump on pad and bass |
| Structure | fast turns, short breaks | long 32/64-bar layers, 16-bar breakdown, 8-bar build |

The engine already has the right skeleton: the atmos is a 3-note chord with per-note detune, the line is a step
array, and the bass is a sixteenth roll. Progressive becomes feasible with:

1. a chord progression driving the atmos (instead of fixed fifths),
2. a hook mode for the line (motif instead of random walk),
3. a sidechain gain (pad and bass duck under the kick),
4. per-world layer entry bars (pad at 8, hats at 16, clap at 24, hook at 24),
5. tuned world values for a soft roll.

No new synth part, no new reverb, no new DSP core is required for the first slice.

---

## 3. What "groove box" means here

The machine stops being only a generator: the player can **lock and edit the pattern** the renderer plays.

Pattern lanes in the first version:

- BASS — 2 bars × 16 steps; on/off, note offset from the root, accent.
- LINE — 2 bars × 16 steps; on/off, note, accent (the existing `ln` arrays, locked).
- PERC — 4 lanes (closed hat, open hat, clap, ride) × 16 steps, on/off.

Pad chords are driven by the world's progression; editing chords is a later extension, not in the first editor.

Editing model:

- White keys 0–15 = steps 1–16; press to toggle.
- Black keys = lanes (BASS, HAT, OPEN, CLAP, RIDE, LINE); the held key names the lane.
- OCT− / OCT+ = bar 1–4.
- K1 = note (bass/line), K2 = accent/velocity, K3 = length/gate, K4 = mutate amount.
- ALGORITHM = lock/unlock the lane (locked = generator off for that lane).
- REC held = clear the lane; SAVE keeps it.
- Edit while playing. The renderer reads the same arrays; a locked lane survives drops and world changes.

Persistence: patterns are per world, saved in their own store object (not inside the settings record). A world you
never edited stays generated.

---

## 4. Design choices (and why)

### 4.1 Reuse the atmos as the pad

The atmos already renders three detuned FM voices with a shared modulator, filter, air, grain and pulse. A chord
progression is a change to `coefs()` (`cf.a_inc[i]`), not a new voice. This is the cheapest path and avoids adding a
seventh part to `NPART`, MIX, mutes, meters, lanes and the save record.

### 4.2 Reuse the line as the hook

The line already stores 32 steps of note/on/slide and re-draws on drops and mutation. "Hook" is a different draw
function: a short rhythmic cell, chord tones, repeated and transposed. `ln_step` stays the same.

### 4.3 Patterns are locks over generated data

Do not build a parallel sequencer. The generated arrays are already the source of truth; a lock flag makes the
generator skip a lane and the editor writes that lane's arrays. Less code, and the existing `ps_lane()` screen keeps
working.

### 4.4 Sidechain is one gain

A kick strike sets a duck envelope; the pad (and optionally the bass tail and line send) is multiplied by it. No
routing changes, no lookahead, one multiply per sample. Depth comes from the world (`duck`, 0 for existing worlds).

### 4.5 No reverb in the first slice

The existing echo already has SMEAR and a 464 ms buffer. A new hall reverb is the one change that can blow the CPU
budget. Use a longer echo time, SMEAR, and the wash send. Revisit only if the pad still sounds dry after tuning.

### 4.6 No new types until the sound needs them

A new kick or bass type changes `PS_NTYPE`, every `TYPE_NAME` row, the UI and the saved settings. The first slice
tunes the existing SOLID kick and ROUND bass through world values. Add a `PROG` kick / `ROLL` bass type only if the
tuned values cannot get there.

### 4.7 World count

`PS_NWORLD` goes 8 → 9 for the slice → 12 for the pack. PRESETS cycles all worlds in one list; there is no bank
switch in the first version (a bank is a UI feature, not a sound feature). The header already names the world.

### 4.8 Installability and flash budget

The expansion does not change the install path: it is still one `.fwsc` written over USB-MIDI by the fm1-base
installer (Chrome/Edge page, or `base/tools/fm1_install.py`). Verified budget against the v1.1 release:

| Region | Size | Used now | Room |
|---|---|---|---|
| App image (0x4000–0x93000) | 585,728 B | 260,744 B (v1.1 `-app.bin`) | ~325 KB |
| Data/store area (0x97000–0xE0000) | 299,008 B | settings + panel | patterns need one 8 KB pair |
| Release package `.fwsc` | — | 616,003 B | includes loader + resources |

- New code (world rows, chord/hook/sidechain, pattern UI) is estimated at ~5–10 KB: no risk against 325 KB free.
- Patterns get `OBJ_PATTERN` at `0xDE000` (two 4 KiB sectors, ending exactly at the data area's end). The template
  uses that pair for Bluetooth; RhinoTiger is built with `ble = false`, so it is free.
- RAM, not flash, is the tighter budget. Keep only the current world's pattern in RAM (a few hundred bytes) and
  read/write the rest through the store; do not keep 12 copies live.
- Building the device package needs the JieLi toolchain (`~/.jieli/toolchain`) and the AC79 SDK
  (`~/fw-AC79_AIoT_SDK`); neither is installed on this machine. The host and web builds work without them.
- Installing from a terminal additionally needs `mido` + `python-rtmidi`; the browser installer needs neither.
- Risk is the same as any third-party firmware: it replaces the stock one, does not read the stock firmware's
  saved data, and reverts through the installer's "Back to the stock firmware". The FM-1 has a safe mode after two
  failed starts, and the installer can reach it there.

---

## 5. Milestones

### M1 — One progressive world, end to end (vertical slice)

**Goal:** a 140 BPM world that sounds progressive enough to judge, with pads, hook, sidechain and a soft roll. No
pattern editor yet.

**World sketch — "SEA OF NIGHT" (starting values; tune by ear):**

| Field | Value |
|---|---|
| bpm / root | 140 / G1 (MIDI 31) |
| trip / gallop / off | 0 / 0 / 0 (straight roll) |
| ratio / index / index_ms / floor | 1.0 / 2.0 / 26 / 0.15 |
| gate / drive | 0.55 / 1.1 |
| kick_bright / kick_len | 0.55 / 1.0 |
| hat_ms / open_ms / hat_hp | 22 / 90 / 0.82 |
| clap_hz / ride | 1200 / 0 |
| ev_density / ev_low / ev_mid | 2 / 20 / 50 |
| atmos / brk | 0.75 / 32 |
| line / line_dens / line_oct / line_range | 0.85 / 0.35 / 24 / 7 |
| line_chrom / line_slide | 10 / 5 |
| line_ratio / line_index / line_ms / line_gate | 1.0 / 2.2 / 120 / 0.7 |
| new: prog / pad_prog / duck / hook | 1 / 1 / 55 / 1 |
| new: layer bars (hat, clap, line) | 16 / 24 / 24 |

**Tasks**

1. `app/dsp/psy.h`
   - `PS_NWORLD` 9.
   - `world_t` additions: `prog`, `pad_prog`, `duck`, `hook`, `lay_hat`, `lay_clap`, `lay_line`.
2. `app/dsp/psy.c`
   - Add the world row; existing rows get zero defaults (C initialises the rest).
   - `prog_chord(w, bar, i)`: 4 progressions, 8-bar loop; `coefs()` uses it for `cf.a_inc[i]`; glide the pitch over
     ~30 ms so chord changes do not click.
   - `s.duck` envelope: set on kick strike, decay ~120 ms; multiply the atmos and the line send by
     `1 - w->duck * s.duck`.
   - `perc_step()`: use `w->lay_hat` / `w->lay_clap` instead of the hardcoded `bar >= 8/16/24`; add a quiet 16th
     shaker for `prog` worlds.
   - `ln_step()`: use `w->lay_line`; call the hook draw when `w->hook`.
   - `line.c`: `ln_draw_hook()` — a 2-bar rhythmic cell (8–12 onsets), notes from the chord/scale, repeated with a
     transpose that follows `pad_prog`; mutate only on Drift/Mutate, not every 4 bars.
3. `app/app.c`
   - Settings validation already follows `PS_NWORLD`; no other change needed for M1.
4. `app/tests`
   - Update `worlds.txt` for the 9th world (the 30 s render).
   - New `progressive.txt`: select the world, check bpm 140, wait through a break/build/drop, check meters on
     KICK/BASS/ATMOS/LINE, check no shed.
5. Docs
   - `app/docs/MANUAL.md` worlds table row (English first; Japanese after tuning settles).

**Acceptance**

- All existing tests pass; new `progressive.txt` passes.
- A 60 s host render of the world is recognisably progressive (ear check: rolling bass, pad, hook, no busy hi-tech
  percussion).
- 8 minutes of host play with no `ps_shedding()`.
- Changing world away and back does not leave stuck chord or duck state.

**Not in M1:** pattern editing, new synth types, bank UI, reverb.

---

### M2 — Pattern editor (the groove box)

**Goal:** author a bassline, hook and percussion pattern on the panel, lock it, save it, hear it after a reboot.

**Data**

```c
#define PAT_BARS 4
#define PAT_STEPS 16
/* per world: 2 bars, 16 steps */
uint8_t  on[3][PAT_BARS][2];      /* bitmask, one bit per step */
int8_t   note[2][PAT_BARS][PAT_STEPS];  /* bass, line */
uint8_t  accent[2][PAT_BARS][PAT_STEPS];
uint8_t  perc_on[4][PAT_BARS][2]; /* hat, open, clap, ride */
uint8_t  lock_mask;               /* 1 << lane */
```

Rough size: < 400 B per world; 12 worlds < 5 KB. Fits the store's two 4 KB sectors if stored as one object (or per
world with a compact header).

**Tasks**

1. `app/dsp/psy.h` / `psy.c`
   - Pattern storage + `ps_pat_*` API (lane/bar/step, note, accent, lock, clear, playhead).
   - Bass: in `step()`, when `lock_mask` has BASS, use the pattern's on/note/accent instead of `s.pat`/`jump`.
   - Perc: when locked, `perc_step()` reads the 4 lane bitmasks.
   - Line: `ln.lock` skips `ln_draw`/mutation; `ln_step` reads the locked on/note/slide.
   - `ps_lane()` shows the locked pattern (already reads the same arrays).
2. `app/app.c`
   - New page `PG_PATTERN`, under EDIT after MIX (`PAGE_NAME`, `PAGE_BTN`, `page_par`, `knob_name`, `page_lane`).
   - Key handling in PATTERN mode: steps, lanes, bar, clear; disabled for the ECHO performance.
   - Draw: 16 pads, lane/bar header, note name, lock state.
   - `app_expect`: `pat_lane`, `pat_bar`, `pat_step`, `pat_lock`, `pat_note`.
3. Persistence
   - `app/app.h`: `OBJ_PATTERN`, add the offset to `APP_STORE_MAP` (e.g. `0xDE000u`).
   - `app.c`: load on boot after the settings, save on GLOBAL SAVE; a magic/version byte; invalid → generated.
   - Per-world sets, or one set tied to the current world in v1 (see open decisions).
4. Tests
   - `pattern.txt`: toggle steps, lock, play, `ps_lane`/`pat_step` checks, unlock.
   - `pattern-save.txt`: edit, SAVE, `reboot`, expect the same steps.
   - `pattern-clear.txt`: REC held clears, world change keeps the other lanes.
5. Docs
   - `MANUAL.md`: the PATTERN page, controls table, a short "pattern editing" section.

**Acceptance**

- Edit a 2-bar bassline and a 4-bar hook; lock both; they play over the generated kick/perc.
- Changes are audible within the next bar, no clicks.
- Save → reboot → same pattern.
- Unlock returns to the generated pattern on the next bar.
- All existing tests pass.

---

### M3 — The progressive pack

**Goal:** a bank of progressive worlds that are distinct from each other and from the dark worlds.

**Worlds (names are placeholders):**

| # | World | BPM | Root | Character |
|---|---|---|---|---|
| 8 | SEA OF NIGHT | 140 | G | melodic, big pad, hook, the reference |
| 9 | DEEP CURRENT | 138 | F | deep/minimal, sub bass, few events, long layers |
| 10 | GLASS HORIZON | 142 | A | bright, plucked hook, wider pads, more ride |
| 11 | SLOW ORBIT | 136 | E | dark progressive, longer bass notes, sparse |

**Tasks**

1. `psy.c`: three more world rows; `PS_NWORLD` 12.
2. Chord progressions: at least 4, assigned per world.
3. `auto.h`: at first verify `au_plan` would pick the new worlds; in the shipped version it keeps its pool at the
   first eight (`AU_WORLDS`) so every AUTO test and setlist stays as it was. Adding the progressive four is a later
   spec change, not a bug.
4. `worlds.txt`: 12 renders; add a shorter `progressive-pack.txt` for routine runs.
5. Docs: manuals, `README.md`, `firmware.json` / `fmhub.json` copy, site if the page lists worlds.

**Acceptance**

- Each of the four worlds is distinguishable in a 30 s render.
- All tests pass, host CPU still no shed on the device-like block load.
- AUTO PLAY keeps its eight-world sets (see §0); progressive chapters are a follow-up.

---

### M4 — Optional, only if M1–M3 ask for it

- New `PROG` kick and `ROLL` bass types (if world tuning is not enough).
- A cheap hall/schroeder reverb as an ECHO kind (only after a CPU measurement on the device).
- Chord editing in the PATTERN page (pad progression per bar).
- A section/arrangement mode (author intro/break/build/drop lengths); not part of this plan.

---

## 6. Test plan

- Host scripts are the contract: every feature gets a script in `app/tests/`, judged by exit code.
- New expectations needed: `choose world 8`, `expect pat_step`, `expect pat_lock`, `expect duck` (or a meter
  proxy), `expect shed 0`.
- Ear checks are not automated: render 60 s WAVs with `wav …` / `wavstop` and listen; keep the reference renders in
  `app/build/host/` out of git.
- Regression: run the full suite before each milestone; `worlds.txt` is slow, so keep a fast subset for the loop
  (`./test.sh basic controls seq pattern`).
- Device: build and install at M1 and M3, listen for dropouts and check GLOBAL's CPU reading; `%!` must not appear
  in normal play.

---

## 7. Risks

| Risk | Likelihood | Mitigation |
|---|---|---|
| It still sounds like dark psy at 140 | Medium | The pad/hook/sidechain are the differentiators; A/B against reference tracks by ear; keep densities low |
| CPU headroom on device | Medium | No reverb; pad is already 3 voices; measure with GLOBAL CPU; shed path exists |
| Chord changes click | Low | 30 ms pitch glide, no phase reset |
| Page count breaks tests | Low | Update the five tests that hardcode page 14; keep PATTERN before ECHO or update indices |
| Pattern storage overflow | Low | ~5 KB of 8 KB; store per world compactly; check `plat_store_room` |
| Old saves | Low | Settings record unchanged in M1/M2; patterns are a separate object with a version byte |
| UI key conflicts with ECHO performance | Medium | PATTERN mode is a page; key roles switch on the page, like ECHO |
| Scope creep into arrangement mode | Medium | M4 is explicitly out; only revisit after the pack plays |

---

## 8. Decisions (resolved)

1. **Pattern ownership:** one set per world, ~200 B each, one compact store object.
2. **Page position:** PATTERN under EDIT, after MIX; page indices and tests updated.
3. **PRESETS:** 12 worlds in one cycle.
4. **Editor scope:** bass + line + the four percussion lanes (HAT, OPEN, CLAP, RIDE).
5. **Manual:** English and Japanese both updated in the same change.
6. **Pattern length:** two bars, not four (matches the line's phrase and keeps the editor's grid one row).

---

## 9. First week (M1 task order)

1. Add `world_t` fields and the `SEA OF NIGHT` row; `PS_NWORLD` 9; host builds and `worlds.txt` updated.
2. Add `prog_chord()` + glide; hear a pad progression over the existing groove.
3. Add the sidechain envelope; hear the pump.
4. Add `ln_draw_hook()`; hear a repeating hook.
5. Tune the world values (kick, bass, perc, levels) with 60 s renders.
6. Add the layer bars and the shaker; check the intro and breakdown.
7. Write `progressive.txt`; run the full suite; render a 60 s WAV for the ear check.

Then stop and judge the slice before starting M2.
