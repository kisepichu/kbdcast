# kbdcast

[English](README.md)

tape ファイルからターミナルの操作を決定的に録画し、押したキーのオーバーレイを焼き込むツール。

![vim で入力し、画面の下の帯に押したキーが出る様子](examples/vim.gif)

[`examples/vim.tape`](examples/vim.tape) を下の 3 つのコマンドで GIF にしたもの（`agg` には `--last-frame-duration 0.5` を付けた）。

```sh
kbdcast rec demo.tape > demo.cast
kbdcast overlay demo.cast > demo.keys.cast
agg demo.keys.cast demo.gif
```

`kbdcast rec` は tape に沿って PTY 上でコマンドを実行し、入力イベント（`i`）付きの [asciicast v3](https://docs.asciinema.org/manual/asciicast/v3/) を標準出力に書き出す。`kbdcast overlay` はそのキー入力をターミナルの下に足した 1 行の帯として描画し、[agg](https://github.com/asciinema/agg) で GIF に変換できる形にする。

`kbdcast overlay` は、入力イベントを含む任意の asciicast v3 ファイル（`asciinema rec --capture-input` で録画したものなど）にも使える。

Linux（`x86_64`）で動作確認済み。

## インストール

[mise](https://mise.jdx.dev/) が必要。Emela・Bun・`agg` のバージョンは `mise.toml` で固定している。

```sh
git clone https://github.com/kisepichu/kbdcast.git
cd kbdcast
mise install
ln -s "$PWD/bin/kbdcast" ~/.local/bin/kbdcast
```

`bin/kbdcast` は呼び出し元の作業ディレクトリと `PATH` を保ったまま、このリポジトリで固定したツールチェインを使って CLI を実行する。そのため、引数に渡す tape と cast のパスは呼び出し元の作業ディレクトリから解決され、`run` のコマンドは呼び出し元の `PATH` から探される。

## tape の書式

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

実行できる例は [`examples/`](examples/) にある。

| 行                       | 意味                                             | 既定値  |
| ------------------------ | ------------------------------------------------ | ------- |
| `" ...`                  | コメント                                         |         |
| `set size <cols>x<rows>` | ターミナルのサイズ（`run` より前）               | `80x24` |
| `set typing <dur>`       | 1 キーごとの待ち時間                             | `50ms`  |
| `set pause <dur>`        | `>` の行ごとの待ち時間                           | `0ms`   |
| `set timeout <dur>`      | `wait` のタイムアウト                            | `10s`   |
| `run <command...>`       | 録画するコマンド（ちょうど 1 回）                |         |
| `wait /<regex>`          | 画面にパターンが現れるまで待つ                   |         |
| `> <keys>`               | Vim 表記でキーを送る（`<CR>`、`<Esc>`、`<C-c>`） |         |
| `sleep <dur>`            | 待つ（`<n>ms` または `<n>s`）                    |         |

- `run` はシェルを通さず、tape のあるディレクトリで制御 TTY 付きで直接起動する。`/dev/tty` からの入力や `<C-c>` もそのまま動く（`setsid -c` で包む必要はない）。
- 録画時刻は `sleep`・`typing`・`pause` の間だけ進み、`wait` の間は進まない。

## キー表示の帯

押したキーは画面の下に追加した 1 行に Vim 表記で表示される（空白は `␣`）。0.5 秒以上空いたキー入力の間には空白が入り（例: `<Esc><Esc> ]u k g2 <CR>`）、最後の入力から 1.5 秒後に消える。

## agg での GIF 生成

`bin/kbdcast` は `agg` を `PATH` に置かない。このリポジトリの外で同じ版を使うには、使う側のプロジェクトの `mise.toml` で固定する（glibc 版は GLIBC 2.38 以上が要るため、musl 版を選ぶ）。

```toml
[tools]
"github:asciinema/agg" = { version = "1.9.0", asset_pattern = "agg-x86_64-unknown-linux-musl" }
```

`agg` の既定フォントにはカラー絵文字が含まれていない。ターミナルの出力に絵文字を含む場合は、`NotoColorEmoji.ttf` を置いたディレクトリを `--font-dir` に指定する。

```sh
mkdir -p ~/.cache/kbdcast-fonts
curl -fsSL -o ~/.cache/kbdcast-fonts/NotoColorEmoji.ttf \
  https://github.com/googlefonts/noto-emoji/raw/v2.047/fonts/NotoColorEmoji.ttf
agg --font-dir ~/.cache/kbdcast-fonts demo.keys.cast demo.gif
```

## 開発

[Emela](https://github.com/emela-lang/emela) で書いている。規則は [`AGENTS.md`](AGENTS.md)、設計仕様は [`docs/superpowers/specs/`](docs/superpowers/specs/)、開発中に Emela で詰まった記録は [`friction/`](friction/) にある。
