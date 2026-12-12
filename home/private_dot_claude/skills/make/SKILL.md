---
name: make
description: >
  Apply this skill whenever writing, reviewing or editing a Makefile or a
  mk/*.mk module, or setting up the build for a C project. Covers GNU Make
  version checks, platform detection from the compiler's target triple,
  per-triple objects, CFLAGS handling, guarded mk/ modules, quiet output with
  a command log, dependency tracking, the src/obj/bin layout, the standard
  targets (all, check, clean, distclean, install), and Windows hosts.
---

# Make

These rules describe how the user builds C projects with Make. Where a
project already does something differently on purpose, follow the project.

---

## GNU Make and Portability

- Portability is a virtue, but do not try too hard. Write plain Make where
  it costs nothing; use GNU Make features where they pay off.
- When the build needs a feature from a particular GNU Make version, check
  for that version at the top and stop with a clear message. A build that
  fails obscurely on an old make is worse than one that refuses to start.
  macOS ships GNU Make 3.81 as `make`, so the message names `gmake`.

```make
# $(file) reads nothing before GNU Make 4.2.
ifeq ($(file < $(firstword $(MAKEFILE_LIST))),)
$(error GNU Make 4.2 or newer is required, try gmake)
endif
```

- Every Makefile starts with these, before anything else:

```make
.DEFAULT_GOAL := all
.DELETE_ON_ERROR:
.SUFFIXES:
```

`.DELETE_ON_ERROR` removes a target whose recipe failed, so a half-written
object never counts as up to date. An empty `.SUFFIXES` turns off the
built-in suffix rules, so only the rules in the Makefile apply.

---

## Layout

```
Makefile
mk/            modules, always
src/           sources and headers
obj/           objects, dependency files, the command log
bin/           the program
```

- `obj/` and `bin/` are committed, each holding only a `.gitignore` that
  ignores everything but itself. Make never has to create them.

```gitignore
*
!.gitignore
```

- Variables a user may set are upper case and assigned with `=` or `?=`
  (`OBJDIR`, `OUTDIR`, `SRCDIR`, `TARGET`, `CFLAGS`). Names the Makefile
  derives are lower case and assigned with `:=` (`program`, `objects`).
- `BINDIR` means the install directory, as GNU uses it. The build output
  directory is `OUTDIR`.

---

## Modules

The Makefile always splits its concerns into `mk/*.mk`, even in a small
project: `status.mk` at least, and usually `platform.mk`, `cflags.mk` and
`log.mk`.

- **Every module has an include guard,** a variable named after its file:

```make
ifndef __PLATFORM_MK__
__PLATFORM_MK__ := 1

...

endif # __PLATFORM_MK__
```

- **A module includes the modules it uses.** `cflags.mk` and `log.mk` both
  start with `include mk/platform.mk`. The guard makes the repeat free, and
  no module depends on the order the Makefile includes them in.
- **One guard per `ifndef`.** A switch a user may set from the command line,
  such as a version string, gets its own check inside the guard, never
  doubles as the guard.
- Modules define variables and functions, not targets.
- The Makefile never includes a module by hand. It sets its own variables
  first, then includes every module in a stable order, and only then
  derives names such as `program` and `objects`. `.DEFAULT_GOAL` lets the
  first rule come after the modules.

```make
modules := $(sort $(wildcard mk/*.mk))

include $(modules)
```

---

## Platform

- **The platform comes from the compiler,** never from the host. Ask
  `$(CC) -dumpmachine` for the target triple and map it to a platform name.
  A cross build then configures itself from `CC` alone.

```make
ifndef __PLATFORM_MK__
__PLATFORM_MK__ := 1

# Ask the compiler which machine it builds for, not which one it runs on.
platform_triple := $(shell $(CC) -dumpmachine)

ifeq ($(platform_triple),)
$(error No response from "$(CC) -dumpmachine")
endif

# Cygwin says windows in its triple, but it is a POSIX system without _WIN32.
ifneq ($(findstring cygnus,$(platform_triple)),)
$(error No support for Cygwin, "$(platform_triple)")
else ifneq ($(findstring darwin,$(platform_triple)),)
platform := darwin
else ifneq ($(findstring linux,$(platform_triple)),)
platform := linux
else ifneq ($(findstring bsd,$(platform_triple)),)
platform := bsd
else ifneq ($(findstring dragonfly,$(platform_triple)),)
platform := bsd
else ifneq ($(findstring mingw,$(platform_triple)),)
platform := windows
else ifneq ($(findstring windows,$(platform_triple)),)
platform := windows
else
$(error No support for "$(platform_triple)")
endif

endif # __PLATFORM_MK__
```

- **Objects are named after the triple,** so builds for different targets
  never reuse each other's objects:

```make
objects := $(sources:$(SRCDIR)/%.c=$(OBJDIR)/%.$(platform_triple).o)
```

- The program's name does not carry the triple, so a file records the last
  one linked, and the program relinks when it changes:

```make
triple := $(OBJDIR)/triple

# Rewritten only when the triple changes, which forces the program to relink.
ifneq ($(file < $(triple)),$(platform_triple))
$(file > $(triple),$(platform_triple))
endif

$(program): $(objects) $(triple)
```

---

## Flags

- **Defaults the user may replace** use `?=` in the Makefile:

```make
CFLAGS  ?= -D_DEBUG -Og -g
LDFLAGS ?=
```

- **Flags the build cannot do without** use `override +=` in `cflags.mk`,
  so they survive a `CFLAGS` given on the command line. `make CFLAGS=-O2`
  then builds with `-O2` and still with every warning:

```make
ifndef __CFLAGS_MK__
__CFLAGS_MK__ := 1

include mk/platform.mk

# The build depends on these, so they survive a CFLAGS from the command line.
override CFLAGS += \
	-MMD \
	-MP \
	-Wall \
	-Werror \
	-Wextra \
	-Wpedantic \
	-std=c2x

ifeq ($(platform),windows)
override CFLAGS += \
	-DUNICODE \
	-DWIN32_LEAN_AND_MEAN \
	-D_UNICODE
endif

endif # __CFLAGS_MK__
```

With more than a few flags, one per line, sorted, so a diff shows exactly
which flag changed.

---

## Rebuilds

- **The compiler writes the header dependencies:** `-MMD -MP` in `CFLAGS`,
  and the Makefile ends with:

```make
-include $(depends)
```

- **Objects also depend on the Makefile and its modules,** so a change to a
  flag or a rule rebuilds everything instead of mixing old and new objects:

```make
$(objects): $(OBJDIR)/%.$(platform_triple).o: $(SRCDIR)/%.c Makefile $(modules)
```

---

## Output

- **Quiet by default.** Recipes print a short status line instead of the
  command:

```
   Compile src/greet.c
   Compile src/main.c
      Link bin/hello
```

- **The real commands go to a log,** `obj/<target>.<triple>.log`, cleared at
  the start of every run, so it always holds what the last run of make
  executed. There is no `V=1`: when something fails, read the log.

```make
ifndef __STATUS_MK__
__STATUS_MK__ := 1

# $(info) drops leading spaces, so an empty variable has to come first.
blank :=

status.compile = $(info $(blank)   Compile $1)
status.install = $(info $(blank)   Install $1)
status.link    = $(info $(blank)      Link $1)
status.test    = $(info $(blank)      Test $1)

endif # __STATUS_MK__
```

```make
ifndef __LOG_MK__
__LOG_MK__ := 1

include mk/platform.mk

# Every command the last run of make executed, for when one of them fails.
log.file := $(OBJDIR)/$(TARGET).$(platform_triple).log

$(file > $(log.file))

# Record a command in the log, then run it without echoing it.
log.run = $(file >> $(log.file),$(strip $1))@$(strip $1)

endif # __LOG_MK__
```

A recipe is then a pair of lines, what is shown and what runs:

```make
	$(call status.compile,$<)
	$(call log.run,$(COMPILE.c) $(OUTPUT_OPTION) $<)
```

`$(file >>)` writes from make itself, so lines never interleave under `-j`.
`make -n` also writes the commands it prints to the log.

---

## Targets

Every Makefile has these, all `.PHONY`. Projects add more as they need.

| Target      | Does |
|-------------|------|
| `all`       | Builds the program. The default goal. |
| `check`     | Builds the program, then runs its tests. |
| `clean`     | Removes what this triple built, listed in `garbage`. |
| `distclean` | Removes everything ignored in `obj/` and `bin/`. |
| `install`   | Copies the program to `$(DESTDIR)$(BINDIR)`. |

- `distclean` needs `-X`. Plain `git clean` leaves ignored files alone, and
  everything in `obj/` and `bin/` is ignored, so without it nothing goes.

```make
.PHONY: distclean
distclean:
	$(call log.run,git clean -X --force $(OBJDIR)/ $(OUTDIR)/)
```

- `install` goes to `.local/bin` in the user's home on every system, so one
  directory on `PATH` covers every program. The machine running make is the
  one being installed on, whatever the compiler targets, so this asks the
  host (`$(OS)`) rather than the triple. `cmd.exe` sets `USERPROFILE`, not
  `HOME`. `DESTDIR` is honoured for staging and packaging.

```make
ifndef __INSTALL_MK__
__INSTALL_MK__ := 1

# The machine running make is the one being installed on, whatever the
# compiler targets, so this asks the host rather than the triple.
ifeq ($(OS),Windows_NT)
PREFIX ?= $(USERPROFILE)/.local
else
PREFIX ?= $(HOME)/.local
endif

BINDIR ?= $(PREFIX)/bin

endif # __INSTALL_MK__
```

```make
.PHONY: install
install: $(program)
	$(call status.install,$(DESTDIR)$(BINDIR)/$(notdir $(program)))
	$(call log.run,install -d $(DESTDIR)$(BINDIR))
	$(call log.run,install -m 755 $(program) $(DESTDIR)$(BINDIR))
```

---

## Cross-Compiling to Windows

Windows programs are built with LLVM's clang and lld against the native
WinSDK, the way Visual Studio lays it out: `VC/Tools/MSVC/<version>` beside
`Windows Kits/10`. `WINSYSROOT` points at it, and defaults to
`~/.local/share/winsdk`. `cl.exe` is not used.

```sh
gmake CC="clang --target=x86_64-pc-windows-msvc"
```

The triple comes from `CC` as always, so `platform.mk` sees `windows` and
everything else follows. Any spelling clang accepts works, because
`-dumpmachine` reports it normalised: `x86_64-pc-win32` and `x86_64-windows`
both come back as `…-windows-msvc`, and clang's `x86_64-w64-mingw32` comes
back as `x86_64-w64-windows-gnu`, without the word `mingw`. Match on
`windows` and `msvc`, never on one exact triple. Cygwin reports
`…-windows-cygnus` and must be refused, since it is POSIX without `_WIN32`.

A module adds what an msvc triple needs:

```make
ifndef __MSVC_MK__
__MSVC_MK__ := 1

include mk/platform.mk

# clang for an msvc triple takes its headers and libraries from a WinSDK laid
# out the way Visual Studio installs it, and links with lld, not link.exe.
ifneq ($(findstring msvc,$(platform_triple)),)
WINSYSROOT ?= $(HOME)/.local/share/winsdk

override TARGET_ARCH += -Xmicrosoft-windows-sys-root $(WINSYSROOT)
override LDFLAGS     += -fuse-ld=lld

# The SDK ships Microsoft's CRT without its debug symbols, and a -g link
# warns about each object it takes from it (LNK4099).
override LDFLAGS += -Wl,/ignore:4099
endif

endif # __MSVC_MK__
```

- `-Xmicrosoft-windows-sys-root` goes in `TARGET_ARCH`, which both
  `COMPILE.c` and `LINK.c` pass on: the compiler needs it for headers, the
  linker for libraries. Without it, clang finds no `stdio.h`.
- `-fuse-ld=lld` is required: the default would look for `link.exe`.
- The program links Microsoft's static CRT (`libcmt.lib`) by default, so it
  imports nothing but `KERNEL32.dll`. Keep it that way: static linking is
  preferred in most cases.
- A `-g` link writes a `.pdb` beside the program, so `clean` lists it in
  `garbage`.
- Each architecture needs its own libraries in the SDK (`lib/x64`,
  `lib/arm64`). An `aarch64-pc-windows-msvc` build fails to link when only
  `x64` is there.
- mingw-w64 is the other route: `CC=x86_64-w64-mingw32-gcc`, with
  `-mconsole` for a console program.

---

## Windows Hosts

Running make under `cmd.exe`, without MSYS or WSL, is required only when the
build is meant to work on Windows. Cross-compiling for Windows from another
system needs none of this. When it is required:

- Commands must work in both `cmd.exe` and `sh`. For example, `2>&1` works
  in both, `2>/dev/null` does not.
- Where no command works in both, use a small script in `scripts/` and
  select it on the host:

```make
ifndef __RM_MK__
__RM_MK__ := 1

# cmd.exe has no rm, and DEL wants backslashes.
ifeq ($(OS),Windows_NT)
RM := scripts\rm.cmd
endif

endif # __RM_MK__
```

- `install` likewise needs a `scripts/install.cmd`: `USERPROFILE` holds
  backslashes, and `copy` can read a forward slash as a switch.

---

## A Complete Makefile

```make
.DEFAULT_GOAL := all
.DELETE_ON_ERROR:
.SUFFIXES:

# $(file) reads nothing before GNU Make 4.2.
ifeq ($(file < $(firstword $(MAKEFILE_LIST))),)
$(error GNU Make 4.2 or newer is required, try gmake)
endif

OBJDIR = obj
OUTDIR = bin
SRCDIR = src

CFLAGS  ?= -D_DEBUG -Og -g
LDFLAGS ?=
TARGET  ?= hello

modules := $(sort $(wildcard mk/*.mk))

include $(modules)

ifeq ($(platform),windows)
EXE = .exe
endif

program := $(OUTDIR)/$(TARGET)$(EXE)
sources := $(sort $(wildcard $(SRCDIR)/*.c))
objects := $(sources:$(SRCDIR)/%.c=$(OBJDIR)/%.$(platform_triple).o)
depends := $(objects:.o=.d)
triple  := $(OBJDIR)/triple

# Everything clean removes. An msvc link also writes the debug info beside
# the program.
garbage := $(depends) $(objects) $(program) $(triple)
garbage += $(OUTDIR)/$(TARGET).pdb

# Rewritten only when the triple changes, which forces the program to relink.
ifneq ($(file < $(triple)),$(platform_triple))
$(file > $(triple),$(platform_triple))
endif

.PHONY: all
all: $(program)

.PHONY: check
check: $(program)
	$(call status.test,$(program))
	$(call log.run,$(program) test)

.PHONY: clean
clean:
	$(call log.run,$(RM) $(sort $(garbage)))

.PHONY: distclean
distclean:
	$(call log.run,git clean -X --force $(OBJDIR)/ $(OUTDIR)/)

.PHONY: install
install: $(program)
	$(call status.install,$(DESTDIR)$(BINDIR)/$(notdir $(program)))
	$(call log.run,install -d $(DESTDIR)$(BINDIR))
	$(call log.run,install -m 755 $(program) $(DESTDIR)$(BINDIR))

$(objects): $(OBJDIR)/%.$(platform_triple).o: $(SRCDIR)/%.c Makefile $(modules)
	$(call status.compile,$<)
	$(call log.run,$(COMPILE.c) $(OUTPUT_OPTION) $<)

$(program): $(objects) $(triple)
	$(call status.link,$@)
	$(call log.run,$(LINK.c) $(OUTPUT_OPTION) $(objects) $(LDLIBS))

-include $(depends)
```

---

## What Not to Do

- No platform detection from the host (`uname`, `$(OS)`), except for
  install paths and tools that run on the host.
- No `include mk/...` in the Makefile; `include $(modules)` covers them.
- No shared object names across triples.
- No module without a guard, and no guard that doubles as a user switch.
- No targets in modules.
- No `CFLAGS =` that throws away the user's flags, and no required flag a
  command-line `CFLAGS` can remove.
- No echoed commands; no `V=1`.
- No `mkdir` for `obj/` or `bin/`; they are committed.
- No `git clean` without `-X` in `distclean`.
