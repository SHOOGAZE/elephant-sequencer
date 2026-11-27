# Changelog

## Unreleased

- Menu block with links to the other two apps of the family.

- REC is red, like in GRAINS and BEHEMOTH.
- Family skin (black and white): raised keys, recessed plates, dot-matrix glass. Pads, tempo keys, tabs, mixer buttons and menus share one key language: raised at rest, dark with a light ring when chosen, milky when lit.
- PATTERN MAP under the trigs on SEQ (phone portrait, TRIG tab): all 16 tracks of the pattern at a glance with a running playhead; tap a row to pick the track. The lone PAGE row is hidden at 16 steps.
- Tap the BPM counter to type a tempo (drag it sideways still works).
- Phone portrait: more air between keys, the menu key sits higher, one backdrop behind the whole page.
- Tablet and desktop held sideways: same shell as BEHEMOTH and GRAINS. A header bar with the logo, transport (PLAY, REC, FILL, MET, BPM), pattern, volume, undo/redo and the menu button; the display strip under it; a rail with the tabs only. SYS left the rail: the menu button opens it and a second press returns to where you were. The slide-out drawer is gone on these screens.- Unified OLED panel (caption, dot-matrix name with Cyrillic, scope) shared by GRAINS, ELEPHANT and BEHEMOTH.
- Fixed: after switching SIMPLE to ADVANCED the FX tab stayed empty until you visited another page (the effects were drawn into the old mixer slot).

## 1.1.0 (2026-11-13)

- Interface levels: SIMPLE (default), ADVANCED and SEQ ONLY. In SIMPLE the effects sit under the mixer.
- Black-and-white glass look on the screens.
- No network requests at all: the unused web font link is gone, the app runs on system fonts.
- The page switch of the sequencer is compact and no longer a white bar.
- Wider tempo buttons on phones; folded phones keep both on screen.
- Sheets close with one compact ✕ button; track arrows match the other apps.
- Knobs report their value to screen readers; tabs are marked as tabs; toasts are announced.
- Install manifest: absolute start address, dark colours, maskable icon.
- Tests: audio fuzz test in the browser (random knobs and notes, the output is watched for NaN and clipping); runs in CI.
