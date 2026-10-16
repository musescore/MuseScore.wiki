## Summary

- [Prerequisites]
- [IDEs] <!-- List IDEs in alphabetical order please. -->
    - [Qt Creator (recommended)]
    - [CLion]
    - [Visual Studio]
    - [Visual Studio Code] _(aka [VS Code])_
    - [Xcode]

## Prerequisites
[Prerequisites]: #Prerequisites

Instructions assume you have already completed the required steps in:

1. [[Set up developer environment]]
2. [Install Qt and Qt Creator](https://github.com/musescore/MuseScore/wiki/Install-Qt-and-Qt-Creator)
3. [Get MuseScore's source code](https://github.com/musescore/MuseScore/wiki/Get-MuseScore%27s-source-code)
4. [Install dependencies](https://github.com/musescore/MuseScore/wiki/Install-dependencies)

If you're a new developer, you should [[compile on the command line]] before you attempt to set up an IDE.

# IDEs
[IDEs]: #IDEs

<!--
    List IDEs in alphabetical order separated by --- markers.
    Each IDE should have a __Summary:__ with links to subheadings (see CLion for example).
    For anchor links to work, subheadings must not match subheadings of other IDEs.
-->

## Qt Creator (recommended)
[Qt Creator (recommended)]: #Qt-Creator-recommended

Qt Creator is a cross-platform IDE that comes with Qt and is specifically designed for building Qt software. For instructions, see [[Compile in Qt Creator]].

The internal team uses Qt Creator, so you'll find it's better supported than the other options. Nevertheless, if you prefer to use a different IDE, feel free to add instructions for it below. Many contributors successfully and easily compile, run, and debug MuseScore Studio in Visual Studio (support is available on Discord).

---

## CLion
[CLion]: #CLion

__Summary:__

1. [Create a CMake profile]
    1. [Default CMAKE_INSTALL_PREFIX]
2. [Create a run (debug) configuration]
    1. [Set install target]
3. [Start debugging]

### Create a CMake profile
[Create a CMake Profile]: #Create-a-CMake-profile

Your CMake profile for MuseScore is where you can make configuration changes. Create one for MuseScore, and deselect the "share" box so it doesn't bother you in other projects. Set the build type to Debug.

#### Default CMAKE_INSTALL_PREFIX
[Default CMAKE_INSTALL_PREFIX]: #Default-CMAKE_INSTALL_PREFIX

It is recommended under the Qt Creator guide to have a dummy install directory under your build. To do this in CLion, add `-DCMAKE_INSTALL_PREFIX=$CMakeCurrentBuildDir$/install` to the CMake Options field.

### Create a run (debug) configuration
[Create a run (debug) configuration]: #Create-a-run-(debug)-configuration

Under the run configurations menu (left of the green run arrow), click edit configurations. Create a new CMake application and choose a name for it (e.g. TestRun). Change the target to "All targets" (the topmost option in the dropdown).

#### Set install target
[Set install target]: #Set-install-target

Set the executable field to `$CMakeCurrentBuildDir$/install/bin/mscore`. Under "Before launch," remove the default build step and add the install step.

### Start debugging
[Start debugging]: #Start-debugging

With the new run configuration, debugging should work as normal with CLion.

---

## Visual Studio
[Visual Studio]: #Visual-Studio

This guide shows how to build MuseScore on Windows using Visual Studio 2022/2026:

**WARNING:** There are known issues where one or more projects may fail to build on Windows due to some paths exceeding 255 characters even if you have long paths enabled. Usually these failures are in the tests projects and the MuseScoreStudio project builds fine which means you can ignore the failures. To avoid this, it is recommended to choose a folder for MuseScoreStudio as short as possible, e.g. `C:\MuseScore` rather than `C:\<your_name>\development\MuseScoreStudio`.

1. **Prerequisites**
   - Install Visual Studio 2022/2026 with the **Desktop development with C++** workload.
   - Install CMake version ≥ 3.21 for VS 2022 and ≥ 4.2 for VS 2026.
   - Install Git.
   - Add Qt's `bin` folder (e.g. `C:\Tools\Qt\6.11.0\msvc2022_64\bin` depending on where and which version of Qt you have) to your PATH environment variable.

2. **Clone the repo**

3. **Optional: Disable CMake Presets in VS**
   If you have **Always use CMake Presets** enabled, Visual Studio will ignore your `CMakeSettings.json`
   and generate a `CMakePresets.json` instead—so you won’t see the expected `msvc.build_x64` folder.
   To restore the default behavior:
   1. In Visual Studio go to **Tools → Options → CMake → General**.  
   2. Under **CMake configuration file**, select **Never use CMake Presets**.  
   3. Reload your “Standard Build” configuration; you’ll again get the `msvc.build_x64` folder.

4. **Configure**
   ```powershell
   mkdir build
   cd build
   cmake .. -G "Visual Studio 17 2022" -A x64 -DCMAKE_BUILD_TYPE=RelWithDebInfo
   ```
   1. You can use any name you want for the build folder but don't make it long due to the possible long paths issue mentioned above.
   2. For VS 2026 use **"Visual Studio 18 2026"**.
   3. Replace `RelWithDebInfo` with another configuration (e.g. `Debug`) if you prefer. Keep in mind that `Debug` runs really slowly.

5. **Open & Build**
   1. Double-click `MuseScore.sln` (`MuseScore.slnx` for VS 2026) in the `build` folder to open the solution in Visual Studio.
   2. Select the **RelWithDebInfo** configuration from the toolbar (or **Debug** if you went with `Debug` above).
   3. Choose **Build → Build Solution** (or press Ctrl+Shift+B).

6. **Run & Debug**
   - Press **F5** to launch MuseScore under the debugger.
   - Set breakpoints in C++ or QML and step through as needed.

Older instructions are [here](https://musescore.org/en/node/272167) in the old Developer's Handbook. Feel free to transfer them to this page (omit anything covered in [Prerequisites]).

---

## Visual Studio Code
[Visual Studio Code]: #Visual-Studio-Code
[VS Code]: #Visual-Studio-Code

Within VS Code:

1. Install VS Code extensions:
    * [**CMake Tools** _by Microsoft_](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools) (for compilation & language support, e.g. syntax highlighting).
        * **Tip:** Uninstall or disable any other CMake extensions, such as [**CMake** _by twxs_](https://marketplace.visualstudio.com/items?itemName=twxs.cmake).
        * See YouTube video: [Getting started with CMake Tools in Visual Studio Code](https://www.youtube.com/watch?v=0mDHVtfuL1I).
    * [**CodeLLDB** _by Vadim Chugunov_](https://marketplace.visualstudio.com/items?itemName=vadimcn.vscode-lldb) (for debugging on macOS; maybe on other platforms too?)
2. Go to **File > Open Folder** and select the [MuseScore repo folder](https://github.com/musescore/MuseScore/wiki/Get-MuseScore%27s-source-code) on your machine.
    * **Note:** This folder is now the [_workspace_](https://code.visualstudio.com/docs/editing/workspaces/workspaces?referrer=vsc-search) in VS Code.
3. Adapt these files and add them in a `.vscode` folder at the root of the workspace folder:
    * If you're unsure, ask an AI assistant to help adapt these files.

<details>
<summary><strong>settings.json</strong></summary>

```JSONC
{
  "cmake.sourceDirectory": "${workspaceFolder}",
  "cmake.buildDirectory": "${workspaceFolder}/builds/Qt_6_10_2_for_macOS-Debug",
  "cmake.generator": "Ninja",
  "cmake.configureOnOpen": false,
  "cmake.buildTask": true, // True makes the Build button run the default task from tasks.json instead of the selected target.
  "cmake.copyCompileCommands": null,
  "cmake.useCMakePresets": "never",
  "cmake.buildEnvironment": { "PATH": "${env:HOME}/Qt/Tools/Ninja:${env:PATH}" },
  "cmake.configureEnvironment": { "PATH": "${env:HOME}/Qt/Tools/Ninja:${env:PATH}" },
  // These repeat the values already in Qt Creator's CMakeCache.txt, so no reconfigure is forced.
  "cmake.configureSettings": {
    "CMAKE_PREFIX_PATH": "${env:HOME}/Qt/6.10.2/macos",
    "CMAKE_MAKE_PROGRAM": "${env:HOME}/Qt/Tools/Ninja/ninja",
    "CMAKE_INSTALL_PREFIX": "${workspaceFolder}/builds/Qt_6_10_2_for_macOS-Debug/install",
    // "MUE_BUILD_MACOS_INTEGRATION": "OFF" // Uncomment if building on macOS without a full Xcode installation.
  },
  "C_Cpp.default.compileCommands": "${workspaceFolder}/builds/Qt_6_10_2_for_macOS-Debug/compile_commands.json"
}
```
</details>

<details>
<summary><strong>tasks.json</strong></summary>

```JSONC
{
  "version": "2.0.0",
  "tasks": [
    {
      "type": "cmake",
      "label": "CMake: build and install",
      "command": "build",
      "targets": ["install"],
      "group": { "kind": "build", "isDefault": true }
    },
    {
      "label": "install",
      "type": "shell",
      "command": "cmake --install .",
      "options": {
        "cwd": "${command:cmake.buildDirectory}",
        "env": { "PATH": "${env:HOME}/Qt/Tools/Ninja:${env:PATH}" }
      },
      "group": "build"
    }
  ]
}
```
</details>

<details>
<summary><strong>launch.json</strong></summary>

```JSONC
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "MuseScore Studio (installed)",
      "type": "lldb",
      "request": "launch",
      "program": "${command:cmake.buildDirectory}/install/mscore.app/Contents/MacOS/mscore",
      "cwd": "${workspaceFolder}",
      "args": [
        "-F",
      ],
      "preLaunchTask": "install"
    }
  ]
}
```
</details>

**Note:** The above files provide a similar configuration to [[Compile in Qt Creator]]. If you keep the configurations identical, you can switch between the two IDEs, using the same build folder in each (just don't try to compile them simultaneously!). Or you can build to a different location if you prefer.

4. The C**Make Tools** extension added a **CMake** icon (🔼) in the left sidebar of VS Code. Click this icon to switch to the **CMake** view.

5. The left panel should show a **Project Status** tree. Expand the **Configure** section and select the first item inside it.

6. Click the pencil icon that appears next to this item to choose a suitable build kit (e.g. `Apple clang, Qt 6.10.2`).

7. Click **Build** in the status bar at the bottom of the screen. The app should start to compile.

8. When it's done, click the **Run and Debug** icon (🪲▶️) in the left sidebar, then start debugging the **MuseScore Studio (installed)** target.

---

## Xcode
[Xcode]: #Xcode

Instructions are [here](https://musescore.org/en/node/280135) in the old Developer's Handbook. Feel free to transfer them to this page (omit anything covered in [Prerequisites]).

---