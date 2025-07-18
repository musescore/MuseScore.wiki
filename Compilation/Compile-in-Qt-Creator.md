## Summary

1. [Prerequisites]
2. [Change default settings]
    1. [Build directory]
    2. [CMAKE_INSTALL_PREFIX]
3. [Open the project]
4. [Configure the project]
5. [Change project settings]
    1. [Build settings]
    2. [Run settings]
6. [Start debugging]
7. [Common issues]
    1. [macOS asks "MuseScore would like to access files in your Desktop folder" too often]

Qt Creator is a cross-platform IDE (integrated development environment) that comes with Qt and is specifically designed for building Qt software.

It's recommended that all developers use Qt Creator to compile MuseScore. The internal team uses Qt Creator, so you'll find it's better supported than other IDEs.

## Prerequisites
[Prerequisites]: #Prerequisites

You should have already completed the required steps in:

1. [[Set up developer environment]]
2. [Install Qt and Qt Creator](https://github.com/musescore/MuseScore/wiki/Install-Qt-and-Qt-Creator)
3. [Get MuseScore's source code](https://github.com/musescore/MuseScore/wiki/Get-MuseScore%27s-source-code)
4. [Install dependencies](https://github.com/musescore/MuseScore/wiki/Install-dependencies)

If you're a new developer, you should learn how to [[compile on the command line]] before you attempt to set up an IDE.

## Change default settings
[Change default settings]: #Change-default-settings

These changes are optional but recommended for a more convenient development experience with MuseScore and other software projects.

### Build directory
[Build directory]: #Build-directory

_By default, Qt Creator creates build directories outside of the source folder, which isn't very tidy. Instead, we'll ask it to create builds in a new subdirectory of the source folder called `builds`._

To change the default build directory in Qt Creator:

1. Go to __Edit > Preferences > Build & Run__.
2. Open the __Default Build Properties__ tab.
3. The __Default build directory__ will look something like `../build-%{JS: Util.asciify("%{Kit:FileSystemName}-%{BuildConfig:Name}")}`.
    - Remove `../` from the beginning and change `build-` to `builds/` to put new builds in a subdirectory of the source folder.
    - This will create build directories named like `builds/Desktop_Qt_6_9_0_MSVC2022_64bit-RelWithDebInfo/`.

> [!NOTE]
> The `builds` folder is mentioned in MuseScore's [`.gitignore`], which is necessary to prevent the files in this folder being tracked by Git and searched by [ripgrep].

> [!TIP]
> If you compile other software projects in Qt Creator, consider adding `/builds` to that project's `.gitignore` file, or your personal ignore file at `.git/info/exclude`.

[`.gitignore`]: https://github.com/musescore/MuseScore/blob/master/.gitignore
[ripgrep]: https://github.com/musescore/MuseScore/wiki/Find-your-way-around-the-code#ripgrep

### CMAKE_INSTALL_PREFIX
[CMAKE_INSTALL_PREFIX]: #CMAKE_INSTALL_PREFIX

_By default, CMake installs files to `/usr/local` on Linux and macOS, or `C:\Program Files` on Windows. However, installing to these locations requires root or Administrator privileges, which isn't safe for developmental code. Instead, we'll ask it to install files to a new subdirectory of the build folder called `install`._

To change the default value of `CMAKE_INSTALL_PREFIX` in Qt Creator:

1. Go to __Edit > Preferences > Kits__.
2. In the __Kits__ tab, select one of the kits you have installed.
    - These will appear under the "Auto-detected" heading with names like `Desktop Qt <version> <compiler>`. You may only have one.
3. At the bottom of the __Kits__ tab, locate __CMake Configuration__ and click __Change__.
    - This opens the __Edit CMake Configuration__ dialog for your chosen kit.
4. In this dialog, add a new definition line below the others:
    ```
    -DCMAKE_INSTALL_PREFIX:FILEPATH=%{buildDir}/install
    ```
    - When building a project, Qt Creator will replace `%{buildDir}` with the actual path to that project's build directory.
    - Using the example [above](#Build-directory), installed files would appear in `builds/Desktop_Qt_6_9_0_MSVC2022_64bit-RelWithDebInfo/install/`.

> [!NOTE]
> You'll need to repeat steps 2–4 for your other kits, if you have any, as well as for any future kits that you install via [Qt's Maintenance Tool].

[Qt's Maintenance Tool]: https://github.com/musescore/MuseScore/wiki/Install-Qt-and-Qt-Creator#Qt-Maintenance-Tool

> [!TIP]
> You can define more variables in the **Edit CMake Configuration** dialog, such as `-DMUSE_ENABLE_UNIT_TESTS:BOOL=OFF` to disable unit tests (see [below](#Build-settings) for ideas). Variables set in this dialog apply to all projects in Qt Creator, not just MuseScore, but most projects will ignore variables that they're not expecting, and the `MUSE` or `MUE` prefix helps to avoid conflicts. The advantage of defining variables here is that they won't disappear when you reconfigure CMake with initial parameters (e.g. if you delete your build folder to do a clean build, or you add another configuration).

## Open the project
[Open the project]: #Open-the-project

Inside Qt Creator's __Welcome__ screen or __File__ menu, use the option to *open an existing project*. (Don't use the option to create a new project.)

[CMakeLists.txt]: https://github.com/musescore/MuseScore/blob/master/CMakeLists.txt

Open the [CMakeLists.txt] file in the root of MuseScore's code directory.

## Configure the project
[Configure the project]: #Configure-the-project

You'll be asked to choose a build kit. You have one build kit for each version and compiler of Qt you have installed.

> Example kit: **Desktop Qt 6.9.0 MSVC2022 64bit**

Pick any build kit and enable at least one build configuration for it.

> Example configuration: **Release with Debug Information** (aka `RelWithDebInfo`). This is a good option for most developers.

<details><summary><strong>Learn about build configurations</strong></summary>

The available configurations are:

Configuration | Description
:---|:---
`Debug` | <p>Special symbols are included in the compiled executable to enable advanced debugging techniques (e.g. set breakpoints, pause the running application, step through code line-by-line, monitor the value of code variables, etc.). QML debugging is also enabled, which has security implications, but should be safe for development purposes as long as you're behind a firewall.</p><p>Failed `assert()` statements, including MuseScore's special `IF_ASSERT_FAILED()` macro, will deliberately crash the program, thereby forcing you to fix the faulty logic that led to the failed assertion.</p>
`Release` | <p>All debugging symbols are removed, and most compiler optimizations are enabled, to create a smaller executable that runs faster on end-users' machines. QML debugging is disabled for better performance and security.</p><p>Normal `assert()` statements are ignored and MuseScore's special `IF_ASSERT_FAILED()` macro won't crash if the assertion fails, but it will execute the safety code enclosed in the subsequent `{}` block.</p><p>_Tip:_ If you're compiling in `Release` mode, you should think carefully before adding any new `assert()` or `IF_ASSERT_FAILED()` statements. They won't crash for you, but they might crash for other developers.</p>
`Profile` | <p>A compromise between `Release` and `Debug` that is optimized but includes some symbols for C++ and QML debugging. `assert()` and `IF_ASSERT_FAILED()` behave like in a `Release` build, so take care when using these statements.</p><p>_Tip:_ Use this option if you find that MuseScore runs slowly when compiled in the `Debug` configuration, which can occur even on fast machines due to the large size and complexity of the codebase.</p>
`RelWithDebInfo` | <p>Similar to `Profile` except QML debugging is disabled, so only C++ debugging is possible.</p><p>_Tip:_ Use this option on Windows if you can't get the program to launch in the `Profile` configuration.</p>
`MinSizeRel` | A release build with further optimizations applied that may sacrifice some performance in return for a smaller executable size.

As a developer using an IDE, it only really makes sense for you to use **Debug**, **Profile**, or **RelWithDebInfo**. If in doubt, choose **RelWithDebInfo**.

</details>

Once you've made a selection, Qt Creator will perform the initial configuration. If it fails, check you have properly completed all [prerequisites].

## Change project settings
[Change project settings]: #Change-project-settings

Once the initial configuration is complete, switch to the __Projects__ screen. The __Build & Run__ section on the left should list available build kits.

Enabled kits look like this:

- 🖥️ __Desktop Qt [version] [compiler]__
    - 🔨 Build
    - ▶ Run

### Build settings
[Build settings]: #Build-settings

From the __Projects__ screen, click **Build** under your chosen kit. This takes you to the **Build Settings** page for that kit.

In the **CMake** section on the right, select the **Current Configuration** tab. You'll see a table of CMake variables listed as __Key__, __Value__ pairs.

We recommend editing the following variables:

Configuration&nbsp;variable | Recommended&nbsp;value
:---|:---
`CMAKE_INSTALL_PREFIX` | `%{buildDir}/install`. It should have this value already if you [changed the default setting][CMAKE_INSTALL_PREFIX] as recommended earlier.
`MUSE_ENABLE_UNIT_TESTS` | `OFF` on Windows (and macOS?) because the tests are broken there anyway. `ON` on Linux so you can [[run unit tests locally\|Fix the CI checks#Building-the-unit-tests-locally]]. Set to `OFF` for a faster initial build, but if the tests fail (or fail to compile) on GitHub Actions, it's a pain to debug them remotely.
`MUSE_COMPILE_USE_UNITY` | <p>Keep this `ON` or the build will likely fail simply because nobody compiles with it `OFF`, so it never gets tested.</p><p>[Unity builds] are faster for the initial build but can be slower for subsequent, incremental builds. Also, IDEs sometimes struggle to understand the code layout of unity builds, although this may be due to configuration problems (i.e. user error). In Qt Creator, if you open a file and see a yellow warning _"This file is not part of any project"_, it may be because of this.</p>

[unity builds]: https://en.wikipedia.org/wiki/Unity_build

Type a variable's __key__ (i.e. name) in the __Filter__ box to find it in the table, then double-click on its __value__ to edit it. If the variable you want isn't there, use the __Add__ button to create a new variable with the required name. The __Batch Edit__ option is also useful.

_Hint:_ Changes made here apply to the current configuration only, so you'll need to repeat these changes if you create a new configuration or re-configure the project with initial parameters.

### Run settings
[Run settings]: #Run-settings

_By default, Qt Creator compiles the project but doesn't install it, so the resulting program lacks external resources such as fonts, sounds, and score templates for the New Score dialog. If you want access to these things (recommended) then it's necessary to install the program._

From the __Projects__ screen, click **Run** under your chosen kit. This takes you to the **Run Settings** page for that kit.

In the **Deployment** section on the right:

1. Click **Add Deploy Step**.
2. Choose **CMake Install**.
    - If you don't see **CMake Install**, choose **CMake Build** and then make sure the **install** target is selected.

In the **Run** section:

1. Find **Run configuration** and click **Add...**.
2. Choose **Custom Executable** and click **Create**.
3. Click **Rename** and type "MuseScore Studio (installed)" as the new name.
4. Click **OK** and enter the following information:
    - __Executable:__
        - __Linux:__ `%{buildDir}/install/bin/mscore`
        - __macOS:__ `%{buildDir}/install/mscore.app/Contents/MacOS/mscore`
        - __Windows:__ `%{buildDir}/install/bin/MuseScore4.exe`
    - __Command line arguments:__
        - Leave blank or add any [valid arguments](https://handbook.musescore.org/appendix/command-line-usage). We recommend using `-F` for development so you always see the program in it's initial state. Remove this option if you are working on Preferences and want to test that your changes are persistent.
    - __Working directory:__
        - `%{sourceDir}`

In the **Environment** section:

1. Click the **Details** button to the right to see environment variables and their values.
2. For the **Base Environment**, choose **Build Environment**.
3. If MuseScore compiles but fails to run, try adding this in the empty box to the right of the variables:
    ```Shell
    PATH=+${QTDIR}/bin
    ```
    This appears to be necessary if you're building with Qt 6.9+ on Windows.

## Start debugging
[Start debugging]: #Start-debugging

To compile the program, click the large green arrow with the small bug symbol ▶️🪲 in the bottom left of the screen. Click the __Compile Output__ tab at the bottom of the screen to follow the progress of the build and check for errors if it fails.

If the code compiles successfully then MuseScore will launch automatically as soon as the build is complete. Click the __Application Output__ tab at the bottom of the screen to view MuseScore's command line output and debug messages.

## Common issues
[Common issues]: #common-issues

### macOS asks "MuseScore would like to access files in your Desktop folder" too often
[macOS asks "MuseScore would like to access files in your Desktop folder" too often]: #macos-asks-musescore-would-like-to-access-files-in-your-desktop-folder-too-often

Every time that you have compiled MuseScore, macOS should ask this one time (one time per folder: Desktop, Documents, Downloads). But on Apple Silicon Macs, the security is a bit more strict; this causes macOS to ask permission again and again, for every single operation MuseScore does with the file system. So, also when loading the list of recent files, macOS will ask it for each recent file again. This is annoying and not workable. The solution is to codesign the compiled MuseScore app. That means running the following command:
```
codesign --force --deep --sign - /path/to/install/directory/mscore.app
```
where `/path/to/install/directory` is the path specified in `CMAKE_INSTALL_PREFIX`.

In Qt Creator, this can be done too:

1. Go to Projects mode
2. Go to "Run"
3. Under Deployment, click "Add Deploy Step" and then "Custom Process Step"
4. Enter the following information:
    - Command: `codesign`
    - Arguments: `--force --deep --sign - /path/to/install/directory/mscore.app` where `/path/to/install/directory` is the path specified in `CMAKE_INSTALL_PREFIX`.
    - (Working directory does not matter.)

If the install directory is `/Users/casper/Desktop/MuseScore/MuseScore4_Qt6.install`, then the result should look like this:

<img width="1440" alt="Setting up the codesign step in Qt Creator" src="https://github.com/musescore/MuseScore/assets/48658420/434048ac-1b0d-4f1e-83bb-a6ac32c44eaa">
