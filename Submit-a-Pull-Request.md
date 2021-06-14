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