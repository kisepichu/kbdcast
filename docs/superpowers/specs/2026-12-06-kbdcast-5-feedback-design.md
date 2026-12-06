# サブプロジェクト 5: 使ってみての改善（mxt の demo から）

## 1. 目的

mxt（kisepichu/mxt）の README の demo を kbdcast で作ったときに、足りない所が 6 つ見つかった（user の報告、2026-12-06）。それを直す。どれも、全体設計の方針（tape の時間、`i` イベントだけからキーを出すこと）の範囲に収まる。

## 2. 決定

| 報告 | 決定 |
|---|---|
| 子のプロセスに制御端末が無い（`/dev/tty` が ENXIO） | pty-bun で、terminal を `Bun.spawn` の options の中に書く形にする（§3） |
| 帯の中の文が `<Space>` だらけ | 修飾の無い Space の印を `␣`（U+2423）にする（§4） |
| キーのまとまりの区切りが無い | 前の印から 500 ms 以上空いたら、帯の中に空白を 1 つ入れて区切る（§4） |
| `>` の行の後に決まった間が欲しい | `set pause <dur>` を足す。既定は 0ms（§5） |
| 他の repo から呼べない | `bin/kbdcast` を足す。PATH に link して使う（§6） |
| agg の絵文字の font | README に `--font-dir` のことを書く（§7） |
| （直す途中で見つけた）終わりの後の `wait` と `sleep` が、終わりの見える時刻で通ったり落ちたりする | 後に `>` の行が無ければ録画を終える。残った `wait` は残った画面で確かめ、`sleep` は何もしない（§3） |

採らなかった案:

- 空白をそのまま出し、まとまりごとに帯の箱を分ける: mxt の tape の `<Space>m` では、空白が箱の端の余白と見分けられない。`…` の置き方の規則も増える。
- 区切りの時間を tape から取る（`typing` より長い間）: overlay は cast だけを読む。`i` イベントの間だけで決める（全体設計 §15「キーの出どころ」）。
- `bin/kbdcast` で、build した `main.mjs` を bun で直に起動する: Emela 0.28.2 の `main.mjs` は、直に起動しても `main` を走らせない（0.29.0 の emela #725 で入った）。0.28.2 で直に起動するには emela の launcher を写すことになり、emela の中の取り決めに頼ってしまう。

## 3. 制御端末

- 原因: Bun の既知のバグ（oven-sh/bun#33237）。`new Bun.Terminal(...)` で作った terminal を `Bun.spawn` に渡すと、子は setsid も TIOCSCTTY もせず、親の session に残る。`Bun.spawn(argv, { terminal: { cols, rows, data, exit } })` と options の中に書く形なら、子は新しい session の leader になり、PTY が制御端末になる。
- bun 1.4.3 で確かめたこと（2026-12-06、`/tmp/ctty/probe.mjs`）:

  | 形 | `ps` の TT | SID | `/dev/tty` |
  |---|---|---|---|
  | 今の形 | `?` | 親のもの | ENXIO |
  | options の中に書く形 | `pts/N` | 子の PID | 開ける |

- 直し方: `pty-bun/src/pty.mjs` の `open` を、options の中に書く形にする。書き込みと close には `process.terminal` を使う。`exit` の callback は、この形では子が終わって PTY が閉じたときに来る。今の drain（`DRAIN_MS`）の仕組みは、端末を開いたまま残る孫のために残す。
- 振る舞いの変化: `<C-c>` が、端末の foreground の process group への SIGINT として届くようになる（今は文字として読まれるだけ）。
- 振る舞いの変化: `run setsid -c …` はもう要らない。付けると起動の直後に終わる。子が既に session の leader なので、`setsid` は fork し（`-w` が無ければ親はすぐに終わる）、孫の TIOCSCTTY は EPERM で失敗する（PTY は最初の session の制御端末になっている）。mxt の `demo/demo.tape` と `demo/login.tape` は、kbdcast を上げるときに `setsid -c` を外す。
- 終わりの伝わり方の変化: これまでは `exit` の callback が来ず、終わりは子が終わってから `DRAIN_MS`（100 ms）後に伝わっていた。この形では、PTY が閉じたときにすぐ伝わる。そのため `examples/shell.tape`（`> kbdcast<CR>` の後に `wait /hi kbdcast`）が、`>` の行の typing の間に終わりを見て失敗するようになった。`> q<CR>` の後に `sleep` が続く tape も同じ。この競合は前からあり、`set typing` が 100 ms 以上なら起きていた。
- そこで、終わりの扱いを時間に依らないものにする（`Recorder.run_tape`）。`>` か `sleep` の行の途中でアプリが終わったとき、その後に `>` の行が無ければ、どこで終わりが見えても録画を終える（これまでは「その後に端末を動かす行が無ければ」）。後に残った `wait` は、アプリが残した画面を見て、パターンがあれば通り、無ければその `wait` の行で失敗する。後に残った `sleep` は、読むものが無いので何もせず、cast にもイベントを足さない（最後の frame は agg の `--last-frame-duration` が残す）。後に `>` の行があれば、どこで終わりが見えても失敗する（揺れるのはエラーの行番号だけ）。`wait` の途中で終わったときは、これまでどおり失敗する。
- この規則では、最後の `>` の行の後に `sleep` だけが続く tape（`>` の行が無い tape も）で、アプリが 0 でない終了コードで落ちても、録画は成功する（cast の `x` に終了コードが残る）。これまでも、最後の行の `sleep` の間に落ちれば成功だったので、落ちたことを見つける仕組みではなかった。`<C-c>` の 130 のように意図した 0 以外の終了もあるので、失敗にはしない。

## 4. キーの帯

印:

- `Key(k)`: k が修飾の無い Space なら `␣`、ほかは `Key.Notation.print(k)`。`<S-Space>` などの修飾の付いた Space は `print` のまま。
- `Paste(_)` は `<Paste>`、`Unknown` は印にしない（4 と同じ）。

まとまり:

- `press(s, t, keys)`: 印の無い `press` は帯を変えない（4 と同じ）。印があれば、次のどれか。
  - 帯が見えていない（最後の印から `FADE_MS` 以上経った、または印が無い）: 帯を空にして、新しいまとまりを 1 つ始める。
  - 最後の印から `GAP_MS` 以上経った: 新しいまとまりを足す。
  - それ以外: 最後のまとまりの後ろに足す。
- 1 つの `press` の印（1 つの `i` イベントのキー）は、同じまとまりに入る。

```emela
pub const FADE_MS: Int = 1500
pub const GAP_MS: Int = 500
pub fn groups(s: Strip, at_ms: Int) -> List[List[String]]  # marks を置き換える。見えている間のまとまり
pub fn row(groups: List[List[String]], cols: Int) -> List[Cell]
```

`row`:

- 中身は、まとまりの中の印をつなぎ、まとまりの間に空白を 1 つ入れたもの。入りきらないときの規則は 4 の spec §5 と同じ。落とすのは、古い方からの印と区切りで、区切りも印と同じく 1 つずつ落とす。区切りが残りの先頭に来たときは、そのまま `" … " + …` になる（まとまりの境で切れたことが見える）。
- 例（cols は十分）: `[["<Esc>", "<Esc>"], ["]", "u"], ["k"], ["g", "2"], ["<CR>"]]` は ` <Esc><Esc> ]u k g2 <CR> `。
- 例（cols 12）: `[["a", "b", "c"], ["d", "e"]]` の ` abc de `（8 列）は入る。cols 7 では ` …c de `、cols 6 では ` … de `、cols 5 では ` …de `。

overlay（`src/overlay.emel`）は、`row(marks(…))` を `row(groups(…))` に変えるだけ。

## 5. `set pause`

- 文法: `set pause <dur>`。`set typing` と同じく、どこに置いてもよく、`run` より前なら最初から、後ならその後の行に効く。既定は `0ms`。
- 意味: `>` の行のキーをすべて送り、最後のキーの `typing` を待った後で、さらに pause の間、出力を読み続ける（`sleep` と同じ。cast の時刻も進む）。pause が 0 なら何もしない（今の cast と同じになる）。後に続く `sleep` とは足し算になる。
- pause の途中でアプリが終わったときは、その `>` の行の途中で終わったのと同じに扱う（最後の、端末を動かす行なら録画の終わり）。
- 型: `Tape` に `pause: Duration`、`Step` に `SetPause(Int, Duration)`。
- `<dur>` の誤りの message は、`set typing` と同じ形で `set pause` を頭に付ける。

## 6. `bin/kbdcast`

- bash の script。repo の `bin/kbdcast` を PATH の上のディレクトリに symlink して使う。
- 動き:
  1. 自分の実体（`readlink -f`）から repo の場所を決める。
  2. `mise -C <repo> which emela` と `mise -C <repo> which bun` で、repo で固定した道具の絶対パスを得る。PATH は変えない。そうしないと、tape の `run` のプロセスまで kbdcast の道具（node、`RUSTUP_TOOLCHAIN` など）で動き、呼んだ repo で固定した道具が黙って置き換わる。呼んだ所の cwd も変えないので、tape と cast のパスは呼んだ所から読む。
  3. `EMELA_JS_HOST=<bun> <emela> run <repo>/cli -- "$@"`。stdout はそのまま。stderr からは、emela 自身が書く 2 種類の行（ld.so の `weak version 'GLIBC_…' not found`、program を起動する前の ``running `…` ``）だけを落とす。終了コードは `emela run` のもの。tape の `run` のプロセスにも渡る環境変数は `EMELA_JS_HOST` だけ。
- 回り道: 0.28.2 で直に起動できないために、`emela run` の行を落としている。friction のメモに記録し、`# FRICTION(NNN)` を付ける。Emela を 0.29 に上げるときに、`emela build` と `bun main.mjs` に変える。
- agg は含めない。README に、使う側の `mise.toml` での固定のしかたを書く。

## 7. README

repo の直下に `README.md`（日本語）を作る。中身:

- 何をするか（tape から、押したキーを焼き込んだ GIF を作る）と、全体の流れ（`rec`、`overlay`、agg）
- 要るもの（mise）と、`bin/kbdcast` の入れ方
- tape の書き方（短い例と、全体設計 §6 へのリンク）
- agg: 1.9.0 の musl 版を mise で固定する行（glibc 版は GLIBC 2.38 を要る）
- 絵文字: agg の既定の font には色の付いた絵文字が無く、単色になったり崩れたりする。Noto Color Emoji（`NotoColorEmoji.ttf`）を置いたディレクトリを `agg --font-dir` に渡す

## 8. テスト

| 対象 | 確かめること |
|---|---|
| pty-bun | 子が `/dev/tty` に書いたものが出力に来る。`sleep` に `\x03` を書くと、終了コードが 130（SIGINT） |
| 帯 | `␣` と、修飾の付いた Space。区切りの境（`GAP_MS` の 499 と 500）。帯が消えた後の press は新しいまとまり。1 つの press の印は同じまとまり。§4 の `row` の例 |
| overlay | 性質テストを `groups` に合わせる |
| tape | `set pause` を `run` の前と後に書いたとき。誤った `<dur>` の message |
| recorder | `TestDriver` で、pause のあとに `idle(pause)` が来ること、pause 0 では来ないこと、pause の途中の終了。終わりの後に `wait`、`sleep`、`set` だけが残るとき、録画を終えて残りの行を呼ぶこと。間に `wait` や `sleep` があっても、後の `>` の行で失敗すること |
| LiveDriver | 終わりの後の `wait` が、残った画面にパターンがあれば通り、無ければその行で `Exited` になること。終わりの後の `sleep` が cast に何も足さないこと |
| smoke | `/dev/tty` から読む使い捨ての tape を `setsid` 無しで rec する。`bin/kbdcast` を別のディレクトリから呼び、stderr に emela の行が出ないこと、終了コード、tape の `run` のプロセスに kbdcast の道具が渡らないこと。使い捨ての vim の tape を GIF にし、帯の `␣` と区切りを frame で見る（`examples/vim.tape` は、このときは `<Esc>` から `:` まで 330 ms で、区切りが出なかった） |

## 9. 全体設計への反映

- §6 の tape の表に `set pause` の行を足す。§15 の「時間」の行に、既定 0 の pause を足したことを書く。
- §10 の「表示には tape と同じ vim 表記の printer を使う」に、修飾の無い Space は `␣` で、まとまりは空白で区切ることを足す。
- AGENTS.md の構成の表に `bin/` の行を足す。
