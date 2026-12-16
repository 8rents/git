# Git Config for Android

> *User global level Git config that uses `delta` for merge/diff, `nano` for edits and `more` as a pager*

---

## Required Installs

- `git` (obviously)
- `gh` - GitHub CLI tool, used for signing into GitHub
- `git-delta` - diff / merge tool
- `diffutils` - diff3 is the set difftool, which comes in this package
- `most` - system pager, especially for colored man docs
- `nano` - text editor for writing commit messages. Maybe more...
- `gnupg` - Creating a signing PGP key to sign commits with

```bash
apt update && apt install -y git gh diffutils git-delta most nano gnupg
```

or just run the installer...

```
./bin/install.sh
```


## How to use these files

The best way to use these files is to simply clone this repository to `XDG_CONFIG_HOME` folder which is usually `~/.config` unless you changed it.

```bash
git clone -b android https://github.com/8rents/git $XDG_CONFIG_HOME/git
```

## Included Files


The `config` file is the main config. Inside it it called several different configs inside the `config.d` folder. 

```
config
config.d
├── aliases
│   ├── abbr.annotated.gitconfig
│   ├── abbr.dev.gitconfig
│   ├── abbr.gitconfig
│   └── macros.gitconfig
├── colors
│   └── auto.gitconfig
├── diff-merge
│   └── delta.gitconfig
├── excludes.gitignore
├── messages
│   └── commit
│       ├── conventional
│       └── human-readable
├── pagers
│   └── delta.gitconfig
├── templates
└── users
    └─ 8rents.gitconfig
```

> The idea here is to make it easy to swap out configs, experiment or have multiple users in the same config with different presets.


### Picking a theme

To view available :

- **dark themes** - `delta --show-syntax-themes --dark`
- **light themes** - `delta --show-syntax-themes --light`


## Further Reading / Sources

- [original gist/ config](https://gist.github.com/daedam/0f738d7baa52920035f837dc22929da2)
- [Documentation & further reading](https://git-scm.com/docs/git-config)

---

🤍 **2024 [Brenton Holiday](https://brenton.holiday)**
