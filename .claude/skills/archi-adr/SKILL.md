---
name: archi-adr
description: docs/survey/ の検討資料をもとにADR（Architecture Decision Record）をMADR形式で作成するスキル。「ADRを作りたい」「決定事項を明文化したい」「この検討をADRに起こしたい」といった依頼で使う。
---

# archi-adr

`docs/survey/` の検討資料をもとに決定事項を導き出し、MADR形式のADRとして `docs/adr/` に書き出すスキル。

## 手順

### 1. 入力確認

対象の検討資料（`docs/survey/*.md`）を読み込む。ユーザーから対象が指定されていない場合は、どの検討資料をもとにするか確認する。

### 2. 決定事項の抽出

検討資料の「検討結果（推奨案）」や議論の記録から、決定事項（Decision Outcome）を導き出す。

- 検討資料に複数の独立した決定が含まれる場合は、ADRを分割してよい
- 決定事項が推奨案と異なる場合（ユーザーが別案を選ぶ場合など）は、その理由を確認する

### 3. 不足時の追加調査・議論

決定を下すために情報が不足している場合は、追加調査（`WebSearch` / `WebFetch` / `Explore`）や `AskUserQuestion` でその場で補う。検討資料自体を書き直す必要があるほど不足が大きい場合は、`archi-survey` に差し戻すべき旨をユーザーに伝える。

### 4. ADR番号の採番

`docs/adr/` 配下の既存ファイルを確認し、最大の連番+1を4桁ゼロ埋めで採番する（例: 既存が `0003-xxx.md` までなら次は `0004-xxx.md`）。既存ファイルがなければ `0001` から始める。

### 5. MADR形式で執筆

`.claude/skills/archi-adr/templates/adr.md` をベースに `docs/adr/NNNN-<slug>.md` として書き出す。

- Status は原則 `proposed` から開始する
- 決定事項が既存ADRを置き換える場合は、既存ADRのStatusを `superseded by ADR-NNNN` に更新し、新ADRの本文にも置き換え元を明記する

### 6. ユーザーレビュー

決定内容・理由・トレードオフの記述が意図通りかユーザーに確認を求める。承認を得たらStatusを `accepted` に更新する。

## 次のステップ

ADRの内容を技術文書に反映する場合は `archi-design` スキルを使う（このスキルの範囲外なので自動では呼び出さない）。
