# 091 js-main-direct-start

- 状態: open
- Emela: v0.28.2
- 意図: kbdcast を他の repo から 1 つのコマンドで呼ぶ（`bin/kbdcast`、サブプロジェクト 5 の計画の Task 4）。`emela build` で cli を JS にし、その `main.mjs` を bun で起動する。stderr には kbdcast の出すものだけを出す
- こう書きたかった:
  ```bash
  emela build "$root/cli" >/dev/null
  exec bun "$root/cli/target/emela/js/main.mjs" "$@"
  ```
- 診断:
  診断は出ない。v0.28.2 の `emela build` が書く `main.mjs` は、`main` と `$start` を export するだけで、bun で直に起動しても `main` を走らせない（2026-12-06、`bun cli/target/emela/js/main.mjs overlay /nonexistent.cast` は何も書かずに終了コード 0。`emela run` なら `/nonexistent.cast: no such file` と終了コード 1）
  `main` を走らせるのは、`emela run` が `bun --input-type=module -e <launcher>` に渡す launcher（`crates/emela-driver/src/run.rs` の `LAUNCHER`、約 70 行）で、`emela.output`、`emela.fail`、`emela.args` の `Symbol.for` の取り決めで runtime とつながる
- 回避策:
  `bin/kbdcast` は、`mise -C "$root" which` で得た emela と bun の絶対パスで `EMELA_JS_HOST="$bun" "$emela" run "$root/cli" -- "$@"` を起動し、stderr から emela 自身が書く 2 種類の行を awk で落とす（`FRICTION(091)` の印）。1 つは ld.so の `weak version 'GLIBC_2.39' not found`（001）、もう 1 つは program の前に書く ``running `bun --input-type=module -e <launcher> -- …` ``（`[cmd.build]`）。終了コードは `set -o pipefail` で emela run のものにする。PATH は変えない（tape の `run` のプロセスが kbdcast の道具で動かないように）
  launcher を repo に写して直に起動する形は採らなかった。emela の中の取り決め（`Symbol.for` の鍵と `$start`）に頼り、版を上げると黙って壊れる
- コスト: script の 4 行（`exec 3>&1` と awk の 3 行）。program の stderr は pipe を通るので、端末ではなくなる（kbdcast は stderr が端末かを見ない）。呼ぶたびに cli を compile し直す（0.2 秒ほど）。普段のコードに基盤レベルは漏れていない
- spec: `[cmd.build]`（v0.28.2: `run` は ``running `<command>` `` を stderr に書く。JS の launcher は `-e` で渡す）、`[target.js.module]`（v0.28.2: `main.mjs` は launcher のために `main` と `$start` を export する）
- 既存: emela の #725（`emela build の main.mjs を JS ホストで直接起動すると main を実行する`、commit `dc2ad3c1`、v0.29.0 で入った）。001（GLIBC の警告）
- 行き先: 版を上げれば解消する → Emela を 0.29 に上げるときに、`bin/kbdcast` を `emela build` と `bun main.mjs` に変え、このメモを resolved にする。emela に出すものは無い
