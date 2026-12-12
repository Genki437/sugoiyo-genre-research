# 「日本いいじゃん」新ジャンル調査

日本すごいよチャンネル（海外の反応／技術・人物すごい）の次の方向性として、昭和ノスタルジーと古代・ルーツを調べた記録のページ。9つの型の見立て、YouTube の実数、伸びたチャンネル（昭和ルーティン・ご先祖ラボ）の台本の型、今のチャンネルへの当てはめをまとめている。

- 見るURL: https://genki437.github.io/sugoiyo-genre-research/
- 中身の正本: `data.json`。`index.html` はこれを読んで表示するだけ。

## 書き換え方（人でも、どのAIでも）

1. `data.json` を直す（数字の更新・分析の追記）。
2. commit して `main` に push する。1〜2分で上のURLに反映される。

## data.json の中身

| キー | 中身 | 出るタブ |
|---|---|---|
| `title`・`lead`・`foot` | ページの見出し・説明・下の注記 | 全体 |
| `summary` | `points`（結論）・`next`（次の一手）・`cautions`（注意） | まとめ |
| `types`・`types_note`・`types_analysis`・`types_sources` | 9つの型の表・見立て・参照元 | 9つの型 |
| `genres`・`channels`・`genre_common` | ジャンルごとの数字と、チャンネルのカード（`group` でジャンルに振り分け） | ジャンルの実数 |
| `deep.showa`・`deep.gosenzo` | チャンネルごとの台本の型（`points`・`timeline`・`formats`・`ponds`・`pond_notes`・`script`・`templates`・`insights`・`top`） | 昭和ルーティンの台本／ご先祖ラボの台本 |
| `apply` | 今のチャンネルへの当てはめ（`points`・`compare`・`trials`） | 今のチャンネルへ |
| `caveats` | 数字の出どころと注意 | 数字の出どころ |

文の中の `**太字**` は赤い太字で表示される。動画は `id`（YouTube の動画ID）・`title`・`views` を入れるとサムネつきで出る。

数字は 2026年12月12日に取得したもの。更新したら `lead` の日付も直す。
