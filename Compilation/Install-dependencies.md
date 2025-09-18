## Summary

- __[Linux]__
    - [Debian-based distros]
    - [Fedora]
- __[macOS]__
- __[Windows]__
    1. [Dependencies archive]
    2. [MSVC build tools]
        1. [Download Visual Studio Installer]
        2. [Run Visual Studio Installer]
- __[Next step]__

You must have followed the required steps in [[Set up Developer Environment]], [[Install Qt and Qt Creator]] and [[Get MuseScore's source code]].

At this point you could proceed straight to [[Compile on the command line]]. If the build fails (which it will) then you can use the error messages to determine which dependencies you need to install. Simply paste the error message into your preferred search engine and see what comes up.

However, to save you time, we have listed the dependencies below. You can also check our [CI build scripts] for ideas.

[CI build scripts]: https://github.com/musescore/MuseScore/blob/master/build/ci

## Linux
[Linux]: #Linux

See [buildscripts/ci/linux/setup.sh] for clues.

[buildscripts/ci/linux/setup.sh]: https://github.com/musescore/MuseScore/blob/master/buildscripts/ci/linux/setup.sh

### Debian-based distros
[Debian-based distros]: #Debian-based-distros

Includes Debian, Ubuntu, and all their [derivatives](https://en.wikipedia.org/wiki/List_of_Linux_distributions#Debian-based) that use the `apt` package manager and DEB packaging format.

See [buildscripts/ci/linux/setup.sh] for the full list of dependencies required on minimal environments like Docker.

```Bash
dependencies=(
    # Alphabetical order please!
    g++
    libasound2-dev
    libfreetype6
    libfreetype6-dev
    libsndfile1-dev
    libssl-dev
    libportmidi-dev
    libpulse-dev
    portaudio19-dev
)

sudo apt install "${dependencies[@]}"
```
On some Ubuntu flavours, you may need to add `libgl1-mesa-dev` and `libxkbcommon-dev` for `build.cmake` to work properly. Also, qtcreator requires libxcb-cursor0

### Fedora
```Bash
sudo dnf install g++ \
    alsa-lib-devel \
    libsndfile-devel \
    freetype \
    freetype-devel \
    openssl-devel \
    portmidi-devel \
    pulseaudio-libs-devel \
    portaudio-devel \
    libxkbcommon-devel \
    mesa-libGL-devel
```

## macOS
[macOS]: #macOS

See [buildscripts/ci/macos/setup.sh] for clues.

[buildscripts/ci/macos/setup.sh]: https://github.com/musescore/MuseScore/blob/master/build/ci/macos/setup.sh

```Bash
brew install libsndfile pkg-config
```
(assuming you have [HomeBrew](https://brew.sh/#install) installed.)

## Windows
[Windows]: #Windows

See [buildscripts/ci/windows/setup.bat] for clues.

[buildscripts/ci/windows/setup.bat]: https://github.com/musescore/MuseScore/blob/master/buildscripts/ci/windows/setup.bat

### Dependencies archive
[Dependencies archive]: #Dependencies-archive

We provide 7-zip archives containing the MSVC and MinGW versions of various libraries.

Install 7-zip from the [website](https://www.7-zip.org/) or by using one of these commands:

```PowerShell
choco install 7zip # requires sudo or Administrator prompt
scoop install 7zip
```

Download one of these files as appropriate for your machine:

- [32-bit dependencies](https://s3.amazonaws.com/utils.musescore.org/musescore_dependencies_win32.7z)
- [64-bit dependencies](https://s3.amazonaws.com/utils.musescore.org/dependencies.7z)

Use 7-zip to extract the file into MuseScore's source code folder on your machine. You should end up with a new folder called "dependencies" inside the source code folder. Make sure the "dependencies" folder doesn't have another folder inside it called "dependencies"; it should only be one layer deep.

```PowerShell
MuseScore\dependencies               # Good!
MuseScore\dependencies\dependencies  # Bad!
```

### MSVC build tools
[MSVC build tools]: #MSVC-build-tools

Follow these steps if you selected MSVC as the [prebuilt component] when you installed Qt.

[prebuilt component]: https://github.com/musescore/MuseScore/wiki/Install-Qt-and-Qt-Creator#choosing-the-prebuilt-component

#### Download Visual Studio Installer
[Download Visual Studio Installer]: #Download-Visual-Studio-Installer

MSVC's build tools are installed via a program called __Visual Studio Installer__, which surprise, surprise, is also used to install Microsoft's IDE, Visual Studio. However, you don't actually need Visual Studio in order to compile MuseScore. In fact, we recommend using Qt Creator instead.

To get the build tools without Visual Studio:

1. Visit https://visualstudio.microsoft.com/downloads/
2. Scroll down to __All downloads__.
3. Expand __Tools for Visual Studio__.
4. Locate __Build Tools for Visual Studio 2022__ and click the __Download__ button next to it.

If you do want Visual Studio, you can use the link at the top of the [downloads page][Visual Studio Downloads] to get the free Community edition, but bear in mind that Visual Studio is a very large program (15GB+) so only download it if you actually plan to use it.

[Visual Studio Downloads]: https://visualstudio.microsoft.com/downloads/

#### Run Visual Studio Installer
[Run Visual Studio Installer]: #Run-Visual-Studio-Installer

When you run the installer (either for the first time, or later on to modify components) you will eventually get to the __Workloads__ tab.

Make sure the __Desktop development with C++__ option is selected. None of the other workloads are required for MuseScore.

Switch to the __Individual components__ tab and make sure the following components are selected:

- __Compilers, build tools, and runtimes__
    - MSVC v[version] - VS [year] - C++ x64/86 build tools *(latest year and version, see note below)*
- __SDKs, libraries, and frameworks__
    - Windows 10 or 11 SDK *(latest version)*

__Note:__ You must pick a VS [year] that is *the same as or newer than* the MSVC [year] of the [prebuilt component] that you installed with Qt. See [MSVC ABI-compatibility].

[MSVC ABI-compatibility]: https://learn.microsoft.com/en-us/cpp/porting/binary-compat-2015-2017#restrictions

Click __Next__ (or __Modify__) to complete the installation.

## Next step
[Next step]: #Next-step

[[Compile on the command line]]