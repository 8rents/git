# Shallow Clones & Sparse Chdckouts

> *Sometimes you don't need all of the files or the entire repositories history, like if you aren't planning on contributing to the repo, only using it as a tool or plugin. Here are some methods to only download the latest commit and also to only download specific files*

---

## Overview

### Shallow Clone 

A shallow `clone` is set with the `--depth x` option. Where `x` is the number of history commits to history to clone.  Not cloning repos entire history saves space. If you are downloading a tool that you are not planning on contributing back go, set the `--depth` flag on clone to save some space

```
git clone --depth <number-of-commits> <repo-url>
```

### Sparse Checkout

A sparse checkout on the other hand is used if you only need certain files from the repo. This is done in 2 parts. 

#### During Clone

The first is on clone, add `--sparse --filter=blob:none` to the clone. This tells git that it will be a sparse repo and not to download (filter) any contents (blobs) of the repo deeper than root level. 

```
git clone --sparse --filter=blob:none
```

#### Checkout the files you want (After Clone) 

The second part is you tell git which files you actually want. This can be as simple as giving it a path to a folder or as complex as regexing files across folders. 

First `cd` into the repo. Then provide a path by

```
cd <repo you just cloned>
git sparse-checkout set <path/to/dirs/you/want>
```

## Using both shallow clone & sparse checkout

```bash
git clone --depth 1 --filter=blob:none --sparse <repo>

cd  <repo>

git sparse-checkout set <path/to/dirs/you/want>
```

---

### Shorthand (uses 2 variables)

Set the `r` and then`p` variables before running. 

```
r=<repo>
p=<files-Path-you-want>
g clsd $r && cd $r && g sco $p 
```


---

## Examples

The following examples show you how to get only the icon files cloned out of huge git repos. 

### Icons

#### \#1. [vorillaz/devicons](https://github.com/vorillaz/devicons)

- **Preview:** `http://devicons.io`
- **Raw:** `https://raw.githubusercontent.com/vorillaz/devicons/refs/heads/main/packages/core/export-files/icons/`

_Arguably the better `devicons`..._

- **Repo** - `https://github.com/vorillaz/devicons`
- **Payload path** - `packages/core/export-files/icons`
- **On GitHub** - `https://github.com/vorillaz/devicons/tree/main/packages/core/export-files/icons`

#### \#2. [devicons/devicon](https://github.com/devicons/devicon) (devicon)

- **Preview:** `https://devicon.dev`
- **Raw:** `https://raw.githubusercontent.com/devicons/devicon/tree/master/icons`

Unfortunately the icons are in subfolders by name...

- **Repo** - `https://github.com/devicons/devicon`
- **Payload** - `icons`
- **github** - `https://raw.githubusercontent.com/devicons/devicon/tree/master/icons`

#### \#3. [primer/octicons](https://github.com/primer/octicons)

- **Preview:** `https://primer.style/octicons/`
- **Raw:** `https://raw.githubusercontent.com/primer/octicons/tree/master/icons`

_pretty simple line drawings that could come in handy in a lot of places..._

- **Repo** - `https://github.com/primer/octicons`
- **Payload** - `icons`
- **github** - `https://github.com/primer/octicons/tree/main/icons`

#### \#4. [marella/material-design-icons](https://github.com/marella/material-design-icons)

- **Preview:** `https://marella.github.io/material-design-icons/demo/font/`
- **Raw:** `https://raw.githubusercontent.com/marella/material-design-icons/tree/main/svg`

_these are in manageable folders: two-tone, outline, round, sharp, filled_

- **Repo** - `https://github.com/marella/material-design-icons`
- **Payload** - `icons`
- **github** - `https://github.com/marella/material-design-icons/tree/main/svg`

---

## Hot Linking

Instead of hosting each of these myself a quick shortcut is simply hotlinking the out of their official repositories.

_Instructions for each repo_

### [vorillaz/devicons](https://github.com/vorillaz/devicons)

Find icon I like here:

https://devicons.io/

Add name to end of `src` string and name to `alt` attribute.

I can either hot link it in an img tag or better yet just **paste the fucking svg data into the target page.**

<img src="https://raw.githubusercontent.com/vorillaz/devicons/refs/heads/main/packages/core/export-files/icons/" height="1rem" alt="">

### [devicons/devicon](https://github.com/devicons/devicon)

The font seems the easiest yet piss poorest...

https://devicon.dev/

```
<img src="https://raw.githubusercontent.com/devicons/devicon/refs/heads/master/icons/git/git-o
plain-wordmark.svg" height="1rem" alt="'>
```
