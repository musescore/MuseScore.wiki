This page lists style settings that were added or had their default values changed between the releases of MuseScore 4.1 and 4.2.

## Settings with updated defaults

Setting | XML Name | 4.1 Default | 4.2 Default | Reference PR
--- | --- | --- | --- | ---
| | `ArpeggioNoteDistance` | 0.5sp | 0.4sp | [#19734](https://github.com/musescore/MuseScore/pull/19734)
| | `ArpeggioAccidentalDistance` | 0.5sp | 0.3sp | [#19734](https://github.com/musescore/MuseScore/pull/19734)
| | `defaultsVersion` | 400 | 420 |
| | `footerAlign` | center, center | center, bottom |
| | `headerAlign` | center, center | center, top |
| | `hairpinLinePosAbobve` | (0, -3) | (0, -1.5) | [#18416](https://github.com/musescore/MuseScore/pull/18416)
| | `hairpinLinePosAbobve` | (0, 4) | 0, 2.5) | [#18416](https://github.com/musescore/MuseScore/pull/18416)
| | `measureNumberPosBelow` | (0, 1) | (0, 2) |
| | `pedalText` | "" | "\<sym\>keyboardPedalPed\</sym\>" | [#19666](https://github.com/musescore/MuseScore/pull/19666)
| | `pedalContinueText` | "" | "(\<sym\>keyboardPedalPed\</sym\>)" | [#19666](https://github.com/musescore/MuseScore/pull/19666)

## Added settings

Setting | XML Name | Default | Description | Reference PR
--- | --- | --- | --- | ---
| | `expressionPosAbove` | (0, -1.5) | added in 4.1 | [#18501](https://github.com/musescore/MuseScore/pull/18501)
| | `expressionPosBelow` | (0, 2.5) | added in 4.1 | [#18501](https://github.com/musescore/MuseScore/pull/18501)
| | `glissandoStyle` | 0 | | 
| | `glissandoStyleHarp` | 2 | | 
Bend line thickness - standard stave | `guitarBendLineWidth` | 0.13sp | | [#19746](https://github.com/musescore/MuseScore/pull/19746), [#20242](https://github.com/musescore/MuseScore/pull/20242)
Bend line thickness - tablature | `guitarBendLineWidthTab` | 0.15sp | | [#20242](https://github.com/musescore/MuseScore/pull/20242)
| | `guitarBendHeightAboveTABStaff` | 1.5 | in units of TAB line distance | [#19746](https://github.com/musescore/MuseScore/pull/19746)
| | `guitarBendPartialBendHeight` | 1.5sp | | [#19746](https://github.com/musescore/MuseScore/pull/19746)
Label for full bends | `guitarBendUseFull` | false | 'full' if true, '1' if false | [#19746](https://github.com/musescore/MuseScore/pull/19746)
Bend arrow width | `guitarBendArrowWidth` | 1.0sp | | [#19746](https://github.com/musescore/MuseScore/pull/19746)
Bend arrow height | `guitarBendArrowHeight` | 1.0sp | | [#19746](https://github.com/musescore/MuseScore/pull/19746)
| | `pedalHookText` | "" | | [#19666](https://github.com/musescore/MuseScore/pull/19666)
| | `pedalContinueHookText` | "" | | [#19666](https://github.com/musescore/MuseScore/pull/19666)
| | `pedalRosetteEndText` | "\<sym\>keyboardPedalPed\</sym\>" | | [#19666](https://github.com/musescore/MuseScore/pull/19666)
| | `stringTuningsFontSize` | 9pt | | [#20253](https://github.com/musescore/MuseScore/pull/20253)
Tie placement on single notes | `tiePlacementSingleNote` | Outside | 'Outside' or 'Inside' | [#19127](https://github.com/musescore/MuseScore/pull/19127)
Tie placement on chords | `tiePlacementChord` | Outside | 'Outside' or 'Inside' | [#19127](https://github.com/musescore/MuseScore/pull/19127)
| | `tieMinShoulderHeight` | 0.3sp | | [#19127](https://github.com/musescore/MuseScore/pull/19127)
| | `tieMaxShoulderHeight` | 2.0sp | | [#19127](https://github.com/musescore/MuseScore/pull/19127)
Use cue sized fret numbers for grace note bends | `useCueSizeFretForGraceBends` | false | | [#19746](https://github.com/musescore/MuseScore/pull/19746)