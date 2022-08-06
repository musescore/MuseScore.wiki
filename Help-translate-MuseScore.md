This page is about how to translate the MuseScore desktop program. It's also possible to help with translations for:

- [MuseScore.org Website and Handbook](https://musescore.org/en/node/49#MuseScore-website-and-handbook)
- [MuseScore Tutorial Videos](https://amara.org/en/videos/08f0PicEUXDI) (just one video right now)

Translation of the MuseScore desktop software happens at [Transifex](https://www.transifex.com/musescore/musescore/).

Information about the sign-up process is currently available [here](https://musescore.org/en/node/49), but will be transferred to this page soon.

Please also read about [[Translating instrument names]].

### Ampersand in action titles

The ampersand symbol (`&`) appears in some strings. When surrounded by spaces it just means "and", but when it occurs in front of a letter or number this creates a _mnemonic_ (pronounced "nemonic"), which has a special meaning to the software. The character after the `&` symbol will be used as an access key on Windows and Linux.

Source string (`en`) | Meaning of `&` | German translation (`de`) | Italian translation (`it`)
:---:|:---:|:---:|:---:
`Repeats & jumps`<br>`Breaths & pauses` | `&` means "and" | `Wiederholungen & sprünge`<br>`Atemzeichen & zäsuren` | `Salti e ripetizioni`<br>`Respiri e cesure`
`&Save`<br>`Save &as`<br>`Exchange voices &2-3` | `&S`, `&a`, `&2`<br>are mnemonics | `&Speichern`<br>`Speichern &als`<br>`Stimmen &2-3 vertauschen` | `&Salva`<br>`Salva &come`<br>`Scambia le voci &2-3`


Translate the rest of the string and then insert the `&` somewhere in the translated string. If `&` means "and" in your language then you need to use `&&`.

If the source does not contain an ampersand then the translation should't contain one either.