## Building in "Intel" mode

It is not yet possible to create a native Apple Silicon (ARM) build, mainly because Qt 5.15 (which we are using) does not support ARM yet. Therefore, you need to build in Intel mode, and then run under Rosetta 2. 

The safest way to start with is then to create a dedicated I386 arch shell as follow :

## Create a dedicated Iterm2

At least on osx 13 duplicating the Apple terminal and make it rue in i386 mode is not supported ; so I suggest here to download  [Iterm2](https://iterm2.com) i386 shell(or any other supporting running in I386 arch mode) 

1. Next, using Finder navigate to Application and Locate Iterm App 
2. Right click on it and chose duplicate.
3. Rename the duplicated Iterm to 'Item Rosetta' 
4. Right click again on it and choose 'Get info' 
5. Inside the info panel check 'Open using Rosetta'

You're done here I just suggest to Put this new rosetta term on your navigation bar close to your standard term.
Click on it to open a new term and enter 'arch' command => it should display I386 (entéring 'arch' command on your standard M1 term would show : Arm64 

This will provide you a safe isolâtes I386 term sandbox on your M1 machine which mal be used for other I386 project as well

All our commands starting from now will be entered in the Rosetta Iterm 

## Brew dual mode 

Unless you really need it and deeply know what you're doing I advise you not to have dual (are/I386 brew system installed At a given time you will do a mistake which will leed you to a corrupted instable brew system).
if you already have an arm brew installed (arm brew is installed in /opt directory) just dump it and uninstall it.
Then in the **Rosetta Iterm** install and I386 brew and restore your packages in it( i386 new will install package in /usr/local)
 
## Installing all dependencies I386 brew mode

IMPORTANT : **all commands bellow should be executed in Rosetta Iterm**

1.  Install HomeBrew in I386 mode in rosetta Iterm :
    ```zsh
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

2.  Install requested dependencies :
    brew install cmake ninja git pkg-config libsndfile

This way the linker will be happy having pkg-config and libsndfile in i386 mode and having other brew command running in i386 mode would not be a problem compared to the the mess of managing brew multiple modes ( NB : you will only need arm brew if you are also having other development library requesting link in arm )   

Install Qt in the same way as described here: [[Install Qt and Qt Creator]].

## Compiling MuseScore

Now that we have these things installed, we can start building MuseScore. 

IMPORTANT : **YOU SHOULD RUN ALL FOLLOWING MuseScore build command in the Rosetta Iterm as well**

```zsh
# Inside the MuseScore source code directory:
PATH_TO_QT=~/Qt/5.15.2/clang_64/bin # This is the default location, but it might be different for you
PATH=$PATH_TO_QT:/usr/local/bin:$PATH ./build.cmake
```
Note that the body of this command is just `./build.cmake`. For information about this script, see [[Compile on the command line]].

The rest of the command makes sure that the $PATH variable is set correctly. When cmake searches for a package, it will look in the directories mentioned in $PATH one by one. 
So when it looks for Qt, it will first look in the first directory, where it will immediately find Qt, because the first directory was the Qt directory. 
When it then looks for pkg-config and libsndfile, it won't find them in the first directory (that was the Qt directory), but it will find them in the second directory, which is where HomeBrew installed them.
When it would look for, for example, Ninja, it won't find it in the first two directories, but then it will look in /opt/homebrew/bin, and there it will be found.

You probably don't want to specify those PATHs every time you run the script. As described on the page about build.cmake, you can also specify these things in a `build_overrides.cmake` file:
```cmake
set(ENV{QTDIR} "$ENV{HOME}/Qt/5.15.2/clang_64") # or wherever Qt is located; note that we are not adding "/bin" to the path
set(ENV{PATH} "/usr/local/bin:$ENV{PATH}")
```
## Qt Creator
After performing these steps, you should also be able to compile MuseScore in Qt Creator, following these instructions: [[Compile in Qt Creator]].

Complementary instruction for M1 MAC : 

Normally if you build MuseScore from terminal you should be able to open the project in Qt creator following above instructions.
You way need to add following Environment variables in QT Creator MuseScore Project Environment 

```cmake
DYLD_FRAMEWORK_PATH {HOME}/Qt/5.15.2/clang_64/lib") # or wherever Qt is located; note that we are not adding "/lib" to the path
DYLD_LIBRARY_PATH {HOME}/Qt/5.15.2/clang_64/lib") # or wherever Qt is located; note that we are not adding "/lib" to the path
```
Ensure also that 'add build library search path to DYLD_LIBRARY_PATH and DYLD_FRAMEWORK_PATH' is checker in project run config panel
This is important for dynamic library loading at runtime

## Installing dependencies dual brew mode (DISCOURAGED WAY)

### Build tools
Build tools like CMake, Ninja and Git can be installed in ARM mode.

1.  Install HomeBrew in ARM mode:
    ```zsh
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
    ```
Follow the instructions that appear after running this command.

2.  Install CMake, Ninja and Git:
    ```zsh
    brew install cmake ninja git
    ```

### Packages
Install Qt in the same way as described here: [[Install Qt and Qt Creator]].

MuseScore depends on a package called `SndFile`. Because you are building MuseScore in x86_64 mode, you need to install this package in that mode too, otherwise, it will cause linker errors. You can use `arch -x86_64 command` to run `command` in x86_64 mode. This should ask you to install Rosetta 2 if you haven't done that yet. 

HomeBrew behaves differently in x86_64 mode. In ARM mode, it puts its packages in `/opt/homebrew/bin`. In x86_64 mode, it puts packages in `/usr/local/bin`. If you installed HomeBrew correctly, `/opt/homebrew/bin` should appear in the `$PATH` variable _before_ `/usr/local/bin`. This means that your shell will first look in `/opt/homebrew/bin` when searching for the `brew` command or any packages installed by it, so by default the ARM version will be used. If you want to use the x86_64 version instead, you need to prepend `/usr/local/bin` to the $PATH variable. You can do that by prepending `PATH=/usr/local/bin:$PATH ` to a command (or by running `export PATH=/usr/local/bin:$PATH`, but that will affect all future commands you run in that shell). Note the use of colons here (`:`) instead of semicolons.

1.  Install HomeBrew in x86_64 mode:
    ```zsh
    arch -x86_64 /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
    ```
2.  Install pkg-config and libsndfile in x86_64 mode:
    ```zsh
    PATH=/usr/local/bin:$PATH arch -x86_64 brew install pkg-config libsndfile
    ```

## Compiling MuseScore

Now that we have these things installed, we can start building MuseScore. 
```zsh
# Inside the MuseScore source code directory:
PATH_TO_QT=~/Qt/5.15.2/clang_64/bin # This is the default location, but it might be different for you
PATH=$PATH_TO_QT:/usr/local/bin:$PATH ./build.cmake
```
Note that the body of this command is just `./build.cmake`. For information about this script, see [[Compile on the command line]].

The rest of the command makes sure that the $PATH variable is set correctly. When cmake searches for a package, it will look in the directories mentioned in $PATH one by one. 
So when it looks for Qt, it will first look in the first directory, where it will immediately find Qt, because the first directory was the Qt directory. 
When it then looks for pkg-config and libsndfile, it won't find them in the first directory (that was the Qt directory), but it will find them in the second directory, which is where HomeBrew installed them.
When it would look for, for example, Ninja, it won't find it in the first two directories, but then it will look in /opt/homebrew/bin, and there it will be found.

You probably don't want to specify those PATHs every time you run the script. As described on the page about build.cmake, you can also specify these things in a `build_overrides.cmake` file:
```cmake
set(ENV{QTDIR} "$ENV{HOME}/Qt/5.15.2/clang_64") # or wherever Qt is located; note that we are not adding "/bin" to the path
set(ENV{PATH} "/usr/local/bin:$ENV{PATH}")
```
## Qt Creator
After performing these steps, you should also be able to compile MuseScore in Qt Creator, following these instructions: [[Compile in Qt Creator]].