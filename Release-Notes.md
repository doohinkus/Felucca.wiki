# Release notes

Newest first. Upgrading from 1.1.5.x: see [[Upgrading-from-1.1.5]].

## New in 1.5.6

1.5.6 is the release after 1.5.1 (1.5.5 was never released): everything below is new since 1.5.1. "OCT− held +
a knob: that value back to its default" (#205) was tried and left out, so OCT− shifts the octave when pressed, as in
1.5.1.

- **Conditions on steps, and FILL** (#209): on **SEQ > DETAIL**, KNOB 1 (CHANCE) goes on past 100 % into the
  conditions **1:2 2:2 1:3 2:3 3:3 1:4 2:4 3:4 4:4 FILL !FILL**. `a:b` plays the step on loop a of every b loops of its
  track (1:2 every other loop, 4:4 only on the 4th; the count starts on PLAY and at each SONG section), so one pattern
  changes over two, three or four bars. **FILL** steps play only while **GLO + E4** (FILL) is held, **!FILL** steps only
  while it is not. A step has a CHANCE or a condition; EDIT on DETAIL puts it back to 100 %. AUTOMATION lists them as
  COND rows, and STEP marks the step.
- **EUCLID in SEQ TOOLS** (#186): SEQ held + **F4**: a Euclidean rhythm on the selected track, written at once (you
  hear it while playing). KNOB 1 **HITS**, 2 **STEPS** (the cycle, repeated through LEN), 3 **ROT**; OCT+ applies, OCT−
  cancels. DRUM: the selected lane; other engines: the hits keep the step's own note (or take the root). One undo.
- **DOUBLE and HALF in SEQ TOOLS** (#85): SEQ held + **D5** doubles the pattern (steps 1..LEN once more after them, LEN
  x2, up to 64 steps), **E5** halves it (the first half kept). The steps go whole, with their CHANCE or condition,
  RATCH, NUDGE, VEL, locks and automation. One undo each.
- **A MIDI channel per track** (Discussions #202, #143): MENU > MIDI > MIDI IN has **TRACK**, and the MIDI tab has
  **T1 CHANNEL … T4 CHANNEL**: 1–16, **OMNI** (any channel no other track has) or **OFF**. Drums on 10, bass on 2, a pad
  on 8 and a lead on 11, for example. Notes, pitch bend, the CC map, CC1 / CC11, aftertouch and Program Change follow
  the track's channel; a channel two tracks have plays the first of them. The channels are 1–4 until you change them,
  so TRACK starts out as CH1-4. Saved with the project, like MIDI IN.
- **MIDI shows the track it plays** (Discussion #208): a MIDI note lights its track's number for a moment (the header,
  HOME TRACKS / LEVELS, the MIXER). **MENU > MIDI > AUTO SELECT** (OFF by default) makes the track the notes play the
  selected one, so the knobs edit what you are playing; it waits while the selected track is playing too, so a chord
  across tracks does not flicker. Not with MIDI IN SEL.
- **MIDI notes wake the screen:** with SCREEN OFF on, a MIDI note turns the screen back on and keeps it on, and still
  plays. Clock, CCs and SysEx do not count. **MENU > MIDI > SCREEN WAKE**: **+MIDI** (the default) or **PANEL** (the
  panel only, as before).
- **SELECT can step the pages** (Discussion #188): MENU > CONTROL > **SELECT**: BPM (the default, the tempo as before)
  or **PAGE**: turning SELECT steps the pages of the page family shown, as a tap of its button does (left goes back).
  The tempo is then GLO + SELECT, CLOCK's KNOB 1 or GLO's TAP.
- **SELECT can play: MODW and VEL** (Discussion #84): two more SELECT values. **MODW**: SELECT moves the selected
  track's mod wheel 0–127, as MIDI CC1 does (so MODW in the MOD matrix follows it), and sends it as CC1. **VEL**:
  SELECT sets the velocity the panel keys play at, 1–127 (100 from power-on), heard, sent and recorded. The value shows
  in the header; neither is saved (the setting is).
- **QNT SEQ+T** (#218): a fifth QNT value on the SCL page, after SEQ: SEQ, and the sequence follows **TRN** too (each
  step's notes move by TRN, then snap onto the scale, as they play; the steps keep what was written), so turning TRN
  transposes the pattern and the keys together. Notes recorded with TRN at +3 already sound 3 up and move again under
  SEQ+T: record at TRN 0, then turn it.
- **LEDS: INV LO and INV HI** (Discussion #212): MENU > DISPLAY > LEDS has two more values after INV, INV with the lit
  LEDs dimmed to a steady low level (HI about 1/8 of full, LO about 1/12), so INV no longer glares in a dark room.
- **The header** centres its play state, metronome and tempo as one group.
- **CLEAN INIT** (#190): the engine's basic sound with nothing added (E1–E8 at the engine's defaults, no FX sends,
  INSERT OFF, no LFO / ENV / MOD amounts; FM6 a single sine). SAVE > TOOLS: KNOB 2 a click past INIT; in the EDIT layer
  F5. INIT is as it was (the engine's first preset).
- **SAVE > PROJECT: ERASE** (#199): KNOB 2 picks ERASE, OCT+ asks "ERASE PROJECT B?", OCT+ again erases the slot.
  Only while stopped.
- **PHASE has FOLD** (Discussion #104): EDIT 2's fourth value (E8, empty until now) is **FOLD**, a wavefolder on each
  voice: first a soft saturation, then up to four folds, brighter and more metallic; above A4 it folds less the
  higher the note, so the top keys stay clean. 0 is off, the default: every PHASE sound plays as before. ⚠ A MOD
  route or a MIDI LEARN CC set to a PHASE track's E8 now moves FOLD (it did nothing before).
- **Humanize: VEL and TIME in the MOD matrix** (Discussion #213): two destinations after DEPTH. **VEL** moves each
  note's velocity (RAND -> VEL: every note, and every note of a chord, its own); **TIME** plays a sequencer step up to
  30 ms late (RAND -> TIME: a loose timing; S&H or an LFO for a drift). Set on LFO > LFO DEST > MOD, saved with the
  sound; no cost while a sound plays.
- **Three more drum kits** (Discussion #216): DRUM's KIT has **DEEP**, **TIGHT** and **PERC** after 77, from the five
  kits' own pieces (the same CPU), and PRESETS lists them as DEEP KIT, TIGHT KIT and PERC KIT. Program Change 6–8 picks
  them on a DRUM track.
- Fixed (#199): PAN (and every other bipolar value) reads −100 … +100 %, its top no longer +98 (the sound is
  unchanged). SEQ > AUTOMATION: KNOB 3 no longer jumps the selection a row while it changes a record's parameter.
- ⚠ **Going back to 1.5 or 1.5.1:** a project with a conditional step does not open there (its slot reads empty
  until something is saved over it; the web editor warns before restoring such a backup there). Clear the conditions
  first, or keep a backup. A project saved with MIDI IN TRACK plays there as CH5-8, CH9-12 or CH13-16 when its four
  channels are such a block in order, else as CH1-4, and saving it there drops the channels. FOLD is ignored there.
  A MOD slot set to VEL or TIME reads as DEPTH there; DEEP, TIGHT and PERC play the 77 kit; QNT SEQ+T reads as SEQ;
  LEDS INV LO / HI read as INV; SELECT MODW / VEL read as BPM. Otherwise 1.5.6 keeps 1.5.1's formats.

## New in 1.5.1

- **SEQ > DETAIL** (Discussion #199): SEQ now goes STEP, **DETAIL**, AUTOMATION. DETAIL is the STEP page (the same
  cursor, the same piano roll or drum grid) with KNOB 1–4 as the cursor step's **CHANCE**, **RATCH**, **NUDGE** and
  **VEL**; PRESETS walks the steps, and on a DRUM track a white key picks its step. The four are drawn as lanes over
  the steps; EDIT puts the step's four back. On STEP and the drum grid a step with a CHANCE, RATCH or NUDGE gets a
  small mark. These are the values AUTOMATION lists (EDIT there still deletes a row): nothing new is stored.
- **MIDI Program Change** (PR #179 by [renebohne](https://github.com/renebohne)): a Program Change on a track's
  channel (routed as notes by MENU > MIDI > MIDI IN) loads that track's sound, numbered from 0 as PRESETS lists
  the engine's sounds. DRUM: its kits (0–5: STD, 80, 10, 66, 55, 77). FM6: 0–7 its presets (F1–F8), 8–39 the voice
  bank's B1–B32 that hold a voice. A number past the last is ignored; the engine never changes. SAVE held undoes it.
- **Dotted delay times:** the DLY page's TIME has **1/4D, 1/8D and 1/16D**, and the knob steps them by length
  (… 1/2, 1/4D, 1/4, 1/8D, 1/8, 1/16D, 8T …). The delay holds 1.49 s, so 1/4D is held to that at 60 BPM and below.
- **REV THROW and ECHO THROW** in the FX layer, on **D5** and **E5** by default: while held, every track's reverb
  send (REV THROW) or delay send (ECHO THROW) is full, gliding in and out without a click; ECHO THROW also lifts the
  delay's FDBK to 70 % if it is lower. Let go and the tails ring out. Nothing is saved or recorded. If you had set
  D5 or E5 to NONE, they now hold the throws: set them to NONE again (hold the key in the FX layer, turn PRESETS).
- Fixed: turning KNOB 4 (LIST) or KNOB 3 (FAV) on PRESETS made all the LEDs flash; the change is now saved once you
  leave the page or after 10 s idle (#197). MOMENTARY (LFO held) now works on MIXER too: LEVEL, PAN, REV and MUTE go
  back when LFO is let go (#195).
- USB audio: the descriptors list the audio streaming interface before the MIDI one, for the USB audio driver of
  older macOS, where the audio input did not appear (#67; expected to fix macOS 15 and earlier, to be confirmed).
- 1.5.1 keeps 1.5's formats: projects, presets and settings move between 1.5 and 1.5.1 both ways (on 1.5 a
  dotted delay TIME plays as 4BAR).

## New in 1.5

- **An INSERT effect on every track, with a dry / wet MIX** (Discussions #78, #177): FX → INSERT. KNOB 1 TYPE: SOFT,
  HARD, FOLD, FUZZ (drives: DRIVE, TONE, LEVEL), CRUSH (BITS, RATE, LPF), PHASR, FLANG, CHOR (RATE, DEPTH, FDBK);
  INSERT 2: MIX. It comes after DIST and before the SLICER, is part of the sound (user presets and projects keep it)
  and works with automation and locks. TYPE OFF, the default, plays exactly as before.
- **MIDI LEARN** (Discussion #170): on any page hold GLO and press D4 (MIDI LEARN ON), turn the FM-1 knob of a
  parameter, then move a knob or fader on your controller: that CC now sets the parameter (the header says e.g.
  "CC74 -> T1 CUT"). Turn the next knob and move the next control; OCT− clears the picked parameter's CC, OCT+ (or
  GLO + D4 again) ends it. Up to 16 CCs, kept with the settings; **MENU > MIDI > LEARN CLEAR** (OCT+) clears them all.
  Nothing changes for anyone who never learns.
- **ANALOG's filter TYPE: LP, BP, HP** (Discussion #104): EDIT → FILTER, a page an ANALOG track has after EDIT 2:
  KNOB 1 TYPE (LP the low-pass as before, BP band-pass, HP high-pass), KNOB 2–4 CUT, RES, KTR.
- **ENV SYNC** (Discussion #175): ENV DEST's KNOB 4 (ESYNC) makes ENV's ATK, DEC and REL note values of the tempo
  (1/64T to 4 bars, dotted and triplets) instead of milliseconds; they follow the tempo and an external clock.
- **A note's length on the piano roll** (Discussions #178, #173): on SEQ → STEP, KNOB 3 on a note step is its **LEN**:
  right ties the steps after it on, left takes them back. It stops before the next note ("NOTE AHEAD").
- **Per-step velocity** (Discussion #173): SEQ → AUTOMATION, **+ ADD VEL** (OCT+: SHOW) lists every note step's
  velocity, KNOB 4 sets it (1–127). Steps entered by hand play 96, steps recorded live keep how hard you played.
- **HELP** (Discussion #156; MENU > SYSTEM > HELP, OFF by default): ON shows a short hint, key caps and a few words, in
  the footer for about 2 s when a page opens, and under a quick layer's map while it shows.
- **SAVE reaches PRESETS on its second tap** (#173): SAVE's pages go USER, PRESETS, PHRASES, PROJECT, TOOLS. The quick
  save (SAVE, OCT+, OCT+) is unchanged.
- **The FX layer's map alternates light and dark columns** (#173), so neighbouring effects are told apart at a glance.
- **HOME LEVELS** (#134): MENU > DISPLAY > HOME has a third value, LEVELS: HOME shows the four tracks' rows and
  KNOB 1–4 set the LEVEL of T1–T4.
- ⚠ **SAMPLE's PIANO is the full piano again** (five notes, as in 1.0 to 1.1.5): sounds and projects made on 1.4 or
  1.4.1 that use PIANO play the full piano. PIANO HD in a user slot is no longer needed.
- Fixed: the arpeggiator follows TRN, ROOT, SCALE and QNT on held and latched notes (#191); MENU > DISPLAY > ANIM no
  longer changes HOME.
- ⚠ The INSERT, the filter TYPE and ENV SYNC are new sound parameters (OFF, LP, OFF by default): everything saved
  before plays as before. But **a project saved by 1.5 does not open on 1.2 to 1.4.1**: its slot shows EMPTY there
  (the data stays in flash until you save something into that slot there), and a backup that holds one is refused.
  User presets saved by 1.5 load there without the new values. The full backup still does not include the FM6
  voice bank.

## New in 1.4.1

- **Engine quick actions on the EDIT layer's black keys.** Hold EDIT: the black keys do what the selected track's
  engine offers, and the map shows it. On a DRUM track, black keys 1–8 (F#3 … A#4) mute its lanes KICK, SNARE, CLAP,
  HATCL, HATOP, TOM, RIM and BELL, one press to mute, the next to unmute. The LEDs show which lanes sound, the drum
  grid dims a muted lane. A muted lane keeps playing unheard, so unmuting brings it back in time. The mutes are for
  live play: never saved, not recorded, not undone; a sound or project load clears them, OCT− in the layer puts them
  back as they were when it opened. Other engines have no quick actions yet.
- **FM6 voice bank** (Discussion #168). The web editor's 6-OP FM tab sends a whole 32-voice SysEx bank (the standard
  4096-byte file) to the FM-1 in one go, with its name. On an FM6 track SLOT (EDIT 2, KNOB 4) now goes F1–F8, OWN,
  then **B1–B32**, the bank's voices; the algorithm chart shows the voice's name. Picking a voice copies it into the
  track, as F1–F8 do, so a project or user preset saved with it keeps that sound after you send another bank (it
  loads with SLOT OWN). With no bank sent, SLOT stops at OWN as before. The bank has its own flash sector and is only
  replaced once a new one arrived whole; projects, presets, samples and settings are not touched. **The full backup
  does not include the bank: keep the .syx file.**
- 1.4.1 opens and saves everything 1.4 does, in the same formats.
