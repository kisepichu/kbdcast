# kbdcast

端末アプリのデモ GIF を、操作を書いた tape から決定的に作る。押したキーは、画面の下に足した 1 行の帯に出る。

```mermaid
flowchart LR
  tape -- "kbdcast rec" --> cast -- "kbdcast overlay" --> keys[キーを焼き込んだ cast] -- agg --> GIF
```

Linux（x86_64）で確かめている。

## 入れ方

[mise](https://mise.jdx.dev/) を使う。Emela、Bun、agg の版は `mise.toml` で固定している。

```sh
git clone https://github.com/kisepichu/kbdcast.git
cd kbdcast
mise install
ln -s "$PWD/bin/kbdcast" ~/.local/bin/kbdcast   # PATH の上のディレクトリならどこでもよい
```

`bin/kbdcast` は、この checkout の cli を、`mise.toml` で固定した emela と bun で動かす。呼んだ所のディレクトリと PATH のまま動くので、tape と cast のパスは呼んだ所から読み、tape の `run` のコマンドは呼んだ repo の道具で動く。

## 使い方

```sh
kbdcast rec demo.tape > demo.cast              # tape を実行して録る
kbdcast overlay demo.cast > demo.keys.cast     # 押したキーを画面の下の帯に焼き込む
agg demo.keys.cast demo.gif                    # GIF にする
```

tape の例（`examples/` にもある）:

```text
" vim のデモ
set size 80x24
set typing 60ms
set pause 500ms
run vim notes.md
wait /notes\.md
> ihello<Esc>
sleep 1s
> :wq<CR>
```

- `run` のコマンドは tape のあるディレクトリで動き、端末を制御端末として持つ（`/dev/tty` から読むパスワードの入力も動く）。`setsid -c` は要らない。付けると起動の直後に終わる。
- `>` の行は vim の表記でキーを送る。1 キーごとに `set typing` の間（既定 50ms）、行の後に `set pause` の間（既定 0ms）待つ。
- `wait /<pattern>` は画面にパターンが出るまで待つ。`wait` の間は、cast の時刻は進まない。
- 文法のすべては[全体設計の §6](docs/superpowers/specs/2026-11-23-kbdcast-design.md#6-tape-言語)にある。

帯には、最後のキーから 1.5 秒以内のキーが vim の表記で並ぶ。空白は `␣` になる。0.5 秒以上空いたキーの間には、空白が 1 つ入る（`<Esc><Esc> ]u k g2 <CR>`）。

## agg

GIF にするのは [agg](https://github.com/asciinema/agg) 1.9.0。

kbdcast を使う側の repo で固定するなら、`mise.toml` に次の行を書く。glibc 版は GLIBC 2.38 以上を要るので、musl 版を選んでいる。

```toml
[tools]
"github:asciinema/agg" = { version = "1.9.0", asset_pattern = "agg-x86_64-unknown-linux-musl" }
```

### 絵文字

agg の既定の font には色の付いた絵文字が無い。そのため、絵文字が単色になったり、形が崩れたりする。[Noto Color Emoji](https://github.com/googlefonts/noto-emoji)（`fonts/NotoColorEmoji.ttf`）を置いたディレクトリを `--font-dir` に渡す。

```sh
mkdir -p ~/.cache/kbdcast-fonts
curl -fsSL -o ~/.cache/kbdcast-fonts/NotoColorEmoji.ttf \
  https://github.com/googlefonts/noto-emoji/raw/v2.047/fonts/NotoColorEmoji.ttf
agg --font-dir ~/.cache/kbdcast-fonts demo.keys.cast demo.gif
```

## 開発

[Emela](https://github.com/emela-lang/emela) で書いている。規則は [`AGENTS.md`](AGENTS.md)、設計は [`docs/superpowers/specs/`](docs/superpowers/specs/)、Emela で詰まった所の記録は [`friction/`](friction/) にある。
