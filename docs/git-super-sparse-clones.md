# super sparse clones with git

> *It's actually possible to clone only ond specific fgile from a repo and leaving the rest of the repoi empty. This voupled ith a depth of 1 clone equals a tiny repository nio matter how large the full repo is*
>
> *The advantage tio doing this as opposed to simply downloading the file is that  you can pull updates to that file(s) from the point in the history forward from where you cloned.

---

## Git commits more shallow that San Francisco bitches

So you find a file in a massive monolithic repo. I'm going to use the `nerd-fonts` repository in this example. I only want to clone the `MesloLGLDZ-Regular.ttf`, simply  __bercause it's the best font to use in a terminal (especially a terminal that doesn't allow for Line Hieght adjustments)__.

This is what I want:

- `https://github.com/ryanoasis/nerd-fonts/blob/v2.3.3/patched-fonts/Meslo/L-DZ/Regular/complete/Meslo%20LG%20L%20DZ%20Regular%20Nerd%20Font%20Complete%20Mono.ttf`

Do note that there nothing less than a metric mega fuckload in side this `nerd-fonts`  repo.

### Crafting the perfect `shallow-clone` for this repo

Clone the repository structure without downloading any file contents. Also because of the depth 1 flag I'm only pulling the very last commit in the repo. 

In my local clone of the nerd0fonts repo I'm naming the folder: `MesloLGLDZ` (which means meslo Line Gap Large with a Dotted (not slashed) Zero character in Autist Acronym speak)

> In retrospect, Naming it simply `meslo` would have been simpler and more well adjusted all the way around. But since I specialize in Autist acronym speak, this works.

```
git clone --depth 1 --filter=blob:none --sparse https://github.com/ryanoasis/nerd-fonts/ MesloLGLDZ
```

Changing directories into the repo

```
cd <repository-name>
```

Now you run thr sparse checkout

```
git sparse-checkout set <path/to/folder1> <path/to/folder>
```

> ___Above:__ I'm downloading 2 specific folders.  <path/to/folder1> <path/to/folder>

#### Explaination 


How the Flags Work

- `--filter=blob:none` - Downloads only the commit history and folder structure (trees), fetching actual file contents (blobs) on demand.
- `--sparse` -  Initializes the working directory with only the files at the root level of the repository.
- `git sparse-checkout set` - Replaces your current selection with the specified directories (plus root-level files) using fast "cone" mode by default.

### Managing Your Sparse Checkout

#### Command Overview

`git-sparse-checkout` has the following commands:

- `add` - adds __folder__ to be check
- `list` - lists the folders that have beena dded to a sparse-checkout.
- `set` - (no-cone mode) sets a specific __file__ to be checked out
- `disable` - restores a sparsely checkedout repository to it's massive former glory.

#### Sparse Checkout Commands in Depth

- `git sparse-checkout add <path/to/another-folder>` - Adds a folder to be checked out. You can add as many folders/ files as you want
- `git sparse-checkout list` - List the files and file paths that have been included int he sparse-checkout.
- 	`git sparse-checkout set --no-cone <path/to/file>` - Set a specific file (not a folder) to be checked out using the mysteriouysly named `no-cone` mode.
- `git sparse-checkout disable` - To restore the entire repo to it's previously mega monolithic state ny disabling `sparse-checkout` on the repo.

For more details on cone vs. non-cone pattern matching, refer to the official Git `sparse-checkout` documentation. You can also read a practical walkthrough in this guide on Git sparse-checkout for large repositories.

git-clone Documentation - Git
git-clone - Clone a repository into a new directory git clone [ --template= ] [ -l ] [ -s ] [ --no-hardlinks ] [ -q ] [ -n ] [ --bare ] [ --mirror ] [ -o ] [ -b...
YouTube·GitLab Unfiltered
2m
Speed Run: Partial Clone, Sparse Checkout, and File Locking
Git
git-sparse-checkout Documentation - Git
INTERNALS — SPARSE CHECKOUT "Sparse checkout" allows populating the working directory sparsely. It uses the skip-worktree bit (see git-update-index[1]) to tell ...
gitflow.dev
Monorepo Git techniques: sparse checkout, partial clones ... - GitFlow
June 7, 2026 — A monorepo is one Git repository that contains many projects. Sparse checkout: don't download files you don't use Sparse checkout lets you have the full repo hi...
YouTube·SRKMasterStack
3m
Get Up to Speed with Partial Clone and Shallow Clone in Git
               