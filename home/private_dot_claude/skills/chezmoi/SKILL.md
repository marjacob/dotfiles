---
name: chezmoi
description: >
  Apply this skill before changing any file in the user's home directory:
  shell profiles, PATH and environment variables, ~/.config, ~/.local/bin,
  editor, terminal and Git settings, application preferences. The home
  directory is managed by chezmoi, so changes go through its source in
  ~/.local/share/chezmoi. Covers finding a file's source, the source naming,
  templates and per-OS differences, applying safely, drift, and chezmoi init.
---

chezmoi
=======

The user's home directory is managed by chezmoi. The source of truth is the
repository in `~/.local/share/chezmoi`, published and shared by every machine. A
file edited in place is overwritten by the next apply, and never reaches the
other machines.

Before changing a file
----------------------

Ask chezmoi whether it manages the file:

```sh
chezmoi source-path ~/.config/fish/config.fish
```

- **Managed**: edit the source it prints, never the file in place.
- **Not managed**: ask the user whether to add it to chezmoi (`chezmoi add`,
  then edit the source) or to edit it in place.

Reading the source
------------------

`.chezmoiroot` points chezmoi at `home/`, which stands for `~`. Names carry
attributes as prefixes and suffixes:

| In the source                | Means                                   |
|------------------------------|-----------------------------------------|
| `dot_`                       | A leading `.` in the target name        |
| `private_`                   | Permissions for the owner only          |
| `executable_`                | Executable                              |
| `empty_`                     | Kept even when empty                    |
| `.tmpl`                      | A Go template, rendered on apply        |
| `run_once_`, `run_onchange_` | A script, in `.chezmoiscripts/`         |

- **Template data** comes from two places. `home/.chezmoidata.yaml` holds the
  values that never vary (`.git`, `.terminal`, …), which take effect on the next
  apply. `home/.chezmoi.yaml.tmpl` computes the values that differ per machine
  (`.font`, `.idle`), which `chezmoi init` saves in the config, so changing one
  needs `chezmoi init` on every machine. chezmoi adds `.chezmoi.os`,
  `.chezmoi.username` and so on.
- **Scripts** live in `.chezmoiscripts/`, and `home/.chezmoiignore.tmpl` decides
  which systems run them. `after_` and `before_` need their underscore, since
  `run_once_after-name` is a plain script named `after-name` that runs before
  the files are applied.
- **Shared files** live in `home/.chezmoitemplates/`. Each target is then a
  short `.tmpl` that includes one, so a program configured in `~/.config/…` on
  one system and `AppData/…` on another shares a single file with a line such as
  `{{- template "vimrc" . -}}`. Edit the shared file, not a copy.
- **Every directory carries a `.chezmoiignore.tmpl`,** usually empty, so a
  condition about what a system gets can be added where it belongs. A new
  directory gets one too. The exceptions: `.chezmoiscripts/`, where chezmoi
  refuses one, and folders outside `home/` such as `.zed/`, which chezmoi never
  reads and which keep an empty `.gitignore` instead.
- **Every file ends in `.tmpl`,** even without template code, so a condition can
  be added later without a rename. The exceptions: `.chezmoidata.yaml`, the
  shared files in `.chezmoitemplates/`, `empty_` files, and a file whose content
  uses `{{` literally, which rendering would mangle (this skill is one).
- Some targets keep the encoding and line endings of the program that reads them
  (CRLF, ISO-8859). Preserve them.

Differences between machines
----------------------------

Two kinds, solved two ways.

**Differs by OS, or by something stable on disk**: a condition in the `.tmpl`
file or in `home/.chezmoi.yaml.tmpl`:

```gotmpl
{{- $fontSize := 11 -}}
{{- if eq .chezmoi.os "darwin" -}}
{{-   $fontSize = 13 -}}
{{- end -}}
```

```gotmpl
{{- if stat "/opt/winsdk" }}
export WINSYSROOT=/opt/winsdk
{{- end }}
```

**Belongs to one machine** (its displays, its hardware, private settings): keep
it out of the repository. The shared config includes a local file or a drop-in
folder through the program's own include mechanism, and chezmoi manages only the
include:

```text
# ~/.config/kanshi/config
include ~/.config/kanshi/config.d/*.conf
```

- When an include that matches nothing is an error, chezmoi manages one
  placeholder in the folder that explains what goes there and keeps the pattern
  matching (`~/.config/kanshi/config.d/README.conf`).
- Where a program reads a single extra file instead of a folder, the same idea
  is a `.local` file: `~/.gitconfig.local`, `~/.profile.local`,
  `~/.vimrc.local`.

Either way, **never write a hostname, username or other identifying value into
the repository,** not even in a condition, because it is published. Using
`.chezmoi.username` to build a path at render time is fine, since the value
never reaches the repository.

Applying
--------

After changing the source, apply what you changed, and only that:

```sh
chezmoi status ~/.config/fish/config.fish
chezmoi apply ~/.config/fish/config.fish
```

`chezmoi status` shows two columns. The first says whether the file on disk
changed since the last apply, and the second whether applying will change it.

- **Second column only (` M`, ` A`)**: apply.
- **First column too (`MM`)**: something changed the file on disk, often the
  program itself. Look at `chezmoi diff`. Usually the source should win: apply
  with `--force`. If the change on disk looks deliberate or important, show it
  to the user and ask whether to bring it into the source instead.
- **Anything you did not expect** in the paths you changed is a reason to stop
  and ask.

On another machine over ssh, run chezmoi in a login shell. A plain ssh command
may get another umask and PATH, so chezmoi wants to change the mode of every
file and renders templates that look up programs differently:

```sh
ssh host "sh -lc 'chezmoi status'"
```

chezmoi init
------------

When chezmoi warns that the config file template has changed, `chezmoi init`
regenerates the config. It can silently undo a value someone set by hand, so
compare first:

```sh
chezmoi execute-template --init \
  < ~/.local/share/chezmoi/home/.chezmoi.yaml.tmpl \
  | diff ~/.config/chezmoi/chezmoi.yaml -
```

- **No difference, or only line endings**: run `chezmoi init`.
- **A value would change**: ask. If the current value is the one wanted, put it
  into the template as a condition instead of losing it.

Afterwards
----------

The source is a Git repository. Commit as the `git` skill says.
