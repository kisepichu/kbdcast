# kbdcast

[日本語](README.ja.md)

Deterministic terminal recordings with a keystroke overlay, driven by tape files.

![Typing in vim with the keystroke strip below the screen](examples/vim.gif)

Recorded from [`examples/vim.tape`](examples/vim.tape) with the three commands below, passing `--last-frame-duration 0.5` to `agg`.

```sh
kbdcast rec demo.tape > demo.cast
kbdcast overlay demo.cast > demo.keys.cast
agg demo.keys.cast demo.gif
```

`kbdcast rec` runs a command in a PTY from a tape file and writes an [asciicast v3](https://docs.asciinema.org/manual/asciicast/v3/) recording (with `i` input events) to stdout. `kbdcast overlay` renders those keystrokes into a one-row strip below the terminal, ready for [agg](https://github.com/asciinema/agg) to convert to GIF.

`kbdcast overlay` also accepts any asciicast v3 file with input events (such as recordings from `asciinema rec --capture-input`).

Tested on Linux (`x86_64`).

## Install

Requires [mise](https://mise.jdx.dev/). `mise.toml` pins Emela, Bun, and `agg`.

```sh
git clone https://github.com/kisepichu/kbdcast.git
cd kbdcast
mise install
ln -s "$PWD/bin/kbdcast" ~/.local/bin/kbdcast
```

`bin/kbdcast` runs this checkout with its pinned toolchain while keeping your working directory and `PATH`: the tape and cast paths you pass are resolved from your working directory, and the `run` command is found on your `PATH`.

## Tape format

```text
" vim demo
set size 80x24
set typing 60ms
set pause 500ms
run vim notes.md
wait /notes\.md
> ihello<Esc>
sleep 1s
> :wq<CR>
```

See [`examples/`](examples/) for runnable tapes.

| Line                     | Meaning                                              | Default |
| ------------------------ | ---------------------------------------------------- | ------- |
| `" ...`                  | Comment                                              |         |
| `set size <cols>x<rows>` | Terminal dimensions (before `run`)                   | `80x24` |
| `set typing <dur>`       | Delay after each key                                 | `50ms`  |
| `set pause <dur>`        | Delay after each `>` line                            | `0ms`   |
| `set timeout <dur>`      | Timeout for `wait`                                   | `10s`   |
| `run <command...>`       | Command to record (exactly once)                     |         |
| `wait /<regex>`          | Wait until the pattern appears on screen             |         |
| `> <keys>`               | Send keys in Vim notation (`<CR>`, `<Esc>`, `<C-c>`) |         |
| `sleep <dur>`            | Wait (`<n>ms` or `<n>s`)                             |         |

- `run` executes directly (no shell) in the tape's directory with a controlling TTY, so `/dev/tty` prompts and `<C-c>` work out of the box (do not wrap commands in `setsid -c`).
- Recording time advances only during `sleep`, `typing`, and `pause`, not during `wait`.

## Keystroke strip

Keys are rendered in Vim notation (`␣` for space) on an extra row below the screen. Keystrokes separated by 0.5s or more are separated by a space (e.g. `<Esc><Esc> ]u k g2 <CR>`), and the strip clears 1.5s after the last key.

## Rendering GIFs with agg

`bin/kbdcast` does not put `agg` on your `PATH`. To use the same version outside this checkout, pin it in your project's `mise.toml` (the musl build avoids the glibc build's GLIBC 2.38 requirement):

```toml
[tools]
"github:asciinema/agg" = { version = "1.9.0", asset_pattern = "agg-x86_64-unknown-linux-musl" }
```

`agg`'s default fonts do not include color emoji. If your terminal output uses them, pass a directory containing `NotoColorEmoji.ttf` via `--font-dir`:

```sh
mkdir -p ~/.cache/kbdcast-fonts
curl -fsSL -o ~/.cache/kbdcast-fonts/NotoColorEmoji.ttf \
  https://github.com/googlefonts/noto-emoji/raw/v2.047/fonts/NotoColorEmoji.ttf
agg --font-dir ~/.cache/kbdcast-fonts demo.keys.cast demo.gif
```

## Development

Written in [Emela](https://github.com/emela-lang/emela). See [`AGENTS.md`](AGENTS.md) for conventions, [`docs/superpowers/specs/`](docs/superpowers/specs/) for specs, and [`friction/`](friction/) for language friction notes collected while building this project.
