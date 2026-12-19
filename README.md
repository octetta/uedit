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
