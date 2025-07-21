- [Getting started]
- [Adding a new language]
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

Translation of the MuseScore desktop software happens at [Transifex](https://explore.transifex.com/musescore/musescore/). To first start translating:

- Log in at [[https://app.transifex.com/signin/?next=/home/]], or register in case you don't have a Transifex account.
- Go to [[https://explore.transifex.com/musescore/musescore/]].
- Click on the Join team button and select your language.
- Once signed in, find your language and click on the Translate button besides it.
- The resources for the MuseScore software are MuseScore and Instruments, if these are not at 100%, click on the resource.
- To find untranslated strings, go to filters and search for "translated:no". You can now start translating.

Please also read about [[Translating instrument names]].

## Adding a new language
[Adding a new language]: #Adding-a-new-language

Check for an [existing](https://github.com/musescore/MuseScore/issues) feature request for your language, or create a [new one](https://github.com/musescore/MuseScore/issues/new/choose). Don't forget to mention:

- The [language name and code](https://explore.transifex.com/languages/) (e.g. _"Serbian (Latin) (Montenegro) [sr_ME@latin]"_)
- The [native name](https://github.com/musescore/MuseScore/blob/master/share/locale/languages.json) of the language to display in MuseScore Studio's Preferences (e.g. _"Srpski (Crna Gora)"_)
- Your Transifex username (if you are willing to help translate into this language).

We may decide to close the request, for example if we think the language is sufficiently similar to another language for which we already have a translation. Otherwise, if the request receives a few upvotes (👍) and at least one person volunteers as translator, a team member will set it up for you on Transifex.

## Common translation patterns
[Common translation patterns]: #Common-translation-patterns

Many source strings contain special characters that have a particular meaning to MuseScore.

Character(s) in source string | Purpose / meaning
:---|:---
`%1`, `%2`, `%3`, … | [Replacement markers]
`%n` or `%Ln` | [Plural forms]
`&` or `&&` surrounded by spaces | [The word "and"][& and]
`&a`, `&b`, `&c`, … or `&1`, `&2`, `&3`, … | [Mnemonic access key][& mnemonics]

These characters must be handled appropriately in translations as explained below.

### Replacement markers
[Replacement markers]: #Replacement-markers

The percent sign followed by a number (i.e. `%1`, `%2`, `%3`, etc.) indicates where a secondary string will be substituted into the main string. You must add each marker to the appropriate place in the translated string for the substitution to work in your language.

Source string | Romanian | Japanese
:---|:---|:---
`Add note %1 to chord` | _Adaugă nota %1 la acord_ | コードに %1 の音を追加
`File "%1" is corrupted.` | _Fișierul „%1” este corupt._ | ファイル "%1" が壊れています
`Start measure: %1; Start beat: %2` | _Măsură început: %1; Timp început: %2_ | 開始小節: %1; 開始拍: %2

The markers in the above strings will be replaced with a note name, a file name, and numeric digits respectively.

_Translator hint:_ Look out for **developer notes** on Transifex that tell you what the markers mean in cases where it isn't obvious. Information in the **Context** tab may also provide clues.

### Plural forms
[Plural forms]: #Plural-forms

The percent sign followed by the lowercase letter 'N' (i.e. `%n`) is a special replacement marker used to represent a _quantity_ of something.

- `Contains %n matching element(s)`
- `Last modified %n day(s) ago`
- `%n error(s) found`

In these source strings, `%n` will be replaced by a number (e.g. `7`), so it’s important that the marker also appears in the translation.

_Aside: In theory you can use `%Ln` instead of `%n` in the translation if you want the number to be localised so that it appears correctly in your language. However, it doesn't make much difference in practice since `n` is always an integer, and almost always less than 1000. Presumably `%Ln` would group digits in higher numbers based on thousands (e.g. one billion would be `1,000,000,000` in English, or `1.000.000.000` in other European languages)._

In the source strings above, the first noun after the `%n` marker is written ending `(s)` for grammatical reasons (e.g. `element(s)`). However, we **don't** want the strings to appear that way in MuseScore.

Here is how the source string `%n error(s) found` should appear in MuseScore’s UI:

`n =` | English (US) | French | Polish | Chinese (China)
:---:|:---|:---|:---|:---
0 | _0 error**s** found_ | _0 erreur trouvée_ | _Znaleziono 0 błęd**ów**_ | 发现 0 个错误
1 | _1 error found_ | _1 erreur trouvée_ | _Znaleziono 1 błąd_ | 发现 1 个错误
2 | _2 error**s** found_ | _2 erreur**s** trouvée**s**_ | _Znaleziono 2 błęd**y**_ | 发现 2 个错误
3 | _3 error**s** found_ | _3 erreur**s** trouvée**s**_ | _Znaleziono 3 błęd**y**_ | 发现 3 个错误
4 | _4 error**s** found_ | _4 erreur**s** trouvée**s**_ | _Znaleziono 4 błęd**y**_ | 发现 4 个错误
5 | _5 error**s** found_ | _5 erreur**s** trouvée**s**_ | _Znaleziono 5 błęd**ów**_ | 发现 5 个错误
6 | _6 error**s** found_ | _6 erreur**s** trouvée**s**_ | _Znaleziono 6 błęd**ów**_ | 发现 6 个错误
…|…|…|…|…
22 | _22 error**s** found_ | _22 erreur**s** trouvée**s**_ | _Znaleziono 22 błęd**y**_ | 发现 22 个错误
…|…|…|…|…
25 | _25 error**s** found_ | _25 erreur**s** trouvée**s**_ | _Znaleziono 25 błęd**ów**_ | 发现 25 个错误
…|…|…|…|…
1 000 000 | _1000000 error**s** found_ | _1000000 <strong>d’</strong>erreur**s** trouvée**s**_ | _Znaleziono 1000000 błęd**ów**_ | 发现 1000000 个错误
1 000 001 | _1000001 error**s** found_ | _1000001 erreur**s** trouvée**s**_ | _Znaleziono 1000001 błęd**ów**_ | 发现 1000000 个错误
…|…|…|…|…

As the table shows, in many languages the translation of `%n error(s) found` varies depending on the value of `n`. These variations are known as the **plural forms**.

_Translator hint:_ You must provide a translation for every plural form that is available in your language.

English has two plural forms: _singular_ (`n = 1`) and _plural_ (all other values of `n`), hence we maintain two English "translations" of each pluralised string. These are identified on Transifex by the labels `1` and `other` respectively.

Source string | Plural label | `n =` | English (US)
:---|:---:|:---:|:---
`%n error(s) found` | `1` | 1 | _%n error found_
`%n error(s) found` | `other` | 0 or 2, 3, 4… | _%n error**s** found_

French is similar but it uses the singular form for `n = 0` as well as `n = 1`, and it has a special case for when `n` is a multiple of a million.

Source string | Plural label | `n =` | French
:---|:---:|:---:|:---
`%n error(s) found` | `1` | 0 or 1 | _%n erreur trouvée_
`%n error(s) found` | `many` | 1 000 000, 2 000 000, 3 000 000, … | _%n <strong>d’</strong>erreur**s** trouvée**s**_
`%n error(s) found` | `other` | 2, 3, 4…999 999, 1 000 001…1 999 999, … | _%n erreur**s** trouvée**s**_

All languages have the `other` form. For some languages, such as Chinese, this is the only plural form, and it is used for all values of `n`.

Source string | Plural label | `n =` | Chinese (China)
:---|:---:|:---:|:---
`%n error(s) found` | `other` | 0, 1, 2, 3… | 发现 %n 个错误

Polish has several plural forms and more complicated rules for when each is to be used. Arabic has six forms, which is the maximum currently required by any language.

_Translator hint:_ Transifex will not allow you to save the translation of a pluralised string until you have provided all of the plural forms needed in your language.

The plural labels, and the rules for when to use them, are defined by the [Unicode Common Locale Data Repository (CLDR)][CLDR Plurals].

[CLDR Plurals]: https://cldr.unicode.org/index/cldr-spec/plural-rules
[CLDR Guidelines]: https://cldr.unicode.org/index/cldr-spec/plural-rules#h.m2v80lrdfvr9
[CLDR Language Plural Rules]: https://www.unicode.org/cldr/charts/43/supplemental/language_plural_rules.html

Transifex<br>label | CLDR<br>label / abbr. | [CLDR guidelines] (values of `n` the label is commonly used for,<br>in order of precedence, decreasing) _[grammatical name]_
:---:|:---:|:---
`other` | `other` / `x` | Most integers *[plural]*, or all values of `n` not covered by a more specific rule. Required.
`1` | `one` / `o` | `n` is 1 *[singular]*, or ends in 1 (e.g. 11, 21, 31, etc.).
`2` | `two` / `t` | `n` is 2 *[dual]*, or ends in 2 (e.g. 12, 22, 32, etc.).
`0` | `zero` / `z` | `n` is 0, or ends in 0 (e.g. 10, 20, 30, etc.).
`few` | `few` / `f` | `n` is 3 *[trial]*, is small *[paucal]*, or small numbers are involved (e.g. ends in 3, 4, or 5, etc.).
`many` | `many` / `m` | `n` is large, is fractional (e.g. 0.5), or large numbers are involved (e.g. multiples of 1 000 000).

The full [CLDR Language Plural Rules] are more complicated than the above guidelines (e.g. Russian uses the `one` form for numbers ending in '1' but not those ending in '11'). Also, rules are merged wherever possible, with the highest rule taking priority (e.g. in French the `n = 0` case always matches the `n = 1` case, hence the `one` label can be used for both cases and there is no need for a separate `zero` form).

_Translator hint:_ If you're not sure when a particular rule applies, you can use trial and error to work it out — for example, by changing the initial number of measures in MuseScore's _New Score_ dialog — to see which translation is used with each value of `n`.

It's worth noting that, while the plural _labels_ are standardized, the _rules_ for when to apply them are not the same in each language (e.g. French uses the `one` form for `n = 0`, whereas English uses the `other` form, as mentioned above). Also, the rules say nothing about *how* the string is to be modified for each form. Even in English, the plural form isn't always the singular noun with an 's' on the end. Counter-examples include:

Singular | Plural | Comment
:---|:---|:---
1 fish | 2 fish
1 man | 2 men
1 child | 2 children
1 baby | 2 babies
1 ox | 2 oxen
1 antenna | 2 antennae
1 staff (US), or 1 stave (UK) | 2 staves
1 penny | 2 pennies | Counting coins
"A pound and a penny" | "Two pounds and two pence" | Prices in sterling

However, all of these can be represented with two forms, _singular_ and _plural_, even if the two forms are sometimes the same (as in "1 fish", "2 fish", which can both be translated as "%n fish").

Historically, English had "tuppence" (two pence) and "thruppence" (three pence), as well as "onepence", "twopence", "threepence", "fourpence", etc., although such terms are no longer in common use. CLDR is only really designed to cope with numeric digits (i.e. 2 pence) rather than numeric words.

It is possible to translate a number as word, but you must be careful when doing this. For example, you could translate the `n = 1` version of `%n day(s) ago` as "yesterday" in English, but you can't translate the `n = 0` case as "today" because that translation will also be used for the `other` case. Meanwhile, in French the `n = 0` and `n = 1` cases share a translation, which rules out both "yesterday" and "today". For this reason, it's usually safer to handle such cases manually in the code rather than abusing the CLDR system.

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

## Legacy instructions

An old page with even more (but potentially outdated) information can be found at https://musescore.org/en/handbook/administrative-guidelines/translation-instructions.