## Summary

* [Introduction]
* [Initial setup]
    1. [Check your Python command]
    2. [Install Python]
* [Run a script]
    1. [Try to run a script]
    2. [Diagnose an error]
* [Install modules with PDM]
    1. [Install pipx]
    2. [Install PDM]
    3. [Install modules]
    4. [Add new dependencies]

## Introduction
[Introduction]: #Introduction

> [!TIP]
> This command lists all first-party Python scripts in MuseScore's repository:
>
> ```Bash
> git ls-files "*.py" ":^*thirdparty/*"
> ```
>
> Alternatively, you can use [GitHub search](https://github.com/search?q=repo:musescore/MuseScore+language:Python&type=code).

We use Python scripts locally and in [[CI jobs|Fix the CI checks#About-the-CI-checks]] to:

- Upload/download files
- Manipulate data (e.g. convert to different formats)
- Run sanity checks (e.g. on translations)
- Generate C++ code

Some scripts produce output that's used in the build process of MuseScore Studio. However, this output is usually checked into the repository as JSON, XML, or C++ files, which means *most developers never need to run the Python scripts*.


## Initial setup
[Initial setup]: #Initial-setup

### Check your Python command
[Check your Python command]: #Check-your-Python-command

If you want to run one of our Python scripts, you'll need a recent version of Python.

Try **all** of these commands to see which version(s) you have available, if any:

```Bash
python3 --version
python --version
py -3 --version
```

If one of these commands reports **Python version 3.9 or higher**, that's the command you should use to [run our Python scripts][try to run a script].

If they all report lower versions, or give `command not found` errors, then you need to install a more recent version.

### Install Python
[Install Python]: #Install-Python

If you need to install Python, use the commands for your [[package manager|Set up developer environment#Install-a-package-manager]].

__macOS__

```Bash
brew install python
```

__Linux__

Python should be preinstalled unless you're using a minimal environment like Docker, in which case you can install it with:

```Bash
sudo apt install python3
sudo dnf install python
sudo pacman -S python3
```

If your distribution's version of Python is too old, you could:

- Install [pyenv](https://github.com/pyenv/pyenv?tab=readme-ov-file#automatic-installer) and use it to install a newer Python.
- Install Python from a third-party repository (e.g. [deadsnakes PPA](https://launchpad.net/~deadsnakes/+archive/ubuntu/ppa)).
- Upgrade to a more recent version of your distribution.

__Windows__

```Bash
choco install python  # Admin prompt or sudo required
scoop install python
```

On Windows, we recommend that you enable [Python's UTF-8 mode](https://peps.python.org/pep-0540/), otherwise you're likely to encounter text encoding errors when reading and writing files. This mode will be [enabled by default](https://peps.python.org/pep-0686/) in Python 3.15 (not yet released), but you have to enable it manually in earlier versions.

To enable Python's UTF-8 mode:

1. Press the **Windows key ⊞** to open the **Start menu**.
    1. Search for "edit environment".
    2. Select **Edit environment variables for your account**.
2. The **Environment Variables** dialog should appear.
    1. Under **User variables for [your name]**, click **New**.
    2. Enter variable name `PYTHONUTF8` and value `1` (i.e. `PYTHONUTF8=1`).
    3. Click **OK** twice to dismiss both dialogs.
3. Close your prompt/terminal and re-open it to load the new environment.

## Run a script
[Run a script]: #Run-a-script

### Try to run a script
[Try to run a script]: #Try-to-run-a-script

Once Python is installed and you know [which command to use][Check your Python command and version], you can try running a script.

```Bash
# Use the Python command that gave suitable output with --version
python3 path/to/script.py
python path/to/script.py
py -3 path/to/script.py
```

For example, if you're using `python3` as the command, and you're trying to run the [`update_instruments_xml.py`] script that's located in [`share/instruments`]:

[`update_instruments_xml.py`]: https://github.com/musescore/MuseScore/blob/master/share/instruments/update_instruments_xml.py
[`share/instruments`]: https://github.com/musescore/MuseScore/tree/master/share/instruments

```Bash
python3 share/instruments/update_instruments_xml.py
```

This may work, or you may get an error.

### Diagnose an error
[Diagnose an error]: #Diagnose-an-error

If you get an error running one of our Python scripts:

1. **Was it `ModuleNotFoundError`?**
    - If so, skip to the next section: [Install modules with PDM].
2. **Does the error message tell you what to do?**
    - If so, try doing it.
3. **Open the script file in a text editor. Can you find the error message in this file?**
    - If so, look at the surrounding code and try to figure out what caused the message to appear.
4. **Paste the error message into a search engine. Are any of the results useful?**
    - You may find someone else has encountered the problem and posted a solution (e.g. on [GitHub](https://github.com/) or [Stack Overflow](https://stackoverflow.com/)).

If you're still stuck, ask for help in the [[Discord server|Contact#MuseScores-Discord-server]]'s `#development` channel or [[open an issue|Contact#report-problems]] on our repository.

## Install modules with PDM
[Install modules with PDM]: #Install-modules-with-PDM

When running a Python script, you may encounter `ModuleNotFoundError`. For example:

```
ModuleNotFoundError: No module named 'requests'
```

This happens when a script tries to `import` a module that's not included in the [Python standard library]. It means the module must be installed separately.

[Python standard library]: https://docs.python.org/3/library/index.html

<details><summary><i>How we used install modules (click to show/hide)</i></summary><table><tr><td>

In the past we used Python's package manager, `pip`, to install the module from the [Python Package Index (PyPI)](https://pypi.org/):

```Bash
pip install requests  # Don't do this!
```

However, this is no longer recommended because it can lead to ["dependency hell"](https://en.wikipedia.org/wiki/Dependency_hell) where different modules depend on different versions of other modules.

Instead, Python recommends that you create a virtual environment and install modules within it, like this:

```Bash
python3 -m venv .venv                # Create folder called '.venv' & set up virtual environment inside.
.venv/bin/pip install requests       # Install a module into the virtual environment.
.venv/bin/python path/to/script.py   # Run a script with access to virtual environment's modules.
```

**Note:** Python provides `.venv/bin/activate` scripts that you can source to "activate" the virtual environment in your current shell. Once activated, you can type `python` and `pip` instead of `.venv/bin/python` and `.venv/bin/pip`. Type `deactivate` to return to the normal shell. _The `bin` folder is called `Scripts` on Windows!_

Modules installed in the virtual environment are isolated from the rest of your system, which means they cannot break your main Python installation. However, the virtual environment itself can still break if conflicting modules are installed within it.

To reduce the chances of this happening, Python recommends that you create separate virtual environments for each Python program you run, so each virtual environment only has to contain the specific modules needed for that program. Tools like [Pipenv] and [pipx] exist to make this easier for libraries and applications respectively.

[pipx]: https://pipx.pypa.io/
[Pipenv]: https://pipenv.pypa.io/

Nevertheless, conflicts are still possible. Internally, Pipenv and pipx rely on `pip` to install modules, and `pip` isn't clever enough to resolve certain kinds of dependency conflict. [Poetry] and [PDM] were created to handle these situations, with PDM being the newer of the two and [having the edge](https://dev.to/frostming/a-review-pipenv-vs-poetry-vs-pdm-39b4) in terms of reliability and performance.

[Poetry]: https://python-poetry.org/
[PDM]: https://pdm-project.org/

</td></tr></table></details>

These days we use [PDM] to manage installation of Python modules. To get PDM, first you need to install [pipx].

### Install pipx
[Install pipx]: #Install-pipx

[pipx] installs Python programs in isolated environments to avoid breaking other Python packages.

To install `pipx`, use the command for your native package manager _(recommended)_, or use the cross-platform method with `pip` _(not recommended)_.

__macOS _(recommended)___

```Bash
brew install pipx
```

__Linux _(recommended)___

```Bash
sudo apt install pipx
sudo dnf install pipx
sudo pacman -S python-pipx
```

__Windows _(recommended)___

```Bash
scoop install pipx
```
**Note:** Chocolatey doesn't have a `pipx` package so you'll have to use `scoop` or `pip` (below) to install `pipx`.

__All platforms _(not recommended)___

Alternatively, use `pip` with the [appropriate Python command][Check your Python command and version].

```Bash
# Use the Python command that gave suitable output with --version
python3 -m pip install --user pipx
python -m pip install --user pipx
py -3 -m pip install --user pipx
```

> [!NOTE]
> You may need to add `--break-system-packages`. That's acceptable here because the purpose of `pipx` is to avoid breaking system packages.

### Install PDM
[Install PDM]: #Install-PDM

By design, `pipx` installs Python _programs_, not individual modules. To install modules, we recommend [PDM].

Use `pipx` to install PDM safely inside its own isolated environment:

```Bash
pipx install pdm
```

> [!WARNING]
> Apps installed via `pipx` are linked to a specific version of the Python interpreter. If you upgrade Python later (e.g. via `brew upgrade python` or whatever), it can break those apps. Use this command to check:
>
> ```Bash
> pipx list  # Shows installed apps & warns if any have an invalid (or missing) Python interpreter.
> ```
>
> If it reports problems with an app, you can fix it with `pipx reinstall [app]`. For example:
>
> ```Bash
> pipx reinstall pdm
> ```

### Install modules
[Install modules]: #Install-modules

Run this command in MuseScore's source directory:

```Bash
pdm install
```

> [!WARNING]
> If you see an error like:
>
> ```
> ~/.local/pipx/venvs/pdm/bin/python: bad interpreter: No such file or directory
> ```
>
> You should run `pipx list` possibly followed by `pipx reinstall pdm`. See [Install PDM].

If PDM is successful, it creates a virtual environment (`.venv` folder) into which it installs the dependencies mentioned in MuseScore's [`pyproject.toml`] file.

[`pyproject.toml`]: https://github.com/musescore/MuseScore/blob/master/pyproject.toml

Now you can [try to run a script] again. You shouldn't get `ModuleNotFoundError` this time.

> [!NOTE]
> Our scripts contain [boilerplate code] to ensure the virtual environment gets loaded.
>
> If a script lacks the boilerplate, you can load the venv manually like this:
>
> ```Bash
> pdm run path/to/script.py
> ```

[boilerplate code]: https://github.com/musescore/MuseScore/pull/23198/files#diff-a9928a88ed66faa1ae5f9faaaceaf023637eebee864d2cdd8b7396c0a0fe58afR22-R44

### Add new dependencies
[Add new dependencies]: #Add-new-dependencies

If you encounter another `ModuleNotFoundError` in the future, simply run `pdm install` again to install any new dependencies that have been added to [`pyproject.toml`] in the meantime.

If that didn't work (e.g. because you added a new `import` statement in a Python script), use this command instead:

```Bash
pdm add <module>  # Replace '<module>' with the name of the missing module or PyPI package.
```

This installs the module to your own virtual environment and modifies the [`pyproject.toml`] and [`pdm.lock`] files in the repository. You should commit the changes to those files so that other developers can pick up the new module with `pdm install`.

[`pdm.lock`]: https://github.com/musescore/MuseScore/blob/master/pdm.lock

You may also need to add [boilerplate code] to the top of the script file to ensure the virtual environment gets loaded.