New contributors are encouraged to compile on the command line before they attempt to setup an IDE.

## Running the commands in this guide

__Windows__

[Windows Terminal]: https://github.com/Microsoft/Terminal#installing-and-running-windows-terminal

Use PowerShell in Windows 10. Please __do not__ use CMD (Command Prompt), WSL (Windows Subsystem for Linux), or Windows versions prior to 10.

*Tip: Once Git is installed, advanced users may want to switch to Git Bash for subsequent commands (preferably in [Windows Terminal] - setup required).*


__macOS__

Use the built-in Terminal application with the built-in shell (Bash 3 or Zsh) on an Intel Mac (not Apple Silicon - yet!).

*Tip: Once Homebrew or MacPorts is installed, advanced users may want to install the latest version of Bash and switch to it for subsequent commands. Shell scripts in the repository often require a recent Bash version, such as version 4 or even version 5. For licensing reasons, macOS only provides version 3 by default.*

__Linux__

You can use your distribution's built-in terminal with the built-in shell, but we recommend Bash for the sake of compatibility.

## Install a package manager

Package managers enable you to install programs quickly via the command line rather than having to visit each program's website to download it or find it in an app store.

Please choose and install __one__ of the following package manager programs according to the instructions on its website:

__Windows__

You __must__ use a PowerShell Admin prompt to install the package manager (open the Start menu, search for "PowerShell", right-click > "Run as Administrator").

[Chocolatey]: https://chocolatey.org/install#individual
[Scoop]: https://scoop.sh/#installs-in-seconds

- [Chocolatey] (`choco`) - __recommended for most users__
- [Scoop] (`scoop`) - recommended for users who lack administrator privileges (but you'll need an admin to install it for you)

*Tip: Once the package manager is installed you can use it from any shell, but we recommend PowerShell or Git Bash.*

If you picked Chocolatey, it is recommended that you install [gsudo](https://github.com/gerardog/gsudo#installation) to enable the `choco` command to be used from a non-Admin prompt:

```PowerShell
# Once from an Admin prompt:
choco install gsudo

# In future, from non-Admin prompts:
sudo choco install [program]  # spawns UAC dialog to request permission
```

If you picked Scoop then you can use a non-Admin prompt by default, but you may still want to install gsudo for use with other commands that require administrator privileges. Install it with `scoop install gsudo`.

__macOS__

[Homebrew]: https://brew.sh/#install
[MacPorts]: https://www.macports.org/install.php

- [Homebrew] (`brew`) - __recommended for most users__
- [MacPorts] (`port`)

__Linux__

Use your distribution's built-in package manager (`apt`, `dnf`, `pacman`, etc.). Use the following command to find out which one is available on your machine:

```Bash
which apt dnf pacman emerge zypper yum
```

This will print the full path to any command that is available (e.g. `/usr/bin/apt`) but you only need the final component (in this case `apt`).

## Install CMake and Git

Use the command(s) corresponding to your chosen package manager:

```Bash
# Chocolatey (Admin prompt or sudo required)
choco install cmake --installargs ADD_CMAKE_TO_PATH=System
choco install git

# others
scoop install cmake git
brew install cmake git
sudo port install cmake git
sudo apt install cmake git
sudo dnf install cmake git
sudo pacmac -S cmake git
```

## Get MuseScore's source code

### Fork MuseScore's repository

[Fork]: #Fork-MuseScores-repository

Create an online copy of the repository (skip this step if you never plan to edit MuseScore's source code, just compile it).

1. [Sign-in](https://github.com/login) to GitHub ([create a free account](https://github.com/join) if necessary).
2. Visit the official repository's page: https://github.com/musescore/MuseScore
3. Click the "Fork" button in the top right to create your personal fork.

Your fork exists at `https://github.com/[USERNAME]/MuseScore` where `[USERNAME]` is your GitHub username (e.g. [shoogle](https://github.com/shoogle)'s fork is [here](https://github.com/shoogle/MuseScore)).

### Clone your personal fork

Download the code to create create an local (offline) copy of the repository.

```Bash
cd ~                # change (go) to your home directory
mkdir src           # create new directory for source repos
cd src              # change to the new directory
git clone https://github.com/[USERNAME]/MuseScore
cd MuseScore        # change to the MuseScore directory
```

Replace `[USERNAME]` with your GitHub username in the `git clone` command. If you skipped the [Fork step][Fork] then you should use `musescore` as the username.

*Tip: If you did make a fork, consider using its SSH URL `git@github.com:[USERNAME]/MuseScore.git` instead of the HTTPS URL with the `git clone` command. This requires [additional setup](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh), but it means that you don't have to enter your password every time you push code changes to GitHub.*

[multi-boot]: https://en.wikipedia.org/wiki/Multi-booting

*__Important information for [multi-boot] users:__ Git uses low-level system calls to increase filesystem performance. Always store Git repositories on a filesystem that is native to your operating system (NTFS for Windows, APFS for macOS, BTRFS or EXT4 for Linux). Do not attempt to use a single repository instance with multiple operating systems as doing so decreases Git performance and may lead to data corruptions. You have been warned!*

### Running subsequent commands

All subsequent commands must be run from inside your local copy of MuseScore's repository. If you use the `cd` (change directory) command or close the terminal window then you'll need to use the following command to return to the repository folder:

```Bash
cd ~/src/MuseScore
```

## Attempt to compile

### Running CMake manually (not recommended)

You could compile MuseScore like any other CMake program:

```Bash
# Don't do this unless you know what you're doing
cmake -S . -B my_build_dir [options]  # configure (first build only)
cmake --build my_build_dir            # build (every build)
cmake --install my_build_dir          # install (every successful build)
```

However, we don't recommend this to most people because it requires a certain amount of setup to get working, and if you ever need to reconfigure then you'll have to try and remember all the options you used last time. Instead, we provide the script [`build.cmake`] to do this for you.

*__Important information for [multi-boot] users:__ CMake and the native build tool process lots of files in a short amount of time. For best performance, always keep your source and build directories on a filesystem that is native to your operating system (NTFS for Windows, APFS for macOS, BTRFS or EXT4 for Linux). Additionally, the build tool uses filesystem metadata to track which files have been changed since the last build and recompile only those changed files (an "incremental build"). This ability can also be affected by use of non-native filesystem, leading to massively increased build times. These problems are in addition to the problems mentioned above with Git performance and data corruptions. You have been warned!*

### Using build.cmake (recommended)

[`build.cmake`]: https://github.com/musescore/MuseScore/blob/master/build.cmake

We provide a script [`build.cmake`] to do the compilation for you. Call it with the following command on any platform:

```Bash
# Recommended way to compile
cmake -P build.cmake  # configure, build, and install MuseScore 
```

*Tip: Users of Unix-like systems (Linux, macOS, and Windows via Git Bash) can replace `cmake -P build.cmake` with `./build.cmake` in this command and in all other commands in which it appears.*

Try running the `build.cmake` script. __The build will fail__ because Qt and other dependencies are not installed, but the error messages that appear in the terminal will tell you how to install them.

## What to do if the build fails

If the build fails during the __configure step__, it's probably because a dependency is missing or because you provided the wrong options to CMake. Follow the instructions in the error messages to fix the problem, then try running the `build.cmake` script again.

If it fails during the __build step__ (compilation) it could be due to mistakes in the code (unlikely if you haven't changed anything) or because library header files were not found. If it fails at the very end of the build step (linking) then it's probably because a library object file was not found. Fix the code, or install the library, and try again.

[CMAKE_INSTALL_PREFIX]: https://cmake.org/cmake/help/latest/variable/CMAKE_INSTALL_PREFIX.html

If it fails during the __install step__ then it could be because you don't have permission to install to the location in question. CMake installs files to a [system-wide location][CMAKE_INSTALL_PREFIX] by default, but our `build.cmake` script overrides this to install within the build directory, so permissions shouldn't be a problem.

[Technology Preview Forum]: https://musescore.org/en/forum/687
[MuseScore Developers Chat]: https://t.me/musescoreeditorchat

In general, if the build fails then you should find clues in the terminal output. Paste the error messages into a search engine to see if other people have had the same problem. If all else fails then you should create a post in the [Technology Preview Forum] to ask for help. Upload your build log as a `.txt` file attachment to the post. Paste a link to your post in the [MuseScore Developers Chat] on Telegram so we can find it quickly and provide help if we can.

*Tip: Advanced users can also take a look at MuseScore's CI scripts and try to use the same process on their machine, but be careful! The CI scripts are intended to run inside a virtual machine that gets wiped after every build. Some of the steps may not be safe to try on a local machine.*

## Editing the code

Use a plain text editor or setup an IDE.

## Finding your way around the code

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

[Git Workflow]: https://musescore.org/en/node/17565

Follow the steps in [Git Workflow] to set MuseScore's official repository as the `upstream` remote and periodically pull in the latest changes.