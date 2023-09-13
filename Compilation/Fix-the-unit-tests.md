When you submit a pull request it triggers several automated build workflows on GitHub Actions, including a workflow for CI (Continuous Integration) tests, a.k.a. unit tests.

If the unit tests fail (and they weren't already failing on the master branch) then you need to work out which of your code changes has caused the test output to change, and whether or not that change is desirable. If the change is desirable then you need to update the reference files in the repository to match the new test output. If it is undesirable then you need to fix your code to ensure the test output matches the existing reference files. It is easiest to do this if you run the tests locally.

Occasionally, some tests may fail to complete at all due to a segmentation fault or other kind of crash, which is certainly not desirable. In this case you definitely need to run the tests locally and to do so in a debugging application.

## Building the unit tests locally

You need to make sure that the CMake option [`MUE_BUILD_UNIT_TESTS`](https://github.com/musescore/MuseScore/blob/f4b6b1b309013c7eeec5979a5c0e5b51af212a65/CMakeLists.txt#L108) is set to `ON` (which is currently the default). The exact method of doing this depends on how you are compiling the program.

### Compiling on the command line

You must pass the option `-DMUE_BUILD_UNIT_TESTS=ON` to CMake when you compile. If you are compiling with the `build.cmake` script then you can do this by adding the following to `build_overrides.cmake`:

```CMake
# somewhere in file build_overrides.cmake
list(APPEND CONFIGURE_ARGS "-DMUE_BUILD_UNIT_TESTS=ON")
```

Delete the CMake cache (or run `cmake -P build.cmake clean`) and run the build again.

### Compiling in Qt Creator

Go to __Projects > Build__ (for selected kit), type "tests" in the Filter box.

![image](https://user-images.githubusercontent.com/11011881/132331614-bf7d973f-d772-4b93-9f20-09d383b23230.png)

Check the box next to `MUE_BUILD_UNIT_TESTS` and click __"Apply Configuration Changes"__. Run the build again.

## Running the tests

Each test is a separate executable created somewhere in the build directory:

```
builds/YOUR_BUILD/src/engraving/tests/engraving_tests
builds/YOUR_BUILD/src/engraving/utests/engraving_utests
builds/YOUR_BUILD/src/framework/global/tests/global_tests
Etc.
```

You can perform all the tests at once by running the command `ctest` inside the build directory, like this:

```Bash
cd builds/YOUR_BUILD
ctest -j CPUS --output-on-failure  # CPUS: number of logical processor cores on your machine (an integer)
```
See `ctest --help` for details and other available options.

## Debugging the tests

If you want to run the tests in a debugger then (I think) you have to run each test executable individually inside the debugging application otherwise `ctest` will swallow any crashes or breakpoints you have set up. However, you could run `ctest` first and then debug only the tests that fail.

### Debugging in Qt Creator

In Qt Creator it is easy to debug tests individually. Go to __Projects > Run__ (for selected kit), and locate the dropdown __"Run configuration"__.

![image](https://user-images.githubusercontent.com/11011881/132337199-ec8256c0-7a16-49a8-be4f-8e0a89001a30.png)

If you configured with `MUE_BUILD_UNIT_TESTS` set to `ON` then the tests will be available in this dropdown.

![image](https://user-images.githubusercontent.com/11011881/132339038-f1800f5f-8955-498e-80a5-44571da533bd.png)

Simply pick the test you want to run, then go to the __Debug__ menu __> Start Debugging > Start Debugging Without Deployment__. Use the normal __Start Debugging__ option instead if you haven't built the project yet, or if you've edited the code since the last build.