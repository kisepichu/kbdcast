# 089 list-intersperse

- 状態: open
- Emela: v0.28.2
- 意図: キーの帯（`src/overlay/strip.emel` の `pieces`、サブプロジェクト 5 の計画の Task 2）で、印のまとまりの List の間に区切りの空白を 1 つずつ入れ、古い方から 1 つずつ落とせる 1 本の List にする
- こう書きたかった:
  `wish/strip_groups.emel:49`。まとまりの間に `[" "]` を挟んで平らにする（Haskell の `intercalate`／`intersperse`、Rust の itertools の `intersperse`、Scala の `mkString` の List 版）
  ```emela
  pieces = groups.intersperse([" "]).flatten()
  ```
- 診断:
  wish check（v0.28.2）: ``error[E0313]: type `List[List[String]]` has no field or function `intersperse` ``
  repo の外の使い捨ての file での最小の形（v0.28.2、2026-12-06）も同じ E0313。help は付かない
- 回避策:
  `row` の中で、`enumerate` と `flat_map` で、最初のまとまり以外の前に空白を付けた（`FRICTION(089)` の印）。fmt は 1 行に収まらないので closure を割る
  ```emela
  pieces = groups.enumerate().flat_map(
    |(index, group)| if index == 0 { group } else { [" ", ..group] },
  )
  ```
- コスト: 1 行の所が 3 行。添字を数えて最初だけを分ける条件が、「間に入れる」という意図を隠す。性能は変わらない。普段のコードに基盤レベルは漏れていない
- spec: `[api.list]`（`join` は String の List にだけあり、List を返す形は無い）
- 既存: emela の issue と PR に無い（2026-12-06、`gh search issues --repo emela-lang/emela --include-prs intersperse` は 0 件）。v0.29.0-33 の checkout の `crates/emela-core/lib/core/list.emel` にも無い
- 行き先: 前提の範囲内で spec に足りない → proposal の下書きの材料（まだ書かない）。`List.intersperse[A](xs: List[A], sep: A) -> List[A]`（`join` の List 版）を core に足す。この 1 か所だけでは理由として弱いので、ほかの使い道が出たら 084（sum）と一緒に List の不足としてまとめる。未提出。出すのは user
