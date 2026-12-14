# 画像と動画のアップロード

ローカルの画像や動画をissue・PRの本文やコメントに貼る時は、`gh` CLIのアップロード機能を使う。ブラウザ操作は不要である。

- `gh` v2.99.0以降では `gh issue {create,edit,comment}` と `gh pr {create,edit,comment}` の `--attach` フラグでローカルファイルを添付できる。利用には対象リポジトリへのwrite/push権限が必要である。
- 実行前に該当サブコマンドの `--help` で引数と仕様を確かめる。
- `gh` CLIが古く `--attach` 機能がない時は、ユーザーに `gh` CLIの更新を提案する。
