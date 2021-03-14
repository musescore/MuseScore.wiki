## Summary

1. [Running the commands in this guide]
2. [Install a package manager]
3. [Install CMake and Git]
4. [Setup advanced developer environment (optional)]

## Running the commands in this guide
[Running the commands in this guide]: #Running-the-commands-in-this-guide

We recommend building on the Intel/AMD 64-bit (`x86_64`) architecture.

__Linux and macOS__

Use your terminal of choice. The built-in Terminal application is fine.

*Linux on ARM should work but is not supported; same goes for macOS on Apple Silicon. Qt doesn't provide binaries for those architectures so you'll need to compile it yourself or install it from a third party (e.g. your Linux distribution).*

__Windows__

Use PowerShell or Git Bash in Windows 10. CMD (Command Prompt) will work for most commands but requires a slightly different syntax.

Please __do not__ use WSL (Windows Subsystem for Linux) or Windows versions prior to 10.

## Install a package manager
[Install a package manager]: #Install-a-package-manager

Having a package manager enables you to install software quickly via the command line.

__Linux__

Congratulations, you already have a package manager! Use the following command to find out what it is called:

```Bash
which apt yum dnf pacman emerge zypper | xargs -n1 basename
```

__macOS__

Please install __one__ of these package managers:

[Homebrew]: https://brew.sh/#install
[MacPorts]: https://www.macports.org/install.php

- [Homebrew] (`brew`) - __recommended for most users__
- [MacPorts] (`port`)

__Windows__

Please install __one__ of these package managers:

[Chocolatey]: https://chocolatey.org/install#individual
[Scoop]: https://scoop.sh/#installs-in-seconds

- [Chocolatey] (`choco`) - __recommended for most users__
- [Scoop] (`scoop`) - recommended for users who lack administrator privileges (but you'll need an admin to install it for you)

## Install CMake and Git
[Install CMake and Git]: #Install-CMake-and-Git

Use the command(s) corresponding to your package manager:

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

## Setup advanced developer environment (optional)
[Setup advanced developer environment (optional)]: #Setup-advanced-developer-environment-optional

__Linux__

Congratulations, you already have an advanced developer environment!

__macOS__

For licensing reasons, macOS only provides Bash version 3 by default. Use these commands to install the latest version:

```Bash
brew install bash
which bash | sudo tee -a /etc/shells # allow Bash to run as login shell
chsh -s "$(which bash)" # optional: use Bash as your default login shell
```

Shell scripts often require a recent version of Bash, such as version 4 or even version 5, in order to function properly.

__Windows__

Now that you have [installed Git][Install CMake and Git], you also have access to Git Bash. This is a full Bash shell plus a core set of familiar Unix tools (like `ls`, `find`, `grep` and `sed`) all compiled to work natively on Windows. You can access Git Bash from the Start Menu, and optionally use it for all subsequent commands instead of PowerShell or CMD.

[Windows Terminal]: https://github.com/Microsoft/Terminal#installing-and-running-windows-terminal
[MinTTY]: http://mintty.github.io/

Unfortunately, Git Bash comes with a terminal emulator called [MinTTY] which is pretty awful (almost as bad as Command Prompt!). Happily, the shiny new [Windows Terminal] can be configured to use Git Bash in addition to PowerShell and CMD. Simply install Windows Terminal from the Microsoft Store, then launch it and open its Settings (actually a JSON config file).

```JSONC
// Windows Terminal's settings.json
// Add this to the "profiles" section to enable Git Bash:
        {
            "guid": "{00000000-0000-0000-0000-000000000001}", // or make up your own GUID
            "name": "Bash",
            "commandline": "\"%UserProfile%\\scoop\\apps\\git\\current\\usr\\bin\\bash.exe\" -i -l",
            "icon": "%UserProfile%\\scoop\\apps\\git\\current\\usr\\share\\git\\git.ico",
            "startingDirectory": "%USERPROFILE%"
        }, // <-- Pay attention to commas in JSON files. They are needed between "}" and "{", but never before "}".
```

Modify the `commandline` and `icon` parameters as appropriate depending on where Git Bash is installed on your machine.

If you use Chocolatey, it is recommended that you install [gsudo](https://github.com/gerardog/gsudo#installation) to enable the `choco` command to be used from within non-Admin prompts for PowerShell, CMD, and Git Bash:

```PowerShell
# Once from an Admin prompt:
choco install gsudo

# In future, from non-Admin prompts:
sudo choco install [program]  # spawns UAC dialog to request permission
```

Scoop can be used from non-Admin prompts by default, but you might want to install gsudo anyway for use with other commands that require administrator privileges.

```PowerShell
scoop install gsudo
```