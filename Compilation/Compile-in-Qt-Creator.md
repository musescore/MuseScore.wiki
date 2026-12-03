## Summary

1. [Prerequisites]
2. [Change default settings]
    1. [Build folder]
    2. [Install folder]
3. [Open the project]
    1. [Configure the project]
    2. [View the source tree]
5. [Change project settings]
    1. [Build settings]
    2. [Deploy settings]
    3. [Run settings]
6. [Start debugging]
    1. [Compile]
    2. [Debug]
7. [Common issues]
    1. [Qt Creator crashes when you try to launch MuseScore]
    2. [macOS asks "MuseScore would like to access files in your Desktop folder" too often]

Qt Creator is a cross-platform IDE (integrated development environment) that comes with Qt and is specifically designed for building Qt software.

We recommend that all developers use Qt Creator to compile MuseScore. Our internal team uses Qt Creator, so you'll find it's better supported than other IDEs.

> [!NOTE]
> In this guide, we refer to Qt Creator's [modes] as _screens_. These are **🏠 Welcome**, **☰ Edit**, **🖋️ Design**, **🪲 Debug**, and **🔧 Projects**. Qt's own documentation sometimes refers to the **🖋️ Design** screen as [Qt Widgets Designer], or simply "Qt Designer".

[modes]: https://doc.qt.io/qtcreator/creator-how-to-switch-between-modes.html
[Qt Widgets Designer]: https://doc.qt.io/qt-6/qtdesigner-manual.html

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

These changes will affect all software projects you build in Qt Creator, not just MuseScore.

### Build folder
[Build folder]: #Build-folder

<details>
<summary><strong>Why change this?</strong></summary>

By default, Qt Creator creates build folders outside the source folder, which isn't very tidy. Instead, we'll ask it to create builds inside the source folder, under a new subdirectory called `builds`. We'll also reduce the length of the folder name on Windows to avoid encountering the [`MAX_PATH`] limit.

</details>

To change the default build directory in Qt Creator:

[`MAX_PATH`]: https://learn.microsoft.com/en-us/windows/win32/fileio/maximum-file-path-limitation

1. Go to __Preferences > 🔨Build & Run__.
2. Open the __Default Build Properties__ tab.
3. Go to the __Default build directory__ field.
4. The field contains a value like:
    ```
    ../build-%{JS:Util.asciify("%{Kit:FileSystemName}-%{BuildConfig:Name}")}
    ```
    On Windows, replace it with this to avoid exceeding the 260 character [`MAX_PATH`] limit during compilation:
    ```
    builds/%{JS:Util.asciify("Qt%{Qt:Version}-%{BuildConfig:Name}")}
    ```
    On other platforms, replace it with:
    ```
    builds/%{JS:Util.asciify("%{Kit:FileSystemName}-%{BuildConfig:Name}")}
    ```
    The important changes are:
    1. Remove `../` from the beginning.
    2. Change `build-` to `builds/` (i.e. replace the first `-` with `s/`).

This creates build directories like `builds/Qt_6_10_1_for_macOS-Debug/` to hold all compiled or CMake-generated files.

> [!TIP]
> If you compile other projects in Qt Creator, consider adding `/builds` to their [`.gitignore`] or your personal ignore file at `.git/info/exclude`. This will stop the files inside being tracked by Git or searched by [ripgrep].

[`.gitignore`]: https://github.com/musescore/MuseScore/blob/main/.gitignore
[ripgrep]: https://github.com/musescore/MuseScore/wiki/Find-your-way-around-the-code#ripgrep

### Install folder
[Install folder]: #Install-folder

<details>
<summary><strong>Why change this?</strong></summary>

During deployment, CMake [installs][`install()`] project files to [`CMAKE_INSTALL_PREFIX`], which defaults to `/usr/local` on Linux and macOS, or `C:/Program Files/${PROJECT_NAME}` on Windows. However, installing to these locations requires running our CMake scripts with root or Administrator privileges, which isn't safe for developmental code. Also, the installed files will be owned by the root/Admin user, which makes them difficult to remove. Finally, installing all builds to the same central location can clobber other installations, cause conflicts, and leave behind orphaned files. We can avoid all of these problems by installing into the build folder, under a new subdirectory called `install`. This makes it easy for you to remove all traces of a build from your machine: simply delete the build folder.

[`install()`]: https://cmake.org/cmake/help/latest/command/install.html
[`CMAKE_INSTALL_PREFIX`]: https://cmake.org/cmake/help/latest/variable/CMAKE_INSTALL_PREFIX.html

</details>

To change the default installation directory in Qt Creator:

1. Go to __Preferences > Kits__.
2. In the __Kits__ tab, select one of the available desktop kits.
    - These usually appear under the "Auto-detected" heading. You may only have one.
    - It will look like `🖥️ Desktop Qt <version> <compiler>` or `🖥️ Qt <version> for macOS`.
3. At the bottom of the __Kits__ tab, locate __CMake Configuration__ and click __Change__.
    - This opens the __Edit CMake Configuration__ dialog for your chosen kit.
4. In this dialog, add a new definition line below the others:
    ```Bash
    -DCMAKE_INSTALL_PREFIX:FILEPATH=%{buildDir}/install
    ```
    Before it passes this definition to CMake, Qt Creator automatically expands the `%{buildDir}` parameter into the actual build folder path, which makes CMake install to folders like `builds/Qt_6_10_1_for_macOS-Debug/install/`.
5. Optionally add more lines for other CMake variables you want to define in this dialog:
    ```Bash
    -DMUSE_ENABLE_UNIT_TESTS:BOOL=OFF # Linux & macOS: Keep this ON. Tests are only broken on Windows.
    -DMUSE_MODULE_MUSESAMPLER:BOOL=OFF # Debugging RelWithDebInfo builds isn't possible with this ON.
    -DMUE_BUILD_MACOS_INTEGRATION:BOOL=OFF # If you get errors about the Swift compiler on macOS.
    ```
    Variables defined here are preserved even if you delete your build directory and start again. Technically, these variables are defined for all projects, not just MuseScore, but the `MUSE` prefix is there to prevent conflicts.
5. Repeat steps 2–5 for your other kits, if you have any.
    - If you install another kit in the future, either manually or via [Qt's Maintenance Tool], you'll need to repeat these steps for that kit as well.

[Qt's Maintenance Tool]: https://github.com/musescore/MuseScore/wiki/Install-Qt-and-Qt-Creator#Qt-Maintenance-Tool

> [!NOTE]
> If you've already [configured a project][Configure the project] in Qt Creator, you'll probably need to edit some of the project's CMake variables to make them match the new values you just specified in the kit.
>
> <details><summary><strong>How to do this</strong></summary>
>
> In the project's [Build Settings]:
>
> 1. Go to the **Initial Configuration** subtab.
> 2. Filter for CMake variables you just changed in the kit, such as `CMAKE_INSTALL_PREFIX`.
> 3. Check the values of those variables.
>     * If all values are correct, click **Re-configure with Initial Parameters**.
>     * If some values are incorrect, one option is to manually **Edit** them to the correct values, then click **Re-configure with Initial Parameters**.
>     * Alternatively, you can **Unset** the incorrect values, then click **Re-configure with Initial Parameters**. This may leave those variables missing or incorrect on the **Current Configuration** subtab, which is not what you want. If so, return to the **Initial Configuration** subtab and click **Batch edit**. Delete the contents of the resulting dialog, then click **Re-configure with Initial Parameters** a second time.
> 3. Switch to the **Current Configuration** subtab.
> 4. Make sure all values are correct here, and parameters like `${buildDir}` have been properly expanded.
>
> </details>

## Open the project
[Open the project]: #Open-the-project

Inside Qt Creator's **🏠 Welcome** screen or **File** menu, use the option to *open an existing project*. (Don't use the option to create a new project.)

[CMakeLists.txt]: https://github.com/musescore/MuseScore/blob/main/CMakeLists.txt

Open the [CMakeLists.txt] file in the root of MuseScore's code directory.

### Configure the project
[Configure the project]: #Configure-the-project

You'll be asked to choose a **build kit**, which means the [Qt prebuilt component] you installed earlier. It looks like:

[Qt prebuilt component]: https://github.com/musescore/MuseScore/wiki/Install-Qt-and-Qt-Creator#choosing-the-prebuilt-component

* **macOS:** `🖥️ Qt <version> for macOS`
* **Windows & Linux:** `🖥️ Desktop Qt <version> <compiler>`

Select a kit and enable at least one **configuration type** for it, such as:

* **Release with Debug Information** (aka `RelWithDebInfo`). _This is the best option for most developers!_
* **Debug**. _This is the best option on very powerful machines, such as Apple Silicon Macs._

<details>
<summary><strong>About configuration types</strong></summary>

The available [configuration types][`CMAKE_CONFIGURATION_TYPES`] (aka [build types][`CMAKE_BUILD_TYPE`]) are:

[`CMAKE_CONFIGURATION_TYPES`]: https://cmake.org/cmake/help/latest/variable/CMAKE_CONFIGURATION_TYPES.html
[`CMAKE_BUILD_TYPE`]: https://cmake.org/cmake/help/latest/variable/CMAKE_BUILD_TYPE.html

Type | Description
:---|:---
`Debug` | <p>Special symbols are included in the compiled executable to enable advanced debugging techniques (e.g. to set breakpoints, pause the running application, step through code line-by-line, monitor the value of code variables, etc.).</p><p>Most compiler optimizations are disabled in `Debug` builds to ensure that control flow in the compiled machine code corresponds very closely to what you wrote in the C++ code. However, this makes the program run more slowly, and a complex app like MuseScore might become unresponsive except on very powerful machines.</p><p>`Debug` is the only configuration type for which the `NDEBUG` preprocessor macro is NOT defined. As a result, `Debug` builds behave differently to other build types when code is made conditional via `#ifdef NDEBUG`, `#ifndef NDEBUG`, `#if defined(NDEBUG)`, or similar. A key example of this is the `assert()` statement, and Muse's special `IF_ASSERT_FAILED()` macro, which _intentionally crash `Debug` builds if the assertion fails_. This is good for development purposes because it forces you to fix the faulty logic that led to the failed assertion.</p><p>In Qt Creator, QML debugging is enabled by default in `Debug` builds, which has security implications, but should be safe for development purposes as long as you're behind a firewall. You can disable QML debugging manually if you prefer. C++ debugging is not affected.</p>
`Release` | <p>All debugging symbols are removed and most compiler optimizations are enabled, which creates a smaller executable that runs faster on end-users' machines. Control flow in the machine code may differ significantly from the C++ code (e.g. more functions may be inlined, and more loops unwound), but the end result should be the same, albeit faster.</p><p>The `NDEBUG` macro _is_ defined in `Release` builds, so there are no artificial crashes. Instead, failed `assert()` statements are simply ignored, and Muse's special `IF_ASSERT_FAILED()` macro just prints a warning on the console and executes the safety code enclosed in the subsequent `{}` brace block. Other kinds of crash are still possible, of course.</p><p>_Tip:_ If you're compiling in `Release` mode, think carefully before you add any new `assert()` or `IF_ASSERT_FAILED()` statements. They won't crash for you, but they might crash for other developers. Filter the app's console output for `ASSERT FAILED` messages to make sure you haven't missed any.</p><p>In Qt Creator, QML debugging is disabled by default in `Release` builds for better performance and security. You can enable it manually, but MuseScore might crash on launch when this option is enabled outside of a `Debug` build, so it's best avoided.</p>
`RelWithDebInfo` | <p>A compromise between `Release` and `Debug`. Most `Release` optimizations are enabled, and most `Debug` symbols for C++ debugging are included. This facilitates most C++ debugging techniques without unduly sacrificing performance. However, the executable size may still be quite large due to the inclusion of those debug symbols.</p><p>The `NDEBUG` macro _is_ defined in `RelWithDebInfo` builds, so these builds behave more like `Release` than `Debug`, and the same warning about adding new assertions applies.</p><p>By default, QML debugging is disabled so only C++ debugging is possible. Again, you can enable QML debugging manually, but MuseScore may crash on launch because this is not a `Debug` build.</p><p>_Tip:_ Use `RelWithDebInfo` if you find that MuseScore runs slowly when compiled in the `Debug` configuration, which can occur even on fast machines due to the large size and complexity of the codebase.</p><p>_Note:_ Apps with built-in crash reporters are often compiled as `RelWithDebInfo` to provide meaningful stack traces.<p/>
`Profile` | <p>A special configuration that's unique to Qt Creator. It's like `RelWithDebInfo` except QML debugging is enabled by default. Unfortunately, MuseScore doesn't appear to launch when this option is used, possibly because the security risks of QML debugging are considered too great outside of `Debug` builds.</p>
`MinSizeRel` | A release build with further optimizations applied that may sacrifice some performance in return for a smaller executable size.

Since you're a developer using an IDE, it only really makes sense for you to use **Debug**, **Profile**, or **RelWithDebInfo**. If in doubt, choose **RelWithDebInfo**.

</details>

Once you've made a selection, Qt Creator will perform the initial configuration via CMake. You can follow its progress in the **General Messages** tab at the bottom of the **☰ Edit** screen. The initial CMake run takes about 30 seconds to complete.

<details>
<summary><strong>About the initial CMake run</strong></summary>

The initial CMake run is necessary for Qt Creator to understand the project structure in terms of CMake [targets] (i.e. MuseScore's modules and third-party dependencies), and to show a list of available CMake variables on the [Build Settings] page. You can't do much in Qt Creator until this run is complete. Once it's complete you can edit CMake variables on the [Build Settings] page, which requires running CMake again via the button on that page.

[targets]: https://cmake.org/cmake/help/book/mastering-cmake/chapter/Key%20Concepts.html#targets

</details>

<details>
<summary><strong>What to do if CMake fails on the initial or subsequent runs</strong></summary>

If configuration fails, scroll up to find the very first error in the **General Messages** log. Ignore all subsequent errors because they may just be symptoms of the first error. Fix the first error, then redo the configuration and see if the other errors remain.

If you've edited any CMake files then the failure was probably caused by a problem in those files. Problems in C++ files will not cause errors at this stage.

If you haven't edited any CMake files then a failure here probably means you need to install another dependency or change one of the CMake configuration variables. Instructions change from time to time, so go back and make sure you've properly completed all [Prerequisites].

If all else fails, make a note of any CMake variables and values that you have manually edited in [Build Settings] (if you had gotten that far in this guide) under the **Initial Configuration** or **Current Configuration** subtabs, then scroll to the top of the **Build Settings** page and copy the current configuration's build directory path. Use your file manager or Terminal to delete that build directory:

```Bash
# Example command to run in MuseScore's source directory:
rm -rf builds/Qt_6_10_1_for_macOS-Debug  # Or whatever your build directory is called.
```

Now go to the **Initial Configuration** subtab in Qt Creator. If you had made edits there previously, redo those edits now. Either way, click **Re-configure with Initial Parameters**. Finally, switch to the **Current Configuration** subtab and redo any edits you had made there too (not that there should be any).

If the **General Messages** log indicates that these attempts at configuration also failed, see [Development support].

[Development support]: https://github.com/musescore/MuseScore/wiki/Contact#Development-support

</details>

> [!NOTE]
> As soon as CMake has finished running, Qt Creator begins analysing the C++ code to build its internal [Clang Code Model]. While this is happening, you'll see a progress bar in the bottom right of the screen counting the number of files it has analysed so far. This can take a _long time_ to complete, but it's done in the background so you can carry on using the program in the meantime, and even try to compile. When it's finished analysing, it unlocks [essential IDE features] that you will need to make use of in order to make any serious contribution.

[Clang Code Model]: https://doc.qt.io/qtcreator/creator-clang-codemodel.html
[essential IDE features]: https://github.com/musescore/MuseScore/wiki/Find-your-way-around-the-code#qt-creator

### View the source tree
[View the source tree]: #View-the-source-tree

On the **☰ Edit** screen in Qt Creator, go to the _tree of files and folders_ in the left sidebar.

Immediately above the tree should be a dropdown ↕️ containing view options like:

* **Projects** _(default)_
* **Open Documents**
* **Bookmarks**
* **File System** _(recommended)_
* ...

Switch to the **File System** view. This reveals a second dropdown ↕️, which you should change to say **MuseScore** (i.e. the project name). Now the tree should show all the files and folders in MuseScore's source directory.

<details>
<summary><strong>What's wrong with the Projects view?</strong></summary>

In the **Projects** view, the tree only shows folders that contain a `CMakeLists.txt`, such as `share`, `src`, and `vtest`. Within those folders, many files are also missing, and many of the "subfolders" aren't really folders, but [targets] defined in MuseScore's CMake files, or groupings like "Headers" and "Sources" that Qt Creator has decided to lump together. The tree is confusing in this view, so we recommend using the **File System** view instead as that matches what you see in Git and on GitHub.

</details>

> [!TIP]
> Select a file in the tree and its contents should appear in the _editor_ on the right. See [[Find your way around the code]].

> [!WARNING]
> Don't make any changes to the code yet! Wait until after you've successfully compiled and run the program, otherwise you won't know whether any errors are ours or yours.

## Change project settings
[Change project settings]: #Change-project-settings

After the initial configuration is complete, switch to the **🔧 Projects** screen. (This is different to the **Projects** _view_ mentioned above, which was on the **☰ Edit** screen.)

### Build settings
[Build settings]: #Build-settings

On the **🔧 Projects** screen, select your kit in the left sidebar and go to:

- **Qt Creator v18+:** The **Build Settings** tab.
- **Older versions:** The **🔨 Build** page.

Here you should see options to set the current project's:

* CMake variables
* Build steps
* Environment variables

If you followed our earlier recommendation to [change the default installation folder][Install folder] then you don't need to do anything here. For now, continue straight to [Deploy Settings]. You can return to this section later if you need to.

<details>
<summary><strong>CMake variables you might want to change</strong></summary>

CMake&nbsp;variable | Recommended&nbsp;value
:---|:---
`CMAKE_INSTALL_PREFIX` | `%{buildDir}/install`. It should have this value already if you changed the default as [recommended earlier][Build folder].
`MUSE_ENABLE_UNIT_TESTS` | `OFF` on Windows because the tests are broken there anyway. `ON` on Linux and macOS so you can [[run unit tests locally\|Fix the CI checks#Building-the-unit-tests-locally]]. Set to `OFF` for a faster initial build, but if the tests fail (or fail to compile) on GitHub Actions, it's hard to debug them remotely.
`MUSE_MODULE_MUSESAMPLER` | `OFF` unless you need to test with MuseSounds specifically. If so, keep this `ON` and read the ⚠️ warning in the [Debug] section.
`MUSE_COMPILE_USE_UNITY` | Keep this `ON` or the build will likely fail simply because nobody compiles with it `OFF`, so it rarely gets tested. <details><summary><strong>About unity builds</strong></summary>[Unity builds] are faster for the initial build but can be slower for subsequent, incremental builds. Also, IDEs sometimes struggle to understand the code layout of unity builds, although this may be due to configuration problems (i.e. user error). In Qt Creator, if you open a file and see a yellow warning _"This file is not part of any project"_, it may be because of this.</details>
`MUE_BUILD_MACOS_INTEGRATION` | `OFF` if you're on macOS and you get [errors about the Swift compiler](https://github.com/musescore/MuseScore/pull/29452#issuecomment-3981099496). The purpose of integration is to build a QuickLook plugin that displays a score preview when you press <kbd>Space</kbd> on a score file in the Finder. It's not used outside the Finder, hence this option has no impact on the behavior of MuseScore.

[unity builds]: https://en.wikipedia.org/wiki/Unity_build

If necessary, use the __Filter__ box above the table to find the variable you need, then double-click on its value to edit it.

You can only use placeholders like `%{buildDir}` on the **Initial Configuration** subtab. If you hover over a value, a tooltip appears telling you what the parameter expands to. Or you can switch to the **Current Configuration** subtab to see the expanded value.

</details>

> [!WARNING]
> Changes made under the **Initial Configuration** or **Current Configuration** subtabs will be lost the next time you delete your build directory. For this reason, it's best to define all CMake variables at the kit level where possible, as recommended for [`CMAKE_INSTALL_PREFIX`][Build folder]. Notice the **Kit Configuration** button above the subtabs that avoids having to go through **Preferences > Kits**.
>
> You should only edit CMake variables at the project configuration level if you have multiple projects/configurations that need to use different values for the same variable. Changes made on the **Current Configuration** subtab will be lost the next time you press **Re-configure with Initial Parameters**, so it's better to use the **Initial Configuration** subtab for this purpose.

### Deploy settings
[Deploy settings]: #Deploy-settings

<details>
<summary><strong>Why is deployment necessary?</strong></summary>

By default, Qt Creator compiles the project but doesn't install it, so the resulting program lacks external resources. You'll notice the following problems if you try to run MuseScore in this state:

- No templates in the **New Score** dialog's **Create from template** tab.
- No braille in the **Braille** panel.
- More crashes and failed assertions.

To avoid these problems, it's necessary to install the program.

</details>

On the **🔧 Projects** screen, select your kit in the left sidebar and go to:

- **Qt Creator v18+:** The **Deploy Settings** tab.
- **Older versions:** The **▶ Run** page, **Deployment** section.

Here:

1. Click **Add Deploy Step**.
2. Choose **CMake Install**.
    - If you don't see **CMake Install**, choose **CMake Build** and make sure the **install** target is selected.

### Run settings
[Run settings]: #Run-settings

On the **🔧 Projects** screen, select your kit in the left sidebar and go to:

- **Qt Creator v18+:** The **Run Settings** tab.
- **Older versions:** The **▶ Run** page, **Run** section.

Here you should find a dropdown labelled **Active run configuration** (or just **Run configuration**). This dropdown contains the names of executable targets declared in our CMake files, such as the main `MuseScoreStudio` target. Each target gets its own run configuration in Qt Creator.

> [!NOTE]
> You might see 20+ targets in the dropdown with names like `braille_tests`, `engraving_tests`, `iex_musicxml_tests`, etc. These appear if the CMake variable `MUSE_ENABLE_UNIT_TESTS` is set to `ON` in [Build settings]. Sadly, the tests only work on Linux and macOS, so Windows users should turn that option `OFF` for a faster build.

> [!TIP]
> If you're on Linux or macOS, select one of the tests in the dropdown to make it the active run configuration. Now when you [start debugging], everything will compile as normal, but afterwards _that test will run instead of MuseScore_. This is useful if you've [[submitted a PR|Submit a pull request]] and you're trying to [[fix the CI checks]]. Running the failed test locally is _much_ faster than waiting for the entire project to recompile on GitHub Actions.
>
> <details><summary><strong>Debugging a test</strong></summary>
>
> When you run a test in Qt Creator, you can view its results on the **Application Output** tab at the bottom of the [**🪲 Debug** screen][Debug]. If the project was [configured][Configure the project] as `Debug` or `RelWithDebInfo` then you can even add breakpoints to pause the test during execution, inspect the live values of C++ variables, and step through the tested code line-by-line.
>
> </details>
>
> <details><summary><strong>Running all the tests in one go</strong></summary>
>
> It's best to run all the tests locally first, and fix any that fail _before_ you create a PR. This way the online CI checks should always pass first time. To make it easier, you can create a new run configuration that executes all the tests at once via [CTest].
>
> [CTest]: https://cmake.org/cmake/help/book/mastering-cmake/chapter/Testing%20With%20CMake%20and%20CTest.html#how-does-cmake-facilitate-testing
>
> Next to the **run configuration** dropdown:
>
> 1. Click **Add...**, choose **Custom Executable**, then click **Create**.
> 2. Click **Rename**, enter `CTest` as the new name, then click **OK**.
> 3. Enter the following in the fields below:
>     - __Executable:__
>         - `%{CMake:Executable:Path}/ctest`
>     - __Command line arguments:__
>         - `-j ${CPUS} #` where `${CPUS}` is the number of logical processor cores on your machine (e.g. `-j 16 #`).
>         - You can add other arguments here (see [`ctest --help`] for ideas) but the final argument must be the hash symbol (`#`) to comment out (i.e. force the shell to ignore) some extra arguments that Qt Creator appends internally, such as `-qmljsdebugger=...`, which won't work with CTest.
>     - __Working directory:__
>         - `%{buildDir}` because that's where the tests are compiled to.
>
> [`ctest --help`]: https://cmake.org/cmake/help/latest/manual/ctest.1.html#synopsis
>
> Futher down, under **Debugger settings**:
>
> * __C++ debugger:__ _Disabled_ otherwise CTest will crash. (Keep this _Enabled_ for individual test configurations.)
> * __QML debugger:__ _Enabled_ or _Automatic_. (Ideally _Disabled_ but Qt Creator forces you to enable at least one debugger.)
> * __Python debugger:__ _Disabled_ or _Automatic_. (Not _Enabled_ because `ctest` is an executable, not a Python script.)
>
> The `ctest` executable lacks debug symbols, so you can't use breakpoints or step through code line-by-line in this configuration, but you can still run it and view the results in the **Application Output** tab on the [**🪲 Debug** screen][Debug]. Once you've seen which tests fail, you can switch to their individual run configurations to debug them properly. Fixing one test might break others, so be sure to run the full CTest configuration again before you push any changes to GitHub.
> 
> </details>

The `MuseScoreStudio` run configuration launches the app itself, but not in its [deployed state][Deploy settings], hence we must create a new run configuration to do that.

Next to the **run configuration** dropdown:

1. Click **Add...**, choose **Custom Executable**, then click **Create**.
2. Click **Rename**, enter `MuseScore Studio (installed)` as the new name, then click **OK**.
3. Enter the following in the fields below:
    - __Executable:__
        - __Linux:__ `%{buildDir}/install/bin/mscore`
        - __macOS:__ `%{buildDir}/install/mscore.app/Contents/MacOS/mscore`
        - __Windows:__ `%{buildDir}/install/bin/MuseScoreStudio5.exe` (or `MuseScore4.exe`, `MuseScore3.exe`, etc.)
    - __Command line arguments:__
        - Leave blank or add any [valid arguments](https://handbook.musescore.org/appendix/command-line-usage).
        - We recommend using `-F` for development so you always see the program in its initial state. Remove this option if you're working on Preferences and want to check that your changes are persistent.
    - __Working directory:__
        - `%{sourceDir}` or any valid path.

Also, if you're building with Qt 6.9+ on Windows, MuseScore won't launch unless you:

1. Scroll down to **Environment** and expand its **Details**.
2. For the **Base Environment**, choose **Build Environment**.
3. Add this in the empty box to the right of the variables:
    ```Shell
    PATH=+${QTDIR}/bin
    ```

## Start debugging
[Start debugging]: #Start-debugging

### Compile
[Compile]: #Compile

To compile the program, click the **▶️🪲 Start debugging** button (large green arrow with the small bug symbol) in the bottom left of the screen. While it's compiling, on the **☰ Edit** screen, click the **Compile Output** tab at the bottom to follow the build's progress.

<details>
<summary><strong>About compilation times</strong></summary>

The initial build takes around 10 minutes to complete, but it could be significantly faster or slower depending on your machine. Subsequent, incremental builds are much faster, because it only needs to compile the files that changed, plus any files that `#include` those files. 

MuseScore's modular structure helps to speed up incremental builds by keeping the number of `#includes` to a minimum, and ensuring that most code changes are confined to each module's internal files, which are not `#included` in other modules.

</details>

<details>
<summary><strong>What to do if the build fails</strong></summary>

If the build fails, scroll up to find the very first error in the **Compile Output** log. Ignore all subsequent errors because they may just be symptoms of the first error. Fix the first error, then try compiling again and see if the other errors remain.

If you've edited C++ or CMake files then the failure was probably caused by an error in those files. If you haven't edited any files then a failure here probably means you need to install another dependency or change a configuration variable. Instructions change from time to time, so go back and make sure you've properly completed all [Prerequisites].

If all else fails, make a note of any CMake variables and values that you have manually edited in [Build Settings] under the **Initial Configuration** or **Current Configuration** subtabs, then scroll to the top of the **Build Settings** page and copy the current configuration's build directory path. Use your file manager or Terminal to delete that build directory:

```Bash
# Example command to run in MuseScore's source directory:
rm -rf builds/Qt_6_10_1_for_macOS-Debug  # Or whatever your build directory is called.
```

Now go to the **Initial Configuration** subtab in Qt Creator. If you had made edits there previously, redo those edits now. Either way, click **Re-configure with Initial Parameters**. Finally, switch to the **Current Configuration** subtab and redo any edits you had made there too (not that there should be any).

Try compiling again. If it still fails, see [Development support].

</details>

### Debug
[Debug]: #Debug

If the build finishes successfully then MuseScore (or whichever executable you specified in [Run settings]) will automatically run. If it has a GUI, that should appear now, otherwise you'll be taken to the **🪲 Debug** screen in Qt Creator where you can follow command line output in the **Application Output** tab.

> [!TIP]
> Now you've done a successful build, you can launch MuseScore more quickly in the future via Qt Creator's **Debug (menu) > Start Debugging > Start Debugging Without Deployment**. This runs the program immediately without checking if it should be recompiled. Obviously, if you've edited the code you'll need to [compile] again to see the effects of those changes.

> [!WARNING]
> Debugging is **not possible** while the MuseSampler library is loaded in MuseScore, and you might have trouble getting MuseScore to quit cleanly.
>
> <details><summary><strong>About MuseSampler and debugging</strong></summary>
>
> MuseSampler is a shared library that's loaded dynamically by MuseScore to enable MuseSounds. It's installed in the background by MuseHub when you install at least one MuseSound. It's not provided with any debugging symbols.
>
> You can check whether the library is loaded via MuseScore's **Diagnostics menu** (or **Help > Diagnostics** in stable releases, which aren't debuggable anyway) **> MuseSampler > Check MuseSampler**. If you don't see this option, or if it says MuseSampler wasn't detected, then you're OK to continue debugging.
>
> If MuseSampler _is_ detected, you need to:
>
> 1. Quit MuseScore and MuseHub.
>     * If MuseScore won't quit the normal way, use the **🟥 Stop** button in Qt Creator, possibly followed by **Debug (menu) > Abort Debugging**.
> 2. Delete or rename the MuseSampler library file (see commands below).
> 3. Relaunch MuseScore in Qt Creator.
>
> **Note:** Next time you open MuseHub, it will silently download MuseSampler again if it's not found at the normal location.
>
> ```Bash
> # Linux
> cd "${HOME}/.local/share/MuseSampler/lib"
> mv libMuseSamplerCoreLib.so libMuseSamplerCoreLib.so.backup
> ```
> ```Bash
> # macOS
> cd "${HOME}/Library/Application Support/MuseSampler/lib"
> mv libMuseSamplerCoreLib.dylib libMuseSamplerCoreLib.dylib.backup
> ```
> ```Bash
> # Windows - Git Bash
> cd "${LOCALAPPDATA}/MuseSampler/lib/"
> mv MuseSamplerCoreLib.dll MuseSamplerCoreLib.dll.backup
> ```
> ```PowerShell
> # Windows - PowerShell
> cd "$env:LOCALAPPDATA\MuseSampler\lib\"
> mv MuseSamplerCoreLib.dll MuseSamplerCoreLib.dll.backup
> ```
> ```CMD
> : Windows - CMD
> cd "%LOCALAPPDATA%\MuseSampler\lib\"
> move MuseSamplerCoreLib.dll MuseSamplerCoreLib.dll.backup
> ```
>
> </details>

Qt Creator's **🪲 Debug** screen is similar to the **☰ Edit** screen, but there's a new panel below the editor with options for the running application:

- **⏸️ Interrupt / Continue** (i.e. pause/unpause the app)
- **🟥 Stop** (i.e. terminate it)
- **↪️ Step Over / Step Into / Step Out** of code statements line-by-line.

There's also a **Locals** panel in the top right. To see how this works, click immediately to the left of a _line number_ in the editor to set a 🔴 breakpoint on that line. When the app reaches that line of code, it will pause execution, and the **Locals** panel should display the values of any variables defined at that point in the code.

> [!NOTE]
> The **Locals** panel can't show values for all variables. Sometimes you have to print the value on the console:
>
> ```C++
> LOGI() << "var is " << var;  // Remember to #include "log.h".
> ```
>
> However, this involves recompiling, so it's better to use breakpoints and the **Locals** panel if you can.

Watch how variables change as you **↪️ Step Over**, **Step Into**, and **Step Out** of code statements line-by-line. You can also click the **Application Output** tab at the bottom of the screen to view MuseScore's command line output and debug messages.

Press **⏸️ Continue** to unpause the app. If the breakpoint is inside a `while` or `for` loop, or a function that gets called repeatedly, the app will pause there again and again until the loop finishes or you click on the 🔴 breakpoint to remove it.

> [!NOTE]
> You can't interact with the app while it's paused. On some systems, you might not even be able to see the app window until you unpause it.

> [!TIP]
> Sometimes it's unclear whether the app is paused, frozen, or properly crashed. The way to tell is via the **⏸️ Interrupt / Continue** button in Qt Creator. If the tooltip for this button says "Interrupt" then the app is running but potentially frozen. If the tooltip says "Continue" then you need to actually press the button to find out what state the app is in. If the app was paused then it should now 'unstick' and continue, or it may hit another breakpoint (or the same breakpoint if it's inside a loop). If the app has crashed, you won't be able to unstick it even if you remove all the breakpoints. Instead, the app might terminate as soon as you press the **⏸️ Interrupt / Continue** button, or you might have to press **🟥 Stop** or even go to **Debug (menu) > Abort Debugging**.

## Common issues
[Common issues]: #common-issues

### Qt Creator crashes when you try to launch MuseScore
[Qt Creator crashes when you try to launch MuseScore]: #Qt-Creator-crashes-when-you-try-to-launch-MuseScore

On macOS (and other platforms?), this crash is related to QML debugging. You can pick any of these options to avoid it:

1. Disable _"QML debugging and profiling"_ on the [Build Settings] tab.
    * You'll have to recompile if you choose this option.
2. Disable _"QML debugger"_ on the [Run Settings] tab.
    * You'll have to enable C++ debugging because Qt Creator forces you to have at least one debugger enabled.
3. Enter `#` (hash) as MuseScore's final command line argument on the [Run Settings] tab.
    * Only do this if you're forced to keep QML debugging enabled for some reason (e.g. because you want to disable C++ debugging, and Qt Creator forces you to have at least one debugger enabled).
    * With QML debugging enabled, Qt Creator launches MuseScore via a shell. Adding `#` comments out subsequent arguments that Qt Creator appends internally, such as `-qmljsdebugger=...`, hence this option makes QML debugging ineffective even though it's enabled in Qt Creator.
    * However, if QML debugging is _properly disabled_ via option 1 or 2, Qt Creator launches MuseScore directly rather than via a shell, so in this case `#` becomes an actual argument that's passed to MuseScore on the command line. This will likely result in MuseScore trying to open a file called `#` and showing an error when no such file is found, hence `#` should only be specified as an argument when QML debugging is _enabled_ in Qt Creator.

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

---

Previous | Current
:---|:---:
[[Compile on the command line]] | [Top of page](#)
