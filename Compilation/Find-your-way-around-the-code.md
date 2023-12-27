## Summary

- [GitHub search]
- [Ripgrep]
- [IDEs]
    - [Qt Creator]

Once you have successfully [[compiled MuseScore|Compile-on-the-command-line]] and found a [task](https://github.com/orgs/musescore/projects/30/views/2) or [issue](https://github.com/musescore/MuseScore/issues) you want to tackle, the next step is to find the relevant part of the code.

It's a good idea to search the source code for terms related to the issue. If the issue has screenshots with any UI text visible, try searching for that text; there's a good chance it's defined near the code you need to edit.

## GitHub search
[GitHub search]: #GitHub-search

The search feature here on GitHub is a good place to start.

Example GitHub query | Searches for files that...
:---|:---
[`note input`](https://github.com/search?type=code&q=repo:musescore/MuseScore+note+input) | Have the word *"note"* and the word *"input"* in the content or in the path.
[`"note input"`](https://github.com/search?type=code&q=repo:musescore/MuseScore+"note+input") | Have the exact string *"note input"* (without quotes) in the content or in the path.
[`content:/note ?(input\|entry)/`](https://github.com/search?type=code&q=repo:musescore/MuseScore+/note+(input\|entry)/) | Contain the exact string *"note input"*, *"noteinput"*, *"note entry"*, or *"noteentry"*.
[`content:/"note-[a-g]"/`](https://github.com/search?type=code&q=repo:musescore/MuseScore+/"note-[a-g]"/) | Contain the exact string *"note-a"*, or *"note-b"*, or ... *"note-g"* (__with__ quotes this time).
[`path:score language:cpp`](https://github.com/search?type=code&q=repo:musescore/MuseScore+path:score+language:cpp) | Are C++ files (including headers) with *"score"* somewhere in the path.
[`path:score path:.cpp`](https://github.com/search?type=code&q=repo:musescore/MuseScore+path:score+path:.cpp) | Have *"score"* and *".cpp"* somewhere in the path.
[`content:score NOT path:/\.cpp$/`](https://github.com/search?type=code&q=repo:musescore/MuseScore+content:score+NOT+path:/\\.cpp$/) | Contain *"score"* but the path does not end in *".cpp"*.
[`symbol:rest`](https://github.com/search?type=code&q=repo:musescore/MuseScore+symbol:rest) | Use *"rest"* in the name of a code symbol (i.e. a variable, function, or class).

See [GitHub search syntax] for more details, or use [advanced search]. Remember to restrict it to `repo:musescore/MuseScore`.

[GitHub search syntax]: https://docs.github.com/en/search-github/github-code-search/understanding-github-code-search-syntax
[advanced search]: https://github.com/search/advanced

GitHub only searches the default branch (i.e. [`master`]). If you want to search other branches (e.g. [`4.2.0`] or [`3.x`]) then you need to use offline search instead.

[`master`]: https://github.com/musescore/MuseScore/tree/master
[`4.2.0`]: https://github.com/musescore/MuseScore/tree/4.2.0
[`3.x`]: https://github.com/musescore/MuseScore/tree/3.x

## Ripgrep
[Ripgrep]: #Ripgrep

[rg]: https://github.com/BurntSushi/ripgrep#installation
[.gitignore]: https://github.com/musescore/MuseScore/blob/master/.gitignore

The command line program [ripgrep][rg] (`rg`) is like Unix `grep` but faster and more powerful. It enables you to search for strings and regular expressions in lots of files very quickly. By default, ripgrep ignores binary files and files that are [ignored by Git][.gitignore], such as those in the `builds` directory created by `build.cmake`.

Here's an example of how to use ripgrep:

```Bash
rg -Fi "note input"
```

This performs a case-insensitive search for *"note input"* in all files in the repository.

Useful options for ripgrep:

- Omit `-F` to search for a **regular expression** instead of a fixed string.
- Omit `-i` to make the search **case-sensitive** (i.e. to avoid matching *"Note Input"* and *"NOTE INPUT"*).
- Add `src` to the end of the command to restrict the search to the [src] directory instead of the whole repository.

[src]: https://github.com/musescore/MuseScore/tree/master/src

Install ripgrep using the [command for your package manager][rg] and see `rg --help` for more options.

## IDEs
[IDEs]: #IDEs

IDEs often have useful shortcuts to make it easier to navigate code.

### Qt Creator
[Qt Creator]: #Qt-Creator

#### <kbd>F4</kbd> - Switch between source and header files

Press <kbd>F4</kbd> in any `.cpp` file to be taken to the corresponding `.h` file, if there is one, and vice versa.

#### <kbd>F2</kbd> - Follow symbol under cursor

Click on the name of any symbol (variable, function, class, etc.) and press <kbd>F2</kbd> to be taken to where the symbol is declared/defined.

#### Right click > Find references to symbol under cursor

Right-click on the name of any symbol and choose this option to see a list of other places the symbol occurs (basically an intelligent search facility).