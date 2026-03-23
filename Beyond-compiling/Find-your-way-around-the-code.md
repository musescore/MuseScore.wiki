## Summary

- [GitHub search]
- [ripgrep]
- [IDEs]
    - [Qt Creator]

Once you've successfully [[compiled MuseScore|Compile-on-the-command-line]] and found a [task](https://github.com/orgs/musescore/projects/30/views/2) or [issue](https://github.com/musescore/MuseScore/issues) you want to tackle, the next step is to find the relevant part of the code.

It's a good idea to search the source code for terms related to the issue. If the issue has screenshots that show UI text, try searching for that text; there's a good chance it's defined near the code you need to edit.

## GitHub search
[GitHub search]: #GitHub-search

> [!NOTE]
> GitHub only searches the default branch: [`master`]. To search other branches (e.g. [`3.x`]) use [offline search][ripgrep] instead.

[`master`]: https://github.com/musescore/MuseScore/tree/master
[`3.x`]: https://github.com/musescore/MuseScore/tree/3.x

The search feature here on GitHub is a good place to start.

Example GitHub query | Searches for files that...
:---|:---
[`note input`](https://github.com/search?type=code&q=repo:musescore/MuseScore+note+input) | Have the word *"note"* and the word *"input"* in the content or in the path.
[`"note input"`](https://github.com/search?type=code&q=repo:musescore/MuseScore+"note+input") | Have the exact string *"note input"* (without quotes) in the content or in the path.
[`content:/note ?(input\|entry)/`](https://github.com/search?type=code&q=repo:musescore/MuseScore+/note+(input\|entry)/) | Contain the exact string *"note input"*, *"noteinput"*, *"note entry"*, or *"noteentry"*.
[`content:/"note-[a-g]"/`](https://github.com/search?type=code&q=repo:musescore/MuseScore+/"note-[a-g]"/) | Contain the exact string *"note-a"*, *"note-b"*, ... or *"note-g"* (__with__ quotes this time).
[`path:score language:cpp`](https://github.com/search?type=code&q=repo:musescore/MuseScore+path:score+language:cpp) | Are C++ files (including headers) with *"score"* somewhere in the path.
[`path:score path:.cpp`](https://github.com/search?type=code&q=repo:musescore/MuseScore+path:score+path:.cpp) | Have *"score"* and *".cpp"* somewhere in the path.
[`content:score NOT path:/\.cpp$/`](https://github.com/search?type=code&q=repo:musescore/MuseScore+content:score+NOT+path:/\\.cpp$/) | Contain *"score"* but the path does not end in *".cpp"*.
[`symbol:rest`](https://github.com/search?type=code&q=repo:musescore/MuseScore+symbol:rest) | Use *"rest"* in the name of a code symbol (i.e. a variable, function, or class).

See [GitHub search syntax] for more details, or use [advanced search]. Remember to restrict it to `repo:musescore/MuseScore`.

[GitHub search syntax]: https://docs.github.com/en/search-github/github-code-search/understanding-github-code-search-syntax
[advanced search]: https://github.com/search/advanced

## ripgrep
[ripgrep]: #ripgrep

[rg]: https://github.com/BurntSushi/ripgrep#installation
[.gitignore]: https://github.com/musescore/MuseScore/blob/master/.gitignore

The command line utility [ripgrep][rg] (`rg`) is like Unix `grep` but faster and more powerful. It enables you to search for strings and regular expressions in lots of files very quickly. By default, ripgrep ignores binary files and files that are [ignored by Git][.gitignore], such as those in the build folder.

Use your package manager to [install ripgrep][rg]. Once installed, here's an example of how to use it:

```Bash
rg -i "note.?input"
```

This performs a _case-insensitive_ search for the [regular expression] `note.?input` across all files in the repository.

[regular expression]: https://docs.rs/regex/1.10.3/regex/#syntax

It would match occurrences of:

- `note input`
- `Note Input`
- `noteInput`
- `NOTE_INPUT`
- `note-input`
- etc.

Here are some useful arguments for ripgrep. See `rg --help` or `man rg` for more.

<!-- NOTE: Add &emsp; to table header to prevent line breaks in long options on narrow screens. -->

Argument&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; | Action
:---|:---
`-F`,<br>`--fixed-strings` | Search for a _fixed string_ instead of a regular expression (e.g. `-F "Note input"`).
`-i`,<br>`--ignore-case` | Perform a _case-insensitive search_. (Without `-i`, searches are _case-sensitive_ by default.)
`-C[num]`,<br>`--context=[num]` | Show this many _neighboring lines_ before (`-B[num]`), after (`-A[num]`), or _both before and after_ (`-C[num]`) each matching line.
`-l`,<br>`--files-with-matches` | Just list matching files; don't show the matching lines.
`--files-without-matches` | List files that _don't contain any matching lines_. Inverse of `-l`.
`-v`,<br>`--invert-match` | Show lines that _do not match_ the given pattern instead of lines that do. (When combined with `-l`, this lists files that contain at least one non-matching line, which normally overlaps with standard `-l` output.)
`-t[type]`,<br>`--type=[type]` | Only search files of this _type_ (e.g. `-tcpp` includes all `.cpp`, `.cxx`, `.h`, `.hpp` and `.hxx` files).
`[path...]` | Only search the specified file(s) or directory tree(s) (e.g. [`src/`][src]).

[src]: https://github.com/musescore/MuseScore/tree/master/src

## IDEs
[IDEs]: #IDEs

IDEs provide shortcuts to navigate code and find references to symbols (variables, functions, classes, etc.).

### Qt Creator
[Qt Creator]: #Qt-Creator

#### Switch between source and header files

Press <kbd>F4</kbd> in any `.cpp` file to be taken to the corresponding `.h` file, if there is one, and vice versa.

#### Follow symbol under cursor

Click on the name of any symbol and press <kbd>F2</kbd> to be taken to where the symbol is declared/defined.

#### Find references to symbol under cursor

Right-click on the name of any symbol and choose this option to see a list of other places the symbol is used.