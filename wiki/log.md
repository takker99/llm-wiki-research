# Log

Append-only timeline of wiki operations.
Format: `## [YYYY-MM-DD] action | 短い題名` + 詳細は本文。

Parse with: `grep "^## \[" log.md | tail -5`

## [2026-08-01] init | wiki created

wiki created for llm-wiki-template research

## [2026-08-01] file-back | このWikiの目的と研究課題

created analyses/ page, updated index/log

## [2026-08-11] source-loss | raw/の6ソース誤削除

raw/の6ソース（nishio 4 + villagepump 2）がユーザー誤削除。raw/はgitignore対象のため復元不可。再取得予定

## [2026-08-11] refactor | 役割分離

AGENTS.mdを運用規則のみに縮小、テンプレート草案をanalyses/テンプレート草案ver.1へ移管、README/overview修正 (touched 6 pages)

## [2026-08-11] refactor | テンプレート草案ver.1をポインタページ化

本文コピー（220行）を削除し原文は git 6c821c1:AGENTS.md を参照 (touched 3 pages)

## [2026-08-11] ingest | LLM Wikiの作文リスク

concept page。きっかけ: overview.mdのソース一覧が実在1件のみと判明

## [2026-08-11] repo-rename | llm-wiki-template → llm-wiki-research

## [2026-08-11] file-back | Cosenseソースのingest方式

subagent相談結果をanalyses/に提案として保存。status: hypothesis、決定ではない。index/log更新

## [2026-08-11] file-back | rawディレクトリの取り扱い

gitignoreの動機・二面性・発見層とrawの分離・manifest.md。repo cloneはraw/外に置く方針。status: hypothesis, open question。index/log更新

## [2026-08-11] adopt | Cosenseソースのingest方式を仮採用

subagent相談2往復+lint正規表現実機検証。仮採用セット10項目。AGENTS.md・lint.sh・.gitignore・提案2ページ・index/log更新

## [2026-08-11] ingest | Karpathy LLM Wiki Gist

touched 33 pages: 1 source + 17 concepts + 9 entities + 4 existing updated + 2 index/log; later +11 existing cross-link updates

## [2026-08-11] ingest | Cosense LLM Wiki議論

villagepump AIを使った知識マネジメント + nishio KarpathyのLLM Wiki勉強会 + 2-hop先7ページ; touched 53 pages: 2 sources + 23 concepts + 15 entities + 11 existing updated + 2 index/log

## [2026-08-11] refactor | 編み込み修正

既存11ページにCosense ingestのクロスリンクを追加

## [2026-08-11] file-back | ingestにおける編み込みの実際

2回のingest実績データ + nishioの定式 + 3層波及構造 + 教訓。index/log更新

## [2026-08-11] file-back | ingestステップの設計判断

3提案のsubagent検証 + 採用/却下の判断。index/log更新

## [2026-08-11] refactor(agents) | ingestステップ改善

既存照合+未カバー領域特定を追加、logフォーマットを内訳付きに拡張、Lintにingest空白指摘の集約を追記

## [2026-08-11] file-back | ingestの監視頻度とソース数の2軸

analyses/新規 + バッチIngest・事前にやろうとしない運用哲学にクロスリンク + index/log更新。きっかけ: nishioのチェック省略はバッチingestと同型という気づき

## [2026-08-11] query | concept/entity境界の検証

raw全ソースに定義なし、villagepumpの表は簡潔さポリシー、入リンク実測でentityもハブ化（Obsidian 9, qmd 7, Marp 6）。4分類は実質3分類＋ナビゲーション用タクソノミ。研究課題の追記 + テンプレート草案ver.1 evidenceに追記

## [2026-08-11] ingest | zenn tsurubee記事

raw/にアーカイブ + manifest追記。touched 13 pages: 1 source + 2 concepts new (繋げる力, 理解のボトルネック) + 8 existing updated + 2 index/log。評価: 要約どまり。理解のボトルネック vs 読まれなくてよい中間産物の対立を研究課題に追加、草案ver.1 claim#7に反証データ点を記録

## [2026-08-11] query | 理解のボトルネックへのnishioの回答

勉強会raw L177-196: LLM Wikiは知識のネットワークを人間の外側で作る。内部ネットワークは手段にすぎない。人間の役割は目的の言語化。概念ページに追記 + 手段の目的化の問い直しを考察として追加 (touched 3 pages: concept + source + index/log)

## [2026-08-11] ingest | OKF (Open Knowledge Format)

raw/に4アーカイブ: nishio OKFとLLM Wiki + 一貫・網羅・頂点 + villagepump 2026/06/13 + stakiran gist。manifest追記。touched 8 pages: 1 source + 1 entity new (OKF) + 1 concept new (一貫・網羅・頂点) + Lint・研究課題更新 + index/log

## [2026-08-11] file-back | nishioのOKF評価

query回答をanalyses/に保存: format層のみ標準化 + cross-run stability批判 + 撤回の内実はドメイン違い。index/log更新

## [2026-08-12] file-back | AIランチエ

query回答をconcepts/に保存: パレートのランチエ/スペキュラトゥール由来、接地の衛生の委譲と境界監督の落とし穴。index/log更新

## [2026-08-12] file-back | GitHubリポジトリ分析の方法論

subagent 3体との相談結果をanalyses/に保存。発見層+選択的アーカイブ、Template Analysis、設計空間マップ、リスク一覧。index/log更新

## [2026-08-12] split | 外部リポジトリ分析のリスクと罠

GitHubリポジトリ分析の方法論からリスク編を分離・拡充。6+3類型の分析罠、リスクマトリクス追加。親ページ・index/log更新

## [2026-08-12] file-back | パイロット分析4ページ

subagentによる3 repo並行分析 → 個別3ページ + 横断所見1ページ。nishio/llm-wiki-about-nishio + grasp + takker99/AMME-2026S-report。index/log更新

## [2026-08-12] file-back | パイロット分析追加2件 + 横断所見更新

BDL-2026S: 最大規模330p + llm-wiki-about-delite: 43時間停止/CLAUDE.mdのみ/Quartz。横断所見を5件に拡張、停止の2類型・init.txtパターン・命名規則2派・grasp名目利用の乖離を追加。index/log/manifest更新

## [2026-08-12] file-back | パイロット発見のconcept化

5新規: purpose-hoist, 二層設計, 徒歩レビュー, 統合解説層, CLA.md管理 + 4更新: Schema, IndexとLog, スケーラビリティ, Post-ingestレビューにパイロット知見反映。index/log更新

## [2026-08-14] ingest | Wikiとコードリポジトリの関係

nishio cosense: 勉強会「中にコードリポジトリを持つパターン」+ kouchou-ai-developer-wikiページ。raw/に1アーカイブ追加 + manifest追記。touched 6 pages: 1 source new + 1 concept new (Wikiとコードリポジトリの関係) + 3 existing updated (Wiki駆動開発, dd2030-wiki, 研究目的Wikiとプロジェクト目的Wiki) + index/log。内容: 同一repo型vs別repo参照型の対比、SSOTの所在、raw 1ページあたりwiki<1の量的観察、「AIが読む想定」、記憶の外部化が目的

## [2026-08-14] review | 目的↔repo型の対応を検証

subagent相談2往復で「知識の蓄積→別repo参照型・成果物管理→同一repo型」の対応を検証 → 不成立と判定。反証例: grasp/BDL-2026S=知識蓄積+同一repo、dd2030-wiki=成果物管理+別repo。代替基準: コードの有無→生まれ方→知識の向き（wiki=SSOTか）→公開性。新規立ち上げは同一repoがデフォルト。concepts/Wikiとコードリポジトリの関係.md を改訂: 比較表更新 + 含意節の4段階選択 + work/運用規定追加（stalenessは防ぐのではなく記録する）。index/log更新

## [2026-08-14] file-back | repo型の知見を4ページに分散

1: 概念ページに「読む主体はrepo型を決めない」「目的軸とrepo型軸は直交」を追記。2: リポジトリ分析BDL-2026Sに分類ラベル補正（主目的=知識蓄積の同一repo型反証例）。3: 研究課題に配布形式の要件「wiki/単独で取り出せる」を追記。4: 横断所見に#12「分類ラベルは目的ラベルでありrepo型ラベルではない」を追加。index/log更新

## [2026-08-14] file-back | raw/不変性の設計思想

query: Karpathyの不変 vs nishioの実運用とgitignore repoでは不変でない。subagent相談2往復: 観察は部分正しく2類型の混在、不変性の3機能（検証/書き換え自由の担保/LLM範囲境界）、入場時の誓約（性質文→時間規則で例外条項消滅）、コーパスモードの条件付き正当化、「git=不変性担保」撤回と新軸「可視性×転載可能性」。analyses/rawディレクトリの取り扱いを更新（claims候補・未解決論点改訂）+ concepts/3層アーキテクチャの乖離修正（概念文言とAGENTS.md運用の矛盾を解消）+ index/log更新

## [2026-08-14] fix | lint.shのraw参照チェックの偽陽性を解消

正規表現の除外文字に全角括弧（）と→を追加。`・`は実在ファイル「一貫・網羅・頂点-2026-08-11.md」を壊すため追加せず、AMME分析の三層定義セルと方法論のmanifest分離記述は文言を意味保持のまま微修正。MISSING RAW 0件に。index/log更新

## [2026-08-14] file-back | log.mdとgit logの分工

query: 「git管理下ならcommit messageで操作履歴を賄えlog.md不要では？」をsubagent相談2往復で検証。結論: 部分的正しく全体としては誤り。操作時刻vsコミット時刻のズレ、git履歴の書き換え可能性、log.mdにしか書けない7種の情報、粒度のトリレンマ、既存議論はDiors.techのGit+log.md分工とCHANGELOG論争のみ。テンプレート示唆: log.md維持+1行規約・ローテーション・lintサイズチェックの軽量化デフォルト化。analyses/新規 + index/log更新

## [2026-08-14] refactor | log.mdエントリ形式の変更

見出しを `## [DATE] action | 短い題名` に短縮し、詳細は本文（body）に移動。rendering時の見づらさ解消。既存エントリは情報を保持したまま再整形（追記専用の例外として明示的に実施）。`grep "^## \["` によるパースは引き続き可能。AGENTS.mdのフォーマット仕様2箇所・analyses/log.mdとgit logの分工の推奨文案を更新

## [2026-08-14] file-back | log.md形式の既存実装調査

query: 既存llm wikiのlog.md形式を実リポジトリで調査（about-nishio/delite/graspはraw.githubusercontentで実地確認、BDL/AMMEはprivateのためwiki記録のみ）。結果: 見出しは全実装で短い（`## [DATE] action | 短い対象名`がデファクト）、詳細は本文に書くのが標準。種別語彙はabout-nishio (filing-back/deliverable/correction/scaffold)・grasp (implementation+file-back複合) へ拡張。粒度はabout-nishio/graspが時刻まで、deliteは日付のみ。当wikiの旧形式（見出し長文込み）は例外的で、2026-08-14の変更でデファクトに追いついた。concepts/IndexとLogに形式バリエーション節を追加。index/log更新

## [2026-08-14] ingest | microsoft-llmwiki

「Microsoft製のLLM Wiki製品repoをingestしてほしい」の依頼で実施。運用repo5件とは異なる**実装repo（ツール型）**として分析。cloneは発見層 ~/git/llm-wiki-samples/microsoft-llmwiki@b44df6ae（raw/コピーなし・ユーザー選択）。抽出した知見: 3層アーキテクチャの独立収束（index/log形式も当wikiとほぼ同一）、init生成の7セクションAGENTS.mdテンプレート（ガチガチ側の極）、lint 6分類（stale-entries/index-completeness）、weighted query（title 3x/summary 2x/body 1x）、操作層の完全ソフトウェア実装（MCP 14ツール・@wiki /save）、Copilot依存。研究課題「既存の実装との差別化」「配布形式」のTODOにデータ点を追加。
(touched 9 pages: 3 new [リポジトリ分析 microsoft-llmwiki / 操作層 / Microsoft llmwiki] + 6 existing updated [3層アーキテクチャ, Schema, Lint, QueryとFile-back, IndexとLog, バッチIngest, 横断所見, 研究課題] + index/log)

## [2026-08-14] file-back | microsoft-llmwikiの草案への落とし込み候補

query「microsoft/llmwikiからテンプレート草案づくりに有用な手法は？」の回答をfile-back。有用5点: lintのstale-entries/index-completeness分離、weighted query（title 3x/summary 2x/body 1x）、init scaffold最小セット、queries/+type:queryのfile-back制度化、MCP write系安全検証の執筆規約への翻訳。不採用: 7セクション全量・slugify・.wiki/埋め込み・Copilot依存。テンプレート草案ver.1のclaims#2/#4にevidence追記（Microsoftもinitで4分類固定＝初期固定型の分岐、index方式の独立実装+保守コスト対策）。リポジトリ分析ページに落とし込み候補セクション追加。index/log更新
## [2026-08-14] ingest | cosense-link-concepts

「2 hop linksや赤リンクなど、Cosenseのリンク概念を取り入れるのが望ましい。基本概念からLLM wikiとの組み合わせまで幅広くingestしたい」の依頼で実施。前半はvillagepump/nishioの基本概念、後半はLLM Wikiとの組み合わせ（nishio+villagepump+grasp理論+実践例BDL/SMS）。

収集元: villagepump/nishioのCosenseページ群（grasp store + cosense CLI browsePage、Cosenseページ14枚をアーカイブしmanifest.md追記）。確認結果: **BDL-2026S（AGENTS.md:231-236, lint_wiki.py参照数分割）とSMS-2026S-report（lint_wiki.py:3-8）の両方がリンク概念を実装使用していた**（ユーザーの記憶通り）。

抽出した知見: ①Cosenseの2 hop linkは「具体→抽象→別の具体」で思考ジャンプを生むshokai由来の概念。②赤リンク=情報の不在の表現で、LLM WikiのOpen Questionと同型（nishio）。③AIによる赤リンクの延伸（赤リンクをベクトル検索の入力にしてページを生成）。④リンクの4仕事（recall/attention/navigation/読者ケア）を1つの`[X]`に束ねるCosenseの設計と、recallを剥がすgrasp最適設計。⑤come-from（用語-大域の1宣言で全出現をgather）がAI default 裸（AI生成ページのリンク疎）問題の解。⑥参照数分割lint（1頁=broken/error、2+頁=aspect_handle/info）が赤リンク論争への第3の選択肢。

(touched 12 pages: 5 new [Cosenseのリンク概念, 赤リンクとLLM Wiki, リポジトリ分析 SMS-2026S-report, sources×2] + 7 existing updated [リポジトリ分析 BDL-2026S, リポジトリ分析 grasp, このWikiの目的と研究課題, Lint, 赤リンクの数の議論のLLM Wiki, index, log] )

## [2026-08-14] refactor | lintに参照数分類を実装、AGENTS.mdに赤リンク許容を明文化

ingestしたリンク概念をこのwikiの運用に取り込んだ。

- `scripts/lint.sh`: 壊れたwikilinkを参照数で分類（1頁参照=BROKEN=typo or 意図的赤リンク、2+頁=ASPECT_HANDLE=ページ作成候補）。併せてエイリアス解決（`[[X|表示名]]`）とインラインコード内wikilinkの除外
- AGENTS.md: Lintセクションに参照数分類を追記、執筆の機械要件に「赤リンクは許容」を追加
- 既存リンク整理: `[[リポジトリ分析 横断所見]]`→`[[パイロット分析 横断所見]]`（typo修正）、`[[vault-separation]]`→`[[Vault分離と人間-AIの境界|vault-separation]]`（リンク解決）、`[[File-back]]`→テキスト化
- `[[fact-wiki-separation]]`（3頁参照=ASPECT_HANDLE）を概念ページ化 — 参照数分類lintの最初の実地適用事例
- 残存: `[[Low-background steel]]`、`[[LLMと盆栽]]` は意図的赤リンクとして放置（LLMと盆栽はrawソースあり、ingest候補）

(touched 5 wiki pages: 1 new [fact-wiki-separation] + 4 existing updated [QueryとFile-back, リポジトリ分析 SMS-2026S-report, Wikiはワークショップ, Lint] + index/log、非wiki 2 files [lint.sh, AGENTS.md] )

## [2026-08-14] adopt | MCP不採用・AGENTS.md+SKILL.md二層採用

query: 「MicrosoftはMCP多用のガチガチ構成。本repoのテンプレートではMCPを採用せず、中間的立ち位置のAGENTS.md+SKILL.mdを採用したい。なぜなのか自分にめっちゃ質問を繰り返したうえでsubagentと相談検討して」の依頼で実施。自己質問8問（context圧迫の実体と定量・デメリット網羅・利点の代償・中間の正しさ・単層との差・固有リスク・表現の正確性・実験台の自己整合性）の後、subagent相談2往復。

1往復目: microsoft/llmwikiのMCP 14ツール定義を実測 — 6.3KB≈1.6-2.0Kトークン/ターン常駐で**単独では軽微**（実害は集約環境・注意容量・キャッシュ無効化）。SKILL.mdもfrontmatter ~100トークン/skillが常駐（ゼロコストではない）。Agent Skillsは2025-12オープン標準化・40+プラットフォームで形式互換（発見パスのみ非標準、`.agents/`へ集約進行・Claude Codeのみ例外）。自己不整合ではないが「薄さはAMME由来の外部実証・自己適用は厚さ側のデータ点」と明文化が必要。1.9KBはスコープ限定で売りにしない。

2往復目: 推奨構成 = 3層同梱（AGENTS.md 4-6KB自己完結 + `.agents/skills/llm-wiki/SKILL.md` + root `scripts/lint.sh`、GitHub Template Repository配布）。lint.shはskill内に移さない（skill非ロード環境から到達不能）。明示パス参照が主契約・auto-discoveryはボーナス。OpenAIがAGENTS.md+`.agents/skills/`+scripts構成を公式OSS運用に採用（文書+skill構成の実証）。

決定: **MCPはデフォルト不採用・オプション追加可**。理由の複合化（context圧迫は単独軽微のため主理由から降格 → 集約環境での加算+セットアップ障壁+環境非依存維持+透明性+scripts/SKILL.mdでの代替可能性が主）。analyses/新規 + テンプレート草案ver.1にclaim#9+evidence追記 + 研究課題に自己適用実験TODO追加。index/log更新
(touched 5 wiki pages: 1 new [MCP不採用とAGENTS.md+SKILL.md二層採用の根拠] + 3 existing updated [テンプレート草案ver.1, このWikiの目的と研究課題, index] + log)

## [2026-08-14] file-back | 配布形式の決定とテンプレートの動機

ユーザーが動機（お決まり経路の再発明防止・llm-wiki.mdからの立ち上げ品質の揺れ対策）と配布形式（`template/`ディレクトリを新規wiki rootに手動コピペ・お膳立てがメイン）を提示。subagent相談2往復で妥当性検証し合意内容をanalyses/に保存。

1往復目: コピペ方式は妥当だが「最終状態ファイルのコピー」であり「init指示のコピー」ではないことが条件（delite init.txt失敗例）。ドリフトは同期機構なしで許容+バージョン記載。研究repoの文言は絶対コピー禁止。形式例はインラインコードブロックのみ。npx create-llm-wiki却下。

2往復目（反論4点: claim#7の2軸性・検証済みonlyの薄さ・複数LLM検証のコスト・customization pointsの矛盾）: ①claims対応表を「記述的検証×規範的決定」の2軸に（未決のままデフォルトは決められる）②「検証済みのみ焼き込み」は撤回・文種4分類（実証済み知見/お決まり経路/多数派デフォルト/研究repo固有）③v0.1検証は1モデル×2回+lint+構造diff（2 LLM×2目的はM2へ繰り下げ）④customization points撤回・設定事項0/記入事項1（purposeのみ）、variant guideへ移行。

template/ v0.1の構成スケッチ（AGENTS.md 9セクション+README+lint.sh+raw/manifest.md+wiki空骨格）とbootstrap成功基準（Stage 0/1/2）も同ページに記録。研究課題の配布形式TODOに暫定採用+クローズ条件（M1/M2/M3）を追記。
(touched 3 pages: 1 new [配布形式の決定とテンプレートの動機] + 1 existing updated [このWikiの目的と研究課題] + index/log)

## [2026-08-14] ingest | SKILL併用LLM Wiki 6事例

「mcpを使ったllm wikiの事例としてmicrosoft/llmwikiをingestした。SKILLを併用している事例を探したい」の依頼でweb検索 → raw/に7ファイルアーカイブ（Astro-Han 1.9k★・jackwener・vanillaflava・toolboxmd・micuintus・ivankuznetsov×2、manifest.md追記済み）→ 観点「SKILL+Wikiの二層設計の詳細比較」でingest。

抽出した知見:
- **AGENTS.md/SKILL分担の5パターン類型化**: A: SKILLがSchema層を吸収（Astro-Han・micuintus） / B: entry file数十行+操作skillの二層（jackwener、**本wikiと同一構造の独立収束**） / C: 薄いCLAUDE.md+外部スキーマ/設定ファイル分離（vanillaflava） / D: hooksによる自動注入（toolboxmd、プラットフォーム固定を許容） / E: 1行トリガー+skill+MCP併用（ivankuznetsov）
- SKILL分割粒度: 単一+lazy-loading（Astro-Han・micuintus）vs 操作別分割4-6個（jackwener・vanillaflava・ivankuznetsov）vs loader+分割（toolboxmd）
- **Astro-Hanが「MCP・hooksはtool-agnostic skillの範囲外、agent harnessの仕事」をDesign Boundariesで明言** → MCP不採用決定の独立収束の追証
- ivankuznetsovはskill→QMD MCPツール呼び出しの併用で実運用成功 → 「デフォルト不採用・オプション追加可」の拡張パス実証
- 大規模実装は「検証・決定的実行はコード（scripts/CLI）、手順はskill」を共通採用、全6実装のが共通のスキーマ外部化（wiki-schema.md）は人間編集とskill手順の分離に有効
- 残課題: lucasastorian/llmwiki（808★・MCP-native）とPratiyush/llm-wiki（229★・16 lint規則コード化）を別途分析候補に追加

(touched 12 pages: 7 new [sources×6 + リポジトリ分析 SKILL併用6事例] + 3 existing updated [AGENTS.md+SKILL.md二層設計, 操作層, MCP不採用とAGENTS.md+SKILL.md二層採用の根拠] + index/log + raw/manifest.md)

## [2026-08-14] file-back | SKILL併用6事例はライト分析で完了と記録

「深掘り分析必要そう？」の問いに対し、不要判断（microsoft-llmwikiのclone実測は設計決定の直接参照点だったが、6事例は既に二層採用決定を支持するデータ点で設計判断は抽出済み。[[事前にやろうとしない運用哲学]]に整合）。深掘りのトリガー（①テンプレートSKILL.md執筆時 ②claim争われた時 ③MCP-native実装がMCP指針の参照点になる時）を付して研究課題ページの「既存の実装との差別化」TODOに記録。
(touched 2 pages: 1 existing updated [このWikiの目的と研究課題] + log)

## [2026-08-14] file-back | AGENTS.mdとSKILL.mdの分担基準

人間との設計議論をfile-back。常時行動（queryの作法・file-back提案・lint発動ポリシー）はAGENTS.md、トリガー操作（ingest）はSKILL.md、機械チェックはscripts/の3分解。opencode仕様（[[2026-08-14 opencode Agent Skills仕様]]、raw/にアーカイブ+manifest追記）からskillロードはagentの自律判断＝LLMの想起依存と判明し、常時行動をskillに置くと信頼性が落ちる根拠に。トリガー表・保険サマリは不要（2025-12-18オープン標準化で非対応環境消滅）、明示パス参照1行のみ残す。 (touched 6 pages: 1 new source + 3 existing updated + index/log)

## [2026-08-14] adopt | v0.1スコープ決定（二層構成・対象範囲・規範のみ原則）

「そろそろtemplateを作れるだけの議論が整ったか」のsubagent相談2往復（外部コンサル2往復）の結果を決定として記録。結論: 議論はv0.1作成水準に達している。事前決定3点:

1. **v0.1は二層構成（skill同梱）で作る。単層自己完結案は撤回** — 単層の根拠だった「配布管理コスト」はGitHub Template Repository（別repo前提）時代の論点で、コピペ方式では消滅。分担基準（skill必須同梱・保険サマリ不要）は配布スケッチより後発決定（log.md順で確認）。二層は最もエビデンスの強い構成要素（AMME実証・jackwener独立収束・6事例全件）で、M2検証の一回性から後回しにできない
2. **claims対応表の骨組み作成**（[[claims対応表]]）— 9 claims × 2軸（記述的検証×規範的决定）の追跡器。確信度タグとしてv0.1執筆の迷いを消す
3. **対象範囲: ビジネス/チーム系以外** — 個人・研究・読書・プロジェクト（開発）系が実証経路（パイロット6件中5件+grasp）。プロジェクト系固有要素（コードrepo・attribution・Qバックログ）は構造の外の追加物で留保不要。ビジネス/チーム系のみvariant guide（実証なし）。スコープ限定はREADMEに明示（暗黙の限定はサイレント離脱を生む）

**執筆原則: templateは規範のみ** — 「こうする」という指示だけを書き、検証状態・エビデンス・根拠・動機は一切書かない（「動機不記載」の一般化）。実証されているかは研究wikiの領分であり、templateを使う側のwikiにとってはどうでもいい。

(touched 5 pages: 1 new [claims対応表] + 2 existing updated [配布形式の決定とテンプレートの動機, このWikiの目的と研究課題] + index/log)

## [2026-08-14] adopt | 検証方針改訂 — determinism撤回・育成評価へ

人間の指摘でQAゲートを改訂。「Stage 1: 同一モデル×2回の決定性」は撤回（再現性は目的ではない。揺れ対策の狙いは「いまいちな方向に進まない」方向付けであり、効果はbootstrap時点で測れず育ったwikiでしか評価できない）。新方針: 立ち上げスモークはM2 wikiが兼ねる（バグは立ち上げ時に自明）、主たる検証は「templateで外部wikiを立ち上げ育て、ある程度大きくなったらこのrepoが読んで評価」— 既存のGitHubリポジトリ分析方法論を適用し、結果をv0.2へフィードバック。confoundは外部リポジトリ分析のリスクと罠のフレームで扱う。旧Stage 0/1/2・構造diff・log形式一致は廃止。
(touched 2 pages: 2 existing updated [配布形式の決定とテンプレートの動機, このWikiの目的と研究課題] + log)

## [2026-08-14] feat | template/ v0.1実装

M1達成。事前決定（v0.1スコープ決定）を実装に落とした。

人間の設計指摘2件を反映:
- **必須/任意の2分類**: concepts/ + sources/ は必須、entities/ + analyses/ は任意（rename・削除可。analyses相当はsynthesis/decisions等の名前が存在）。templateには4分類同梱、AGENTS.md+READMEに任意性を明記
- **skillは操作別分割**: llm-wiki-ingest / llm-wiki-lint の2つ（6事例の操作別分割が多数派）。query/file-backは常時行動としてAGENTS.mdに残留（分担基準維持）。不要なskillはユーザーが削除可=Optionality
- **starter kit原則**: templateはstarter kitであり改変は前提・推奨。継承すべきは設計思想（3層・raw/不変・indexカタログ・file-back習慣）のみ。改変はdriftではなく適応（git履歴で戻せる）。README+AGENTS.mdに宣言を明記

実装ファイル（15ファイル）: AGENTS.md 4.8KB（9セクション）/ README.md（コピー手順・最初の30分・設計思想・スコープ宣言・改変自由宣言）/ scripts/lint.sh（研究repo版からraw検証2種を除去し一般化。赤リンク参照数分類は維持）/ skills×2（スタンドアロン可読）/ raw/manifest.md / wiki骨格（index・log・overview + 4分類.gitkeep）

スモークテスト: templateを /tmp にコピーしlint.sh実行 → 空骨格でクリーン。検証方針（2026-08-14改訂）に従い、正式な検証はM2（templateで育てた外部wikiをこのrepoが読んで評価）。

(touched 3 pages: 2 existing updated [配布形式の決定とテンプレートの動機, claims対応表] + template/ 15ファイル新規 + log)

## [2026-08-14] file-back | ingestとfile-backの反映方法の同型性

query: 「ingestとfile-backはrawから抽出かログから抽出かの違いで、反映方法は同じでは？」の検証をsubagent相談2往復で実施。結論: 設計思想レベルで正しい（gist L13/L39: 複利は同型、nishio L240定義+L222実践=新規+既存更新の複数ページ編み込み）。本当の違いはソースの性質・義務性・grounding契約・動機の4点のみ。頻度制御=非対称維持・実行深さ=軽同型の2軸分解を採用。template/AGENTS.mdのFile-back節に実行契約の欠損を実地確認（研究wikiのstep5よりさらに欠損）。analyses/新規 + concepts/QueryとFile-back.mdに注記（「このログ」=会話ログ）+ 当wiki実装の更新 + index/log更新
(touched 3 pages: 1 new [ingestとfile-backの反映方法の同型性] + 1 existing updated [QueryとFile-back] + index/log)

## [2026-08-14] refactor(agents) | file-backに実行契約を追加

研究wiki AGENTS.md Query step5とtemplate/AGENTS.md File-back節に「既存ページへのwikilink・明らかに影響を受けるページの更新・矛盾の明示・index/log更新」を追加（ingestの実行契約の軽量版。頻度制御の非対称は維持。フィルタ規則は追加せず人間ゲートに委任）
(touched 2 files: AGENTS.md + template/AGENTS.md + log)

## [2026-08-14] refactor | template v0.1レビュー反映（README移動・メタ文言削除・frontmatter委譲）

人間のtemplateレビュー指摘4点を反映:

1. **template/README.md廃止** — コピー先の既存README.mdと衝突するため。コピー手順・最初の30分・設計思想・スコープ宣言は配布側repoのroot README.mdに移動（root READMEの陳腐化修正も兼ねる: 「raw/は1件のみ」等の乖離解消）
2. **バージョン番号を全部削除** — templateに自己言及メタ文言を置かない。配布形式ページの「templateにバージョン+日付の1行記載」も撤回（改変される前提なら番号は無意味）。migration noteは配布側READMEのみ
3. **AGENTS.mdから出所・git履歴の言及を削除** — 「このwikiはStarter Kit（v0.1）からコピー」「改変はgitの履歴に残るので気軽に試せる」を除去し、冒頭の設計思想継承+改変自由の2行に統合
4. **frontmatter形式はingest skillに委譲** — file-backは既存wikiページを形式例として参照するため、最初のページ生成に使うingest skillに書くだけで足りる（AGENTS.mdの機械要件は引用の流れ・index行・log行・赤リンク許容のポリシーのみに縮小）。index行・log行はingest/file-back/lintの交差点のためAGENTS.mdに残留（分担基準の交差点ルール）

(touched 4 pages: 3 existing updated [配布形式の決定とテンプレートの動機, claims対応表, overview] + README.md刷新 + template/ 5ファイル修正 + log)

## [2026-08-14] refactor | template調整（manifest廃止・file-back拡張・PDF方針1行）

人間の事前レビュー指摘5点への対応。M2着手前の軽微調整:

1. **raw/manifest.md廃止** — 研究repoのmanifestは「raw/*がgitignoreされる」前提の存在記録だった（例外構成の実証例）。templateはraw/追跡デフォルトなのでgitが一覧・履歴を提供し、出典URLもsourcesページfrontmatter（source_url:）で記録済み → 重複メンテ作業なので削除。README・ingest skill・treeスケッチも修正
2. **file-backを広義化** — トリガーを「Query回答後」から「Query回答後や作業（実装・議論・調査）中の知見の後」に一般化（nishioのプロジェクト目的Wiki「実装中に発覚したことを書く」がエビデンス）
3. **PDF等の非テキストingest** — ingest skillの注意に1行追加: 「まずテキスト抽出で読む。図表が重要と判断したページのみ、当該ページと前後数ページを画像化して視覚モデルで読む」。詳細手順（references/化）は初回実遭遇時に書く（事前にやろうとしない）
4. **言語（英語化）は現状維持で記録のみ** — AGENTS.mdは人間と共進化するファイルで、wiki本文が日本語なら指示も日本語で一貫が整合的。英語化は国際配布（M3）時の選択肢
5. **AGENTS.md肥大化は既存知見で解決済みと確認** — BDL 15.8KBの原因はドメイン知識（skillで吸収不可）、解決はvanillaflava Cパターン（外部スキーマファイル分離、ver.2採用検討）。v0.1はvariant guide候補に維持

(touched 3 pages: 2 existing updated [配布形式の決定とテンプレートの動機, README.md] + template/ 4ファイル修正 + log)

## [2026-08-14] file-back | overviewの役割

query: 「overview.mdの役割は？Karpathyの原型にはなかったのでは」→ 検証結果: 原型（gist）の特殊ファイルはindex/logのみで、overviewは本wikiの初期コミットでの独自発明。ただし機能（人間向けの入門の1枚）はnishio実測12.6%・vanillaflava Home/Overviewに元ネタあり。人間向けの入口ページとして位置づけ、concepts/新規作成。index/log更新のほか、理解のボトルネック・このWikiの目的と研究課題にリンク追加
(touched 3 pages: 1 new [overviewの役割] + 2 existing updated [理解のボトルネック, このWikiの目的と研究課題] + index/log)

## [2026-08-14] file-back | templateに書き換え原則とconcepts atomicを反映

query: 「conceptsはatomicに保ち、追記ではなくページそのものを書き換える」話の所在確認 → raw源を検証し2話の隣接を特定（villagepump L253-260: concepts/強く簡潔（atomic）/リンクハブの簡潔さポリシー + L244: nishio「source of truthがあると追記追記になってしまう」）。[[Wikiはワークショップ]]・[[fact-wiki-separation]]にfile-back済みだったため新規ページなし。これをtemplate v0.1に反映（人間の承認済み・A+B+C全部）:

1. **A: template/AGENTS.md冒頭** — 設計思想リストに「追記ではなく書き換える・conceptsはatomic」を追加
2. **B: template/AGENTS.md執筆の機械要件** — 「wiki/のページは追記ではなく書き換えで更新（raw/がsource of truthなので書き換え・削除は自由）」「concepts/はatomicに保つ（肥大化したら株分け提案）」「ページタイプ別簡潔さの目安（concepts強く簡潔/entities簡潔/sources中程度/analyses長め可）」の3行
3. **C: ingest SKILL.md手順4** — 「追記ではなく既存記述と新ソースを統合して書き直す」を明示

整合のため設計思想リストを3箇所同時更新: root README.md（設計思想セクションに2項目追加）+ claims対応表starter kit原則 + 配布形式の決定とテンプレートの動機
(touched 3 pages: 2 existing updated [claims対応表, 配布形式の決定とテンプレートの動機] + README.md + template/ 2ファイル修正 + log)

## [2026-08-14] file-back | 書き換え原則の適用外

query: 「統合した書き換えではなく追記が適しているパターンは？」→ 判別軸は状態vs出来事。概念（状態）は書き換え、時系列の蓄積（出来事）は追記。具体例: log.md・日記（[[IndexとLog]]・[[日記とLLM Wikiの併用]]）、履歴が価値のページ（nishio実Wikiの## Updates追記、[[リポジトリ分析 llm-wiki-about-nishio]]）、人間の手が入った領域。注釈: 追記も永続せず蓄積の後に整理（書き換え）が来る（villagepump L226の1日単位の切り取り）。[[fact-wiki-separation]]に「書き換え原則の適用外」節として追記
(touched 2 pages: 1 existing updated [fact-wiki-separation] + index/log)

## [2026-08-14] file-back | index.md存廃の設計判断

query: 「index.mdは本当に必要か？Cosenseの思想ではindexは筋悪に見える。肥大化のデメリット vs 廃止のデメリットはどちらが大きいか？」→ subagent相談2往復で検証。結論: **index必須維持**（廃止のデメリットが大きい）。Cosense批判の分解: 大きなリンク論は適用範囲外（indexはwikilinkグラフ外）、本質はプラットフォーム非対称性、真の核心は「明示的登録作業」への違和感。代替4案（ls/検索/タグ/グラフ）は部分地図に過ぎず、組み合わせは分散した非決定的indexに退化。肥大化は可視・有界・出口あり（カテゴリ分割/1/8圧縮/株分け）、廃止は不可視・サイレントなrecall低下。推奨3段階（未実装）: ①lintにstale-entries追加 ②AGENTS.mdに「indexはキャッシュ」宣言 ③生成型indexをvariant提示。analyses/新規作成、IndexとLog・LLM Wikiのスケーラビリティにリンク追加
(touched 3 pages: 1 new [index.md存廃の設計判断] + 2 existing updated [IndexとLog, LLM Wikiのスケーラビリティ] + index/log)

## [2026-08-14] feat | index.md存廃の結論をtemplate v0.1に反映

「index.md存廃の設計判断」の3段階アクションを実装（人間の承認済み）:

1. **stale-entries lint追加** — `scripts/lint.sh`・`template/scripts/lint.sh`に「indexエントリ→実在ファイル」チェックを追加（URLエンコード%20デコード対応。ヘッダ例示行は除外）。負荷テスト: 実在しないエントリをSTALE検出→復元で0件を確認
2. **「indexはキャッシュ」宣言** — `template/AGENTS.md`・本wiki `AGENTS.md`の執筆の機械要件に「index.mdはページから導出可能なビューのキャッシュ。陳腐化・欠損時はページ冒頭を読んで再生成してよい（lintが検証）」を追加。lint手順の機械チェック一覧にもstaleを追記（本wiki AGENTS.md + template lint SKILL.md）
3. **生成型index variant** — `template/VARIANTS.md`を新規作成（frontmatter要約+生成スクリプト方式とトレードオフ）。README.md「改変は自由」にVARIANTS.mdへの言及追加

(touched 2 pages: 1 existing updated [index.md存廃の設計判断] + template/ 6ファイル修正 [AGENTS.md, scripts/lint.sh, .agents/skills/llm-wiki-lint/SKILL.md, VARIANTS.md(新規)] + 本wiki AGENTS.md + scripts/lint.sh + README.md + log)

## [2026-08-14] refactor | VARIANTS.md撤回（改変事例集は不要）

前エントリで作成した `template/VARIANTS.md`（生成型indexの改変事例集）を削除し、READMEの言及もrevert。理由（人間の判断）: 「改変は自由（starter kit）」宣言がある以上、**改変の仕方は各wikiのagentが自分で考えればよく、改変事例集を配布する必要はない**。生成型indexのトレードオフ分析は[[index.md存廃の設計判断]]の検証メモに残存。1・2（stale-entries・「indexはキャッシュ」宣言）は有効のまま
(touched 2 pages: 1 existing updated [index.md存廃の設計判断] + template/VARIANTS.md削除 + README.md revert + log)

## [2026-08-14] refactor | lint.shをskillディレクトリ内へ移動（記録済み決定の撤回）

query: 「templateにscripts/lint.shがあるけど、.agents/skills/llm-wiki-lint/に移していいのでは？rootに置く意味が薄い」→ 記録済み決定（2026-08-14 adopt: 「lint.shはskill内に移さない」）の撤回議論を経て、**本wiki + template 両方に自己適用**（人間が「template + root自己適用」を選択）。

- **撤回の根拠**: 旧決定の理由「skill非ロード環境から到達不能」はauto-discoveryとfile-reachabilityの混同。同一決定内の「明示パス参照が主契約」と矛盾——AGENTS.mdがパスを明示すれば、スクリプトはskillロードの有無と無関係にファイルとして実行可能
- **新配置の利点**: ①手順（SKILL.md）と決定スクリプトの凝集性（lint.shの出力解釈はSKILL.mdに定義されている） ②root `scripts/`名前空間の解放（既存コードrepoに埋め込む場合のdev用スクリプトとの衝突・`scripts/lint.sh`の曖昧さを回避） ③skill単位の移植性
- **6事例との関係**: 「検証・決定的実行はコード」の分担原則は維持（配置は規定しない）。6事例のroot `scripts/`配置は記述的な観察であり規範ではない
- 実装: 本wiki + template のlint.shを `.agents/skills/llm-wiki-lint/scripts/` へ移動（自己相対パスを `../../../wiki` に修正）、本wiki AGENTS.mdのLintセクションをスキル委譲に書き換え（手順は `.agents/skills/llm-wiki-lint/SKILL.md` 新規に移管。root初のskill）、template lint SKILL.mdのパス参照を更新
- 自己適用実験の部分着手: lint操作のskill化（[[MCP不採用とAGENTS.md+SKILL.md二層採用の根拠]]残課題TODOに記録。ingest等の他操作は未実施）

(touched 8 pages: 7 existing updated [MCP不採用とAGENTS.md+SKILL.md二層採用の根拠, 配布形式の決定とテンプレートの動機, このWikiの目的と研究課題, Lint, AGENTS.md+SKILL.md二層設計, リポジトリ分析 SKILL併用6事例, index.md存廃の設計判断] + log + 非wiki [本wiki AGENTS.md, .agents/skills/llm-wiki-lint/SKILL.md 新規, lint.sh×2移動, template lint SKILL.md])

## [2026-09-03] observation | template instantiateのfrontmatter沈黙

`~/git/elastic-wave-analyzer-wiki`（template v0.1 で instantiate）を確認したところ、frontmatter が `sources/*.md`（2ファイル）にしか付いていなかった。concepts（17）・entities（2）・analyses（1）・index/overview/log は全て frontmatter なし。subagent 相談の結果:

- 挙動は template + ingest SKILL.md の明示的仕様に忠実（`raw:` は sources のみ必須）。concepts/entities/analyses の frontmatter は template AGENTS.md で完全に沈黙
- lint も frontmatter を検査しない＝「書いても書かなくてもよい」領域
- ユーザーには「意図してない結果」に見え、沈黙は無自覚に発生している
- 研究wiki AGENTS.md には「frontmatter は任意」と明記、template には不在 → 二層間のポリシー不一致

1. `template/AGENTS.md` 執筆の機械要件に「frontmatter は任意（sources 以外）。書く場合はページ種別に応じて `tags:` / `dates:` / `status:` / `sources:` 等のメタ情報を付加してよい。書かなくても wiki は機能する」を追加。沈黙を「意図された沈黙」に変える最小介入
2. AMME-2026S-report（パイロット3、100ページ・frontmatter 不使用）と独立した2例目の「frontmatter 最小運用」事例として記録

教訓: template の沈黙は実装上は最小哲学と整合するが、instantiate 側が「concept にもメタ情報が載る」挙動を期待すると意図の不一致になる。沈黙は書かないことが正解ではなく、**「書かなくてよい」を1行で宣言する**ことが正解。

## [2026-09-03] refactor | LLM Wiki main value = knowledge network の明文化

ユーザーの「knowledge graph の側面のほうが大事に思える」指摘を出発点に、subagent と深く相談。根底的な発見:

1. **「raw/ が唯一の source」は gist に書かれていない派生解釈** — Karpathy は raw/ を source of truth として定義するが、**価値の中心として 3 回繰り返される主張（compounding artifact / cross-references / synthesis）に raw/ への言及は一度もない**。file-back も明示的に 2 つ目の source として位置付け（gist line 39）
2. **nishio の raw/ への態度は 3 段階で変遷**: 厳格視 → 階層化・分散化 → 「再生成可能なら gitignore 可」。**捨てたのではなく役割を 2 種類に分けた**（スナップショット型/ライブ型）
3. **LLM Wiki の main value = knowledge network** — Karpathy/nishio/全パイロット実装/ユーザーの直感の全てが支持。raw/ SSOT は補助装置（4 機能: 検証可能性・作文リスク防衛・ライセンス・LLM 範囲境界）

反映:

- 新規ページ 2 件: `analyses/raw SSOT原則への根本検証.md`（605行、根本検証の包括的議論）+ `concepts/LLM Wikiのmain value.md`（統合的結論のサマリ）
- 既存ページ 3 件更新: [[3層アーキテクチャ]] に「価値の中心は knowledge network」を明記・[[rawディレクトリの取り扱い]] に「補助装置」補遺セクション追加・[[LLM Wikiの作文リスク]] に「主要防御は sources frontmatter」を明文化
- [[claims対応表]] に新規 claim#10 追加（文種②お決まり経路）。既存 claim#1/#6/#8 の規範的決定欄に補助装置視点を追記
- template への反映は保留（v0.1 はほぼ妥当、v0.2 への minor 反映で足りる）

教訓: 過剰解釈（raw/ SSOT = main value）の解消は、本質（knowledge network = main value）の明文化と同義。 template 設計にとって重要な方針転換であり、ver.2 以降の claims に反映する価値がある。 M2（template で育てた外部 wiki をこの repo が読んで評価）で事後検証する。

(touched 6 pages: 2 new [raw SSOT原則への根本検証, LLM Wikiのmain value] + 4 existing updated [3層アーキテクチャ, rawディレクトリの取り扱い, LLM Wikiの作文リスク, claims対応表] + index/log)

## [2026-09-25] feedback | 下流wiki (txa-xray-ct-wiki) の出典運用の明文化を取り込み

下流wiki (txa-xray-ct-wiki) で「conceptsページがどれもfrontmatterを持たない。どのrawやURL、repoから参照したのかわからない」という不満が再発 — 2026-09-03 の frontmatter沈黙 observation と同型だが、今回は**研究wiki (検証可能性要求が高い用途) での実感**として出た。subagent 2往復相談の結果、claim#10 の撤回と衝突しない形で落とし所が見つかった:

- concepts/entities の出典は**本文中の sources ページ [[wikilink]] (claim粒度) が正本**、frontmatter `sources:` は必須化しない — claim#10 と整合。理由: (a) 一般知識由来の著者-年表記は対応物が存在せずfrontmatterに書けない (b) 書き換え運用では二重帳簿のsync漏れ＝偽出典 (c) atomicity は概念の粒度で引用の粒度ではない (複数出典混在が普通)
- analyses の frontmatter `sources:` は入力 raw の列挙 (**reproducibility manifest**) という別の意味として明文化。reproducibility manifest は「ファイル列挙→再実行可能」の計算的依存に成立し、証拠的依存の concepts には通用しない
- 著者-年表記は**帰属引用 (命名・背景) vs 内容引用 (原典の主張が根拠)** で区別。内容引用は原典 ingest を前に必要。「数値→ingest」ではなく「内容引用→ingest」で切る
- lint: 出典引用ゼロページ列挙 (赤リンクは `?` 併記)・著者-年表記棚卸し (LLM判定)・analyses manifest の raw パス存在チェック

template への反映: template AGENTS.md 執筆の機械要件に2行・template lint SKILL.md に provenance 機械/意味チェックを追加。正本の設計記録は txa-xray-ct-wiki の `wiki/analyses/出典運用の設計判断.md`。

教訓: 「意図された沈黙」の1行宣言 (2026-09-03) に加えて、**出典の正本がどこにあるか (frontmatter でなく本文wikilink) を1行で宣言する**必要がある。宣言なしの沈黙は下流wikiで「欠陥」として再発見される。

(touched: template/AGENTS.md, template/.agents/skills/llm-wiki-lint/SKILL.md, template/wiki/log.md)

## [2026-09-25] adopt | 目的の再定義 — 設計対象を作者本人のwiki群に限定

「汎用テンプレート（誰もが使える）」から「**自分のニーズの範囲で一般化されたテンプレート**」へ軌道修正。動機の記録（[[配布形式の決定とテンプレートの動機]]）は初めから「**自分が** wikiを安心して楽に立ち上げられるようになる」であり、動機=自己利便／研究課題=汎用抽象の乖離を是正する形。AGENTS.mdの乖離顕在化規則の適用にあたる。subagent相談1往復（波及マップ・中間案のレビュー）を経て決定。

- **設計対象**: 第一のユーザーは作者本人。一般化は「自分の複数wiki×複数LLMに足りる水準」まで。80億人・数千万人に共通する操作の仮定は立てない。検証オラクルは「purposeの異なる自分のwiki群」（下流wiki 2件）——欠陥は自分の運用スキルで吸収されず別コンテキストで表面化する（2026-09-03 / 2026-09-25の下流wikiフィードバックが実例）
- **配布**: GitHub公開は維持。「使ってもいい」であって他人の使いやすさへの配慮義務ではない（as-is）
- **研究**: LLM Wikiの運用・自体の研究は継続。他人の事例をingestしてアイデアを得ることは目的と矛盾しない
- **削除**: 既存実装との差別化を研究課題から削除（配布競合の位置づけが消えるため）。分析ページの知識は設計判断の根拠として残す。llm-wiki.app・CLIツールの未着手分析も不要化
- **語定義**: 「汎用」=ドメイン非依存（自分の複数wiki×複数LLMに共通）。「誰にでも使える」は主張しない
- **M2再定義**: 「外部wiki」→「この研究wiki以外のwiki」。下流wiki 2件（elastic-wave-analyzer-wiki、txa-xray-ct-wiki）が該当
- **npx却下の再検討条件**「外部利用者10人以上」は廃止（却下自体は戦略ミスマッチで維持）

波及: AGENTS.md（目的・問い）／[[このWikiの目的と研究課題]]（再定義節・課題更新）／[[配布形式の決定とテンプレートの動機]]（動機・M2・対象範囲・npx）／[[claims対応表]]（語定義）／README・overview（スコープ・現状）／concepts群の規範的「汎用」6箇所（語定義に反映）／index。template/とリポジトリ分析ページ群は無変更（「動機をtemplateに書かない」決定のおかげ）。

教訓: 動機の記録と研究課題の記述が乖離していても、片方（動機）だけが正しかった。目的を見直すときは「当初の動機の記録」を最初に読み戻す。

(touched 14 files: 12 wiki [このWikiの目的と研究課題, 配布形式の決定とテンプレートの動機, claims対応表, overview, index, log + concepts 6件: 研究目的Wikiとプロジェクト目的Wiki, LLM Wikiの応用領域, 目的明示（purpose-hoist）, AGENTS.md+SKILL.md二層設計, LLM WikiテンプレートのOptionality, 理解のボトルネック] + 非wiki [AGENTS.md, README.md])

## [2026-09-25] file-back | 下流wiki 2件のentityページ作成

M2の一次資料である下流wiki 2件をentitiesに登録。2件とも本文中で2+頁から参照されておりentity化の基準を満たしていたが未登録だった。

- [[elastic-wave-analyzer-wiki]] — template v0.1 instantiate 1件目。frontmatter沈黙（2026-09-03 observation）のフィードバック元。**追加観察: AGENTS.mdのpurpose欄がプレースホルダのまま**（2026-09-25時点。目的は overview 側にのみ存在）— purpose-hoist「空欄のまま運用しない」指示が未遵守の実例
- [[txa-xray-ct-wiki]] — 2件目。出典運用（2026-09-25 feedback）のフィードバック元。app/・tests/とwiki/が同居するコードrepo一体型

あわせて [[このWikiの目的と研究課題]]・[[配布形式の決定とテンプレートの動機]] 内の実名表記をwikilink化し、READMEにリンク追加、index.mdに収載。

(touched 7 files: 2 new [elastic-wave-analyzer-wiki, txa-xray-ct-wiki] + 4 existing updated [このWikiの目的と研究課題, 配布形式の決定とテンプレートの動機, README, index] + log)

## [2026-10-03] file-back | Hermes Agent llm-wiki skillとの比較

query: 「Hermes AgentにはLLM wikiを作る組み込みのagent skillがあるようだ。自分はそれとは別にLLM wikiの研究&template開発をするLLM wikiを~/git/llm-wiki-templateに作成し、そこのtemplateを用いている。双方を比較し、機能レベル、設計思想レベルの双方で相違点を明らかにしてほしい。またllm-wiki-templateの流儀からみて、意外に感じられるHermes AgentのLLM wiki skillの特徴もあれば教えてほしい」

Hermes Agentの`llm-wiki` skill（v2.1.0）と本テンプレート（v0.1）を比較。analyses/新規作成。

- 機能レベル: 管理ファイル（単一SKILL.md vs AGENTS.md+2skill+lint.sh）、frontmatter（必須 vs sourcesのみ必須）、タグ管理（タクソノミー vs なし）、provenance（段落末マーカー vs wikilink）、source drift検出（sha256 vs なし）、矛盾処理（frontmatter vs lint意味チェック）、品質シグナル（confidence vs なし）、lint（12項目 vs 機械+意味）、Obsidian連携（充実 vs なし）、ファイル命名（英語強制 vs 言語非依存）、赤リンク（broken vs 許容）、目的（なし vs 必須）、配布（プラットフォーム組み込み vs as-is starter kit）
- 設計思想: agent管理の完成システム vs 人間とLLMの共進化、機械的メタデータ vs 人間の判断、raw不変+sha256 vs raw不変（人間の目）、Obsidian依存 vs git+エディタ、完成品 vs 研究仮説
- テンプレートの流儀から見たHermesの意外な特徴: agentへの権限集中、provenanceの過剰設計、sha256による完全検証、Obsidianへのツールロックイン、「追記ではなく書き換え」の共通点、赤リンクの扱い、研究リポジトリとしての自己言及、「目的」の必須化

(touched 4 files: 1 new [Hermes Agent llm-wiki skillとの比較] + 3 existing updated [赤リンクとLLM Wiki, Schema（AGENTS.md）, このWikiの目的と研究課題] + index/log)

## [2026-10-23] file-back | LLM Wiki実装のingest形式と運用の比較

`~/git/`配下のLLM Wiki 8実装と実装repo 1件を4 subagentでsurveyし、ingestの形式と操作・運用を横断比較した。対象は自作wiki 5件（txa、wings、EWA、information-seeking、template root）、外部3件（nishio、delite、grasp）、実装repo 1件（microsoft）。主要な事実は元ファイルで抜き取り検証した。

- ingest単位は入力のトポロジーで分岐する。文書は1:1、WebはトピックN:1、Cosenseは1–2hopバンドル、実験データはディレクトリ、成果物はファイル単位
- sourceページは要約・台帳・目録・決定の4類型に分かれる。テンプレートは見出し骨格を定義しておらず、実装ごとに「含意」の節が異なる仕事をしている
- 出典ポインタはアーカイブ・URL・commit・セッションの4モード。information-seekingはraw 0・22/23がURLのみ、wingsのsubmoduleはcommit pinがdrift
- 長期運用ではingestよりfile-back・訂正・成果物同期が主経路になる。txaはanalysis 60・file-back 39・ingest 30、template rootはfile-back 27・ingest 9で8/14以降ingest 0
- 共通の失敗は、出典規約の文書間不一致、規則とlint実装のずれ、意図的赤リンクとlintの衝突、purposeの空文化、re-ingestの未定義、analysesの意味の揺れ、口頭知識のprovenance欠如
- template自身も、AGENTS.md・ingest SKILL・lint SKILL・lint.shの4箇所で出典規約が一致せず、lint SKILLが列挙するsourcesのraw検査をlint.shが実装していない

設計への含意として、provenanceモード、sourceのrole、ingest/re-ingest/batch/refactorの語彙、lintのself-check、purposeの非空検証を整理した。claim#6（10–15ページ）はentityを作るwikiに限られること、claim#9（文書構成）は規約の実行を保証しないことを[[テンプレート草案ver.1]]のevidenceと[[claims対応表]]に追記した。

(touched 7 files: 1 new [LLM Wiki実装のingest形式と運用の比較] + 5 existing updated [テンプレート草案ver.1, claims対応表, このWikiの目的と研究課題, パイロット分析 横断所見, index] + log)

## [2026-10-23] file-back | 自作wiki群の構成変異と規約の流通

query: 「~/git/にあるllm wikiを、ingestの形式及び操作・運用についてsubagentにsurveyし、傾向や違いを報告して」。なお本エントリ前に、別sessionが同じqueryでsurveyした結果が[[LLM Wiki実装のingest形式と運用の比較]]としてfile-back済み。本調査は3 subagentで講義系10・テーマ系7・開発系3をsurveyし、前ページの方針を練り直して統合した。

- 前ページの対象外だった12実装を観察: 構成原理5軸（概念軸・講義回軸・製作物軸・API解説軸・flat）、authority 5型（markdown直編集・コードSSOT・SQLite作業層・SQLite SSOT）、template家族の規約流通（PGE発祥→starter kit経由でMACS/SP1→EGME移植、SMS→PGE逆輸入）、失敗の3段階（purpose空欄→AGENTS.md不在→wiki不在）
- re-ingestの最初の実運用実例: SP1-2026Aが2026-10-13にlog種別`re-ingest`で4本のsubagent並列・新規1更新16ページを実行。一方SP1・PGE・SMSのSKILLには手順がなく、語彙が手順に先行
- purposeの非空確認はREADME:25とtemplate/AGENTS.md:63と家族wiki規約に既に存在。⚠ Contradiction: 前ページ「template rootのコピー手順にはpurposeの非空検証がない」vs READMEのコピー手順。欠落の実態はlintの機械検証側にあり、EWA・SMS・FFPの3実例が下流での不遵守を示す
- rawの変異3件の観察も追加: PGEの年度raw差し替え（templateの例外規定の未定義域）、arduinoのraw直下SOURCES.md手作りmanifest（gitignore型raw）、txa-xray-ct-wiki-papergraphのworktree運用
- 前ページから受け取り、本ページで統合した事項: 系統4分類・ingest単位・失敗パターンは再記述せずリンクで参照。本survey側の「グループ別3区分」は前ページの系統分類と重複するため削り、構成・authority・raw・失敗を読み取り軸に置換

(touched 4 files: 1 new [自作wiki群の構成変異と規約の流通] + 2 existing updated [LLM Wiki実装のingest形式と運用の比較, index] + log)

## [2026-10-23] file-back | ingestの意義とsourcesページの役割

query: 「HEAD commitで調べたllm wikiはkarpathyの設計思想にそったingestになっているのか。ingestの本質が忘れられていることはないか。そもそもingestの意義は何だったのか。sourcesページの意義がわからん」。2つのHEAD surveyをKarpathy gist原文（ingest節）へ照合し直した。survey自体は原文照合をしていなかった。

- Karpathyのingest節は3関節に分解できる: ①既存ネットワークへの統合 ②compiled once and then kept current ③schemaへの明文化。post-ingestレビューはbatch許容と併記された本人の選好で、3関節の外側
- 照合結果: ①はむしろ精緻化された（単位のトポロジー分岐・波及数のwiki依存性・孤立要約は失敗パターンに不在）。②の前半は普及したが後半が制度化されていない（re-ingest手順なし・wingsのpin drift・PGEの年度差し替え未定義域・SP1の語彙先行）。③は規則と実装のdriftで実質失敗（template自身4箇所の不一致・家族内コピー差分）
- ingestの本質（編み込み）は忘れられていない。名前から脱退してfile-backとanalysisに移住した（txaでingest 30に対しanalysis 60・file-back 39）。欠けているのは現状維持の半分で、複利効果の半滅に対応
- ingestの意義の定式: 要約を作ることではなく「後に来る全ての問いとソースの結合確率を高める初期投資」。front-loadedで、種まき期後の主経路がfile-backに譲るのは正常状態
- sourcesページの4仕事の分解: 出典単位の主張の台帳 / 編み込みの照合台帳 / stalenessのハンドル / 人間レビューの接点。survey 1の4類型観察を意義面から補強し、role:提案を支持。re-ingestの対象は既存sourcesページなので、骨格と手順の同時設計を提案

(touched 6 files: 1 new [ingestの意義とsourcesページの役割] + 3 existing updated [Ingest, LLM Wiki実装のingest形式と運用の比較, 自作wiki群の構成変異と規約の流通] + index/log)

## [2026-10-23] file-back | ingestの意義とsourcesページの役割（kept currentの検出・修復分解）

query: 「re-ingest/keep currentって、そもそも言及しているllm wikiはあるの？llm wikiをよく研究しているnishioは何も触れてないの？」。前エントリで作ったページの②節を精読し直して更新した。

- Karpathyはkept currentの検出をLintに先行して定義している（"stale claims that newer sources have superseded"）。Karpathyの設計は「検出はLintの仕事、修復手順は書かない」。本テンプレートのlint機械検査にはstale-claims項目がなく、検出側から未実装
- re-ingestを名指す実装は2件: Hermes（rawのsha256を保存しre-ingest時drift検出。調査範囲で唯一の機械検出）、vanillaflava（raw/→ingested/状態管理で冪等な再ingest＋reliability更新で`## Pending Review`解除）。実運用ではSP1のlog語彙・EWA・information-seeking・PGEが手順なしに自然発生
- nishioはre-ingestという語彙を持たない（raw/・勉強会原文のgrepで不在）。ただし名指しなしの4戦略でkept current問題を解く: 時系列の重ね書き（猫wiki・家計wiki型）、発見駆動の一括修正（[[事前にやろうとしない運用哲学]]）、作り直し（raw-source [[株分け（kabuwake）]]）、深化型再ingest（[[ChatGPT ProとLLM Wikiの併用]]の2段構え）。cost inversionの帰結として、定型的なre-ingest手順を候補から外したと読める
- 限定を追加: re-ingestが必要になるのはrawが変異するwiki（年度PDF・コードpin・コーパス更新）だけ。raw不変＋時系列append型ではstalenessはappend構造に吸収される。「どのSKILLにもない」は不足と入力特性が生む負荷の偏りの両方。含意を更新: template側から着手するなら手順より先にlintのstale-claims検査項目追加、re-ingest手順の義務化射程はraw変異型wikiに限定

(touched 3 files: 1 existing updated [ingestの意義とsourcesページの役割] + index + log)

## [2026-10-23] file-back | Cosense Skillとgraspに学ぶQuery近傍読解とIngest書き込み設計

query: 「現在llm wikiを読むときは、単純にファイルを順次読み込んでいる。しかし、knowledge graphを活かすなら、cosense skillやgraspが行っているように、2 hop linksを重視して、関連ページも含めて読んでいく手法のほうがいいのではないか？」「熟練者と同等のCosense読み書きを実現するハーネスとAgent Skillも、queryの設計に有用な情報だと思う。加えて、cosense skillは書き込みの工夫も記しているかも。それを読んで、ingestの方法に反映したい」

- shokaiのCosenseページを`raw/cosense/shokai/`にアーカイブし、`@helpfeel/cosense-cli`の`SKILL.md`・`read-page.md`・`edit-page.md`・`cli-vs-skill.md`と合わせて[[2026-10-23 熟練者と同等のCosense読み書きを実現するハーネスとAgent Skill (shokai)]]を作成
- 単体ファイル順次読解に対する2 hop近傍読解の優位性を5点に整理: ①具体⇄抽象の思考ジャンプ ②逆リンクの不可視性とAI作ページのリンク疎問題の解消 ③未作成の赤リンクを概念ハブとして機能させる ④`index.md`の1行要約では見えない編み込み波及の回収 ⑤人間向けUIのAI版による手順書簡素化
- Query用shell scriptの設計原則を整理: 単一ページ閲覧時のメタデータ＋本文＋1 hop/2 hop同梱、未作成ページの概念ノード扱い、`index.md`の1行要約と被リンク数を用いた2 hop一覧と巨大ハブ除外、CLIの`--help`とSkillの責任境界
- Cosense Skillの`edit-page.md`からIngest・File-backへ輸入する5つの書き込み規律を整理し、`template/.agents/skills/llm-wiki-ingest/SKILL.md`と`AGENTS.md`に反映: ①新規作成でも先に近傍と未作成リンクへの言及を読む ②固定スタイルをSchemaに肥大化させず同ディレクトリの直近ページ1〜2枚を観察して合わせる ③内部リンクは中心概念に絞り巨大ハブへの雑リンク・重複リンクを却下する ④人間との合意対象に編み込み計画を含める ⑤書き込み後にリンク表記と既存ページタイトルの一致を確かめる

(touched 10 files: 2 new [2026-10-23 熟練者と同等のCosense読み書きを実現するハーネスとAgent Skill (shokai), Cosense Skillとgraspに学ぶQuery近傍読解とIngest書き込み設計] + 4 existing wiki pages updated [QueryとFile-back, Ingest, Cosenseのリンク概念, AGENTS.md+SKILL.md二層設計] + index/log + AGENTS.md + template ingest SKILL)

## [2026-10-24] file-back | Query近傍読解スクリプト実装とIngest・Query usability test

- `search-pages.sh`と`read-page.sh`を`template/.agents/scripts/`と`.agents/scripts/`に実装:
  - `search-pages.sh`: 実在ページタイトル・全`[[wikilink]]`（未作成赤リンク含む）のSellers編集距離による曖昧部分一致検索＋`index.md`の1行要約検索。0件時または`--fulltext`指定時は本文全文検索を実行
  - `read-page.sh`: メタデータ・本文（未作成リンクの場合は逆リンク行抜粋）・`## 1 hop link`・本文リンク媒介かつ被リンク10以上のハブを除外した`## 2 hop link`を`index.md`の1行要約付きで出力
- `flash_lite`・`opencode-go/deepseek-v4.1-flash`・`opencode-go/glm-5.3-flash`の3モデルでIngestおよびQuery・File-backのusability testを実施し、インタビューとtranscript監査から以下を改善:
  - Ingest: 過去`sources/`ページを時点要約として保全し矛盾・比較が長くなる場合は`analyses/`へ切り出すこと、同義語を初出で既存ページタイトルに揃えてリンクすること、ステップ5で`lint.sh`を実行することを明記
  - Query・File-back: File-back時に新規ページと関連する既存ページとで相互にwikilinkを張ること、`search-pages.sh`の全文検索条件を「見つからない時は`--fulltext`」とすること、`lint.sh`のOrphan・Broken wikilinks集計から`index.md`・`log.md`・自ページを除外することを反映
- [[Cosense Skillとgraspに学ぶQuery近傍読解とIngest書き込み設計]]のstatusを`tentatively-adopted`に更新

(touched 11 files: 4 new scripts [template/.agents/scripts/{search-pages,read-page}.sh, .agents/scripts/{search-pages,read-page}.sh] + 2 existing wiki pages updated [Cosense Skillとgraspに学ぶQuery近傍読解とIngest書き込み設計, QueryとFile-back] + index/log + AGENTS.md + template/AGENTS.md + template/root lint.sh & ingest SKILL)

## [2026-10-24] file-back | IngestとFile-backの書き込み手順をllm-wiki-write/SKILL.mdに一本化

query: 「file backとingestは、queryを起点とするかarchiveしたrawを起点とするかの違いで、それ以外の読み書きは同じ操作ではないか？もしそうだとすると、操作の記述がAGENTS.mdとSKILL.mdに重複して分散しているのは懸念では？」

- `template/.agents/skills/llm-wiki-ingest/SKILL.md`を`llm-wiki-write/SKILL.md`へ発展・改名し、外部ソース起点のIngestとQuery回答・対話知見起点のFile-back実行の両方を担う単一の書き込みSkillに統合
- `template/AGENTS.md`および本研究wikiの`AGENTS.md`では、File-backの提案習慣だけを常時行動として残し、Ingest時およびFile-back承諾後の書き込み実行はともに`.agents/skills/llm-wiki-write/SKILL.md`を参照する構成に統一。これにより`AGENTS.md`と`SKILL.md`の重複記述を排除し、File-back時にもスタイル観察・内部リンク選定基準・`lint.sh`機械検証が一貫して適用されるようにした
- [[ingestとfile-backの反映方法の同型性]]、[[AGENTS.md+SKILL.md二層設計]]、[[Cosense Skillとgraspに学ぶQuery近傍読解とIngest書き込み設計]]を更新

(touched 9 files: 2 new/renamed skills [template/.agents/skills/llm-wiki-write/SKILL.md, .agents/skills/llm-wiki-write/SKILL.md] + 3 existing wiki pages updated [ingestとfile-backの反映方法の同型性, AGENTS.md+SKILL.md二層設計, Cosense Skillとgraspに学ぶQuery近傍読解とIngest書き込み設計] + index/log + AGENTS.md + template/AGENTS.md)

## [2026-10-24] file-back | 知識グラフ読み書きの先行研究サーベイ

query: 「knowledge graphの効果的な読み書き（human/AI）についての研究はないか。subagent（GLM-5.3 Flash Free high）に調べさせて」

subagentの文献サーベイを出発点に、主要文献を出版社・arXiv・ACM DLの原典ページで再確認してanalysesページを作成した。結論は「研究はあるが単一分野としては存在せず、人間の読み書き（ハイパーテキスト・information foraging・sensemaking・PKM）、AIの読み（GraphRAG・multi-hop retrieval）、AIの書き（agent memory・KG構築）の3系統に分断」。近傍同梱はHippoRAGのPPRやGraphRAGのlocal searchとアルゴリズム的に同型で裏付けが厚い一方、2 hop linkの認知効果、大きなリンクの実害、意図的赤リンクの設計、書く前の近傍読解の因果効果はPKM文脈では未実証であることを整理した。subagent報告の書誌誤り（Chi et al.の年、Lydon-Staleyの掲載誌、McDonald & Stevensonの題名、West et al.の著者、Salton & Buckleyの誤用）は修正済み。URL引用のみで、raw/へのアーカイブは行っていない。

(touched 5 pages: 1 new [知識グラフ読み書きの先行研究サーベイ] + 3 existing updated [Cosense Skillとgraspに学ぶQuery近傍読解とIngest書き込み設計, Cosenseのリンク概念, LLM Wikiのmain value] + index/log)

## [2026-10-24] refactor | 未解決リンクをオープンリンクへ改名、空リンク/赤リンクの定義を原典に合わせる

user: 「赤リンクや空リンクの定義を確認して修正して。赤リンクは未来へのハンドルなのにbrokenと扱うのは誤解を生む」

- 原典確認: Cosense公式ヘルプでは「空リンク」が正式用語で、リンク先ページがまだ存在しないリンクを指す（赤リンクは通称）。参照数は公式定義に含まれない。seibe提案（villagepump「赤リンク」）は1参照=赤/2+参照=青の機能的整理。nishioは色非依存の「開いたリンク／オープンリンク／未来へのリンク」を推奨
- lint.sh（root/template）のラベルを`BROKEN`/`ASPECT_HANDLE`から`OPEN_LINK`へ統一。1参照は表記・パス形式の確認、2+参照は仮想ページ／ハブ候補として扱う
- llm-wiki-lint SKILL / llm-wiki-write SKILL / AGENTS.md / template AGENTS.md の「壊れたリンク」表現を「オープンリンク」へ変更
- [[Cosenseのリンク概念]]に用語3層（空リンク／赤リンク／開いたリンク）とseibe提案の注記を追加。[[赤リンクとLLM Wiki]]・[[Lint]]・[[claims対応表]]を更新
- 歴史的記録（raw/、sources/、log.mdの既存行、他実装の分析ページ）は変更しない

(touched 13 files: lint script ×2, lint SKILL ×2, write SKILL ×2, AGENTS.md ×2, concepts ×3 [Cosenseのリンク概念, 赤リンクとLLM Wiki, Lint], claims対応表 + index/log)

## [2026-10-27] ingest | 低コストLLMの日本語矯正とスキル設計 + LLM知識ベースの言語ドリフト検証

低コストモデル（DeepSeek/GLM等）運用の日本語劣化をスキル設計で抑制する報告と、read-optional知識ベースの言語ドリフト放置仮説への反証検証の2報告をingest。前者は実装面（造語抑制の4技法・トークン経済学）、後者は理論面（自己消費ループの非可逆劣化・複合名詞化と同義語増殖の実害・許容圧縮と必須抑制の境界線）で相互補完。両rawファイルに圧縮パイプライン由来のspanノイズがある旨をsourcesページに注記。raw/manifest.mdに2ファイル登録（出典不明・ユーザー提供）。

編み込みは初回の3概念から拡張: 自己消費ループ・プロンプト自己言及汚染・Knowledge Atom・Instruction Dilutionを独立概念化、8スキルの設計空間をanalyses化し、Schema（書き込みゲート）・Lint（語用論的ドリフトの検知不能性）・raw SSOT検証（出典切断禁止の裏付け）・複利効果（複利の裏面）・ingestの意義（可逆的照合）・サーベイ（自己消費ループ系研究）・二層設計（定量根拠の委譲）に反映。

(touched 21 files: 2 new sources [低コストLLMの日本語矯正とスキル設計, LLM知識ベースの言語ドリフト検証] + 7 new concepts [言語ドリフト（LLM Wiki）, 語彙接地（Lexical Grounding）, 同義語増殖, 自己消費ループ, プロンプト自己言及汚染, Knowledge Atom, Instruction Dilution] + 1 new analyses [日本語矯正Agent Skill群の設計空間] + 8 existing updated [読まれなくてよい中間産物, AGENTS.md+SKILL.md二層設計, 知識グラフ読み書きの先行研究サーベイ, Schema（AGENTS.md）, Lint, raw SSOT原則への根本検証, 永続Wikiと複利効果, ingestの意義とsourcesページの役割] + index/log + raw/manifest.md)

## [2026-10-27] file-back | 出典の読み優先度（2026-10-27 ingest）

本日のingestレポート2件（引用出典リスト計104件）の出典を、既存ページの定量主張への検証価値で評価したquery回答をfile-back。Tier1（原典検証5件）: IJCNLP 2025伝達チェーン・Gerstgrasser 2024（累積で再帰の呪いが破れる→append-only設計に直結）・AtomicRAG・SSGM・Lazaridou 2020。Tier2（テンプレート課題に効く実装系6件）: Pratiyush/llm-wiki（既存分析候補の再発見）・prompt-lsp・Agent Skills設計論文・「AI臭は語彙よりリズムに出る」・運用進化系・MCP対比。Tier3（需要が生えたら7系統）と「ingestしなくてよい系」の判別基準も整理。DeepResearch出典の品質勾配、spanノイズによるURL破壊、書誌確認の注意を記録。

(touched 5 files: 1 new analyses [出典の読み優先度（2026-10-27 ingest）] + 2 existing updated [低コストLLMの日本語矯正とスキル設計, LLM知識ベースの言語ドリフト検証] + index/log)

## [2026-10-27] ingest | 多言語LLMの擬似漢語生成と過剰圧縮の機構

擬似漢語造語と過剰圧縮を生成的に解明した第3ソースをingest。本日の前2件（言語ドリフト検証=wiki影響・低コストLLMの日本語矯正=実装）に対し生成機構側で相互補完し、4機構を全部ページ化: メンタルレキシコン不在（語彙的阻止の欠如。PNAS 2025。同義語増殖の生成根）、CJトークンファミリー（BBPEの中日漢字統合・SFTでCJ高ノルム占有率2.46倍・LCG持続ルールの死角）、中国語ピボットCoT（言語固有ニューロンの中日異常重複、中国語CoTのAttention転写、蒸留SFT模倣トラップ）。要約指示による圧縮誘発（トークン予算へ情報密度最大化→ひらがな機能語削ぎ→高ノルムCJトークン直結、IFMTBenchの非対称劣化）と緩和策はsourcesページに集約。語彙接地に造語を斥ける辞書がモデル内にない・中国語CoT転写の2bulletとパイプライン層の防御（CoT言語固定・量子化回避・モデル選択）を追加し、二段階設計の独立検証を技法3に注記。言語ドリフトに生成機構との対応を新設、同義語増殖に生成側機構を追加。語彙接地の連続漢字長キャップがCJトークン構造への実効防御という配線が新たに効いた。raw/manifest.mdに1ファイル登録（出典不明・ユーザー提供）。数値主張の原典検証は未了（出典68件）。

(touched 10 files: 1 new sources [多言語LLMの擬似漢語生成と過剰圧縮の機構] + 3 new concepts [メンタルレキシコン不在, CJトークンファミリー, 中国語ピボットCoT] + 3 existing updated [言語ドリフト（LLM Wiki）, 語彙接地（Lexical Grounding）, 同義語増殖] + index/log + raw/manifest.md)

## [2026-10-27] file-back | 出典の読み優先度のTier分割を第3報告に拡張

第3報告（多言語LLMの擬似漢語生成と過剰圧縮の機構）の出典68件を [[出典の読み優先度（2026-10-27 ingest）]] に追記（通しで4層構造: Tier1/疑義/Tier2/Tier3/読まない系に統合）。引用番号22件→原典12作をTier1へ: LCG（CJ 27,658、高ノルム0.87%→2.14%）とTang言語固有ニューロンがwiki新規ページの中核定量で最優先。切断確認すべき出典結合の疑義3件を新設: Leech格子論文（量子化劣化主張の出典としての結合は疑わしい）、docs.rs/tiktoken（GLM語彙数の出典として不成立）、2.46係数の別主張間重複。PNAS 2025研究は二次報道のみで原典が不在という出典同定課題をflag。Tier2に13件（確信的作話定義、ai-edge-lab実証、LLM文体統計群、反名詞化Reddit実例等）、Tier3に9件、読まない系に22件。計172件（43＋61＋68）の評価が一つのページに統合された。読みの実施ではなく優先度の確定まで。

(touched 3 files: 1 existing analyses [出典の読み優先度（2026-10-27 ingest）] + index/log)

## [2026-10-28] refactor(agents) | Query時のread-page.sh逸脱対策（選択時点ナッジ）

実運用中の別wikiで、agentがQuery時にsearch-pages.shは使いつつ本文候補をreadで直接読む逸脱を複数回起こした。逸脱agentの回顧: index.mdに完全パス付きエントリが並んでいたため「直読みのほうが安い」と判断した逸脱（契約違反は自覚）。AGENTS.mdのQuery規則と2026-10-24の3モデルusability test合格があっても実運用で逸脱が起きること、read-page.shは<title-or-path>を受け付けるためパス判明後のコスト優位は実在しないことを確認。対策は指示強化ではなく、逸脱が起きる決定時点の文脈に規則を置く方針（本wiki+template双方）:

- search-pages.sh ×2: 出力末尾に「候補ページの本文はread-page.shで読む（パス直readではhop情報が得られない）」の1行ナッジ
- read-page.sh ×2: Related Pages節に「深掘りするページの本文もread-page.shで読む」の1行ナッジ
- AGENTS.md ×2: Query節2を「必ずread-page.shで読む」+「再読・部分読み等で直接readした場合は回答末尾にdirect-readと1行明示」に改稿。例外列挙は薄さ方針により書かず、自己申告が例外許可と観測可能性を兼ねる
- [[Cosense Skillとgraspに学ぶQuery近傍読解とIngest書き込み設計]] §4に逸脱観察と対策を追記（status: tentatively-adoptedのまま）。§1⑤「出力で強制」の一段上流（スクリプトを呼ぶ選択）への拡張

(touched 8 files: scripts×4 [search/read × root/template] + AGENTS.md×2 + 分析ページ + log)

## [2026-10-28] file-back | index.md存廃の再検証 — 問いは要約台帳の居場所へ縮退

query: 「そもそもindex.mdっているの？窓口役割はページ数にスケールしない。概要ならfrontmatter summaryを拾って都度一覧を作ればいい。スクリプト前提ではindex.mdは不要なのでは？」をsubagent相談1往復で検証。

- 縮退: 窓口の本体=完全要約カタログ機構は否定回答・語彙浮上・横断併存の根拠から廃止できない。ページから導出できないのは要約の中身だけで、存廃論の実体は「要約の単一情報源の居場所（中央台帳 vs ページ同置）」
- 前提崩れの確認: 等価物（検索・逆リンク・2hopのスクリプト提供）が実在し、生成型index variantの破棄根拠「等価物不在」は消失。一方スクリプトはindex.mdを要約台帳として消費しており「導出可能なキャッシュ」宣言は部分的に虚偽だった
- 反転を支えない実測: 73コミット中47(64%)がindex.mdに触れ登録は機能中。「要約だけの陳腐化」実害は未観測（意味チェック割当済み・logに実行記録0件）→測定ファースト。co-location利得は仮説（編集忘れ型のみ構造的に減らす）。AMMEは互換性データ点で規範的反証に非ず・frontmatter要約の観察例ゼロ→デフォルト反転はさらに重い。bypass論点は廃止を支持せず（逸脱対策の未適用箇所=indexヘッダはナッジで補完）
- 行動方針: Phase 0（文言縮小・indexヘッダナッジ・staleness audit）→ Phase 1（search-pages.sh --catalog）→ Phase 2（実測後に新規小wikiでパイロット。研究wiki自体の移行は検証系汚染で非推奨）
- 実施: AGENTS.md ×2「（lintが検証）」文言縮小・lint SKILL ×2 同一文言修正（scope拡張）・wiki/index.md ×2 ヘッダナッジ・QueryとFile-back.md step5の1世代陳腐化修正・IndexとLog.md存廃論節更新。auditは別sessionへ（prompt: .dev/index-staleness-audit-prompt-2026-10-28.md）
- 記録用memo: 本日のsubagent相談が回答末尾にdirect-read申告を行った=朝のdirect-read契約が実効を上げた最初の観測データ点

(touched 11 files: 3 wiki pages updated [index.md存廃の設計判断, IndexとLog, QueryとFile-back] + AGENTS.md×2 + lint SKILL×2 + wiki/index.md×2 [root/template ヘッダナッジ+エントリ更新] + log + .dev/index-staleness-audit-prompt)

## [2026-10-28] file-back | index.md staleness audit（149件）の実施と陳腐化率0%の観測

全149エントリの要約陳腐化監査（staleness audit）を実施し、結果を [[index.md存廃の設計判断]] に反映。3体のsubagent並行で全エントリの現行本文冒頭・定量記述を直接照合（AGENTS.md Query節2のdirect-read契約遵守）。結果: ①一致 149件（100.0%）、②軽微なずれ 0件、③陳腐化 0件、④参照不能 0件。陳腐化率は0.0%。「要約だけの陳腐化」という唯一の実害仮説は反証され、Phase 2（frontmatter summary正本＋生成ビュー＋index.md省略パイロット起動。目安10-15%以上）はトリガー非発火（見送り・index維持支持）と判定。手続的同時性（llm-wiki-write SKILLの同時更新ワークフロー）が要約の品質と鮮度を強力に担保している実態を確認。

(touched 2 files: 1 existing analyses [index.md存廃の設計判断] + index/log)

## [2026-10-28] experiment | PGE-2026Aでindex.md廃止＋frontmatter summary正本の実装実験（baseline/after test完了）

- Phase 0/1/2の刻みを放棄し（ユーザー判断「無駄に慎重」）、実在wiki PGE-2026Aへの1実験に圧縮。移行（スクリプト・SKILL・AGENTS.md改稿＋index.md削除・3コミット）とusability-test（baseline/after・同課題・同model・T1-T3読み系＋T4 ingest probe）を実施
- 結果: 制御実験内で失敗指標ゼロ。T1のsearch bypass消滅・T2語彙はfm summaryへ置換されて到達維持・T3否定回答維持（ただし--catalogはopt-inで未発動）・T4でsame-edit summary規則2/2遵守・index再生成ゼロ
- 前提訂正: 「frontmatter要約の観察例ゼロ」は誤りだった（PGE-2026Aが76/76頁・lint完備の反例実在。誰にも消費されないwrite-onlyなdual-copy）。要約の注入案はindex×fm一致0/79のため廃止。PGEコミットe6c479d（本文+18行で要約両方未更新）の観測によりsame-edit規則を明示し遵守率を測る設計に変更
- 発見: 廃止検知はlog末尾依存／summary「1〜2文」規則と実例の乖離／overview.mdを被験体が誰も読まない／direct-read規則の射程がQuery節限定
- 採用判断は観測期間（目安≥4週 or ≥10コミット・指標はrecall劣化/summary陳腐化/語彙到達失敗/汚染）後に。template側は変更なし
- 詳細: [[index.md存廃の設計判断]] のPGE-2026A実験節。生データは `.dev/pge-2026a-experiment/`

## [2026-11-02] checkpoint | PGE-2026A実験の中間点検（移行5日目）

- 実運用17コミット・wiki 80→125頁で点検。index再生成汚染0・recall劣化未観測・lint ORPHAN/MISSING 0・catalog 120頁正常
- summary陳腐化1件実測。原因はwrite SKILL内の規則矛盾（旧「過去sourcesページは時点の要約を維持」節×same-edit規則）。実運用LLMは選別的適用（同一コミットでanalyses2頁は更新・sources1頁だけ不更新）→ 矛盾解消の改稿＋summary遡及更新を実施（PGE: bd35c25・d62e54f）
- same-edit規則遵守率: 機械計測27/32（84%）・妥当性判定込み30/32（94%）
- ≥10コミット基準は到達。ただし同日の採用判断はせず次点検で再評価。templateは未変更
- 委譲編集の検証工程の実証: beam-free#max subagentのsummary遡及更新が本文に無い数式を混入→検証で捕捉・除去
- 詳細: [[index.md存廃の設計判断]] 中間点検節。生データ `.dev/pge-2026a-experiment/midterm-checkpoint-2026-11-02.md`

## [2026-11-02] adoption | templateのデフォルトをfrontmatter summary正本＋--catalogへ反転（index.md廃止を採用）

- stress-round（125頁現状態・読み専4課題・同model）が失敗指標ゼロでクリーン → 事前合意の「ストレステスト→採用」経路でtemplate反転を実行。分析ページはtentatively-adoptedへ遷移
- T6横断統合（6系統・20頁超をカタログ要約＋1hop要約のみで繋ぎT8広域列挙で被験体が自発的に--catalog使用）が読み経路の残余リスクを実測で閉じた
- template改稿: search/readスクリプトはPGE検証版コピー、lint.sh/SKILL/AGENTS.mdは意味改修の部分適用（PGE分岐後のtemplate別改訂を尊重）。skeletonのindex.md削除・fm summary必須化（ユーザー当初提案どおり）
- commit: `c3d4fd1`。研究wiki自身はindex.md維持（検証系保護）


## [2026-10-28] decision | template骨格からoverview.mdを除外（Option A）

- subagent相談（GLM-5.3-Flash Free max）を経て、template/ の骨格から overview.md を完全に除外する Option A を採用
- 主根拠は「LLMが読まない」ではなく、claims対象外の骨格継承品・AGENTS.md目的欄＋READMEと機能重複・陳腐化罠の実証・Optionality原則との整合
- 実装: template/AGENTS.md ディレクトリ構成節からoverview行削除 / template/wiki/overview.md 削除 / template/wiki/index.md の top-level overviewエントリ削除。scripts×5 のoverviewハードコードは無変更（メタファイル判定のため）
- 下流3 wiki の stub 実使用データ（txa 16 commits / PGE 豊富 / EWA 4 commits）は Option B の材料として [[overviewの役割]] に記録。将来の再検討材料
- usability testは不要と判断（失敗モードが可視・可逆）
- 本wiki自身のoverview.mdは残す（研究対象保護・後方適用しない既存規定）。重複解消は禁則checklistで対応
- 詳細: [[overviewの役割]] の「テンプレート骨格からの除外決定」節

## [2026-11-03] file-back | 下流wiki（txa-xray-ct-wiki）の大規模リストラクチャリングと文体・リンク規約の検証

下流wiki 2件目 [[txa-xray-ct-wiki]]（154ページ・コード一体型）における大規模リストラクチャリングと全変更差分の5クラスタ監査の知見を [[下流wikiの大規模リストラクチャリングと文体・リンク規約の検証]]（status: tentatively-adopted）としてfile-backし、本wikiおよび`template/`のスキル・スクリプトへ反映。

- **ディレクトリ境界とテーマ別フォルダコロケーション**: 非ドメイン運用文書（手順書・環境設定・ポスター発表準備等62本）を `docs/`・`poster/docs/` へ分離し、日付別断片ページ73本を12個の実験テーマフォルダ `wiki/analyses/<テーマ名>/`（`<テーマ名>.md`＋固有スクリプト＋生成図表＋データを同居）に統合、一般理論・文献調査10本を `wiki/concepts/` へ抽出。未整理状態のwikiの大規模整理は上位モデル（Gemini / DeepSeek等）で一度だけ行い、整備後の日常運用を軽量モデルでも回せる薄いSchemaにする役割分担を確認
- **ページ内2回目以降の `[[wikilink]]` 維持と `SAME_LINE_DUPLICATE` への転換**: 「同一ページ内の2回目以降のリンクを平文にする」規則は、①誤字・表記ゆれが `OPEN_LINK` で検出できなくなる、②ページ統合・改名時の一括追従から漏れる、③長大ページで後半節や表から参照先へ飛べなくなる実害が判明したため撤回。ページ内の複数回 `[[wikilink]]` を維持し、一括置換の事故で生じる同一行内の重複リンク（`SAME_LINE_DUPLICATE`）のみを `lint.sh` で検出する方式へ転換
- **機械的文体リンターの過剰規制による「研究ノート構造の散文化」アンチパターン**: 体言止め・丸括弧・太字・スラッシュ・矢印・ダッシュを機械的に禁止すると、LLMがエラー回避のために箇条書き・番号付きリスト・比較表・`> [!WARNING]` Calloutを「第1に…第2に…」という1段落の論文調散文へ平坦化し、バグ検死プロセスや棄却仮説の検証数値、文献表まで削ぎ落とす副作用（Cluster 2・3・4）を実証。機械検査は構造を壊さない `CHAR_DRIFT`（簡体字・繁体字混入）と `STYLE_SPACE`（和欧間の不要な半角空白）のみに限定し、文体指針は「視覚的に構造化された研究ノート（箇条書き・番号付きリスト・階層リスト・ラベル付き箇条書き・表・Calloutの活用）」とする
- **スクリプト・SKILLの更新**: `llm-wiki-write/SKILL.md` ×2・`llm-wiki-lint/SKILL.md` ×2・`lint.sh` ×2（root/template）を `SAME_LINE_DUPLICATE` 方式およびサブディレクトリ・相対画像リンク・表内エスケープパイプ `\|` 対応に更新。`template/.agents/scripts/search-pages.sh` の `--catalog` 見出しをトップレベルディレクトリ単位のグルーピングに修正

(touched 15 files: 1 new analyses [下流wikiの大規模リストラクチャリングと文体・リンク規約の検証] + 5 existing wiki pages updated [txa-xray-ct-wiki, 日本語矯正Agent Skill群の設計空間, Cosense Skillとgraspに学ぶQuery近傍読解とIngest書き込み設計, このWikiの目的と研究課題, claims対応表] + index/log + SKILL.md×4 + lint.sh×2 + search-pages.sh×1)

## [2026-11-03] revise | 下流wikiリストラクチャリング知見の論文型統一部分を仮説に降格

[[下流wikiの大規模リストラクチャリングと文体・リンク規約の検証]]の `status` を tentatively-adopted から hypothesis に変更し、「事後検証」節を追加した。

- 論文型（仮説・方法・結果・結論）への統一は、調査（[[karpathy-llm-wiki-gist]]等）から導かれたものではなく、[[txa-xray-ct-wiki]]のリファクタリング中に導入された規則だった。リファクタリングの結果が根拠として調査側に逆流していた
- 全analysisをこの型にした結果、計画の進捗や候補の採否など、型に収まらない情報が欠落した（OpenCodeがgit logを遡って回答した事例）
- 維持候補は、図・スクリプトの同居（テーマ別フォルダ）と `docs/` 分離。型の統一は仮説として扱う
- 再改修の方針は相談中。決まり次第、[[このWikiの目的と研究課題]]に反映する

## [2026-11-17] file-back | template schemaの破綻点検と修正計画

agy の Gemini 4 Argon (High) との2往復相談とコード再検証で、template/ のAGENTS.md・SKILL・lintに初日から誤作動する矛盾（初回ingestの概念ページ作成ロック、sourcesのraw必須とsource_url許容の衝突、未実装のlint検査列挙、write-onlyなtype必須、summary単一行前提の未明記）を確認し、[[template schemaの破綻点検と修正計画]]（status: tentatively-adopted）としてfile-backした。

- 下流wiki固有規則（系譜・判別パターン、p.XX基本化、表セル1リンク、年度別表、reproducibility manifest）のtemplateへの逆流を特定し、一般原則1文を残して層移動する方針を記録
- 未参照の研究用スクリプト2本（diagnose-wiki.sh / number-dup-check.sh）のtemplate混入を確認
- rootがtemplateをdogfoodingしていない分岐（index.md・frontmatter任意・過去sources維持の旧文言）を記録。移行かfork維持かは別途判断
- 実装順序: ①C1+H2+C2+H3 → ②C3+C5 → ③C4+H1+M2+M3 → ④lint単体テストと初回ingestシミュレーション → ⑤root/template分岐の記録

(touched 3 files: 1 new analyses + index + log)

## [2026-11-17] implementation | template schema修正を実装

[[template schemaの破綻点検と修正計画]] のC1/C2/C3/C4/C5/H1/H2/H3/M1/M2/M3/M4をsubagent分担で実装し、fixtureで検証した。

- `template/AGENTS.md`: `type`削除・summary「1行・1〜2文」・`raw:`/`source_url:`統一・`direct-read`削除・初期化/よくあるパターン圧縮・fulltext説明同期
- `template/.agents/skills/llm-wiki-write/SKILL.md`: 初回ingest例外、系譜1文、下流固有規則・p.XX基本化・表セル1リンク・transcript・年度別表・reproducibility manifest削除
- `template/.agents/skills/llm-wiki-lint/{SKILL.md,scripts/lint.sh}`: 未実装検査削除、summary空/複数行検出、全サブディレクトリ走査・大小文字非区別・メタ文字安全、raw拡張子可変、ポインタ検査一本化、空wikiのstdin待ち回避
- `template/.agents/scripts/`: diagnose-wiki.sh / number-dup-check.sh を削除
- 検証: summary正常/空/複数行、raw PDF参照切れと空白区切り、ディレクトリrename、大小文字・alias・anchor付きリンク、sources孤立、空wiki、最小1ソースingestと--catalogまでPASS。残課題は空白入りrawファイル名、`[`を含むタイトル、macOS実機未検証

(touched 9 files: AGENTS.md + write SKILL + lint SKILL + lint.sh + search-pages.sh + 2 script deletions + analyses page + log)

## [2026-11-17] revise | template schema修正の2回目レビューと追加修正

[[template schemaの破綻点検と修正計画]] の実装後にGemini 4 Argonへ再レビューを依頼し、N1（表内 `[[Page\|Alias]]` のOrphan回帰）、N3（summaryのコメント/空白/継続行の検出漏れとシングルクォート剥がし漏れ）、N4（`[[#見出し]]` のOPEN_LINK誤報）、N5（引用フローのanalyses欠落）を追加修正した。N2（空白入りrawパスの存在検査）は残課題。

- 修正commit: 0112ff4 `fix(template): handle escaped pipes and validate summary strictly`
- 再検証: 表内エスケープパイプ、summaryの4異常系と正常系、anchor-only、シングルクォートのcatalog/read、既存fixture t1-t9、空wiki、root lintをすべてPASS

## [2026-11-17] revise | N2（空白入りrawパス）の実在検査を追加

`lint.sh` のraw参照検査を、クォートされた `"raw/..."` / `'raw/...'` の抽出に対応させ、空白を含むファイル名（`raw: "raw/my paper.pdf"`）も実在検査できるようにした。クォートなしの本文参照は従来どおり空白で区切る。

- 修正commit: 40ab723 `fix(template): check raw paths that contain spaces`
- 検証: 実在/不在、クォートあり/なし、1行複数参照、インライン/フェンスドコード除外、既存fixture t1-t9、root lintをすべてPASS
- 残課題: 1組の引用符内に複数のraw参照を書く場合は1パスとして扱う（現行の単一パス仕様では問題なし）

## [2026-11-17] implementation | rootを現行template schemaへ移行

[[template schemaの破綻点検と修正計画]] の「templateとrootの分岐」の判断に従い、研究wiki自身を `template/` の現行schemaへ移行した。旧schemaのforkとして維持しない。

- `.agents/skills/{llm-wiki-write,llm-wiki-lint}` と `.agents/scripts/{read-page.sh,search-pages.sh}` をtemplate実装に同期。root専用の `diagnose-wiki.sh`・`number-dup-check.sh` は残した
- `wiki/index.md`・`wiki/overview.md` を削除。全150ページにfrontmatter `summary:` を付与（147ページは既存frontmatterへ挿入、2ページはfrontmatter新設、既存summary 1ページは維持）。要約は旧index.mdの1行要約を移した
- `AGENTS.md`: summary必須・`raw:`/`source_url:`統一・`direct-read`削除・Queryの`--catalog`化・File-back節を反映。研究固有の目的/Review/Git規約は維持
- `README.md`: root移行と150ページを反映
- [[このWikiの目的と研究課題]]・[[LLM Wikiの作文リスク]]・[[template schemaの破綻点検と修正計画]]・[[index.md存廃の設計判断]] のindex/overview参照と現状を更新
- 検証: lint ORPHAN 0・summary欠落0、`--catalog` 150ページ、read-page動作。残るOPEN_LINKは歴史的記述の `[[overview]]`/`[[index]]` と既存の1参照リンクのみ

(touched 159 files: 149 wiki pages with summary/related edits + 2 deletions + 5 .agents files + AGENTS.md + README + log)

## [2026-11-17] revise | root移行に伴う既存記述のcontent同期

root schema移行で形式だけでなく、現行schemaを説明する記述が古くなっていたため、28ページのcontentを同期した。歴史的な設計判断・調査記録は消さず、日付付きの追記で旧→新を残した。

- [[overviewの役割]]: template骨格除外に加え、rootも2026-11-17に削除したことを反映
- [[LLM Wikiの本質定義]]・[[LLM Wikiのスケーラビリティ]]・[[IndexとLog]]・[[qmd]]・[[3層アーキテクチャ]]・[[Schema（AGENTS.md）]]: index前提の現行記述を、frontmatter summaryカタログへの移行として更新
- [[ingestステップの設計判断]]・[[Cosenseソースのingest方式]]・[[配布形式の決定とテンプレートの動機]]・[[MCP不採用とAGENTS.md+SKILL.md二層採用の根拠]]・[[LLM Wiki実装のingest形式と運用の比較]]: 当時の設計/調査記録に追記を置き、raw/source_url統一・summary必須・index廃止を反映
- [[raw SSOT原則への根本検証]]・[[claims対応表]]・[[Hermes Agent llm-wiki skillとの比較]]・[[パイロット分析 横断所見]]・[[elastic-wave-analyzer-wiki]]: frontmatter任意/provenance必須の対立を整理し、summary必須はカタログ正本であってprovenance必須化ではないと記録
- [[このWikiの目的と研究課題]]: 現状の件数を2026-11-17時点に更新
- [[語彙接地（Lexical Grounding）]]・[[同義語増殖]]・[[言語ドリフト（LLM Wiki）]]・[[メンタルレキシコン不在]]・[[日本語矯正Agent Skill群の設計空間]]・[[RAG]]: index照合をカタログ照合へ読み替え

(touched 29 files: 28 wiki pages + log)

## [2026-11-17] refactor | conceptページの重複圧縮とLint/赤リンクの正本化

肥大化したconceptページのうち、分割ではなく重複の圧縮で解決できる2件を整理した。

- [[LLM Wikiのmain value]]: 153行→53行。Karpathyの価値主張・nishioの態度変遷・パイロット表・raw/の6機能は [[raw SSOT原則への根本検証]] に委譲し、concept側は定義・正しい問い・テンプレートへの含意に限定した
- [[Lint]]: 赤リンク論争と参照数分類の詳細を [[赤リンクとLLM Wiki]] に委譲。lint側は現在の`OPEN_LINK`語彙と、[[fact-wiki-separation]]が最初の概念ページ化事例だったことだけ残した
- [[赤リンクとLLM Wiki]]: 赤リンクの理論・リンクの4仕事・come-from・参照数分類の由来の正本と明記。lintの出力語彙は [[Lint]] を参照する分担にした

(touched 4 files: 3 wiki pages + log)

## [2026-12-14] file-back | 引き継ぎ・レビュー・学習のcontextを正本から生成する

作者との対話からanalyses 1ページを新規作成し、concepts 2ページを更新した。[[テンプレート草案 Contextを用途別に生成する]]を[[QueryとFile-back]]と[[自己消費ループ]]に接続。継続性・批判可能性・回復可能性・理解可能性を区別した。事後報告の採否と研究者が理解を追いつかせる時期は未決。運用規則は変更していない。

## [2026-12-14] file-back | PR #8の独立レビューで確認した記録の限界

[PR #8のレビュー](https://github.com/takker99/llm-wiki-research/pull/8#issuecomment-7698520961)から、未記載と不採用案なしを区別できない例を[[テンプレート草案 Contextを用途別に生成する]]に反映した。概念ページの要約は元の主題を中心に戻した。analyses 1件、concepts 2件を更新。

## [2026-12-14] file-back | 作業台帳とレビューの具体設計

[[テンプレート草案 作業台帳とPRレビューの分担]]を新設し、[[テンプレート草案 Contextを用途別に生成する]]から接続。analyses新規1件・更新1件。PR #8での試行と未実装の運用を分けた。

## [2026-12-14] file-back | PR作成前に判断を失いうる条件

[PR #9のレビュー](https://github.com/takker99/llm-wiki-research/pull/9#issuecomment-7699038778)を受けて[[テンプレート草案 作業台帳とPRレビューの分担]]に残件の正本と未決の引き継ぎ条件を記録した。[[2026-12-14 レビューで重要なのは検証ではなく主張の方 (shokai)]]を原典に接続。analyses更新1件、sources新規1件。

## [2026-12-14] file-back | 設計の再検討条件と外部指摘の適用範囲

[[テンプレート草案 作業台帳とPRレビューの分担]]に、LintとReviewの共通化を再検討する条件と、PR #8・#9で規則の適用範囲を照合して指摘を選別した事例を編み込んだ。analyses更新1件。

## [2026-12-14] file-back | PR #10のレビューに基づく設計草案の表現訂正

[PR #10のレビュー](https://github.com/takker99/llm-wiki-research/pull/10#issuecomment-7700002183)を受け、[[テンプレート草案 作業台帳とPRレビューの分担]]のPR #9相対表現とPR #8コメントへの根拠帰属を一次資料に合わせて訂正し、[[自己消費ループ]]へ接続した。analyses更新1件。

## [2026-12-14] file-back | shokai/agent-skillsの検証プロトコルとkuden心得の取り込み判断

[[2026-12-14 shokai agent-skills (sanity-review・kuden)]] を原典として新設し、[[テンプレート草案 作業台帳とPRレビューの分担]] に対象非依存8節テンプレート・ハイブリッドモデル要件・references分離の設計判断を反映。[[日本語矯正Agent Skill群の設計空間]] には `kuden:writing` の心得3・4と構造散文化アンチパターンの衝突および `references/writing.md` 同梱判断を編み込んだ。sources新規1件、analyses更新2件。

## [2026-12-14] file-back | マクロ操作skillとミクロ文章心得の直交性と共有参照

`llm-wiki-write` と `writing.md`（`kuden:writing` 由来）を比較し、マクロ操作層（`write`・`pr`・`review`）とミクロ文章層の直交性を [[日本語矯正Agent Skill群の設計空間]] と [[テンプレート草案 作業台帳とPRレビューの分担]] に反映した。文章心得の正本を `.agents/references/writing.md` へ移し3スキル共通参照とした。analyses更新2件。

## [2026-12-14] file-back | PR #10 の再レビューに基づく原典事実・手順記述・summaryの訂正

[PR #10 の再レビュー](https://github.com/takker99/llm-wiki-research/pull/10#issuecomment-7701243725)を受け、[[2026-12-14 shokai agent-skills (sanity-review・kuden)]] の原典条件・警告配置先、[[テンプレート草案 作業台帳とPRレビューの分担]] の予備調査手順・`summary:` 主題・リンク表記、および [[日本語矯正Agent Skill群の設計空間]] の原典射程表現・`summary:` 主題を訂正した。sources更新1件、analyses更新2件。

## [2026-12-14] file-back | PR #10 再レビューの派生知見（外部CLI上書き・再構築回帰・summary主題脱落）

[PR #10 の再レビュー](https://github.com/takker99/llm-wiki-research/pull/10#issuecomment-7701243725)で得た派生知見3点を編み込んだ。[[テンプレート草案 作業台帳とPRレビューの分担]] に外部CLI既定設定の明示上書き実測とスキル大幅再構築時の過去修正回帰を追記し、[[index.md存廃の設計判断]] にsame-edit更新時の既存主題脱落インシデント（ PR #8 と #10 ）を記録した。analyses更新2件。

## [2026-12-14] file-back | PR #10 の方針確定（Callout統一・SKILL文面へのwriting.md自己適用）

PR #10 の人間判断事項のうち、単独実行警告の `> [!WARNING]` Callout 統一、出力先固定理由と担当tier未確認時の扱い明文化、および [[プロンプト自己言及汚染]] 回避のための `llm-wiki-review/SKILL.md` 自身への `writing.md` 心得3・4自己適用を [[テンプレート草案 作業台帳とPRレビューの分担]] に反映した。analyses更新1件。

## [2026-12-14] file-back | Hydrogen実験によるwriting.md心得3ただし書きの反証と削除

`gemini-4-hydrogen-tiered-high` に心得3のただし書き削除版 `writing.md` を渡して PR #10 コメント2件を書き直させた結果、1段落散文化は起きず心得4の子リスト展開で箇条書き・見出し・番号リストが増加し情報欠落も0件であることを確認した。両版 `.agents/references/writing.md` から同ただし書きを削除し、`llm-wiki-review/SKILL.md` の項目ラベル太字も揃えた上で、実験結果と旧→新の判断系譜を [[日本語矯正Agent Skill群の設計空間]] と [[テンプレート草案 作業台帳とPRレビューの分担]] へ記録した。analyses更新2件。

## [2026-12-14] file-back | 概要欄の評価を過去のレビューから分離する

再レビューで説明不足を補ってしまわないよう、既存の議論と差分の取得を概要欄の評価記録後に移した。[[テンプレート草案 作業台帳とPRレビューの分担]]を更新。analyses更新1件。

## [2026-12-14] file-back | shokai/agent-skillsと本wiki 3層・2スキルの対応表

[[テンプレート草案 作業台帳とPRレビューの分担]] に、`conversation-context-export`・`kuden:github`・`sanity-review` と本wikiの3層（ `next.d/`・PR概要欄・ `wiki/` ）および `llm-wiki-pr`・`llm-wiki-review` の対応表と、exportファイル廃止に伴う構造差を追記した。analyses更新1件。

## [2026-12-14] fix | summary検証とcatalog出力の汎用改善をtemplateへ還流

2026-11-18のMACS-2026A template移行レビューで見つかった汎用改善だけを `template/` と root `.agents/` に還流した。MACS固有の図表・frontmatter形式・注意節はこのrepoのtemplateには入れていない。

- lint: `summary:` の引用符閉じ忘れと、二重引用符の中のバックスラッシュ（LaTeXの `\s` など）を失敗として検出するようにした。LaTeXを含むsummaryは単一引用符で書く
- write/lint SKILL: 上記の単一引用符ルールと、lintが検出する範囲を明記した
- search-pages: `--catalog` ではread-pageへの誘導フッターを出さないようにし、カタログ出力を純粋な一覧にした
- 検証: root lint 150ページPASS、空の `template/wiki` でもPASS、不正summary（`"$\sigma$"`）を入れたfixtureでFAIL、単一引用符に直すとPASS。root `.agents` と `template/.agents` は同期済み

## [2026-12-18] fix | Lintを診断・トリアージ・治療のワークフローへ再構成

PR #5（2026-11-11作成、index.md廃止前に書かれた）のアイデアを、現行のsummary正本・writing.md・review skill構成に合わせて作り直した。

- lint SKILLを、機械・意味・構造の診断（read-only）→トリアージと報告→承認後の治療の3段階に改稿。治療はwrite SKILLに委譲し、ログactionは`lint`で1件に統一
- 構造の診断（deep lint）をroutine lintから分離し、`--catalog`を起点にする
- リファクタは意味保存、re-ingestは意味変更の線引きを追加。迷う変更はre-ingest側へ倒す
- write SKILLの手順1・3にLint治療時の分岐を追加し、手順5のログactionを操作に応じて`ingest`/`file-back`/`lint`へ一般化
- AGENTS.md（root/template）のLint節に治療の委譲先を追記
- [[Lint]]の「当wikiでの実装」を現行schemaへ更新し、「診断と治療」節を追加。index.md廃止に伴うMicrosoft llmwikiのstale-entries/index-completenessの扱いも書き換えた

(touched 8 files: 1 existing concept [Lint] + log + lint SKILL×2 + AGENTS.md×2 + write SKILL×2)

## [2026-12-19] file-back | session間判断引き継ぎとPR前同期の設計反映

EGME-2026A PR #7 の観察と設計相談に基づき、PR作成前後の複数session間で一過性の判断が失われる問題への対処をtemplate・root・研究wikiへ反映した。

- template/rootの `AGENTS.md`・`llm-wiki-pr`・`llm-wiki-review`・`TEMPLATE.md` を更新し、commit本文1〜3行での判断記録、レビュー前の `llm-wiki-pr` 同期、スコープ分離の推奨、手順2・4でのcommit本文照合、手順4での「該当なし」と「記録なし」の区別を導入した（commit `097bcbd`）
- [[テンプレート草案 作業台帳とPRレビューの分担]] を更新し、PR作成前の未決記述を改定したうえでEGME-2026A PR #7 観察の3要因・過剰反応の切り分け・不採用案の理由を記録した
- [[log.mdとgit logの分工]] に、3層分担導入後の `log.md`・`next.d/`・commit本文・PR概要欄の役割整理を追記し、`[[テンプレート草案 作業台帳とPRレビューの分担]]` への関連リンクを追加した

(touched 11 files: AGENTS.md×2 + llm-wiki-pr SKILL×2 + llm-wiki-review SKILL×2 + TEMPLATE×2 [097bcbd] + 2 existing analyses + log)

## [2026-12-19] file-back | PR #14 レビュー指摘の自律修正と既存体系の整合

PR #14 のレビュー報告書（ https://github.com/takker99/llm-wiki-research/pull/14#issuecomment-7864908304 ）を受けた自律修正として、テンプレート規則と既存wiki・作業台帳の整合を修正した。

- template/rootの `AGENTS.md` でレビュー前同期の対象を概要欄と `next.d/` へ明確化し、template/rootの `llm-wiki-pr/SKILL.md` で `` `raw/` `` のバッククォート表記を統一した
- [[テンプレート草案 作業台帳とPRレビューの分担]] の `template/AGENTS.md` 誤帰属を [[log.mdとgit logの分工]] の前提へ訂正し、 https://github.com/takker99/EGME-2026A/pull/7 の追補commit数・未更新範囲を精密化した。対応表・会話圧縮の構造差・不採用案5件目・リンク表記も整合させた
- [[log.mdとgit logの分工]] の末尾追記節を廃止し、第1・4・5節・推奨文案・`summary:` へ旧→新の系譜を残して書き換え統合した（末尾改行も付与）
- [[IndexとLog]] の論理的依存箇所と `next.d/PR10.md` の未決事項1点目を3層分担後の整理へ更新した。追記専用規約と履歴非改変のため、`wiki/log.md` 既存エントリと既存commit `e39c879` 本文は編集していない

(touched 9 files: AGENTS.md×2 + llm-wiki-pr SKILL×2 + 2 existing analyses + 1 existing concept [IndexとLog] + next.d/PR10.md + log)

## [2026-12-19] file-back | 未commit会話圧縮リスクの受け入れとPR #14 レビュー知見の記録

PR #14 の人間判断事項と新たな知見を研究wikiおよび作業台帳へ反映した。

- [[テンプレート草案 作業台帳とPRレビューの分担]] に、単一session内の未commit会話圧縮リスクの懸念・追加運用3案（途中commit・`next.d/` 先行作成・Draft PR早期作成）の不採用理由と受け入れ決定、および PR #14 レビュー（ https://github.com/takker99/llm-wiki-research/pull/14#issuecomment-7864908304 ）で得た2知見（他リポジトリPRへの `#数字` 短縮参照による誤リンク、既存分析ページの追記のみ更新による矛盾と被リンク1 hop確認の有効性）を記録した
- `next.d/PR10.md` の未決事項1点目を確定済みへ移し、残る未決事項を2点へ更新した
- 既存commit `e39c879` 本文および `wiki/log.md` 過去エントリの他リポジトリ短縮表記は、force-pushと追記専用規約の例外を避けるため今回は修正を見送った

(touched 3 files: 1 existing analysis + next.d/PR10.md + log)
