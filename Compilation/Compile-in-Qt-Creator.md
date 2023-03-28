## Summary



1. [Open the project]
2. [Configure the project]
3. [Change Project install settings]
    1. [Edit Build settings]
    2. [Edit Run settings]
4. [Start Debugging]

You must have followed the steps to [[install Qt and Qt Creator]] and [[get MuseScore's source code]]. You are also encouraged to [[compile on the command line]] before you attempt to compile in Qt Creator or other IDEs.


## Open the project
[Open the project]: #Open-the-project

Launch Qt Creator. From the File menu or Welcome screen, use the option to open an existing project. (Don't use the option to create a new project.)

[CMakeLists.txt]: https://github.com/musescore/MuseScore/blob/master/CMakeLists.txt

Open the [CMakeLists.txt] file in the root of MuseScore's code directory.

## Configure the project
[Configure the project]: #Configure-the-project

You will be asked to choose a build kit. You have one build kit for each version and compiler of Qt you have installed.

Pick any build kit and enable at least one build configuration for it. The options are:

Configuration | Description
:---|:---
`Debug` | Special symbols are included in the compiled executable to enable advanced debugging techniques (e.g. to set breakpoints, pause the running application, step through code line-by-line, monitor the value of code variables, etc.).
`Release` | All debug symbols are removed to create a smaller executable that runs faster on end-users' machines.
`RelWithDebInfo` | A compromise between Release and Debug that includes some symbols for limited debugging. Use this option if you find Debug builds are too slow on your machine.
`MinSizeRel` | A release build with further optimizations applied that may sacrifice some performance in return for a smaller executable size.

As a developer using an IDE, it only really makes sense to use **Debug** or **RelWithDebInfo**.

*Tip: If you want to work on the Release configuration for deployment to end-users then you should compile on the command line using the same method as the CI scripts.*

## Change Project install settings
[Change Project install settings]: #Change-Project-install-settings

By default, Qt Creator will compile the project but not install it. This gives you a program that basically works, but it will be missing certain features that rely on external resources such as fonts, sounds, and score templates for the New Score Wizard. If you want access to these things (recommended) then it is necessary to install the program.

Once the initial configuration is complete, switch to the __Projects__ screen. The __Build & Run__ section on the left should list available build kits. Note that if you did not follow the [dependencies portion](https://github.com/musescore/MuseScore/wiki/Get-MuseScore%27s-source-code#adding-required-dependencies) of getting the source code, QT will say you have a "cmake" error.        
Enabled kits look like this:

- 🖥️ __Desktop Qt [version] [compiler]__
    - 🔨 Build
    - ▶ Run

### Edit Build settings
[Edit Build settings]: #Edit-Build-settings

From the __Projects__ screen, click **Build** under your chosen kit. This takes you to the **Build Settings** page for that kit.

In the **CMake** section on the right:

1. Select the **Current Configuration** tab.
2. Type "install" in the **Filter** box.
3. Locate the variable `CMAKE_INSTALL_PREFIX`.

The default value of `CMAKE_INSTALL_PREFIX` is `/usr/local` on Linux and macOS, or `C:\Program Files` on Windows. However, we don't want to install to those locations, and you can't anyway without root/Administrator privileges. Instead, we want to install to a new directory called `install` located directly inside the build directory.

To change the installation directory:

1. Locate where **Build directory** is displayed higher up the screen.
2. Right-click on the build directory path and choose **Select All**, then right-click again and choose **Copy**.
3. Double-click inside the value for `CMAKE_INSTALL_PREFIX` and delete the current value.
4. Paste the build directory as the new value in `CMAKE_INSTALL_PREFIX` and type `/install` after it.
5. Press the <kbd>Return</kbd> key to confirm the new value, then click **Run CMake**.

### Edit Run settings
[Edit Run settings]: #Edit-Run-settings

From the __Projects__ screen, click **Run** under your chosen kit. This takes you to the **Run Settings** page for that kit.

In the **Deployment** section on the right:

1. Click **Add Deploy Step > CMake Build**.
2. Next to **Targets**, ensure the **install** target is selected.

In the **Run** section:

1. Find **Run configuration** and click **Add...**.
2. Choose **Custom Executable** and click **Create**.
3. Click **Rename**
4. Type "MuseScore (installed)" as the new name and click **OK**.

Now enter the following information:

- __Executable:__
    - __Linux:__ `%{buildDir}/install/bin/mscore`
    - __macOS:__ `%{buildDir}/install/mscore.app/Contents/MacOS/mscore`
    - __Windows:__ `%{buildDir}/install/bin/MuseScore4.exe`
- __Command line arguments:__
    - Leave blank or add any [valid arguments](https://musescore.org/en/node/329750). We recommend using `-F` for development so you always see the program in it's initial state. Remove this option if you are working on Preferences specifically.
- __Working directory:__
    - `%{sourceDir}`

## Start Debugging
[Start Debugging]: #Start-Debugging

To compile the program, click the large green arrow with the bug symbol in the bottom left of the screen. Click the "Compile Output" tab at the bottom of the screen to follow the progress of the build and check for errors if it fails.

If the code compiles successfully then MuseScore will launch automatically as soon as the build is complete. Click the "Application Output" tab at the bottom of the screen to view MuseScore's command line output and debug messages.