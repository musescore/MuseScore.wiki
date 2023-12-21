## Summary

1. [Create a CMake profile]
    1. [Default CMAKE_INSTALL_PREFIX]
2. [Create a run (debug) configuration]
    1. [Set install target]
3. [Start debugging]

You should already have CMake installed and the MuseScore source code ready before proceeding.

## Create a CMake profile
[Create a CMake Profile]: #Create-a-CMake-profile

Your CMake profile for MuseScore is where you can make configuration changes. Create one for MuseScore, and deselect the "share" box so it doesn't bother you in other projects. Set the build type to Debug.

### Default CMAKE_INSTALL_PREFIX
[Default CMAKE_INSTALL_PREFIX]: #Default-CMAKE_INSTALL_PREFIX

It is recommended under the Qt Creator guide to have a dummy install directory under your build. To do this in CLion, add `-DCMAKE_INSTALL_PREFIX=$CMakeCurrentBuildDir$/install` to the CMake Options field.

## Create a run (debug) configuration
[Create a run (debug) configuration]: #Create-a-run-(debug)-configuration

Under the run configurations menu (left of the green run arrow), click edit configurations. Create a new CMake application and choose a name for it (e.g. TestRun). Change the target to "All targets" (the topmost option in the dropdown).

### Set install target
[Set install target]: #Set-install-target

Set the executable field to `$CMakeCurrentBuildDir$/install/bin/mscore`. Under "Before launch," remove the default build step and add the install step.

## Start debugging
[Start debugging]: #Start-debugging

With the new run configuration, debugging should work as normal with CLion. 