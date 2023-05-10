Here is a list of settings that are being added or changed for 4.0–this is going to be useful for the eventuality of having to convert from 3.6 scores to 4.0 ones.

The following settings are always reset to the new defaults when migrating a score to 4.0: `bracketDistance`, `measureSpacing`, `propertyDistance`, `propertyDistanceHead`, `propertyDistanceStem`, `articulationDistance`.

## Settings with updated defaults

Setting | XML Name | 3.6 Default | 4.0 Default | Reference PR
--- | --- | --- | --- | ---
Thick barline distance <sup>[1](#distance)</sup> | `endBarDistance` | 0.70sp | 0.37sp | [#9138](https://github.com/musescore/MuseScore/pull/9138)
Double barline distance <sup>[1](#distance)</sup> | `doubleBarDistance` | 0.55sp | 0.37sp | [#9138](https://github.com/musescore/MuseScore/pull/9138)
Repeat barline to dots distance <sup>[1](#distance)</sup> | `repeatBarlineDotSeparation` | 0.70sp | 0.37sp | [#9138](https://github.com/musescore/MuseScore/pull/9138)
Footer offset <sup>[2](#offset)</sup> | `footerOffset` | PointF(0.0, 5.0) | PointF(0.0, 0.0) | [#9193](https://github.com/musescore/MuseScore/pull/9193)
Dynamics font sizes | `dynamicsFontSize` | 11pt | 10pt | [#9395](https://github.com/musescore/MuseScore/pull/9395)
Stem width | `stemWidth` | 0.11sp | 0.10sp | [#9792](https://github.com/musescore/MuseScore/pull/9792)
Shortest stem | `shortestStem` | 2.25sp | 2.5 (no units) | [#9792](https://github.com/musescore/MuseScore/pull/9792)
Broken beam minimum length | `beamMinLen` | 1.3sp | 1.2sp | [#10613](https://github.com/musescore/MuseScore/pull/10613)
Chord Symbol font size | `chordSymbolAFontSize` | 11pt | 10pt | [#10613](https://github.com/musescore/MuseScore/pull/10613)
Chord Symbol (Alternate) font size | `chordSymbolBFontSize` | 11pt | 10pt | [#10613](https://github.com/musescore/MuseScore/pull/10613)
Subtitle font size | `subTitleFontSize` | 16pt | 14pt | [#10613](https://github.com/musescore/MuseScore/pull/10613)
Minimum measure width | `minMeasureWidth` | 5sp | 8sp | [#10613](https://github.com/musescore/MuseScore/pull/10613)
Minimum note distance | `minNoteDistance` | 0.2sp | 0.4sp | [#10613](https://github.com/musescore/MuseScore/pull/10613)
Even footer, center | `evenFooterC` | "$: copyright:" | "$C" <sup>[3](#footer)</sup> | [#10613](https://github.com/musescore/MuseScore/pull/10613)
Odd footer, center | `oddFooterC` | "$: copyright:" | "$C" <sup>[3](#footer)</sup> | [#10613](https://github.com/musescore/MuseScore/pull/10613)
Measure repeat number position | `mmRestNumberPos` | -1.5sp | -0.5sp | [#10616](https://github.com/musescore/MuseScore/pull/10616)
Lyrics min. bottom margin | `lyricsMinBottomDistance` | 2.0sp | 1.5sp | [#13496](https://github.com/musescore/MuseScore/pull/13496)
Bracket distance | `bracketDistance` | 0.1sp | 0.45sp | [#13496](https://github.com/musescore/MuseScore/pull/13496)
Bracket width | `bracketWidth` | 0.44sp | 0.45sp | [#13496](https://github.com/musescore/MuseScore/pull/13496)
Brace distance | `akkoladeBarDistance` | 0.4sp | 0.35sp | [#13496](https://github.com/musescore/MuseScore/pull/13496)
Brace thickness | `akkoladeWidth` | 1.6sp | 1.5sp | [#13496](https://github.com/musescore/MuseScore/pull/13496)
Ledger line length | `ledgerLineLength` | 0.35sp | 0.33sp | [#13496](https://github.com/musescore/MuseScore/pull/13496)
Slurs/ties line thickness at end | `slurEndWidth` | 0.07sp | 0.05sp | [#13496](https://github.com/musescore/MuseScore/pull/13496)
Let ring line thickness | `letRingLineWidth` | 0.15sp | 0.11sp | [#13496](https://github.com/musescore/MuseScore/pull/13496)
Palm mute line thickness | `palmMuteLineWidth` | 0.15sp | 0.11sp | [#13496](https://github.com/musescore/MuseScore/pull/13496)
Articulation minimum vertical distance | `articulationMinDistance` | 0.5sp | 0.4sp | [#13522](https://github.com/musescore/MuseScore/pull/13522)
Articulation distance from notehead <sup>[5](#articulation)</sup> | `propertyDistanceHead` | 1.00sp | 0.4sp | [#13522](https://github.com/musescore/MuseScore/pull/13522)
Articulation distance from stem <sup>[4](#articulation)</sup> | `propertyDistanceStem` | 1.80sp | 0.4sp | [#13522](https://github.com/musescore/MuseScore/pull/13522)
Articulation distance from staff <sup>[5](#articulation)</sup> | `propertyDistance` | 1.00sp | 0.4sp | [#13522](https://github.com/musescore/MuseScore/pull/13522)
Minimum multi-measure rest width | `minMMRestWidth` | 4sp | 6sp | [#15778](https://github.com/musescore/MuseScore/pull/15778)

<sup><a name="distance">1</a>: These distance-related settings used to indicate distance between the centers of elements. Now, they refer to the distance from the right side of one to the left side of the other. Consequently, the default values have been reduced somewhat. When migrating a score from an older version, the appropriate calculations are made to give the same visual result.</sup>

<sup><a name="offset">2</a>: See [#9340](https://github.com/musescore/MuseScore/issues/9340)</sup>

<sup><a name="footer">3</a>: i.e. copyright line will be shown on first page only</sup>

<sup><a name="articulation">5</a>: previously called 'Notehead distance', 'Stem distance' and 'Articulation distance'

## Removed settings

Setting | XML Name | Description| Reference PR
--- | --- | --- | ---
Beam distance | `beamDistance` | Superseded by `useWideBeams` | [#9937](https://github.com/musescore/MuseScore/pull/9937)
Progression (of stem shortening) | `shortStemProgression` | Fixed at 0.25 | [#12472](https://github.com/musescore/MuseScore/pull/12472)

## Added Settings
Mostly not yet exposed in the UI.

Setting | XML Name | Default | Description | Reference PR 
--- | --- | --- | --- | ---
| | `systemTrailerRightMargin` | 0.5sp | The distance between the system trailer and <br>the right side of the stave | [#9158](https://github.com/musescore/MuseScore/pull/9158)
| | `ArpeggioAccidentalDistance` | 0.5sp | The distance between arpeggios and accidentals | [#9097](https://github.com/musescore/MuseScore/pull/9097)
| | `ArpeggioAccidentalDistanceMin` | 0.33sp | The minimum distance between arpeggios and accidentals | [#9097](https://github.com/musescore/MuseScore/pull/9097)
| | `alignSystemToMargin` | true | Aligns the system to the margin (ignoring brackets) when staff names are hidden | [#9277](https://github.com/musescore/MuseScore/pull/9277)
| | `instrumentNameOffset` | 1sp | The amount of padding between staff names and the system | [#9277](https://github.com/musescore/MuseScore/pull/9277)
| | `staffHeaderFooterPadding` | 1sp | The min amount of space between the header/footer and music | [#9193](https://github.com/musescore/MuseScore/pull/9193)
| | `stemLength` | 3.5 | The default stem length | [#9792](https://github.com/musescore/MuseScore/pull/9792)
| | `stemLengthSmall` | 2.25 | The default stem length for small notes | [#9792](https://github.com/musescore/MuseScore/pull/9792)
| | `shortStemStartLocation` <sup>[1](#removed)</sup> | 1 | Number of spaces outside the staff that stems start to become reduced | [#9792](https://github.com/musescore/MuseScore/pull/9792)
| | `minStaffSizeForAutoStems` <sup>[1](#removed)</sup> | 4 | Minimum number of staff lines for automatic stem directions. Staves with fewer lines will have all stems pointing the same direction | [#9792](https://github.com/musescore/MuseScore/pull/9792)
| | `smallStaffStemDirection` | Direction::UP | The default stem direction for small staves | [#9792](https://github.com/musescore/MuseScore/pull/9792)
| | `preferStemDirectionMatchContext` | false | If notes on the middle line should match the stem direction of the surrounding notes | [#9792](https://github.com/musescore/MuseScore/pull/9792)
| | `keysigAccidentalDistance` | 0.3sp | Default gap between accidentals in key signatures | [#9389](https://github.com/musescore/MuseScore/pull/9389)
| | `keysigNaturalDistance` | 0.4sp | Default gap between naturals in key signatures | [#9389](https://github.com/musescore/MuseScore/pull/9389)
| | `useWideBeams` | false | If beams are 1-space apart instead of the default 0.75-spaces | [#9937](https://github.com/musescore/MuseScore/pull/9937)
| | `snapCustomBeamsToGrid` | true | When positioning a beam manually, the beam will automatically snap to a quarter space grid | [#10130](https://github.com/musescore/MuseScore/pull/10130)
| | `tremoloNoteSidePadding` | 1.25 | The amount of padding between a note and its tremolo (measuring from vertical centre of notehead to top/bottom of tremolo bounding box) | [#10131](https://github.com/musescore/MuseScore/pull/10131)
| | `tremoloOutSidePadding` | 0.5 | The amount of padding between the tip of a stem and a tremolo | [#10131](https://github.com/musescore/MuseScore/pull/10131)
| | `headerSlurTieDistance` | 1.0sp | Distance between the header and the start of a slur/tie/line | [#12451](https://github.com/musescore/MuseScore/pull/12451)
| | `headerSlurTieDistance` | 1.0sp | Distance between the header and the start of a slur/tie/line | [#12451](https://github.com/musescore/MuseScore/pull/12451)
| | `alwaysShowSquareBracketsWhenEmptyStavesAreHidden` | false | Always show thin square brackets even if only one spanned stave is shown on the system | [#13634](https://github.com/musescore/MuseScore/pull/13634)
| | `multiVoiceRestTwoSpaceOffset` | false | Offset rests in multiple voices vertically by 2sp if true, by 1sp if false | [#16719](https://github.com/musescore/MuseScore/pull/16719)

<sup><a name="removed">1</a>: never actually used; removed in 4.1 ([#17419](https://github.com/musescore/MuseScore/pull/17419/))

## TODO
Settings that probably should be added based on new layout work that is being done
* Distance from right barline of system for continued slurs/ties/lines ([#8953](https://github.com/musescore/MuseScore/pull/8953))
