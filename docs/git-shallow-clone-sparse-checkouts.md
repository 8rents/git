# Git snippets

---

## In this Doc

- [Submodules](#submodules)
  - [Add a New Submodule](#add-a-new-submodule)
  - [Initialize all Submodules](#initialize-all-submodules)
  - [Update all Submodules](#update-all-submodules)
  - [Remove a Submodule](#remove-a-submodule)
- [Cloning](#cloning)
  - [Shallow Clone](#shallow-clone)
  - [Sparse Clone](#sparse-clone)

---

## Submodules

Submodules in a repo are complete other git repos pulled in as a dependencies at specific commits5

### Add a new Submodule

`g-sm-add.sh`

syntax
```
git submodule add [-b <branch-name> -n <name-within-parent>] url [<path/in/parent>]
```

> [!note]
> __Required__ 
> `url` is required (The full path to a repo)
> 
> __Optional__
> `branch` defaults to the submodule default
> `name` defaults to last folder in `url` 
> `path` defaults to `name` in root


__Examples__

```
git submodule add -b android https://github.com/8rents/zsh shells/zsh
```

> Clones the `android` branch of the `zsh` repo into `./shells/zsh` the names the submodule `zsh`.

This creates the following entry in the `.gitmodules` file;

```
[submodule "zsh"]
   path = shells/zsh
   url = https://github.com/8rents/zsh
   branch = android
```

### Initialize all submodules

`g-sm-init.sh`

If the submodules have been added but not cloned (the submodule directories are still empty)

After adding the submodule, it must be initiaized and the contents clone

> [!tip]
> When `clone` with the `--recursive` flag all submods will be initialized

```
git submodule update --init -recursive
```

### Update all submodles

`g-sm-update.sh`

```
git submodule update --remote --merge --recursive
```

This says "update submodules from their remote (instead of parent repo), do all submodules (recursively) and merge any changes.

`--merge` saves the most typing, since we'd need to check `status`, `add` changes and then `commit` them.

### Remove a Submodule

`g-sm-rm.sh`

There's sadly no clean one liner to remove a submodule

> [!tip]
> Defining a variable with the modules name would make a script pretty easy

```
# Deinitialize submodule
git submodule deinit -f <submodule-name>

# Remove the folder
git rm -f <path/to/submodule>

# Remove submodule from modules index
rm -rf .git/modules/<module-name>
```

---

## Cloning

Cloning a repo in git generally makes a complete copy of the repo. 

These 3 object types are copied:

- files
- branches
- history

### Shallow Clone

*only recent history*

A shallow clone copies only the last `x` commits from the repos history. You get the repo in it's current state without the entire history attached.

`--depth 1` means only the last commit is cloned. 

```bash
git clone -b <branch> --depth 1 https://github.com/8rents/zsh
```

### Sparse Clone

A sparse clone only downloads the files you request. Say you're using a repoas a dependency not developing the repo itself, you'd probably only need thecompiled production files.

```bash

```
