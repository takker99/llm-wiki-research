# 親子PRの組み方

大きな変更を段階的にレビュー・統合する時は、以下の規則で親子PRを組む。

- 親PRの概要欄に `## 子PR` の節を置き、子PRを作る度に `- #1234` の形で追記する。
- 子PRの概要欄の1行目に `#1234 の子PRです` と書く。
- 親branchは、default branchに空のcommitを1つ積んで作り、親PRにする。default branchにないcommitが1つもないとPRを作れない。
- 子PRは親branchに向け、子PR同士は兄弟にする。ある子PRのbranchから次の子PRを切ると、先のPRのcommitがdiffに混ざる。
- PRをどこに向けるかをユーザーに尋ねる時は、branch名ではなくPRの関係で尋ねる。「`feature-x` からbranchを切るか」ではなく「#1234 の子PRにするか、mainに向けたPRにするか」と尋ね、統合時期などの帰結を添える。
- 親PRの概要欄は、親PRをmergeするまでに、統合される実装に合わせて書き直す。作成時の仮置き表現が子PRのmerge後に古くなるのを防ぐ。
- 未統合の子PRが残った状態で親PRをmerge・削除しない。残る子PRがある場合は先に子PRを統合するか、向き先をdefault branch等へ付け替えてから親PRを閉じる。
