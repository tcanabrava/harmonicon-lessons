# Harmonicon lessons

The lesson curriculum for [Harmonicon](https://github.com/tcanabrava/harmonicon),
a rhythm game you play with a real instrument. Choose the instrument in
Play → Lessons before its lesson paths are loaded. The game downloads this
repository on first start (only the latest commit) and offers to update it
from its Options page whenever there are new commits.

Lessons live here, not in the game, so they can change without waiting for a
game release. Anyone can publish lessons the same way: a git repository laid
out like this one can be added to the game from Options.

## Layout

```
pack.json                       what this is and which game it needs
<instrument>/locales/<lang>.ftl names shared within one instrument: units, tracks
<instrument>/<unit>/<lesson>/lesson.json     one lesson (schema: assets/lesson_schema.dtd.json
                                in the game repository)
<instrument>/<unit>/<lesson>/locales/<lang>.ftl   that lesson's text
<instrument>/<unit>/<lesson>/song/*.harpchart     its drill, if it has one
scripts/                        tools that generate some of the charts
```

The `01_`/`02_` prefixes on unit and lesson folders are the curriculum order.
A lesson's `id` is how the game records progress and how other lessons name it
as a prerequisite, so an id that has shipped must never change.

## Instruments and progress

The top-level curriculum folders are `harmonica/`, `guitar/`, `piano/` and
`flute/`. A lesson declares the matching `"instrument"` in its manifest.
The game reads only the selected instrument’s lesson manifests and text.
The pack includes harmonica, flute, piano and guitar courses.

The harmonica curriculum keeps every existing lesson id and prerequisite.
Moving its files under `harmonica/` does not reset progress. IDs must remain
unique throughout the pack, and prerequisites must stay within one instrument.
Old, unscoped harmonica packs remain supported by the game.

## Flute: first steps

The concert-flute course has four units, fourteen lessons and thirteen original,
short playable exercises. It fits C-foot and B-foot flutes. Start with setup,
a steady B4, breathing and pulse; connect B4–A4–G4, add C5 and D5, and then
play a five-note fragment and a short melody. The E4/E5 octave exploration
is an elective, not a requirement for continuing. A fourth unit develops
quarter/half-note lengths, counted rests, paired eighth notes and a phrase
in 3/4, using the pitches already learned.

Pitch and timing are scored. Posture, breathing comfort, choice of fingering
and articulation quality are listening, self-assessment and teacher checks.
The course does not claim that passing an exercise certifies those skills.
Texts are supplied in English, Spanish and Brazilian Portuguese.

Teaching references consulted for physical setup, airflow and articulation:
[Yamaha’s flute guide](https://www.yamaha.com/en/musical_instrument_guide/flute/play/)
and [first-year flute guidance](https://hub.yamaha.com/music-educators/instruments/winds-instruments/first-year-flutes-success/).
Fingering diagrams use Harmonicon’s existing table, sourced from
[The Woodwind Fingering Guide](https://www.wfg.woodwind.org/flute/).
All lesson prose and musical exercises added here are original, under MIT.

## Piano: first steps

The piano course has three units, nine lessons and eight original playable
exercises. It starts with keyboard orientation and right-hand C4–G4, adds
left-hand C3–G3 in bass clef, and develops alternating hands, rests and a
short two-hand piece. The optional C-major chord follows the main path.
Every exercise fits a keyboard covering C3–G4. Simultaneous-note exercises
need FFT or NMF chord detection, which their instructions explain.

The score checks sounding pitches and timing. It does not identify which
hand or fingers were used, nor certify posture or articulation. Instructional
text is provided in English, Spanish and Brazilian Portuguese. Physical
setup references: [Yamaha’s piano guide](https://www.yamaha.com/en/musical_instrument_guide/piano/play/play002.html).
The exercises and lesson prose are original, under MIT.

## Guitar: first steps

The guitar course has three units, ten lessons and nine original playable
exercises for a six-string guitar in standard E–A–D–G–B–E tuning without a
capo. It maps all six open strings, introduces frets 1 and 3 on strings 1
and 2, and develops a two-string melody, counted rests and an E-minor
arpeggio. A simultaneous Em strum is an elective after the main path.

Charts carry explicit string/fret positions and sounding pitches. Scoring
checks pitch and timing; the learner and teacher check the chosen string,
finger placement, unwanted strings and strum direction. The optional chord
requires FFT or NMF chord detection. All text is in English, Spanish and
Brazilian Portuguese. Playing references:
[Yamaha’s guitar guide](https://www.yamaha.com/en/musical_instrument_guide/acoustic_guitar/play/play003.html)
and [guitar examples](https://www.yamaha.com/en/musical_instrument_guide/acoustic_guitar/play/).
All new prose and exercises are original, under MIT.

## Translations

Text is [Fluent](https://projectfluent.org/). `lesson.json` holds message
*keys* (`title_key`, `body_key`, a widget's `title_key`), defined in the
`locales/` folder beside the lesson; unit and track names
(`lesson-unit-<unit>`, `lesson-track-<track>`) are defined in that instrument’s `locales/` folder.
`en-US` is required everywhere, since it is what a player whose language is
missing falls back to, and every other language must define every key `en-US`
does. Prefix a lesson's keys with its id so they cannot collide with another
lesson's or the game's.

## Compatibility

`pack.json`'s `requires` says which game can read this pack:

- `harmonicon`: a semver range on the game's version.
- `lesson_format`: the newest lesson format a lesson here uses. When a lesson
  starts using something new in the game (a widget or pass criterion added in
  a later release), raise this to that release's `LESSON_FORMAT_VERSION`, so
  older games refuse the pack with a clear message instead of failing on it.

## Checking a change

```sh
# from a checkout of the game
cargo run --bin validate-pack -- ../harmonicon-lessons
cargo run --bin validate-pack -- --choice-report ../harmonicon-lessons
```

CI runs the first on every push and pull request. To play a change before
publishing it, point the game at this folder instead of the published
repository: in the game's `settings.json`, set

```json
"content_sources": { "lessons": [{ "path": "/path/to/harmonicon-lessons" }] }
```

A local folder is read in place, so edits show up without committing.

## License

MIT, like the game; see `LICENSE`.
