# kbdcast 設計

- 日付: 2026-11-23
- 状態: 全体設計。サブプロジェクトごとの spec は、着手するときに別のファイルとして書く

## 1. 目的

kbdcast は、TUI などの端末アプリのデモ GIF を、操作を書いた tape から決定的に作るツールである。GIF には押したキーを表示する。

このプロジェクトには目的が 3 つある。

1. 製品: mxt の README に載せるようなデモ GIF を、キー表示付きで、同じ tape から何度でも作れるようにする。急ぎではない。
2. 学び: 関数型ドメインモデリング、型システム、アーキテクチャ、effect system を、実際のコードで身につける。
3. 貢献: Emela で書き、詰まった所を記録し、issue、proposal、Pome として Emela と ecosystem に返す。

## 2. 既存ツールとの関係

| ツール | できること | kbdcast との違い |
|---|---|---|
| asciinema-player 3.16 以降 | `keystrokeOverlay` で `i` イベントのキーを表示する（Web） | GIF にはならない |
| agg | asciicast を GIF にする（GPL-3.0 以降）。Noto CJK JP を同梱 | キー表示がない。kbdcast は最終段にそのまま使う |
| VHS | tape から GIF を作る。`Wait` は画面に対する regex | キー表示がない（README に記述がない）。tape の文法が vim 表記ではない |
| `asciinema rec --capture-input` | 手で操作して `o` と `i` を録る | 決定的ではない。kbdcast の入力にもなる |

kbdcast だけが持つ価値は「tape で決めた通りに録る」と「キー表示を GIF に焼き込む」の 2 点である。

## 3. 範囲

対象:

- 入力: kbdcast の tape と、`asciinema rec --capture-input` の cast
- 出力: キー表示を焼き込んだ asciicast v3。GIF にするのは agg。途中の cast（`i` イベント入り）も成果物として扱う
- ターゲット: Emela の JS ターゲットを Bun（`EMELA_JS_HOST=bun`）で動かす。native は後で、わざと詰まりに行く回として別に扱う

非目標（要るまで足さない）:

- MP4 や WebM の出力、自前の GIF エンコーダとラスタライザ
- Windows
- 録画中の端末の大きさの変更、環境変数の追加、VHS の Hide/Show にあたるもの
- GIF のバイト単位の一致。決定性は、画面の中身が同じになるところまでとする

## 4. 全体の流れ

```mermaid
flowchart LR
  tape --> rec[recorder: PTY]
  arec[asciinema rec -I] --> cast
  rec --> cast[(asciicast v3: o / i / x)]
  cast --> vt[VT emulator]
  cast --> kd[key codec]
  vt --> comp[overlay: 画面 + キー表示]
  kd --> comp
  comp --> kcast[(キー表示入りの cast)]
  kcast --> agg --> gif[GIF]
  vt -. wait とモードの追跡 .-> rec
```

CLI:

```sh
kbdcast rec demo.tape > demo.cast           # i イベント入り。asciinema-player でもそのまま見られる
kbdcast overlay demo.cast > demo.keys.cast  # キー表示を焼き込む
agg demo.keys.cast demo.gif
```

出力はすべてテキストなので、標準出力に書く。

## 5. 分割と順序

| 順 | サブプロジェクト | 中身 | 単体で得られるもの | 主に出る見込みの friction |
|---|---|---|---|---|
| 0 | 仕組み | AGENTS.md、`friction/`、`wish/`、`tools/check.ts`、hook、prek、レビュー用の skill、版の固定 | 以降の記録の土台 | 公式の Linux バイナリの glibc（friction 001） |
| R | regex | 汎用の正規表現の Pome | ecosystem への貢献 | 文字の扱い、Array と Map の性能 |
| 2 | key codec | Key、表記、encode、decode | tape のキー表記と overlay の表記 | enum の設計 |
| 3 | VT | parser、screen、幅の表、端末への返事 | `wait` と overlay の前提 | `Array.set` のコピー、幅の表、UTF-8 のストリーム |
| 1 | recorder | tape、Driver、pty、pty-bun、`kbdcast rec` | tape から cast を作る | host の境界、callback、Bytes |
| 4 | overlay | 合成、`kbdcast overlay` | agg を通して GIF | 長い cast での性能 |

順序の理由:

- tape のキー表記は 2 にある。キーの encode が依存するモードと、`wait` が見る画面は 3 にある。純粋な部品から作れば、どの段も最初から最終形になり、途中で意味を変える非互換を作らずに済む。
- R は外に依存しない純粋な library で、一番早く公開できる。kbdcast 本体のドメインに入る前に、よく知られた問題の上で friction の記録の流れを一度回す練習にもなる。
- 2 と 3 の開発中に使う実データは、`asciinema rec --capture-input` で mxt などを録って作る。

各サブプロジェクトは、着手するときに spec、plan、実装の順で回す。

## 6. tape 言語

### 例

```text
" vim のデモ
set size 80x24
set typing 60ms
run vim notes.md
wait /notes\.md
> ihello<Esc>
sleep 1s
> :wq<CR>
```

### 行の種類

| 行 | 意味 | 書ける位置 |
|---|---|---|
| 空行 | 無視する | どこでも |
| `" ...` | コメント（行頭が `"`） | どこでも |
| `set size <cols>x<rows>` | 端末の大きさ。既定は 80x24 | `run` より前 |
| `set typing <dur>` | 1 キーを送るたびに待つ時間。既定は 50ms | どこでも |
| `set timeout <dur>` | `wait` が待つ上限。既定は 10s | どこでも |
| `set pause <dur>` | `>` の行の後に待つ時間。既定は 0ms（5 の spec §5） | どこでも |
| `run <command...>` | 起動するコマンド | ちょうど 1 回 |
| `wait /<pattern>` | パターンが画面全体に現れるまで待つ | `run` より後 |
| `> <keys>` | vim 表記のキー列を送る | `run` より後 |
| `sleep <dur>` | 待つ | `run` より後 |

- `<dur>` は `<整数>ms` か `<整数>s` で、単位は省略できない。vim の `:sleep 500m` の `m` は分と紛らわしいのでエラーにし、`ms` を勧める。
- コマンドの行では、行頭の空白を無視する。

### キー表記（`>` の行）

- `>` の後の空白 1 つを区切りとし、その後ろを行末まで読む。2 つ目以降の空白は、空白のキーとして送る。キーが 1 つもない行はエラーにする。
- vim の `:help key-notation` に合わせる。名前は大文字と小文字を区別しない。
  - 特殊キー: `<CR>`（別名 `<Enter>`、`<Return>`）、`<Esc>`、`<Tab>`、`<BS>`、`<Del>`、`<Space>`、`<Up>`、`<Down>`、`<Left>`、`<Right>`、`<Home>`、`<End>`、`<PageUp>`、`<PageDown>`、`<Insert>`、`<F1>` からの F キー、`<lt>`
  - 修飾: `C-`、`M-`（別名 `A-`）、`S-`、`D-`（super）。重ねて書ける（`<C-S-x>`）。super は kitty keyboard protocol を足すまで送れず、`Unencodable` になる（2 の spec §6）
- 行末で Enter は送らない。mapping の右辺と同じく `<CR>` を明示する。
- vim と違う点は 1 つ: `<`、英数字と `-` の並び、`>` という形なのに名前を知らないもの（`<Ecs>`）はエラーにする。この形にならない `<`（`a < b`）は文字として送る。
- キー名の一覧と、修飾の組み合わせの規則（F キーの上限、`<S-a>` と `A` の関係など）は 2 の spec で決める。

### 時間の扱い

- 時間は書いた所だけで流れる。行と行の間には、`set pause` の他は何も足さない。cast の時刻もこの tape の時間で刻む。`wait` の間は進まず、`sleep`、`typing`、`pause` の間だけ進む（1 の spec §2）。
- `>` の行: キーを 1 つずつ、その時点の端末のモードで bytes にし、1 キーを 1 つの `i` イベントとして送る。送るたびに `typing` の分だけ待ち、最後のキーの後でさらに `pause` の分だけ待つ。待っている間も出力は読み続ける。
- `sleep`: 指定した時間、出力を読み続ける。
- `wait`: パターンが画面に現れた時点で次に進む。`timeout` を過ぎたら失敗し、行番号、パターン、その時点の画面を出す。
- パターンは `/` の後ろから行末まで。閉じの `/` は書かず、行末の空白もパターンに含む。構文は regex の Pome のもので、R の spec で決める。

### 開始と終了

- `run` の引数はシェル風に分ける（`'...'`、`"..."`、`\`）が、シェルは通さない。環境変数は kbdcast のものを引き継ぎ、`TERM=xterm-256color` を設定する。作業ディレクトリは tape のあるディレクトリにする。プロセスは新しい session を始め、端末を制御端末として持つ（`/dev/tty` を開ける。`<C-c>` は SIGINT になる。`setsid -c` を挟むと起動の直後に終わる。5 の spec §3）。
- 最後の行が終わったら録画を終える。プロセスが残っていれば終了させる。
- `>` か `sleep` の行の途中でプロセスが終了したとき、その後に `>` の行があればエラーにし、終了したときの行の番号を出す。無ければ、どこで終了が見えても録画を終える（`> :wq<CR>`）。後に残った `wait` は、プロセスが残した画面を見て、パターンが無ければその `wait` の行でエラーにする（`> exit<CR>` の後の `wait`）。後に残った `sleep` は何もしない。`wait` の途中で終了したときは、パターンがまだ現れていないので、エラーにする（5 の spec §3）。

## 7. Pome の構成

1 つの repo（`github.com/kisepichu/kbdcast`）に directory Pome を並べる。分け方は spec の `[module.pome]` が勧める「effect だけの Pome、ターゲット別の handler Pome、ターゲット別の entry Pome」に従う。

```text
kbdcast/
├── Pome.toml        github.com/kisepichu/kbdcast          core。@external を持たない
├── src/
│   ├── key.emel, key/{notation,encode,decode}.emel        (2)
│   ├── utf8.emel                                          UTF-8 のストリーム用デコーダ
│   ├── vt.emel, vt/{parser,screen,terminal,width}.emel     (3)
│   ├── cast.emel                                          asciicast v3 の読み書き (Std.Json)
│   ├── tape.emel, recorder.emel                           (1)
│   └── overlay.emel                                       (4)
├── test/
├── text/            github.com/kisepichu/kbdcast/text      (R) std に足りない String の関数。std に入ったら消す
├── regex/           github.com/kisepichu/kbdcast/regex     (R) 汎用の正規表現
├── pty/             github.com/kisepichu/kbdcast/pty       effect Pty の宣言だけ。全ターゲットで使える
├── pty-bun/         github.com/kisepichu/kbdcast/pty-bun   handler BunPty。targets = ["js"]
├── cli/             github.com/kisepichu/kbdcast/cli       main。[external] allow = [pty-bun]
├── wish/            理想のコード（src の外）
├── friction/        回り道の記録
├── tools/           check、lint、wish check
└── AGENTS.md
```

```mermaid
flowchart LR
  cli --> core[kbdcast core]
  cli --> bun[pty-bun]
  core --> pty
  core --> regex
  regex --> text
  bun --> pty
```

決めごと:

- `@external` は pty-bun（後で pty-native）にだけ置く。dependency の Pome については、`[external] allow` に無ければコンパイラが E0233 にする。core、text、regex、cli の中の `@external` は lint で止める。
- lint の対象は core、text、regex、cli の `src/`。`pty*/`（host を触る library）と `test/`（Test 用の handler や、テストで正解役として呼ぶ `@external` を置く）は対象外とする。
- 対象の中では、基盤レベルのキーワード（`effect`、`handler`、`layer`、`suspend`、`trait`、`impl`、`@external`、明示した `fails` と `uses`）を、`tools/lint/foundation.allow` に理由と一緒に登録したモジュールでだけ使える。それ以外の場所に出てきたら `FRICTION(NNN)` の印が要る。
- 兄弟の Pome は `[replace]` で参照する。汎用の Pome（text、regex、後の pty）は `emela-lang/x` の形で作り、x に出すときに source path を `github.com/emela-lang/x/<name>` に変える。出すのは user。
- PTY の寿命は handler の init と release に乗せる（`with BunPty(argv, size) { ... }`）。init でプロセスを起動し、release で止める。

## 8. ドメインモデル

### 方針

| 方針 | kbdcast での使い方 |
|---|---|
| Parse, don't validate | tape のパーサは、正しくない形を表現できない `Tape` を返す（`run` は 1 回だけ、`size` は `run` の前、steps は `run` の後） |
| 不正な状態を表現できなくする | Bool を並べずに enum を使う（`CursorKeys = Normal \| Application`）。値に範囲があるもの（F キーの番号の `FKey`）は、opaque な型と検査付きの構築関数で作る |
| エラーは型で表す | 想定内の失敗は `fails` で返し、tape の行番号を持たせる。バグは defect にする |
| 純粋な core | VT、key codec、overlay は純粋な関数の fold として書き、effect を付けない |
| effect は 2 つの層の port | host の port（`Pty`、`Clock`、`Stdout`）と、ドメインの port（`Driver`）。handler が adapter、layer が「本番用」「テスト用」の組み合わせ |

opaque な型と構築関数の Emela での書き方は、R の段階で spec を見て確かめる。

### 主要な型

| 型 | 中身 | 置き場所 |
|---|---|---|
| `Key(code, mods)` | `KeyCode` は `Char \| Enter \| Esc \| Tab \| ... \| Function(FKey)` | 2 |
| `InputModes` | `CursorKeys`（DECCKM）、LNM、modifyOtherKeys の段階。VT が持ち、encoder が読む（2 の spec §6） | 2 と 3 |
| `encode(Key, InputModes) -> Bytes` | 今のモードで表せないキーは `fails Unencodable` | 2 |
| `decode(Bytes) -> List[Decoded]` | `Decoded` は `Key \| Paste \| Unknown(Bytes)`。失敗しない | 2 |
| `Vt.feed(t, String) -> (Terminal, List[Reply])` | parser と画面の fold。入力は文字列で、PTY の bytes は `Utf8` のストリーム用デコーダで先に文字列にする（3 の spec §2） | 3 |
| `Event` | `Output \| Input \| Resize \| Marker \| Exit` | cast |
| `Tape(settings, command, steps)` | `Step` は `Keys \| Sleep \| Wait \| SetTyping \| SetTimeout` で、それぞれ行番号を持つ | 1 |

### キーの出どころ

overlay に出すキーは、常に `i` イベントの bytes をデコードして作る。tape 由来と `asciinema rec --capture-input` 由来を同じ経路で扱うためである。

- recorder は 1 キーを 1 つの `i` イベントにするので、単独の ESC か Alt の接頭かはイベントの切れ目で区別できる。
- legacy の表現で区別できないもの（Tab と `<C-i>`、Enter と `<C-m>`、BS が 0x7f か 0x08 か）は、一般的な名前で表示する。名前（代表）の表は 2 の spec §6。

### 端末への返事

crossterm などは起動時に、カーソル位置（`CSI 6n`）、DA1、kitty keyboard protocol の対応（`CSI ? u`）を端末に問い合わせ、返事を待って止まることがある。そのため `feed` は返事（`Reply`）も返し、recorder はそれを PTY に書き戻す。overlay は録画済みの cast を処理するだけなので、返事は捨てる。

encoder は kitty keyboard protocol を扱わない（2 の spec §2。WezTerm の既定と同じ）ので、VT は kitty の問い合わせに「非対応」と答える。nvim などは、そのとき xterm の modifyOtherKeys を有効にする。kitty を足すときに、この答えを変える。

### cast

- 形式は asciicast v3。時刻は前のイベントからの間隔で書く。間隔の丸めは、v3 の推奨どおり誤差を次に持ち越して、累積のずれを防ぐ。
- 書くイベントは `o`、`i`、`x`。読むイベントは `o`、`i`、`r`、`m`、`x`。知らないコードは無視する（v3 の規則）。
- 内部では録画開始からの経過時間で持ち、間隔との変換は codec だけが行う。

## 9. recorder

### effect の 2 層

```mermaid
flowchart TB
  run[run_tape: tape が何を意味するか] -->|uses Driver| drv
  subgraph live[本番用の layer]
    drv[Recorder.Live.record<br/>LiveDriver と State（VT、tape の時間）] -->|uses| ports[Pty / Clock / Stdout]
    ports --> impl[BunPty / SystemClock / SystemStdout]
  end
  run -.テスト.-> td[TestDriver: 呼ばれた操作を記録]
  drv -.テスト.-> fake[FakePty + TestClock + TestStdout]
```

- `run_tape` は「tape が何を意味するか」だけを書いた普段のレベルのコードで、`use Driver` しか使わない。
- 端末をどう動かすかは `LiveDriver` の中に閉じ込める。

最初の wish（spec を確かめる前に推測で書いたもの）:

```emela
effect Driver {
  suspend fn press(key: Key) -> () fails Unencodable | ProcessExited
  suspend fn idle(d: Duration) -> () fails ProcessExited
  suspend fn wait_for(p: Regex, timeout: Duration) -> () fails WaitTimeout | ProcessExited
}
```

`effect Driver` と `handler LiveDriver` は設計として意図した基盤レベルのコードなので、`foundation.allow` に登録する。

### 並行処理

- fiber 1 本で回す。時間が流れる操作（`idle`、`wait_for`、キーを送った後の待ち）は、すべて「期限まで PTY の出力を読んで `feed` し続ける」処理にする。読み込みは `Fiber.timeout` で打ち切る。
- fiber 間で状態を共有しないので、`TestClock` の下で決定的に動く。

### Pty effect の要件

- `read` は届いたデータを Bytes で返す。読み込みを打ち切られても、届いていたデータを失わない。
- `write(Bytes)` で入力を送る。
- プロセスの終了と終了コードを知らせる。
- 操作の正確な形は 1 の spec で決める。

### エラー

- `run_tape` は、Driver から受けたエラーに `escape` で tape の行番号を足して外に出す。
- `WaitTimeout` には、その時点の画面のテキストを持たせる。
- tape の構文エラーは、行、列、理由を持つ。

## 10. overlay

- 入力は `i` イベント入りの cast、出力はキー表示を焼き込んだ cast。
- 自前の VT で画面を作ってキー表示を重ね、合成した画面を描き直す出力として書き出す。それを agg が描く。
- キーは `i` イベントのデコードから作り、表示には tape と同じ vim 表記の printer を使う。ただし修飾の無い空白は `␣` にする（5 の spec §4）。
- 配置は画面の下に足した 1 行の帯。最後のキーから 1.5 秒以内のキーを vim の表記でつなぎ、入りきらなければ古い方を `…` にする。0.5 秒以上空いたキーの間には空白を 1 つ入れる（5 の spec §4）。回数でまとめることはしない。描き直すのは変わった行だけ（4 の spec §2）。

## 11. テストの戦略

テストは `@test` に、brix の assert と pbt を使う。

| 対象 | 主な手法 | 中身 |
|---|---|---|
| regex | 性質テスト + 差分テスト | 対応する範囲のパターンと文字列をランダムに作り、一致するかどうかを JS の RegExp と比べる。RegExp は `test/` の中で `@external` を通して正解役（oracle）として呼ぶだけで、製品のコードには入らない |
| key codec | 性質テスト + golden | `parse(print(k)) == [k]`。モード m で表せる k について、`decode(encode(k, m))` が k の代表に戻る。golden の表は、WezTerm が使う encoder（termwiz 0.22.0）を Rust の harness から呼んで生成する。手で打つと、Windows 版 WezTerm と WSL の間の ConPTY を通り、組み合わせも打ち切れないため（2 の spec §8） |
| VT | 性質テスト + golden | 入力をどこで分割しても結果が変わらない（`feed(feed(t, a), b) == feed(t, a ++ b)`）。escape の列の途中で切れる場合もまとめて検査できる。UTF-8 の途中で切れる場合は `Utf8` のデコーダの性質テストと、JS の `TextDecoder` との差分テストで見る。カーソルが画面の外に出ないことも見る。golden の表は、avt 0.18.0（agg 1.9.0 が中で使う emulator）を Rust の harness から呼んで生成する（3 の spec §9） |
| tape のパーサ | golden | パース結果と、エラーの行、列、文言 |
| recorder | fake | `TestDriver` で、tape から操作の並び（キーを送る間隔を含む）を見る。`FakePty` と `TestClock` で、問い合わせへの返事、遅れて届く出力、途中での終了を決定的に再現する |
| pty-bun | 結合テスト | 本物の PTY で `cat` や小さなスクリプトを動かす。時間は揺れるので、中身だけを確かめる |
| overlay | 固定の例と性質 | 出力の data の文字列（固定の例）。3 の golden の入力を通した出力を VT で読み直すと、アプリの部分と帯が合う（性質） |
| E2E | smoke | tape、cast、overlay、agg を通す。GIF の frame を PNG にして目で見る。GIF のバイトは比べない |

## 12. 開発手法

### 基本方針

- Emela で直接書く。Koka などで先に書いて写すことはしない。
- 回り道はすべて記録する。agent は回り道を普通のコードだと思い込むので、検知を自己申告に頼らず、仕組みで拾う。
- Koka は、苦しい箇所に概念の名前（FBIP、reuse analysis など）を付けるためだけに小さく書く。得た名前は proposal の Prior art に使う。

### 流れ

```mermaid
flowchart LR
  w[wish を書く<br/>wish/unit.emel] --> wc[bun tools/wish.ts check] --> c1[wish だけを commit]
  c1 --> impl[src に実装] --> chk[bun tools/check.ts]
  chk -->|編集のたび| hook[agent の hook]
  chk -->|commit 時| prek[prek]
  impl --> pr[PR] --> rev[別セッションでレビュー<br/>wish と実装の差 + 臭いの一覧]
  rev --> f[friction/NNN-slug.md]
```

### AGENTS.md に書く規則

1. wish-first: 単位ごとに、spec を調べる前に推測の文法で理想のコードを `wish/` に書き、`bun tools/wish.ts check` の診断を貼ってから、wish だけを commit する。
2. 黙って回避しない: 回避したら、コードに `# FRICTION(NNN)` の印を付け、`friction/NNN-slug.md` を作る。
3. 基盤レベルのキーワードは `foundation.allow` に登録したモジュールでだけ使う。
4. 1 件 1 決定: 1 つのメモには 1 つの論点だけを書く（proposal の「1 draft に 1 決定」に揃える）。
5. 版の固定: Emela の版を上げたら、open のメモをすべて見直す。消えた friction は進歩の記録として resolved にする。

### friction のメモ

```md
# NNN <slug>

- 状態: open | filed | resolved | dropped
- Emela: v0.28.2
- 意図:
- こう書きたかった: wish/<unit>.emel の該当部分
- 診断: (E0443 など)
- 回避策:
- コスト: 行数 / 性能 / 普段のコードに基盤レベルが漏れたか
- spec: [ext.boundary] など
- 既存: open question / issue / proposal
- 行き先: 分類とリンク
```

分類と行き先:

| 分類 | 行き先 |
|---|---|
| 自分の誤解だった | ドキュメントや診断メッセージの改善（`spec/diagnostics.md`） |
| spec と実装がずれている、またはバグ | issue |
| 既に知られている制限（`open-questions.md`、Known limitations） | 実際の使い道を添えて issue にするか、既存のものに足す |
| 前提の範囲内で spec に足りない | proposal の下書き（`emela-proposal` skill で詰める） |
| 前提（`[intro.premises]`）に反する | 捨てる。コストだけメモに残す |

### 仕組み

| 部品 | 中身 |
|---|---|
| `AGENTS.md` | 上の規則、メモの雛形、分類の表。`CLAUDE.md` からは AGENTS.md を参照するだけにする |
| `wish/` | 理想のコードを src の外に置く。この repo の中で src の外のファイルを `emela check` に渡すと E0208 になるので、`bun tools/wish.ts check` が repo を一時ディレクトリに写し、wish を置く予定の場所に書いてから検査し、診断をファイルの末尾に貼る |
| `tools/check.ts` | 全部の検査の入口: Emela の版の確認、各 Pome の `emela fmt --check` と `emela check`、lint（対象の `src/` にある、allowlist の外の基盤キーワードと `@external`）、`FRICTION` の印に対応するメモがあるか、メモの必須欄 |
| agent の hook | Claude Code は `.claude/settings.json`。編集後（PostToolUse）に `tools/check.ts` を走らせて結果を返し、ターン終了時（Stop）に fail なら続けさせる。omp は `.omp/hooks/post/` の factory で、`tool_result` と `session_stop` を使って同じことをする |
| prek | `.pre-commit-config.yaml` の local hook から `tools/check.ts` を呼ぶ。agent に依存しない最後の砦 |
| レビュー | `.agents/skills/friction-review/` に置き、`.claude/skills` からリンクする（emela の流儀）。PR ごとに別のセッションで動かし、wish と実装の差と、臭いの一覧（回避のためだけの補助関数、String を経由した base64、自前の UTF-8 処理、まわりくどい再帰、Option の握りつぶし）を走査する |
| 版の固定 | mise の `github:emela-lang/emela` で v0.28.2 を固定する |

`tools/` は Bun 上の TypeScript で書く。Bun は JS の host として元々要るので、追加の依存はない。lint が要るのは Emela のコードを書き始める前で、そのときはまだ regex もない。道具づくりは学びの対象ではないが、後で Emela に移すのは friction の多い練習として良い題材になる。

## 13. Emela への貢献候補

| 候補 | 現状 | 行き先 | kbdcast で当たる所 |
|---|---|---|---|
| 正規表現 | std に無い。issue、PR、proposal を探したが対応するものは無い。std の方針（`15-stdlib.md`）は、形の決まっていない純粋な部品をまず std の外に出すこと | regex の Pome として公開する。公開先は x（下の「regex の x への持ち込み」）。必要なら使い道付きの issue を立てる。動機に使える材料: `Std.Shape` の `pattern` 注記は正規表現を持つのに Emela の中で検査できない、`proposals/array.md` が正規表現エンジンの遷移表を例に挙げている | R |
| String の部分文字列と code point からの組み立て | std に無い（`[target.string]`: 「There is no API that takes a position as a number」）。issue と proposal も無い。R で `text` Pome に、std に入れるならこうなる名前と型（`Text.slice`、`Text.from_code_points`）で置いた。code point の List を経由するので、1 回 O(n) | friction 002（003 も）。proposal にする（下書きは friction 002） | R（regex の一致の text、`replace`、`split`）、3 |
| regex の x への持ち込み | x に正規表現の Pome は無い（2026-11-25 時点）。R で x の形（`Pome.toml`、`README.md`、`src/`、`test/`）で作った。依存する text も同じ形。上の「正規表現」の公開の手段 | x への issue と PR。text も一緒に出し、source path を `github.com/emela-lang/x/<name>` に変える | R |
| brix の pbt の組み合わせの関数 | brix v0.4.0 の `Brix.Pbt.Gen` に、選択（`one_of`、`frequency`、`element`）、値から次の生成器を作る `and_then`、長さに上下限のある list が無い。R の差分テストの生成器で、`Gen` と `Tree` を直に使って書いた | friction 028。brix への issue にする（下書きは friction 028） | R（regex の差分テスト） |
| PTY | std にも ecosystem にも無い | pty と pty-bun の Pome として公開する | 1 |
| native の C FFI で Bytes、Array、callback を渡せない | open question #38（`[ext.boundary]`）。issue は無い | PTY の使い道を添えて issue にする | pty-native |
| `Array.set` が in place になるかを確かめられない | WASM と C では「最後の参照なら in place」と約束されている（`[api.std.array]`）。in place になるかをコンパイラが教える仕組みは無く、JS は常にコピーする | VT の画面バッファで測った（3。1 MB あたり 0.62〜0.89 秒で、回避は要らなかった。数字は friction 024）。今のところ proposal の動機にはならない | 3 |
| native に `String.chars` が無い | Known limitations に記載（grapheme の表が無い） | 使い道を添える | 3 を native で動かすとき |
| ストリーム用の UTF-8 デコーダが無い | `Bytes.decode_utf8` は入力全体が正しくないと `None` を返す | 3 で root の Pome に `Utf8` として作った（WHATWG の手順、`TextDecoder` との差分テスト）。当面は root の Pome に置き、recorder（1）で使ってから、std の proposal にするか x の Pome にするかを決める | 3 |
| 複数の Pome をまとめる workspace | spec が「後の版で考える」としている（Bushel）。`[replace]` だけでもネットワーク無しで動くことは確かめた | 兄弟の Pome を `[replace]` で扱った実例を添える | 0 以降 |
| 公式の Linux バイナリが glibc 2.39 の weak シンボル（`pidfd_spawnp`、`pidfd_getpid`）を要求する | README は「Linux (x86_64)」とだけ書いている。release は `ubuntu-latest` で build している。issue は無い | friction 001。issue にする | 0 |
| FileSystem でバイナリを扱えない | Known limitations に記載 | kbdcast では当たらない（GIF は agg が書き、kbdcast が書くのは cast だけ） | なし |
| #687 Implement: A built-in trait for capability types | 担当者が 0 人（2026-11-23 時点） | 実装で貢献する | kbdcast とは別 |

## 14. 確かめていないリスク

- 公開していない兄弟の Pome を `[replace]` で参照したときの lock の振る舞い。0 で確かめ、ネットワーク無しで動くことを確認した（replace した依存は lock に載らない）。
- `Bun.Terminal` の API の細部（データの渡し方、resize、終了コード）。pty-bun の handler の中で、pull 型の `read` に合わせる。1 で確かめる。
- omp が Claude Code の hook を読むか。0 で確かめ、読まないことを確認した。omp には `.omp/hooks/post/` の factory を別に置く。
- mise の `github:` backend で emela のリリースが取れるか。0 で確かめ、取れることを確認した。ただし公式の Linux バイナリは glibc 2.39 の weak シンボルを要求し、Ubuntu 22.04 では呼ぶたびに警告が出る（friction 001）。
- Emela 0.29 で capture checking が既定になる予定（#666）。版を固定し、上げるときにメモを見直す。
- JS ターゲットでは `Array.set` が常にコピーするので、VT の画面の更新が遅い可能性がある。3 で測る。
- overlay が画面を描き直す出力は cast を大きくする。4 で、変わった行だけを書くことにした。
- Rust のビルド。2 の termwiz の harness で用意し（Rust の版は `mise.toml` で固定）、3 の avt の harness も同じ形で足した。

## 15. 決定の記録

| 論点 | 採用 | 採らなかった案と理由 |
|---|---|---|
| 描画 | 合成までを自前で書き、ピクセルは agg に任せる | 全部自前（フォントと GIF エンコーダで範囲が膨らむ）、SVG のフレーム（外部への依存が増え、Emela 側で得られる発見は同じ） |
| tape の文法 | 独自の文法。コマンドは行単位、キーの行は `>` | VHS 互換のサブセット（vim 表記にできない）、疑似キーを混ぜる（新しく覚えることが残り、行が長くなる）、コマンドの行に印を付ける（行頭の印の escape という例外が残る） |
| 時間 | 書いた所だけで流れる。`>` の行の後の間は `set pause` で足す（既定 0。5 で足した） | 行の後に既定の間を入れる（暗黙の規則が増える）、行ごとに速さを上書きする（記法が増える） |
| 正規表現 | 汎用の構文の Pome を作る | 文字列の一致だけ（貢献につながらない）、vim の方言（他の場所で使い回せない） |
| キーの出どころ | 常に `i` イベントをデコードする | tape のラベルを別に持つ（経路が 2 つになる） |
| 決定性 | 画面の中身が同じになるところまで | GIF のバイト一致（PTY の時間の揺れがあり、CI での比較も中身で足りる） |
| ターゲット | JS（Bun）を先にする | native を先にする（詰まって止まりやすい） |
| recorder の並行処理 | fiber 1 本で出力を読み続ける | 読み込み用の fiber と queue（状態を共有することになり、テストが決定的でなくなる） |
| 順序 | 0、R、2、3、1、4 | recorder を先にする（`wait` を一度仮の意味で作り、後で意味を変えることになる） |
| tools の言語 | Bun 上の TypeScript | Emela（Emela のコードより前に要り、そのときはまだ regex もない） |
| VT の意味論 | avt 0.18.0（agg 1.9.0）と同じ画面を作る。入力は文字列 | xterm の ctlseqs を正にする（agg が元の cast を描いたときと食い違いうる）、Bytes を受ける（cast の `o` は文字列） |
| key codec の encode | WezTerm の既定（普通のキー、DECCKM、LNM、modifyOtherKeys）を真似る。今の mode で表せないキーは `Unencodable` | kitty も扱う（flags の扱いが増え、golden に WezTerm の設定の変更が要る）、表せないキーは修飾を落として送る（書いた意図が黙って失われる） |
| key codec の正解 | termwiz を Rust の harness から呼んで生成した表 | WezTerm で手で打って録る（ConPTY を通り、組み合わせを打ち切れない） |
| cast の時刻 | tape の時間（`wait` の間は進めない） | 実際の時刻（`wait` やアプリの起動にかかった時間が入り、同じ tape でも GIF の時間が毎回変わる） |
| キー表示の配置 | 画面の下に 1 行足した帯（vim の表記、1.5 秒で消える） | アプリの画面に箱を重ねる（アプリの内容を隠しうる） |
| 帯の空白とまとまり | 空白は `␣`、0.5 秒以上空いたキーの間に空白を 1 つ | 空白をそのまま出し、まとまりごとに箱を分ける（`<Space>m` の空白が箱の端の余白に紛れる） |
| 終了の後の `wait` と `sleep` | 後に `>` が無ければ録画を終え、`wait` はプロセスが残した画面で確かめる | 終了を見た行でエラーにする（終了が見える時刻で結果が変わり、`typing` が長いと失敗する） |
