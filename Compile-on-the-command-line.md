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
# Once from Admin prompt:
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

- Use your distribution's built-in package manager (`apt`, `dnf`, `pacman`, etc.).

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

All subsequent commands start from inside your local copy of MuseScore's repository. If you use the `cd` (change directory) command or close the terminal window then you'll need to use the following command to return to the repository folder:

```Bash
cd ~/src/MuseScore
```

## Attempt to compile

[`build.cmake`]: https://github.com/musescore/MuseScore/blob/master/build.cmake

You could compile MuseScore like any other CMake program, but this is __not recommended__:

```Bash
# Don't do this unless you know what you're doing
cmake -S . -B my_build    # configure
cmake --build my_build    # build
cmake --install my_build  # install
```

Instead, we provide a script [`build.cmake`] to do the compilation for you. Call it with the following command on any platform:

```Bash
# Recommended way to compile
cmake -P build.cmake  # configure, build, and install MuseScore 
```

*Tip: Users of Unix-like systems (Linux, macOS, and Windows via Git Bash) can replace `cmake -P build.cmake` with `./build.cmake` in this command and in all other commands in which it appears.*

Run the `build.cmake` script. __The build will fail__ because Qt and other dependencies are not installed, but the error messages that appear in the terminal will tell you how to install them. 

Follow the instructions in the error messages to install the missing dependencies, and keep running the `build.cmake` script until it succeeds.

## Editing the code

Use a plain text editor or setup an IDE.


## Keeping the code up-to-date

[Git Workflow]: https://musescore.org/en/node/17565

Follow the steps in [Git Workflow] to set MuseScore's official repository as the `upstream` remote and periodically pull in the latest changes.