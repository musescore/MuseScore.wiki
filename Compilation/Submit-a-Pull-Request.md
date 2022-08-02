If you have made changes to the code that you want to share with us then you need to create a pull request (PR) on GitHub.

Firstly, you must have followed all the steps in [[Get MuseScore's source code]] so that you have a fork of the repository on GitHub and a local copy on your machine. Naturally, you should also have compiled and edited the code.

## Create the PR

### Create a local branch

Changes should not be made on the `master` branch, so create a new one with an appropriate name relating to the change (e.g. `play-panel`, `note-input`, `transposition`, etc.).

```Bash
git checkout -b branch-name
```

### Push to your remote fork

```Bash
git push origin branch-name
```

### Visit GitHub to create the PR

Use the "Compare & Pull Request" button on your forked repository page.

## Update the PR

### Push to same branch

You can update an existing PR by pushing to the same branch on GitHub. Please do this instead of creating a new PR.

```Bash
git push origin branch-name     # normal push
git push -f origin branch-name  # force push
```

You might have to "force push" (use `-f` option to `git push`) if you changed an existing commit rather than just adding new commits.

### Rebase on latest upstream code

```Bash
git pull --rebase upstream master
```

If you are rebasing to run the CI tests again, follow this with a force push

## Squash commits

You might have numerous commits on your Pull Request (or your branch). To quite literally squash those commits into a single one:

```Bash
git rebase -i HEAD~3  # perform an interactive rebase on last 3 commits
```
This results in a new interface showing the last 3 commits on your branch. Each commit is preceded by `pick`:

```Bash
pick 5ce6edc274 first_commit
pick 195db66b9a second_commit
pick 1912836a12 third_commit
```

[vi]: https://en.wikipedia.org/wiki/Vi
[nano]: https://en.wikipedia.org/wiki/GNU_nano

This interface is actually a text editor (usually [vi] or [nano]) running inside your terminal. You need to edit the file to tell Git what you want to do with each commit. The options include `pick`, `squash`, `edit` and `drop`, and their meanings are explained in comments further down the text file. You can even rearrange commits in the editor to change their order in the history.

When you replace `pick` in the second line with `squash`, you are going to squash the second commit onto the first. So if you want to squash the second and third commit onto the first, replace the `pick` with `squash` in the second and third lines.

- If you're editing in [nano] then you can replace the text right away just by typing.
- If you're in [vi] you'll need to press <kbd>I</kbd> to get into insert mode before you can replace the text.

Once this is completed, you need to save the file and close the editor.

- In [nano], press `^O` (<kbd>Ctrl</kbd>+<kbd>O</kbd>) to _output_ the file, followed by <kbd>Enter</kbd> to use the default filename, then `^X` (<kbd>Ctrl</kbd>+<kbd>X</kbd>) to  _exit_ nano.
- In [vi], press <kbd>Esc</kbd> (Escape) to leave insert mode (i.e. return to command mode), then type `:wq` to _write_ the file and _quit_ the editor.

Since you chose to `squash` some commits (i.e. replace them with one big commit), another text file will open for you to type a commit message for the new commit. Type the message and delete (or comment out) any lines that you don't want to keep from the default message, then save the file and quit the editor as before. Use `git status` to check that the rebase was complete, followed by `git log` and `git show` to check that it did what you wanted.

If you already have a PR open with the unsquashed commits, you need to force push to update it with the squashed one:

```bash
git push -f origin branch-name
```

## Squashing the last X commits

If you want to squash your last X commits into one commit using Git, first rollback all the changes made in the last X commits. All changes will be automatically staged by Git.

```bash
git reset --soft HEAD~{NUMBER_OF_COMMITS}
```

Then commit all the changes together.

```bash
git commit -m "{COMMIT_TITLE}"
```

If you have a PR open with multiple commits to be squashed, you also have to force push.

```bash
git push -f origin branch-name
```