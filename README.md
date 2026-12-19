# uedit

[![CodeFactor](https://www.codefactor.io/repository/github/octetta/uedit/badge)](https://www.codefactor.io/repository/github/octetta/uedit)

A single-header C library for interactive line editing in the terminal.
Drop `uedit.h` into your project and get cursor movement, insert/delete,
multi-line history, inline ghost suggestions, Tab completion, live status bars,
and async event wakeups with zero dependencies.

## Features

- **Single-header, zero dependencies:** drop `uedit.h` into any C/C++ project.
- **Cross-platform:** native support for Linux, macOS, and Windows (VT100 + Win32 Console).
- **Multi-line history:** circular buffer (100 entries by default, configurable via `uedit_config_history`), load/save to disk, and optional Fish-style inline history hints.
- **Inline ghost hints (`hint_cb`):** dim suggestions after the cursor (`Right Arrow` / `Ctrl+F` to accept) plus optional non-inserted descriptions.
- **Tab completion (`complete_cb`):** unique match insertion, longest common prefix expansion, and columned/described candidate listings.
- **Dynamic prompts & bottom status bar:** optional `prompt_cb`, dim right-aligned `rprompt_cb`, and 1-line bottom `status_cb` below the entry row.
- **Event-loop friendly:** wake on a POSIX file descriptor (`select`) or Windows waitable `HANDLE` (`WaitForMultipleObjects`), print async logs cleanly above the prompt with `uedit_println()`, and return `UEDIT_EV_NONE / REDRAW / SUBMIT / CANCEL`.
- **Instant resize & long lines:** wakes immediately on `SIGWINCH` (POSIX) or `WINDOW_BUFFER_SIZE_EVENT` (Windows), cleans wrapped rows, and horizontally scrolls lines wider than the terminal with `<` / `>` edge markers.
- **Bracketed paste:** preserves multi-line pastes cleanly.

*this is an intentionally low-feature option that scratches my own itch*
If you need more features or better written code, I **highly** recommend
one of these two projects:

- [`linenoise`](https://github.com/antirez/linenoise)
- [`bestline`](https://github.com/jart/bestline)

## Quick Usage

```c
#include "uedit.h"

// optional: change history size (default is 100)
uedit_config_history(250);
char buf[1024];
int r = uedit("> ", buf, sizeof(buf));
```

`uedit` blocks until the user presses Enter or Ctrl-D.

**Returns** the number of characters in `buf` on Enter (`>= 0`), `-1` on Ctrl-D / EOF.

## API

### Classic API (backwards-compatible)

```c
typedef void (*uedit_event_cb)(void *user);

int uedit(const char *prompt, char *buf, int max_line);

int uedit_with_event(const char *prompt,
                     char *buf,
                     int max_line,
                     int event_fd,
                     void *event_handle,
                     uedit_event_cb on_event,
                     void *event_user);

void uedit_config_history(int n);
int  uedit_load_history(const char *filename);
int  uedit_save_history(const char *filename);
```

### Extended API (`uedit_opts_t` + `uedit_read`)

```c
typedef enum {
    UEDIT_EV_NONE   = 0, /* handled silently unless output was printed */
    UEDIT_EV_REDRAW = 1, /* redraw prompt / rprompt / status / line */
    UEDIT_EV_SUBMIT = 2, /* submit current buffer immediately */
    UEDIT_EV_CANCEL = 3  /* abort uedit_read with -1 */
} uedit_event_action_t;

typedef struct {
    const char       *prompt;        /* static left prompt (default "# ") */
    uedit_prompt_cb   prompt_cb;     /* optional dynamic left prompt */
    uedit_prompt_cb   rprompt_cb;    /* optional dim right-aligned status */
    uedit_prompt_cb   status_cb;     /* optional 1-line status bar below prompt */
    int               event_fd;      /* POSIX selectable fd, or -1 */
    void             *event_handle;  /* Windows waitable HANDLE, or NULL */
    uedit_event_ex_cb on_event;      /* optional async event callback */
    uedit_hint_cb     hint_cb;       /* optional inline ghost hint callback */
    uedit_complete_cb complete_cb;   /* optional Tab completion callback */
    int               history_hints; /* 1 = fallback to matching history ghost */
    void             *user;          /* opaque pointer passed to callbacks */
} uedit_opts_t;

void uedit_opts_init(uedit_opts_t *opts, const char *prompt);
int  uedit_read(const uedit_opts_t *opts, char *buf, int max_line);

/* Helper for printing async lines cleanly above the prompt inside on_event: */
void uedit_println(uedit_ctx_t *ctx, const char *text);

/* Helper for adding candidates inside complete_cb: */
int  uedit_completions_add(uedit_completions_t *c, const char *text, const char *desc);
```

- On Linux/macOS, pass a selectable `event_fd`, or `-1` if unused.
- On Windows, pass a waitable `HANDLE` as `event_handle`, or `NULL` if unused.
- All callbacks run on the same thread that called `uedit_read()`; no background thread is created.

## How Suggestions & Completion Work

`uedit.h` itself has **no** built-in command list and **never** touches the filesystem. Instead, it delegates context-aware suggestions and completion to two optional callbacks so any application (REPL, debugger, shell, SQL client, synth) can complete whatever makes sense at the cursor:

1. **Inline ghost hints (`hint_cb`):**
   - Called on every refresh when the cursor is at the end of the line.
   - Inspects `buf[0..cur]` and optionally fills two strings:
     - `accept_out`: text appended in dim gray that the user can accept with **`Right Arrow`** or **`Ctrl+F`** (e.g., the rest of a command name or filename).
     - `desc_out`: informational dim text shown next to `accept_out` that is **never** inserted (e.g., `-- set filter cutoff` or `(dir)`). You can leave `accept_out` empty and set only `desc_out` to show a live argument hint after a command + space.
   - If `hint_cb` returns `0` (or is `NULL`) and `history_hints = 1`, `uedit` falls back to suggesting the most recent matching line from history.

2. **Tab completion (`complete_cb`):**
   - Called when the user presses **`Tab`** anywhere in the line.
   - Your callback looks backwards from `cur` to find the token being edited (a command word, a `-flag`, a filename inside quotes/brackets, etc.) and sets:
     - `out->replace_start`: byte offset in `buf` where that token begins (so `uedit` only replaces `buf[replace_start..cur]`, leaving everything before it untouched).
     - `out->append_space`: `1` to add a trailing space on a unique match, `0` if you want to stay inside the token (such as a directory path ending in `/`).
   - Push candidates with `uedit_completions_add(out, text, desc)`:
     - **1 match:** immediately replaces `buf[replace_start..cur]` with `text`.
     - **Multiple matches:** extends to the longest common prefix; pressing `Tab` again prints the candidate list (with dim descriptions if provided) above the prompt.

### Recipe: Context-Aware Filename Completion

Because `complete_cb` receives the whole buffer and cursor offset, you can switch completion modes based on what the user is typing — for example, completing filenames whenever the cursor is inside `[...]` (or after a keyword like `load `):

```c
#include <dirent.h>
#include <sys/stat.h>

static int complete_path(const char *prefix, int replace_start, uedit_completions_t *out) {
    char dir_path[512];
    const char *slash = strrchr(prefix, '/');
    const char *bslash = strrchr(prefix, '\\');
    if (bslash && (!slash || bslash > slash)) slash = bslash;
    const char *base = slash ? slash + 1 : prefix;
    size_t dir_len = slash ? (size_t)(slash - prefix + 1) : 0;

    if (slash) snprintf(dir_path, sizeof(dir_path), "%.*s", (int)dir_len, prefix);
    else       snprintf(dir_path, sizeof(dir_path), ".");

    DIR *d = opendir(dir_path);
    if (!d) return 0;

    out->replace_start = replace_start;
    out->append_space = 0; /* keep cursor inside path/brackets */

    size_t blen = strlen(base);
    struct dirent *ent;
    while ((ent = readdir(d)) != NULL && out->count < UEDIT_MAX_COMPLETIONS) {
        const char *name = ent->d_name;
        if (strcmp(name, ".") == 0 || strcmp(name, "..") == 0) continue;
        if (blen == 0 && name[0] == '.') continue;
        if (blen > 0 && strncmp(name, base, blen) != 0) continue;

        char full[640], cand[128];
        if (slash) snprintf(full, sizeof(full), "%.*s%s", (int)dir_len, prefix, name);
        else       snprintf(full, sizeof(full), "%s", name);

        struct stat st;
        int is_dir = (stat(full, &st) == 0 && S_ISDIR(st.st_mode));
        snprintf(cand, sizeof(cand), is_dir ? "%s/" : "%s", full);
        uedit_completions_add(out, cand, is_dir ? "dir" : "file");
    }
    closedir(d);
    return out->count;
}
```

You can also call the exact same `complete_path()` helper from `hint_cb` and return `comp.items[0].text + prefix_len` in `accept_out` to get live inline filename ghost hints as you type.

## Extended Example (Hints, Completion, Status Bar, Async Events)

```c
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include "uedit.h"

static void status_bar(char *out, size_t cap, void *user) {
    (void)user;
    snprintf(out, cap, "ready | Tab: complete | Right: accept | Ctrl-D: quit");
}

static int complete_cmd(const char *buf, int cur, uedit_completions_t *out, void *user) {
    (void)user;
    static const char *cmds[] = { "help", "history", "status", "quit", NULL };
    out->replace_start = 0;
    out->append_space = 1;
    for (int i = 0; cmds[i]; i++) {
        if (strncmp(cmds[i], buf, (size_t)cur) == 0) {
            uedit_completions_add(out, cmds[i], "command");
        }
    }
    return out->count;
}

static uedit_event_action_t drain_event(uedit_ctx_t *ctx, void *user) {
    int fd = *(int *)user;
    char tmp[64];
    while (read(fd, tmp, sizeof(tmp)) > 0) {}
    uedit_println(ctx, "[event serviced]");
    return UEDIT_EV_REDRAW;
}

int main(void) {
    int pipefd[2];
    char line[256];
    if (pipe(pipefd) != 0) return 1;
    fcntl(pipefd[0], F_SETFL, fcntl(pipefd[0], F_GETFL, 0) | O_NONBLOCK);
    fcntl(pipefd[1], F_SETFL, fcntl(pipefd[1], F_GETFL, 0) | O_NONBLOCK);

    uedit_opts_t opts;
    uedit_opts_init(&opts, "> ");
    opts.status_cb = status_bar;
    opts.complete_cb = complete_cmd;
    opts.event_fd = pipefd[0];
    opts.on_event = drain_event;
    opts.user = &pipefd[0];

    while (uedit_read(&opts, line, sizeof(line)) >= 0) {
        if (strcmp(line, "quit") == 0) break;
        printf("command: %s\n", line);
    }

    close(pipefd[0]);
    close(pipefd[1]);
    return 0;
}
```

On Windows, pass a waitable object such as a manual-reset event created with
`CreateEvent` as `event_handle`. Non-key console input records (mouse, focus,
resize) are drained automatically so `event_handle` wakes without blocking.

## Keybindings

| Key | Action |
|-----|--------|
| Left / Right (or Ctrl-B / Ctrl-F) | Move cursor (Right / Ctrl-F at end-of-line accepts ghost hint) |
| Alt-Left / Alt-Right (or Ctrl-Left / Ctrl-Right, Alt-B / Alt-F) | Jump by word |
| Home / End (or Ctrl-A / Ctrl-E) | Jump to start / end of line |
| Up / Down | Cycle through command history |
| Tab | Complete current token / list candidates / accept ghost hint |
| Backspace / Delete | Delete character |
| Ctrl-W | Delete previous word / path segment |
| Ctrl-U | Clear entire line |
| Ctrl-K | Kill text from cursor to end of line |
| Ctrl-L | Clear screen and redraw prompt |
| Ctrl-D | Delete character at cursor, or EOF if line is empty |
| Enter | Confirm |

## Building

No build step required — just include the header. Compile your program as usual:

```sh
cc -o myapp myapp.c
```

## Notes

- History management: History is a circular buffer. It is shared across all `uedit()` / `uedit_read()` calls in the same program.
- Buffer safety: `max_line` should be the full size of your buffer. At most `max_line - 1` characters will be stored.
- Character support: Only printable ASCII (32–126) is accepted during normal typing (bracketed paste also preserves newlines). Multibyte / Unicode input is not supported.
