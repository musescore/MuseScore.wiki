## Summary

- [GitHub search]
- [Ripgrep]
- [IDEs]
    - [Qt Creator]

Once you have successfully [compiled MuseScore](https://github.com/musescore/MuseScore/wiki/Compile-on-the-command-line), you can start to make changes to the code to fix bugs or add new features. Look for something that interests you in one of the issue trackers.

- __[GitHub Issues]__ - New issues affecting MuseScore 4 development
- __[MuseScore.org Tracker]__ - Legacy issues carried over from MuseScore 3

[GitHub Issues]: https://github.com/musescore/MuseScore/issues
[MuseScore.org Tracker]: https://musescore.org/en/project/issues/musescore

Once you have an idea what you want to work on, the next step is to find the relevant part of the code.

## GitHub search
[GitHub search]: #GitHub-search

The [search feature][MuseScore GitHub search] here on GitHub is a good starting point. See [GitHub search syntax] for advanced options like searching by file path, size, or language.

[MuseScore GitHub search]: https://github.com/musescore/MuseScore/search?q="note+input"
[GitHub search syntax]: https://docs.github.com/en/github/searching-for-information-on-github/searching-on-github/searching-code#search-by-the-file-contents-or-file-path

__Example query:__ [`score in:path language:cpp`](https://github.com/musescore/MuseScore/search?q=score+in%3Apath+language%3Acpp) - Searches for all C++ files with "score" in the path name

Also notice the links to __"Advanced search"__ and __"Cheat sheet"__ under the filter boxes on left side of the [search page][MuseScore GitHub Search].

Unfortunately, GitHub search doesn't support regular expressions, so you'll soon find yourself wanting something a bit more powerful.

## Ripgrep
[Ripgrep]: #Ripgrep

[rg]: https://github.com/BurntSushi/ripgrep#installation
[.gitignore]: https://github.com/musescore/MuseScore/blob/master/.gitignore

The command line program [ripgrep][rg] (`rg`) is like Unix `grep` but faster and more powerful. It enables you to search for strings and regular expressions in lots of files very quickly. By default, ripgrep ignores binary files and files that are [ignored by Git][.gitignore], such as those in the `builds` directory created by `build.cmake`. Here's an example of how to use ripgrep:

```Bash
rg -F "Play Panel"
```

This performs a search for the exact string "Play Panel" in all files in the repository and prints the filenames and matching lines. Useful options:

- Add `-i` to make the search case-insensitive.
- Omit `-F` to search for a regular expression instead of a fixed string.
- Add `src` to the end of the command to restrict the search to the [src] directory instead of the whole repository.

[src]: https://github.com/musescore/MuseScore/tree/master/src

Install ripgrep using the [command for your preferred package manager][rg].

## IDEs
[IDEs]: #IDEs

IDEs often have useful shortcuts to make it easier to navigate code.

### Qt Creator
[Qt Creator]: #Qt-Creator

#### `F2` - Follow symbol under cursor

Click on the name of any symbol (variable, function, class, etc.) and press `F2` to be taken to where the symbol is declared/defined.

#### Right click > Find references to symbol under cursor

Right-click on the name of any symbol and choose this option to see a list of other places the symbol occurs (basically an intelligent search facility).