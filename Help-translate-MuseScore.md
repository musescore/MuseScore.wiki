- [Getting started]
- [Common translation patterns]
    - [Replacement markers]
    - [Plural forms]
    - [Ampersand in action labels]
        - [& and]
        - [& mnemonics]
        - [Double &]

This page is about how to translate the MuseScore desktop program. Please visit the following pages if you are interested in helping with translations for:

- [MuseScore.org Website and Handbook](https://musescore.org/en/node/49#MuseScore-website-and-handbook)
- [MuseScore Tutorial Videos](https://amara.org/en/videos/08f0PicEUXDI) (just one video right now)

## Getting started
[Getting started]: #Getting-started

Translation of the MuseScore desktop software happens at [Transifex](https://www.transifex.com/musescore/musescore/).

Information about the sign-up process is currently available [here](https://musescore.org/en/node/49), but will be transferred to this page soon.

Please also read about [[Translating instrument names]].

## Common translation patterns
[Common translation patterns]: #Common-translation-patterns

Many source strings contain special characters that have a particular meaning to MuseScore.

Character(s) in source string | Purpose / meaning
:---|:---
`%1`, `%2`, `%3`, ... | [Replacement markers]
`%n` or `%Ln` | [Plural forms]
`&` or `&&` surrounded by spaces | [The word "and"][& and]
`&a`, `&b`, `&c`, ... or `&1`, `&2`, `&3`, ... | [Mnemonic access key][& mnemonics]

These characters must be handled appropriately in translations as explained below.

### Replacement markers
[Replacement markers]: #Replacement-markers

The percent sign followed by a number (i.e. `%1`, `%2`, `%3`, etc.) indicates where a secondary string will be substituted into the main string. You must add each marker to the appropriate place in the translated string for the substitution to work in your language.

Source string | Romanian | Japanese
:---|:---|:---
`Add note %1 to chord` | _Adaugă nota %1 la acord_ | コードに %1 の音を追加
`File "%1" is corrupted.` | _Fișierul „%1” este corupt._ | ファイル "%1" が壊れています
`Start measure: %1; Start beat: %2` | _Măsură început: %1; Timp început: %2_ | 開始小節: %1; 開始拍: %2

The markers in the above strings will be replaced with a note name, a file name, and numeric digits respectively. Hopefully you were able to work this out for yourself just be looking at the strings, but sometimes it isn't so obvious.

_Translator hint:_ Look out for **developer notes** on Transifex that tell you what the markers mean in cases where it isn't obvious. Information in the **Context** tab may also provide clues.

### Plural forms
[Plural forms]: #Plural-forms

The percent sign followed by the lowercase letter 'N' (i.e. `%n`) is a special replacement marker used to represent a _quantity_ of something.

- `Contains %n matching element(s)`
- `Last modified %n day(s) ago`
- `%n error(s) found`

In these source strings, `%n` will be replaced by a number (e.g. `7`), so it is important that the marker also appears in the translation.

_Translator hint:_ Use `%Ln` instead of `%n` in the translation if you want the number to be localised so that it appears correctly in your language.

In the source strings above, the first noun after the `%n` marker is written ending `(s)` for grammatical reasons, but we don't want it to appear that way in MuseScore. Here is how the source string `%n error(s) found` should appear in MuseScore's UI:

`n =` | English (US) | French | Polish | Chinese (China)
:---:|:---|:---|:---|:---
0 | _0 error**s** found_ | _0 erreur trouvée_ | _Znaleziono 0 błęd**ów**_ | 发现 0 个错误
1 | _1 error found_ | _1 erreur trouvée_ | _Znaleziono 1 błąd_ | 发现 1 个错误
2 | _2 error**s** found_ | _2 erreur**s** trouvée**s**_ | _Znaleziono 2 błęd**y**_ | 发现 2 个错误
3 | _3 error**s** found_ | _3 erreur**s** trouvée**s**_ | _Znaleziono 3 błęd**y**_ | 发现 3 个错误
4 | _4 error**s** found_ | _4 erreur**s** trouvée**s**_ | _Znaleziono 4 błęd**y**_ | 发现 4 个错误
5 | _5 error**s** found_ | _5 erreur**s** trouvée**s**_ | _Znaleziono 5 błęd**ów**_ | 发现 5 个错误
6 | _6 error**s** found_ | _6 erreur**s** trouvée**s**_ | _Znaleziono 6 błęd**ów**_ | 发现 6 个错误
...|...|...|...
22 | _22 error**s** found_ | _22 erreur**s** trouvée**s**_ | _Znaleziono 22 błęd**y**_ | 发现 22 个错误
...|...|...|...
25 | _25 error**s** found_ | _25 erreur**s** trouvée**s**_ | _Znaleziono 25 błęd**ów**_ | 发现 25 个错误
...|...|...|...

As you can see, the translation of `%n error(s) found` in any particular language can vary depending on the value of `n`. These variations are known as the **plural forms**.

_Translator hint:_ You must provide a translation for each of the plural forms available in your language.

English has two plural forms: _singular_ (`n = 1`) and _plural_ (all other values of `n`), hence we maintain two English "translations" of each pluralised string. These are identified on Transifex by the labels `1` and `other` respectively.

Source string | Plural label | `n =` | English (US)
:---|:---:|:---:|:---
`%n error(s) found` | `1` | `1` | _%n error found_
`%n error(s) found` | `other` | `0, 2, 3, 4...` | _%n error**s** found_

French is similar but it uses the singular form for the `n = 0` case as well as for `n = 1`.

Chinese only has one plural form, which is labelled on Transifex as `other` and is used for all values of `n`.

Source string | Plural label | `n =` | Chinese (China)
:---|:---:|:---:|:---
`%n error(s) found` | `other` | `0, 1, 2, 3...` | 发现 %n 个错误

Polish has several plural forms and more complicated rules for when each is to be used. Arabic has six forms labelled `0`, `1`, `2`, `few`, `many` and `other`.

_Translator hint:_ Transifex will not allow you to save the translation of a pluralised string until you have provided all of the plural forms needed in your language.

### Ampersand in action labels
[Ampersand in action labels]: #Ampersand-in-action-labels

The ampersand symbol (`&`) appears in some strings. It can have different meanings in different places.

_Translator hint:_ As a general rule, the translation should never contain more `&` symbols than the source string.

#### & and
[& and]: #-and

When surrounded by spaces, `&` just means "and". It should be translated to a word or a symbol that means "and" in your language.

Source string (`en`) | German translation (`de`) | Italian translation (`it`)
:---:|:---:|:---:
_Repeats & jumps_ | _Wiederholungen & Sprünge_ | _Salti e ripetizioni_
_Breaths & pauses_ | _Atemzeichen & Zäsuren_ | _Respiri e cesure_

#### & mnemonics
[& mnemonics]: #-mnemonics

_Aside: In English, the word "mnemonic" is pronounced "nemonic" (the first 'm' is silent)._

When `&` occurs in front of a letter or number it creates a **mnemonic access key**, which has a special meaning to the software as explained below. In this case the `&` character itself should appear in all translations. It will _not_ show up in the UI, although the character after it may be underlined in menus and button labels on Windows and Linux (usually only if the user presses the Alt key).

Source string (`en`) | German translation (`de`) | Italian translation (`it`)
:---:|:---:|:---:
_&Save_ | _&Speichern_ | _&Salva_
_Save &as_ | _Speichern &als_ | _Salva &come_
_Exchange voices &2-3_ | _Stimmen &2-3 vertauschen_ | _Scambia le voci &2-3_

The character after `&` is the mnemonic. On Windows and Linux, users can press Alt followed by the mnemonic character to trigger a button or menu item. For example, in the File menu, users can press <kbd>Alt</kbd>+<kbd>S</kbd> to trigger the 'Save' action without having to navigate the entire File menu.

_Translator hint:_ Each translated string should either contain one mnemonic (if the source string has one) or no mnemonics. There should never be more than one mnemonic. Mnemonics must be unique within a menu or dialog, but you can use the same letter/number key again in submenus and child dialogs.

See Microsoft's guidelines for help choosing mnemonics to use as access keys:

- https://docs.microsoft.com/en-gb/windows/win32/uxguide/cmd-menus#access-keys
- https://docs.microsoft.com/en-us/windows/apps/design/input/access-keys#choose-access-keys

**Important:** If the source string doesn't contain a mnemonic then you **must not** provide one in the translation. If you try to do this then the `&` character itself will be visible in the UI, which in this situation is undesirable.

#### Double &
[Double &]: #double-

Note: those don't seem to exist anymore in the current version.

It may occasionally be necessary to use `&` as itself (e.g. to mean "and") in a string that already contains a mnemonic. This is achieved by doubling the `&` symbol in places where you want it to appear as itself. `&&` in a source or translated string will appear as a single `&` in the UI.

Source string (`en`) | German translation (`de`) | Italian translation (`it`)
:---:|:---:|:---:
_&Repeats && jumps_ | _Wiederholungen && &Sprünge_ | _Salti e &ripetizioni_
_Breaths && pa&uses_ | _Atemzeichen && Zäsuren_ | _R&espiri e cesure_

Notice that the German translator did not provide a mnemonic for _Atemzeichen && zäsuren_ (there is no requirement to provide mnemonics, although it is recommended to do so). Nevertheless, _Atemzeichen && zäsuren_ still needs the double ampersand because the source string contains a mnemonic.

**Important:** If the source string doesn't contain a mnemonic then you **must not** use `&&` in the translation (use `&` instead). If you try to use `&&` in this situation then both `&` characters will be visible in the UI.