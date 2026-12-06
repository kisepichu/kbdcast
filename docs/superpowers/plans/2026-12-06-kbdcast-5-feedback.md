# サブプロジェクト 5: 使ってみての改善 Implementation Plan

**Goal:** mxt の demo で見つかった 6 つの不足を直す（spec `docs/superpowers/specs/2026-12-06-kbdcast-5-feedback-design.md`）。

**進め方:** 規模が小さいので、manager が自分で実装する。最後にレビューの subagent を 1 つ走らせ、PR にする。branch は `sp5/feedback`。

## Global Constraints

- Emela の版は `mise.toml` の 0.28.2 のまま。新しい依存は足さない。
- 新しい単位を書くときは wish-first（AGENTS.md 規則 1）。回り道は `FRICTION(NNN)` とメモ（089 から）。
- `src/` に `@external` も effect も足さない。`foundation.allow` は変えない見込み。
- commit は `type: 日本語の説明`、`--no-gpg-sign`、パスを指定して add する。

## Tasks

1. **制御端末**（spec §3）: `pty-bun/test/bun_pty_test.emel` に `/dev/tty` と `\x03` のテストを足して失敗を見てから、`pty-bun/src/pty.mjs` の `open` を直す。`mise exec -- emela test pty-bun`。commit `fix: pty-bun の子のプロセスに PTY を制御端末として持たせる`。
2. **帯**（spec §4）: `wish/strip_groups.emel` を書いて check し、wish だけを commit する。`test/strip_test.emel` を新しい規則に直して失敗を見てから、`src/overlay/strip.emel` と `src/overlay.emel` と `test/overlay_test.emel` を直す。commit `feat: 帯の空白を ␣ で出し、間の空いたキーを空白で区切る`。
3. **`set pause`**（spec §5）: `test/tape_test.emel` と `test/recorder_test.emel` にテストを足して失敗を見てから、`src/tape.emel` と `src/recorder.emel` を直す。commit `feat: tape に set pause を足す`。
4. **`bin/kbdcast` と README**（spec §6、§7）: `bin/kbdcast`、friction のメモ、`README.md`、AGENTS.md の構成の表。smoke は別のディレクトリから呼ぶ。commit `feat: 他の repo から呼べる bin/kbdcast を足し、README を書く`。
5. **全体設計と smoke**（spec §8、§9）: 全体設計の §6、§10、§15 を直す。`/dev/tty` を読む使い捨ての tape と、vim の tape の GIF の frame を見る。commit `docs: 全体設計に set pause と帯の表記を足す`。

各 task の後に `mise exec -- bun tools/check.ts --commit --test` を通す。最後に `mise exec -- bun test tools/test` と `mise exec -- prek run --all-files`。
