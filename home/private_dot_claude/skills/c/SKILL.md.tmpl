---
name: c
description: >
  Apply this skill for ALL C coding tasks: writing, reviewing, editing, or
  explaining C code. Triggers on any C snippet, .c/.h file, or C design
  question. Covers language standard, formatting, naming, error handling,
  overflow checking, object lifecycle, cleanup without goto, and portability
  across clang, GCC and mingw-w64, including clang cross-compiling to Windows
  against the WinSDK. Use it even for a quick C question, since style and
  idiom apply to any code produced.
---

# C Style

The user is an expert. Do not explain pointers, structs or basic C semantics
unless the question is about them.

Where a project has its own `.clang-format`, `.editorconfig` or established
conventions, those win on anything this skill leaves open.

---

## Language and Toolchain

- **Standard:** the newest published C standard, adopted as soon as it is
  published. Use its features freely; do not guard them or offer an older
  fallback. Today that is C23 (`-std=c2x` where the compiler still needs it).
- **Compilers:** clang first, GCC and mingw-w64 alongside. Windows builds
  cross-compile with clang against the native WinSDK in `${WINSYSROOT}`.
  Do not write for `cl.exe`.
- **Warnings are errors:** build with `-Wall -Wextra -Wpedantic -Werror`.
- **Link statically** in most cases, the C runtime included.
- **Windows means the MSVC CRT:** it has no POSIX. Keep calls such as
  `getopt`, `strndup` or `getcwd` behind `#ifdef _WIN32` and use the CRT or
  Win32 equivalent on the other side, or write the code without them.

---

## Formatting

- **Tabs for indentation, spaces for alignment.** Indent with tab characters
  (width 8) to the block's level, then align with spaces. The code then reads
  correctly at any tab width.
- **80 columns, counting a tab as 8.** This is a design constraint, not a
  formatter detail: write within it from the start. When a line will not
  fit, prefer a shorter precise name, a named local or a helper over a
  wrapped expression.
- **Braces on every block**, even a single statement. Never a braceless
  `if`, `else`, `for` or `while`.
- **The return type goes on its own line**, for definitions and prototypes.
- **Functions without parameters say `void`:** `size_t vm_page_size(void);`.
- Anything else (brace placement, alignment of consecutive declarations,
  argument wrapping) follows the project's `.clang-format`. When wrapping
  arguments, either all fit on one line or each gets its own.

```c
static inline Arena
make_arena(const size_t size)
{
	return (Arena){
	    .offset  = 0,
	    .size    = size,
	    .address = NULL,
	};
}
```

The members above are indented with one tab and aligned with spaces.

---

## Comments

- `/* block comments */` only, never `//`.
- Comments say **why**, in plain sentences: an invariant, a platform quirk,
  a reason a check exists. Never narrate what the next line does.
- A comment in a header states the contract: what the function returns,
  what failure looks like, which error codes it reports, and who owns what.

```c
/*
 * The next entry, or an empty text once the tree is exhausted. Failure is
 * also empty, so read the operating system error to tell them apart.
 */
Text
walk_next(Walk *walk);
```

```c
/* A drained queue starts over at the front. */
if (--queue->count == 0) {
	queue->head = 0;
}
```

---

## Header Layout

Top to bottom, each group separated by a blank line:

1. `#pragma once`
2. System headers: `<windows.h>` first; platform headers inside
   `#ifdef _WIN32` / `#else` blocks.
3. Project headers (`"arena.h"`).
4. Standard C headers (`<stdbool.h>`, `<stddef.h>`, …).
5. Macros, each guarded with `#ifndef`.
6. Types.
7. An `extern "C"` block holding only the non-inline prototypes.
8. `static inline` definitions, after the `extern "C"` block, never inside
   it.

```c
#pragma once

#include "arena.h"

#include <stdbool.h>
#include <stddef.h>

typedef struct {
	const char *address;
	size_t      size;
} Text;

#ifdef __cplusplus
extern "C" {
#endif

Text
text_copy(Arena *arena, Text text);

#ifdef __cplusplus
}
#endif

static inline Text
make_text(void)
{
	return (Text){
	    .address = NULL,
	    .size    = 0,
	};
}
```

---

## Naming

- `snake_case` for functions, variables and struct members.
- Typedef every struct and enum, with a `PascalCase` name: `Arena`, `Text`,
  `EntryKind`.
- `UPPER_SNAKE_CASE` for macros and enum constants; macro parameters in
  `PascalCase` (`ARRAY_SIZE(Array)`).
- Globals take a `g_` prefix. File-local helpers take short verbs (`grow`,
  `unwrap`) because the file already supplies the context.
- A variable that feeds an API is named after that API's parameter, even
  when the API's naming differs from ours (`cchWideChar`, `cbMultiByte`).

---

## Object Lifecycle

- **`make_*` can never fail.** It returns the struct in a known empty state
  and does no work: no allocation, no system call. Every field is spelled
  out in a designated initialiser, including the zero ones.
- **Setup happens on first use.** The first call that needs the resource
  (`*_next`, `*_commit`, `*_enqueue`) acquires it, and that call reports the
  failure.
- **`_close` releases**, and is safe on a value straight from `make_*`, on a
  partly set-up value, and twice in a row. It leaves the empty state behind.
- There is no fallible `_init`. A type that would need one takes its
  arguments in `make_*` and defers the work to first use.

```c
Queue queue = make_queue(sizeof(Job)); /* cannot fail */

if (queue_enqueue(&queue, &job) == false) {
	/* the first enqueue commits the memory and reports the failure */
}

queue_close(&queue); /* safe whatever happened */
```

---

## `const`

- `const` on every local assigned once, declared at the point of first use.
- `const` on value and pointer parameters in **definitions**:
  `char *const buffer, const size_t capacity`. Prototypes leave it out,
  since it is not part of the interface.
- Storage class, then qualifiers, then type: `static const int`, never
  `const static int`.

---

## Comparisons

- **Never use `!`.** Not on booleans, pointers, integers or `BOOL`.
- Booleans: test plainly when the name reads well (`if (exists)`), otherwise
  compare with `false`: `if (grow(queue) == false)`.
- Pointers: always `== NULL` or `!= NULL`, including optional
  out-parameters. Never `if (ptr)`.
- Integers: compare explicitly: `if (count == 0)`.

---

## Control Flow

- Validate at the top and return early; the happy path runs straight down.
- At most three scopes deep in a function. Deeper logic becomes a helper.
- A function does one thing. Splitting is preferred to nesting.
- Prefer `for (;;)` with a plain `break` to a compound loop condition:

```c
while (last > root) {
	if (is_separator(path.address[last - 1]) == false) {
		break;
	}

	--last;
}
```

---

## Error Handling

- A function that can fail says so in its return value: `false`, `NULL`,
  zero, or an empty value such as `(Text){0}`. Error details never go in
  the return value.
- The reason goes in the operating system's error slot: `errno` on POSIX,
  `SetLastError` on Windows. Callers read it there.
- Use portable error codes the project maps to each platform's native value
  (`EINVAL` / `ERROR_INVALID_PARAMETER`), not raw platform codes.
- **Failing is one statement.** The project has a helper that sets the
  error and evaluates to the return value. The examples here call it
  `fail(Error, Value)`; use whatever the project has.
- Setting the success code on purpose is a valid signal. A function that
  returns empty both at the end and on failure clears the error at the end,
  so the caller can tell the two apart.
- Out-parameters are written only on success.

```c
void *
queue_peek(const Queue *const queue)
{
	if (queue == NULL) {
		return fail(E_PARAMETER, NULL);
	}

	if (queue->count == 0) {
		return fail(E_EMPTY, NULL);
	}

	return slot_address(queue, queue->head);
}
```

---

## Overflow

Overflow is taken seriously. Wrapped arithmetic on a size is a memory
safety bug, not an edge case.

- **No unchecked arithmetic on sizes, counts, offsets or indices.** Every
  `+`, `-`, `*`, `/`, `%`, rounding and `++`/`--` goes through a checked
  helper that returns `bool`, reports overflow through the error slot, and
  writes its result only on success.
- **Conversions are checked both ways:** `int` ↔ `size_t`,
  `size_t` → `DWORD`, and so on. Where the type widths make a check
  impossible to fail, compile it out with a preprocessor width comparison
  instead of deleting it.
- **`count * size` is checked before allocating**, never after.
- **API results are checked before use:** a negative `int` from `vsnprintf`
  or a zero from `WideCharToMultiByte` is a failure, not a length.
- **Raw arithmetic is allowed only where an invariant already bounds the
  values**, such as an offset that can never pass a capacity checked
  earlier. A comment names the invariant. A caller's input is never
  bounded, so a fast unchecked helper never sees it.
- **Tests cover the edges:** `0`, `1`, `SIZE_MAX`, and the values either
  side of a page or power-of-two boundary.

```c
static inline bool
size_multiply(size_t *const product,
              const size_t  multiplicand,
              const size_t  multiplier)
{
	if (multiplier != 0 && multiplicand > (SIZE_MAX / multiplier)) {
		return fail(E_OVERFLOW, false);
	}

	if (product != NULL) {
		*product = multiplicand * multiplier;
	}

	return true;
}
```

```c
static inline bool
size_to_int(int *const value, const size_t size)
{
#if ((SIZE_MAX) > (INT_MAX))
	/* A size_t no wider than an int always fits. */
	if (size > ((size_t)INT_MAX)) {
		return fail(E_OVERFLOW, false);
	}
#endif

	if (value != NULL) {
		*value = (int)size;
	}

	return true;
}
```

---

## Cleanup Without `goto`

Never use `goto`. Make teardown safe to run whatever happened, then run it
unconditionally:

- Put the object in its empty state before anything can fail, so `_close`
  works on every path.
- Where one function owns a temporary, record whether it was acquired and
  release it once at the end.

```c
static bool
print_message(const size_t size)
{
	char       static_buffer[256];
	char      *buffer  = static_buffer;
	const bool on_heap = (size > sizeof(static_buffer));

	if (on_heap) {
		buffer = malloc(size);

		if (buffer == NULL) {
			return fail(E_MEMORY, false);
		}
	}

	const bool success = render(buffer, size);

	if (on_heap) {
		free(buffer);
	}

	return success;
}
```

---

## Memory

- Arenas (reserve address space up front, commit pages as they are needed)
  suit code that allocates a lot or frees everything at once. They are a
  lot of machinery for code that rarely allocates; there, plain `malloc`
  and `free` are fine.
- Whatever the allocator, a function that allocates temporary memory says
  why in a comment when it is not obvious.

---

## Macros

- Guard every macro with `#ifndef` / `#endif`.
- Parenthesise every argument and the whole expansion.
- A macro that expands to statements wraps them in `do { } while (0)`.

```c
#ifndef ARRAY_SIZE
#define ARRAY_SIZE(Array) (sizeof(Array) / sizeof((Array)[0]))
#endif

#ifndef LOG_ERROR
#define LOG_ERROR(Format, ...)                                 \
	do {                                                   \
		log_write(LOG_LEVEL_ERROR,                     \
		          (Format)__VA_OPT__(, ) __VA_ARGS__); \
	} while (0)
#endif
```

---

## Portability

```c
#ifdef _WIN32
/* Win32 */
#elifdef __APPLE__
/* macOS */
#elifdef __linux__
/* Linux */
#else
#error "No support for this platform."
#endif
```

- Fail the build with `#error` on an unknown platform instead of guessing.
- Text is UTF-8 inside the program. Convert to and from UTF-16 only where a
  Windows API needs it, and call the `W` functions, never the `A` ones.
- Functions that wrap Win32 may use Win32 types (`DWORD`, `HANDLE`, `BOOL`).
  Library interfaces use standard C types (`bool`, `size_t`, `uint32_t`).
- Prefer `<stdint.h>` fixed-width types where the width matters.

### CRT or `Rtl`/`Nt`

- **Ordinary applications:** use the CRT (`memcpy`, `memset`, `malloc`).
  Compatibility and less code win.
- **Minimal executables with few dependencies:** use the `Rtl*` and `Nt*`
  functions, mostly from ntdll, instead of the CRT.

---

## What Not to Do

- No `!`, anywhere.
- No `if (ptr)`; compare with `NULL`.
- No unchecked arithmetic on sizes, and no unchecked narrowing.
- No `goto`.
- No `//` comments.
- No braceless blocks.
- No lines past 80 columns; no spaces for indentation.
- No `make_*` that can fail, and no fallible `_init`.
- No inventing struct fields: ask when the layout is not clear from context.
- No explaining basic C to this user.
