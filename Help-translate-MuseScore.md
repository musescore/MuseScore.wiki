This page is about how to translate the MuseScore desktop program. It's also possible to help with translations for:

- [MuseScore.org Website and Handbook](https://musescore.org/en/node/49#MuseScore-website-and-handbook)
- [MuseScore Tutorial Videos](https://amara.org/en/videos/08f0PicEUXDI) (just one video right now)

Translation of the MuseScore desktop software happens at [Transifex](https://www.transifex.com/musescore/musescore/).

Information about the sign-up process is currently available [here](https://musescore.org/en/node/49), but will be transferred to this page soon.

Please also read about [[Translating instrument names]].

## Ampersand in action labels

The ampersand symbol (`&`) appears in some strings. It can have different meanings in different places.

### & and

When surrounded by spaces, `&` just means "and". It should be translated to a word or a symbol that means "and" in your language.

Source string (`en`) | German translation (`de`) | Italian translation (`it`)
:---:|:---:|:---:
_Repeats & jumps_ | _Wiederholungen & sprünge_ | _Salti e ripetizioni_
_Breaths & pauses_ | _Atemzeichen & zäsuren_ | _Respiri e cesure_

### & mnemonics

_Aside: The word "mnemonic" is pronounced "nemonic" (the first 'm' is silent)._

When `&` occurs in front of a letter or number it creates a **mnemonic access key**, which has a special meaning to the software as explained below. In this case the `&` character itself should appear in all translations. It will _not_ show up in the UI, although the character after it may be underlined in menus and button labels on Windows and Linux (usually only if the user presses the Alt key).

Source string (`en`) | German translation (`de`) | Italian translation (`it`)
:---:|:---:|:---:
_&Save_ | _&Speichern_ | _&Salva_
_Save &as_ | _Speichern &als_ | _Salva &come_
_Exchange voices &2-3_ | _Stimmen &2-3 vertauschen_ | _Scambia le voci &2-3_

The character after `&` is the mnemonic. On Windows and Linux, users can press Alt followed by the mnemonic character to trigger a button or menu item. For example, in the File menu, users can press <kbd>Alt</kbd>+<kbd>S</kbd> to trigger the 'Save' action without having to navigate the entire File menu.

 If `&` means "and" in your language then you need to use `&&`.

If the source does not contain an ampersand then the translation should't contain one either.