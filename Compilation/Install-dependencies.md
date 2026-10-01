## Summary

- __[macOS]__
- __[Linux]__
    - [DEB]
    - [RPM]
- __[Windows]__
    1. [Dependencies archive]
    2. [MSVC build tools]

You must have completed all required steps in [[Set up Developer Environment]], [[Install Qt and Qt Creator]] and [[Get MuseScore's source code]].

At this point, you _could_ proceed straight to [[Compile on the command line]]. The build would fail due to missing dependencies, but the error messages should tell you what you need to install. Simply paste the error into your preferred search engine and see what comes up. It'll work eventually, but it requires a lot of effort!

To save time, we've listed the dependencies below. After installing them, if you still get errors compiling, our [CI build scripts] may provide clues about more dependencies, or steps that we forgot to mention elsewhere in this guide. (If so, feel free to add them yourself!)

[CI build scripts]: https://github.com/musescore/MuseScore/blob/main/buildscripts/ci


## macOS
[macOS]: #macOS

See [buildscripts/ci/macos/download_dependencies.sh] for more clues.

[buildscripts/ci/macos/download_dependencies.sh]: https://github.com/musescore/MuseScore/blob/main/buildscripts/ci/macos/download_dependencies.sh

```Bash
# Homebrew
brew install libsndfile pkg-config
```

> [!NOTE]
> Xcode's command line tools are also required. These should have been installed automatically when you installed Homebrew.
>
> Xcode itself is not required. In fact, we recommend that you [[compile in Qt Creator]] instead.

## Linux
[Linux]: #Linux

See [buildscripts/ci/linux/setup.sh] for more clues.

[buildscripts/ci/linux/setup.sh]: https://github.com/musescore/MuseScore/blob/main/buildscripts/ci/linux/setup.sh

### DEB
[DEB]: #deb

Commands for Debian, Ubuntu, and other [Linux distros that use the DEB packaging format](https://en.wikipedia.org/wiki/List_of_Linux_distributions#Debian-based).

```Bash
# MuseScore Studio
deb_packages=(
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

# build.cmake
deb_packages+=(
    libgl1-mesa-dev
    libxkbcommon-dev
)

# Qt Creator
deb_packages+=(
    libxcb-cursor0
)

sudo apt install "${deb_packages[@]}"
```

### RPM
[RPM]: #rpm

Commands for Fedora and other [Linux distros that use the RPM packaging format](https://en.wikipedia.org/wiki/List_of_Linux_distributions#RPM-based).

```Bash
rpm_packages=(
    # Alphabetical order please!
    alsa-lib-devel
    freetype
    freetype-devel
    g++
    libsndfile-devel
    libstdc++-static
    libxkbcommon-devel
    mesa-libGL-devel
    openssl-devel
    portaudio-devel
    portmidi-devel
    pulseaudio-libs-devel
)

# Use the command for your package manager:
sudo dnf install "${rpm_packages[@]}"
sudo yum install "${rpm_packages[@]}"
```

## Windows
[Windows]: #Windows

See [buildscripts/ci/windows/setup.bat] for more clues.

[buildscripts/ci/windows/setup.bat]: https://github.com/musescore/MuseScore/blob/main/buildscripts/ci/windows/setup.bat

### Dependencies archive
[Dependencies archive]: #Dependencies-archive

We provide 7-zip archives containing the MSVC and MinGW versions of various libraries.

Install 7-zip from [its website](https://www.7-zip.org/) or via one of these commands:

```PowerShell
choco install 7zip # requires sudo or Administrator prompt
scoop install 7zip
```

Now download the appropriate MuseScore dependencies for your machine:

- [32-bit dependencies](https://s3.amazonaws.com/utils.musescore.org/musescore_dependencies_win32.7z)
- [64-bit dependencies](https://s3.amazonaws.com/utils.musescore.org/dependencies.7z)

Once downloaded, _(Windows 11 only: hold Shift and)_ right-click on the file in File Explorer. Choose **7-zip > Extract**.

Put the extracted `dependencies` folder directly inside MuseScore's source code folder on your machine.

> [!IMPORTANT]
> Make sure there's not another `dependencies` folder inside the first one; it should only be one layer deep.
> ```PowerShell
> MuseScore\dependencies               # Good!
> MuseScore\dependencies\dependencies  # Bad!
> ```

### MSVC build tools
[MSVC build tools]: #MSVC-build-tools

Follow these steps if you selected MSVC as the [prebuilt component] when you installed Qt.

[prebuilt component]: https://github.com/musescore/MuseScore/wiki/Install-Qt-and-Qt-Creator#choosing-the-prebuilt-component

> [!NOTE]
> MSVC's build tools are installed via a program called __Visual Studio Installer__, which (surprise, surprise!) is also used to install Microsoft's IDE, Visual Studio. However, _you **don't** need Visual Studio to compile MuseScore_. In fact, we recommend that you [[compile in Qt Creator]] instead.

#### Download Visual Studio Installer
[Download Visual Studio Installer]: #Download-Visual-Studio-Installer

To get the build tools _without_ Visual Studio:

1. Visit https://visualstudio.microsoft.com/downloads/
2. Scroll to __All downloads__ near the bottom of the page.
3. Expand __Tools for Visual Studio__.
4. Download __Build Tools for Visual Studio 2022__.

If you _do_ want Visual Studio, you can use the link at the top of the [downloads page][Visual Studio Downloads] to get the free Community edition, but bear in mind that Visual Studio is a very large program (15GB+) so don't download it unless you're actually going to use it. It's not needed to compile MuseScore.

[Visual Studio Downloads]: https://visualstudio.microsoft.com/downloads/

#### Run Visual Studio Installer
[Run Visual Studio Installer]: #Run-Visual-Studio-Installer

When you run the installer (either for the first time, or later to modify components) you'll eventually reach the __Workloads__ tab.

Make sure the __Desktop development with C++__ option is selected. None of the other workloads are required for MuseScore.

Switch to the __Individual components__ tab and make sure the following components are selected:

- __Compilers, build tools, and runtimes__
    - MSVC v[version] - VS [year] - C++ x64/86 build tools *(**Important!** See below to get the right year)*
- __SDKs, libraries, and frameworks__
    - Windows 10 or 11 SDK *(pick the latest version available)*

> [!IMPORTANT]
> You should pick the VS year that matches the MSVC year of the [prebuilt component] you installed with Qt. You can pick a _newer_ VS year, but you might see warnings about it in Qt Creator. You **cannot** pick an older VS year. See [MSVC ABI-compatibility].

[MSVC ABI-compatibility]: https://learn.microsoft.com/en-us/cpp/porting/binary-compat-2015-2017#restrictions

Click __Next__ (or __Modify__) to complete the installation.

---

Previous | Current | Next
:---|:---:|---:
[[Get MuseScore's source code]] | [Top of page](#) | [[Compile on the command line]]
