---
summary: "wikiナビゲーションを支えるindexとlogの設計史。2026-11にtemplate/rootはindex.mdを廃止し、frontmatter summary正本＋--catalogへ移行"
sources: [[2026-08-11 Karpathy LLM Wiki Gist]], "[[2026-08-11 KarpathyのLLM Wiki勉強会 (nishio)]]", "[[パイロット分析 横断所見]]", "[[リポジトリ分析 microsoft-llmwiki]]"
tags: [template-design, llm-wiki-pattern]
---

# IndexとLog

LLM Wikiのナビゲーションを支える2つの特殊ファイル。

## index.md（廃止前の設計）

コンテンツ指向。wiki内の全ページのカタログ。各エントリはリンク＋1行要約（＋任意で日付やソース数などのメタデータ）。カテゴリ別に整理される。

使い方:
- Query時、LLMは最初にindex.mdを読んで関連ページを探す（廃止前の運用）
- Ingest時、LLMは新ページの追加と要約変更を反映する
- 中規模（〜100ソース、〜数百ページ）まではembeddingベースのRAGインフラなしで機能する

Karpathy: "This works surprisingly well at moderate scale"

### 配置の2派

パイロット分析から、index.mdの配置には2つの派閥がある:

| 派 | 例 | 特徴 |
|---|---|---|
| **ルート直下派** | about-nishio (1/5) | AGENTS.mdからの即時参照。パスが1段短い |
| **wiki/配下派** | grasp, AMME, BDL, delite (4/5) | wiki/が自己完結。多数派 |

### 形式のバリエーション

| 形式 | 例 |
|---|---|
| 1行リスト | about-nishio, 本wiki |
| 説明付きテーブル | grasp (各エントリにdescription付き) |
| HTMLテーブル | AMME (wikilinkバックリンクを代替) |
| カテゴリ別大規模リスト | BDL (266概念を11カテゴリに分割、409行) |

[[Microsoft llmwiki]] もH2カテゴリ（## Entities / ## Concepts / ## Sources）+ `- [Title](path) — summary #tag` の
同一形式を独立実装（Karpathy/nishio系統と独立の収束）。log.mdも `## [YYYY-MM-DD] verb | subject` で当wikiと同一。
→ リポジトリ分析 microsoft-llmwiki

nishioの実測（[[LLM Wikiの実運用データ]]）:
- 188ページでindexは約12K tokens = Opus 4.7の1.2%（問題ない）
- Gemma 4等ローカルLLMでは超過。人間の可読性を捨てAI用に書き換えで1/8圧縮可能

## index.md存廃論（2026-08-14検証・2026-10-28再検証）

「Cosenseの思想から見てindex.mdは筋悪では？」という論点をsubagent相談2往復で検証済み（[[index.md存廃の設計判断]]）:

- 「大きなリンク」論は適用範囲外（index.mdはplainリンクでwikilinkグラフの外）。真の批判の核心は「明示的登録作業」への違和感
- 当時の結論: index必須維持。肥大化は可視・出口あり（カテゴリ分割/1/8圧縮/株分け）、廃止は不可視・サイレントなrecall低下（後にstress-roundを経て2026-11-02に反転）
- 対応策3段階: stale-entries lint（✅実装）、「indexはキャッシュ」宣言（✅実装。2026-10-28に宣言文言を機械検査の実態に縮小）、生成型index variant（❌撤回・改変事例集は不要）

2026-10-28再検証（Query用スクリプト実装後）: 等価物（検索・逆リンク・2hopのスクリプト提供）が実在し、問いは「index.mdというファイルの存廃」から「**要約台帳の居場所**（中央 vs ページ同置）」へ縮退。生成型index variantの破棄根拠（等価物不在）は消失したが、反転の根拠となる要約陳腐化の実害は未測定で、登録作業は実測上機能している（73コミット中47がindexに触れる）。測定（staleness audit）→可逆な能力追加（`--catalog`）→新規wikiパイロットの順で評価する。

**2026-11-02**: stress-round（読み系4課題）クリーンを受け、templateのデフォルトを反転。frontmatter `summary:` を正本とし、`index.md` を廃止した（[[index.md存廃の設計判断]]）。**2026-11-17**: 研究wiki自身も150ページで移行した。以下の `index.md` に関する記述は、廃止前の設計と他実装の観察として読む。

## log.md

時系列指向。追記専用の出来事記録。ingest、query、lintパスを記録する。

KarpathyのTip: 各エントリの先頭を一貫したプレフィックスにすると（例: `## [2026-04-02] ingest | Article Title`）、シンプルなUNIXツールでパース可能になる。例: `grep "^## \[" log.md | tail -5`

### 形式のバリエーション（既存実装の実測）

2026-08-14時点の実リポジトリ調査で、見出しは全実装で**短い**（`## [DATE] action | 短い対象名`がデファクト）、**詳細は本文**に書くのが標準。

| wiki | 見出し形式 | 詳細の置き場所 | 粒度 |
|---|---|---|---|
| Karpathy gist（原典） | `## [2026-04-02] ingest | Article Title` | 本文前提 | 日付 |
| about-nishio | `## [2026-06-04 23:00] filing-back | 書く場所による言語化の効果` | 本文に箇条書き | **時刻まで** |
| delite | `## [2026-05-22] refactor | concepts/ → wiki/...` | 本文に詳細 | 日付 |
| grasp | `## [2026-06-28 08:17] implementation+file-back | title` | 本文を `code: / tests: / file back:` で構造化 | **時刻まで** |
| BDL | Query→作業→Changesの定型フォーマット | 構造化 | — |
| tsurubee記事 | `\| YYYY-MM-DD HH:MM \| ingest-paper \| Added [[論文名]], updated [[concept名]] \|` | テーブル形式 | 時刻まで |

種別語彙も拡張される: Karpathyの ingest/query/lint に対し、about-nishioは `filing-back`, `deliverable`, `correction`, `scaffold`、graspは `implementation+file-back` のような複合アクション。Microsoft llmwiki は `## [YYYY-MM-DD] verb | subject` で当wikiと同一（リポジトリ分析 microsoft-llmwiki）。

→ 当wikiの旧形式（見出しに長文全込み）はむしろ例外的で、2026-08-14の変更でデファクト（見出し短＋本文詳細）に追いついた。

### log.md肥大化と自動化の相関

パイロット分析から、file-back自動化がlog爆発を引き起こすことが確認された:

| repo | log.md | 自動化 |
|---|---|---|
| about-nishio | 313行 | 手動 |
| AMME | 336行 | 手動 |
| BDL | 1,347行 | 手動（構造化フォーマット） |
| grasp | **2,018行/334KB** | 自動（ship loop） |

テンプレートにはlog肥大化抑制ルール（例: 1回のfile-backで最大N行まで）が必要。

### log.md vs git logの分工

「git管理下ならcommit messageで賄えるのでlog.md不要では？」という論点は、[[log.mdとgit logの分工]]で検証済み。結論は「log.mdは維持しつつ軽量化」。要点: gitはコミット時刻しか測れず操作時刻は記録できない、gitの時系列は書き換え可能だがlog.mdは追記専用で不変、株分けやコピーにも付いて行き操作単位のまとまりを1エントリで表せる。なお3層分担の導入後、未完了の持ち越し作業は `next.d/`、今回限りの判断や破棄した案はcommit本文とPR概要欄へ分担する整理へ移ったが、上記根拠により `log.md` を維持しつつ軽量化する結論は変わらない。

## 当wikiでの実装

`index.md` は2026-11-17に廃止した。現在は各ページのfrontmatter `summary:` がカタログの正本で、`bash .agents/scripts/search-pages.sh --catalog` が全ページの要約付き一覧を出力する。`log.md` は見出し `## [DATE] action | 短い題名` + 詳細は本文（2026-08-14変更）。

## 関連概念

- [[LLM Wikiのスケーラビリティ]] — index.mdの有効範囲と限界
- [[qmd]] — indexベースを超えた後の検索ソリューション
- [[Ingest]] / [[QueryとFile-back]] — 両方を更新する操作
