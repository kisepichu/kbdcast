# 090 list-update-last

- 状態: open
- Emela: v0.28.2
- 意図: キーの帯（`src/overlay/strip.emel` の `press`、サブプロジェクト 5 の計画の Task 2）で、前の印から `GAP_MS` 経っていなければ、新しい印を最後のまとまりの後ろに足す。まとまりは押した順の `List[List[String]]`
- こう書きたかった:
  `wish/strip_groups.emel:27-28`。最後の要素だけを関数で変える（Kotlin の `dropLast(1) + f(last())` を 1 つにしたもの、Scala の `updated(xs.length - 1, …)`、Haskell の `Data.Sequence.adjust`）
  ```emela
  before.update_last(|group| group.append(added))
  ```
- 診断:
  wish check（v0.28.2）では、腕の本体を `->` の次の行に書いた所（078）と文字の literal（013）の構文の誤りにまぎれて、届かなかった
  repo の外の使い捨ての file での最小の形（v0.28.2、2026-12-06）: ``error[E0313]: type `List[List[String]]` has no field or function `update_last` ``。help は付かない。`[api.list]` には、添字で 1 つの要素を変える関数（`set`、`update`）も無い
- 回避策:
  List を逆にして、最後の要素を先頭のパターンで取り出し、変えてから逆に戻した（`FRICTION(090)` の印）
  ```emela
  pressed = (before.reverse(), s.last_ms) match {
    ([newest, ..older], Some(last)) if at_ms - last < GAP_MS -> [
      newest.append(added),
      ..older,
    ].reverse()
    _ -> before.append([added])
  }
  ```
  新しい順に持つ形（先頭が最新）にすれば `reverse` は 1 回で済むが、`groups` が返す順と逆になり、読む所ごとに逆にする
- コスト: 2 回の `reverse`（帯のまとまりの数は数個なので性能は問題にならない）。「最後を変える」意図が、逆にする変換に隠れる。普段のコードに基盤レベルは漏れていない
- spec: `[api.list]`（`last`、`take`、`drop` はあり、要素を変える関数は無い）
- 既存: emela の issue と PR に無い（2026-12-06、`gh search issues --repo emela-lang/emela --include-prs "List update"` に当たったのは別の話題）。v0.29.0-33 の checkout の `crates/emela-core/lib/core/list.emel` にも無い
- 行き先: 前提の範囲内で spec に足りない → proposal の下書きの材料（まだ書かない）。`List.update[A](xs: List[A], index: Int, f: fn(A) -> A) -> List[A]`（範囲の外なら xs のまま）か、`update_last` を core に足す。089（intersperse）、084（sum）と一緒に List の不足としてまとめる。未提出。出すのは user
