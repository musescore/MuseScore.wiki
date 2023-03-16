## Summary

- [What is CMake?]
- [Build tools supported by MuseScore]
- [CMake files]
- [Adding new C++ files to the build system]

## What is CMake?
[What is CMake?]: #What-is-CMake

CMake is a build system generator. It doesn't compile any code, and it doesn't even interact directly with the compiler. CMake's job is to create instructions for a native build tool (e.g. Make, Ninja, XCode, Visual Studio). The build tool uses those instructions to run the compiler.

CMake serves as abstraction layer: we write one set of generic instructions for CMake, and then CMake translates those instructions into new instructions that are specific to whichever build tool happens to be available on your machine.

## Build tools supported by MuseScore
[Build tools supported by MuseScore]: #Build-tools-supported-by-MuseScore

CMake can generate instructions for many build tools. These are the ones currently supported by MuseScore:

- __Windows:__ Visual Studio, MinGW or Ninja
- __macOS:__ Xcode, Unix Makefiles or Ninja
- __Linux:__ Unix Makefiles or Ninja

You can type `cmake --help` to see the full list of [CMake build system generators][CMake Generators] available on your platform, but note that MuseScore only supports the ones listed above.

[CMake Generators]: https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html

## CMake files
[CMake files]: #CMake-files

The `CMakeLists.txt` and `*.cmake` files in the repository contain instructions for CMake to generate the native build system. If you are not familiar with CMake then it is tempting to ignore these files and write instructions for your native tool directly, or write shell scripts that bypass the build system entirely. __DO NOT DO THIS!__

Compiling a CMake project should be as simple as running these commands on any platform:

```Bash
# First build only
mkdir my_build_dir  # create build directory used for subsequent commands
cd my_build_dir
cmake .. [options]  # Configure: run CMake to generate a build system for the native tool

# Every build
cmake --build .     # Build: run the native build tool (or ask CMake to run it)
cmake --install .   # Install: copy compiled files to destination folder

# For a release
cpack               # Package: create binary archive or MSI/DMG installer
```

If you create separate scripts then the steps to compile become different on each platform, and then we would have to write detailed documentation about all the different ways to compile. However, if we put all the code in the CMake files (using `if` statements to handle differences between platforms) then the actual steps needed to compile remain the same on all platforms and documentation can be shorter.

Note that you can get CMake to run external scripts during any stage of the build, which allows you to write native code while still keeping the overall steps the same. The following commands allow you to run native code (e.g. shell scripts) at specific stages of the build.

Build&nbsp;stage | CMake command to run native code (e.g. shell scripts) | Comment
:---|:---|:---
`configure` | •&nbsp;[`execute_process()`] | Runs every time the `configure` step is called.
`build` | •&nbsp;[`add_custom_target()`]<br>•&nbsp;[`add_custom_command()`] | Prefer [`add_custom_command()`] because it only runs when its output files are outdated. [`add_custom_target()`] runs on every `build`, which can be useful if the command doesn't create any output files.
`install` | Use [`execute_process()`] within:<br>&nbsp;&nbsp;&nbsp;&nbsp;•&nbsp;[`install(SCRIPT)`]<br>&nbsp;&nbsp;&nbsp;&nbsp;•&nbsp;[`install(CODE)`] | Runs on every `install`.
`package` | Use [`execute_process()`] within:<br>&nbsp;&nbsp;&nbsp;&nbsp;•&nbsp;[`CPACK_EXTERNAL_PACKAGE_SCRIPT`]<br>&nbsp;&nbsp;&nbsp;&nbsp;•&nbsp;[`CPACK_INSTALL_COMMANDS`]<br>&nbsp;&nbsp;&nbsp;&nbsp;•&nbsp;[`CPACK_*_SCRIPTS`] | Runs on every `package`. Use [`CPACK_EXTERNAL_PACKAGE_SCRIPT`] to build packages that CPack can't generate by itself (e.g. AppImages - see [example PR][Audacity AppImage PR]). Use the other options to modify [packages that CPack can build by itself][CPack Generators] (e.g. [MSI][CPack WIX MSI Generator] and [DMG][CPack DragNDrop DMG Generator] installers).

[Audacity AppImage PR]: https://github.com/audacity/audacity/pull/843/files#diff-ba64276e50ff8bf4bb0ae32faa45d777da0f5b15b22374b4b6f64a5fc96bc916R44
[CPack Generators]: https://cmake.org/cmake/help/latest/manual/cpack-generators.7.html#manual:cpack-generators(7)
[CPack WIX MSI Generator]: https://cmake.org/cmake/help/latest/cpack_gen/wix.html
[CPack DragNDrop DMG Generator]: https://cmake.org/cmake/help/latest/cpack_gen/dmg.html

[`execute_process()`]: https://cmake.org/cmake/help/latest/command/execute_process.html
[`add_custom_target()`]: https://cmake.org/cmake/help/latest/command/add_custom_target.html
[`add_custom_command()`]: https://cmake.org/cmake/help/latest/command/add_custom_command.html
[`install(SCRIPT)`]: https://cmake.org/cmake/help/latest/command/install.html#script
[`install(CODE)`]: https://cmake.org/cmake/help/latest/command/install.html#code
[`CPACK_EXTERNAL_PACKAGE_SCRIPT`]: https://cmake.org/cmake/help/latest/cpack_gen/external.html#variable:CPACK_EXTERNAL_PACKAGE_SCRIPT
[`CPACK_INSTALL_COMMANDS`]: https://cmake.org/cmake/help/latest/module/CPack.html#variable:CPACK_INSTALL_COMMANDS
[`CPACK_*_SCRIPTS`]: https://cmake.org/cmake/help/latest/module/CPack.html#variable:CPACK_INSTALL_SCRIPTS

## Adding new C++ files to the build system
[Adding new C++ files to the build system]: #Adding-new-C-files-to-the-build-system

If you create new `.h` or `.cpp` code files then you need to tell CMake about them before they will be compiled. To do this, you need to add the name of your new code files to one of the CMake files (`CMakeLists.txt` or `*.cmake`) that you will find throughout the repository. Find an existing C++ file that's near to your new files (e.g. in the same directory or a parent directory) and check to see which CMake file the existing code file is mentioned in, then mention your new file in the same way.