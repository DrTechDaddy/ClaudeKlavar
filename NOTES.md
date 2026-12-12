# ClaudeKlavar – project notes

Working notes for `midi2klavar.html`. See `README.md` for the short version.

## The notation in one minute

This is a **piano-roll style score**. It is related to Klavarskribo (Cornelis Pot, 1931) but not a faithful copy.

- **Every pitch has its own lane**, laid out like the piano keyboard: left to right = low to high. White keys are the
  spaces, black keys are drawn as **lines** (the pairs and triples of lines match the 2 and 3 black keys on a keyboard).
  You can see where you are by the pattern of lines, the same way you see it on the keys.
- **Time runs up the page**, bottom to top, like Synthesia or Midiano falling-note displays. (Traditional Klavarskribo
  reads top to bottom; we kept bottom to top on purpose.) Horizontal lines are beats and bar lines; the bar number is
  at the left of each bar line.
- **A note is a head placed in its pitch lane at the time it starts.** The thin line running up from the head is the
  **duration tail** (blue when heads are black).
- **Noteheads use Aikin 7-shape shapes** as an aid to reading scale degree: do, re, mi, fa, sol, la, ti. "Do" is the
  key (auto-detected, or pick it with *Do =*). Notes outside the key take the shape of the degree below.
- **Stems are short horizontal bars** across the staff, starting at the bottom centre of the head and 3.5 head widths
  long. They show which hand/part plays the note: higher-pitched tracks point right, lower-pitched point left.
  The track checkboxes let you change this per track (R / L / none).
- **Columns** (systems) are read left to right; each column is read from bottom to top.

## Using the page

1. Open `midi2klavar.html` in Chrome or Edge (needs internet the first time for d3 and @tonejs/midi).
2. Drop a `.mid` file (or `toJSON()` JSON from @tonejs/midi). The title is the file name.
3. Check the tracks, stems, key, head size, and bars per column.
4. **Breaks** field: type column breaks as `bar:beat`. For Old Hundredth use `3:3, 6:3, 9:3` (three-measure lines that
   start and end on a half measure). Empty = use *Bars / column*.
5. Print… and use the browser's own print dialog (Ctrl+P). Don't use "Print using system dialog": it can print a
   landscape page as clipped portrait. Printing worked from Edge.

## Decisions and why

- **Bar numbering:** the pickup (anacrusis) is bar **0**, first full bar is **1**. The pickup does not count towards
  *Bars / column*.
- **Pickup auto-detect:** if the music starts part-way through a bar on a beat, *Pickup* and *Start* are set for you
  (Old Hundredth: 2-beat pickup, 2 beats of silence skipped). Set both to 0 if that guess is wrong.
- **Head size:** "fit to notes" shrinks heads so the piece's usual shortest note doesn't overlap along the time axis
  (needed for the Bach Prelude's sixteenths). Stems and tail widths scale with the heads.
- **Fa head:** right triangle, base along the stem, perpendicular side away from the stem tip; mirrors with stem
  direction. **Ti head:** pie slice, point down, rounded top.
- **Tails** are on by default; colour is separate from the black heads so they don't look like staff lines.
- **Left-aligned pages** leave the right margin blank so printed sheets can overlap on a music stand.
- **Fit to page** re-flows bars per column for the paper, except when manual breaks are set (those are kept).

## Known gaps / to do

 ** Code walkthru **  Claude with walkthru the code with owner so owner can make modifications off-line.

 ** reverse-color noteheads ** add an option to Color the black-key noteheads "white" (transparent with black outline) and the white-key noteheads black; TBD: handling of adacent notes of two colors; some options: divide notes between their centers, or white note outline intersects black note.

- **Auxiliary ("sidecar") file next to each MIDI**, e.g. `Old-Hundredth.klavar.json`, loaded when the MIDI is dropped.
  MIDI can't carry everything, so it would hold per-piece settings:
  - custom line and page breaks (phrase ends instead of typing `bar:beat` each time),
  - **fingering numbers** (not stored in MIDI; entered by clicking a note and pressing 1-5, shown small beside the
    head away from the stem; right/left hand; maybe an auto-fingering first draft to correct by hand),
  - title, key / "do", stem sides, and other overrides.
  - **stem side per note** (override the track's R/L for single notes, e.g. to move a hymn from the soprano+alto /
    tenor+bass split to soprano / alto+tenor+bass); keyed like fingerings, set by clicking a note.
- **Fingering display** (decided so far): digits in the margin, right-hand notes at the right edge and left-hand at
  the left, on the note's time row, side by side in pitch order for chords; digit size independent of head size.
  Digits inside the notehead only suit big heads (hymns), so that would be an optional mode later.
- Offline use: bundle d3 and the MIDI reader into the page (or write a small MIDI reader).
- Direct `.mid` loading in a browser works for the files tried so far, but was never tested in the build
  environment (only JSON was).
- **LilyPond source files** (the author keeps a large collection of `.ly` files with `\midi` blocks, fingerings, slurs,
  chords): route 1 = let LilyPond write the MIDI and drop it on the page (works now). Route 2 (planned) = a small
  LilyPond Scheme engraver that writes fingerings, slurs and similar markings to the sidecar file, keyed by bar and
  beat, since LilyPond has already parsed everything. Next step: get one sample `.ly` (fingerings, slurs, chords)
  plus its `.mid`. LilyPond was not available in the build environment, so the snippet has to be run on the
  author's machine.
- Possible Express Stave output (John Keller, a music teacher who uses his Express Stave notation with students): the
  same engine could render Express Stave from MIDI or MusicXML. MusicXML may matter there because MIDI loses
  sharp/flat spelling. Needs his rules (Express Stave Guide on the Music Notation Project wiki) and his review.
  A note to him is drafted; no reply yet.
- **Layout to suit the piece and the paper:** most hymns fit 2 columns on one portrait page, but a 20-bar piece could be
  4 columns of 4 or 5 bars on landscape Letter or Legal, with head size, spacing and fonts scaled to fit (e.g. 4 x 4
  bars landscape Letter, 4 x 5 landscape Legal). Add Legal. Published music is often 9 x 12 in, which standard
  printers and paper don't take, so that would be a custom size (check what the printer accepts).
- **Printout clean-up:** move app-only information (the shape legend, size / colour / stem notes, track list) off the sheet-music
  page, perhaps onto a final page. The sheet music itself should carry: song title; composers of the music and words;
  copyright if any; time signature, key and tempo; date printed; file name; page n of m. Much of that isn't in the MIDI
  file, so it needs to come from somewhere else (the sidecar file, or added to the MIDI). Deferred.
- **Breaks as measure + fraction of a whole note** (`7+1/2`) already work in any meter; `7:3` (beat) also works.
- **Page placement** (top / middle / bottom) is an option; decide the default after comparing printouts (bottom may
  suit bottom-to-top reading).
- Pages print 2 per sheet at Letter; a landscape / larger-paper option for one-page hymns could be tuned.

## Test files

- `midi/Old-Hundredth.mid` – SATB hymn, 4/4, half-measure pickup; good for pickup, numbering, mid-bar breaks.
- `midi/PIANO Bach Prelude 1  cam.mid` – mostly sixteenth notes; good for head size and print pagination.
