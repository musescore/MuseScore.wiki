## Summary

1. [Running CMake manually (not recommended)]
2. [Using build.cmake (recommended)]
    1. [Locating Qt]
    2. [Passing options to CMake]
3. [What to do if the build fails]
    - [The configure step fails]
    - [The build step fails]
    - [The install step fails]
    - [Failures in general]
4. [Editing the code]
5. [Finding your way around the code]
6. [Keeping the code up-to-date]

You must have Qt installed and a copy of MuseScore's repository on your machine (see [[Get MuseScore's source code]]).

*Tip: New contributors are encouraged to compile on the command line before they attempt to setup an IDE.*

## Running CMake manually (not recommended)
[Running CMake manually (not recommended)]: #Running-CMake-manually-not-recommended

You could compile MuseScore like any other CMake program:

```Bash
# Not recommended. Only do this if you know what you're doing.
cmake -S . -B my_build_dir [options]  # configure (first build only)
cmake --build my_build_dir            # build (every build)
cmake --install my_build_dir          # install (every successful build)
```

We don't recommend this because it requires effort to get working, and you have to remember all the options you passed to CMake in case you need to configure again at a later date. Instead, we provide the script [`build.cmake`] to do all of this for you.

[multi-boot]: https://en.wikipedia.org/wiki/Multi-booting

__Important information for [multi-boot] users:__ CMake and the native build tool process lots of files in a short amount of time. For best performance, always keep your source and build directories on a filesystem that is native to your operating system (NTFS for Windows, APFS for macOS, BTRFS or EXT4 for Linux). Failing to do this can lead to massively increased build times as well as other problems.

## Using build.cmake (recommended)
[Using build.cmake (recommended)]: #Using-buildcmake-recommended

[`build.cmake`]: https://github.com/musescore/MuseScore/blob/master/build.cmake

We provide a script [`build.cmake`] to do the compilation for you. Call it like this on any platform:

```Bash
# Recommended way to compile on any platform
cmake -P build.cmake  # configure, build, and install MuseScore 
```

Users of Unix-like systems (including Linux, macOS, and Git Bash on Windows) can use an even simpler form:

```Bash
# Recommended way to compile on Unix-like platforms
./build.cmake  # configure, build, and install MuseScore 
```

Try running the `build.cmake` script. __The build will fail__, but don't worry; we'll try to fix this now.

### Locating Qt
[Locating Qt]: #Locating-Qt

__Skip this step if you are compiling within Qt Creator via a Custom Process Step. Qt Creator sets the `QTDIR` environment variable for you. It also adds the MinGW binary directory to `PATH` if you are using that compiler.__

If you get an error about Qt not being found then you need to tell `build.cmake` where to find it. To do this, create a text file `build_overrides.cmake` in the root of the repository and use it to set the environment variable `QTDIR` to wherever Qt is located.

*Tip: Advanced users can add conditional logic to `build_overrides.cmake` to load different versions of Qt depending on various factors, such as whether a certain option was passed to the `build.cmake` script on the command line. Study [`build.cmake`] to see how this kind of thing is done.*

__Linux__

```CMake
# build_overrides.cmake
set(ENV{QTDIR} "$ENV{HOME}/Qt/5.15.2/gcc_64") # or wherever Qt is located
```

__macOS__

```CMake
# build_overrides.cmake
set(ENV{QTDIR} "$ENV{HOME}/Qt/5.15.2/clang_64") # or wherever Qt is located
```

__Windows - MSVC__

```CMake
# build_overrides.cmake
set(ENV{QTDIR} "C:/Qt/5.15.2/msvc2019_64") # or wherever Qt is located
```

We use forward slashes (`/`) in the path because backward slash (`\`) is an escape character in CMake. You can use it if you double it though (`\\`).

__Windows - MinGW__

You must add MinGW's binary directory to your PATH environment variable. Doing this via Windows Settings can cause conflicts with other compiler toolchains, so we recommend adding it to `build_overrides.cmake` instead.

```CMake
# build_overrides.cmake
set(ENV{QTDIR} "C:/Qt/5.15.2/mingw81_64") # or wherever Qt is located
set(ENV{PATH} "C:/Qt/Tools/mingw810_64/bin;$ENV{PATH}") # or wherever MinGW's binary directory is located
```

We use forward slashes (`/`) in the path because backward slash (`\`) is an escape character in CMake. You can use it if you double it though (`\\`).

### Passing options to CMake
[Passing options to CMake]: #Passing-options-to-CMake

Any options passed to `build.cmake` on the command line will be forwarded to CMake during the [configure step][Running CMake manually (not recommended)]:

```Bash
# Not recommended
cmake -P build.cmake -G Ninja  # build with Ninja 
```

But this still involves remembering options to pass them again next time. Instead, use `build_overrides.cmake` to store the options you require.

```CMake
# build_overrides.cmake
list(APPEND CONFIGURE_ARGS -G Ninja) # build with Ninja
```

Now you don't need to specify options to `build.cmake`.

*Tip: Advanced users can add conditional logic to `build_overrides.cmake` to set different CMake options depending on the value of an environment variable, or which version of Qt is being used. Study [`build.cmake`] to see how this kind of thing is done.*

## What to do if the build fails
[What to do if the build fails]: #What-to-do-if-the-build-fails

At what stage does the build fail?

### The configure step fails
[The configure step fails]: #The-configure-step-fails

If the build fails during the __configure step__ (initial CMake run), it's probably because a dependency is missing or because you provided the wrong options to CMake. Follow the instructions in the error messages to fix the problem, then try running the `build.cmake` script again.

### The build step fails
[The build step fails]: #The-build-step-fails

If it fails during the __build step__ (compilation) it could be due to mistakes in the code (unlikely if you haven't changed anything) or because library header files were not found. If it fails at the very end of the build step (linking) then it's probably because a library object file was not found. Fix the code, or install the library, and try again.

### The install step fails
[The install step fails]: #The-install-step-fails

[CMAKE_INSTALL_PREFIX]: https://cmake.org/cmake/help/latest/variable/CMAKE_INSTALL_PREFIX.html

If it fails during the __install step__ then it could be because you don't have permission to install to the location in question. CMake installs files to a [system-wide location][CMAKE_INSTALL_PREFIX] by default, but our `build.cmake` script overrides this to install within the build directory, so permissions shouldn't be a problem.

### Failures in general
[Failures in general]: #Failures-in-general

[Technology Preview Forum]: https://musescore.org/en/forum/687
[MuseScore's Discord Server]: https://musescore.org/en/node/271551

In general, if the build fails then you should find clues in the terminal output. Paste the error messages into a search engine to see if other people have had the same problem. If all else fails then you should create a post in the [Technology Preview Forum] to ask for help. Upload your build log as a `.txt` file attachment to the post. Paste a link to your post in [MuseScore's Discord Server] so we can find it quickly and provide help if we can.

*Tip: Advanced users can also take a look at MuseScore's CI scripts and try to use the same process on their machine, but be careful! The CI scripts are intended to run inside a virtual machine that gets wiped after every build. Some of the steps may not be safe to try on a local machine.*

## Editing the code
[Editing the code]: #Editing-the-code

Use a plain text editor or setup an IDE.

## Finding your way around the code
[Finding your way around the code]: #Finding-your-way-around-the-code

[ripgrep]: https://github.com/BurntSushi/ripgrep#installation
[.gitignore]: https://github.com/musescore/MuseScore/blob/master/.gitignore

The command line program [ripgrep] (`rg`) enables you to search for strings and regular expressions in lots of files very quickly (like `grep` but faster). By default, ripgrep ignores binary files and files that are [ignored by Git][.gitignore], such as those in the `builds` directory created by `build.cmake`. Here's an example of how to use ripgrep:

```Bash
rg -F "Play Panel"
```

This performs a search for the exact string "Play Panel" in all files in the repository and prints the filenames and matching lines. Useful options:

- Add `-i` to make the search case-insensitive.
- Omit `-F` to search for a regular expression instead of a fixed string.
- Add `src` to the end of the command to restrict the search to the [src] directory instead of the whole repository.

[src]: https://github.com/musescore/MuseScore/tree/master/src

Install ripgrep using the [command for your preferred package manager][ripgrep].

## Keeping the code up-to-date
[Keeping the code up-to-date]: #Keeping-the-code-up-to-date

[Git Workflow]: https://musescore.org/en/node/17565

Follow the steps in [Git Workflow] to set MuseScore's official repository as the `upstream` remote and periodically pull in the latest changes.