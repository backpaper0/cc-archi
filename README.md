# cc-archi

ITアーキテクトのタスク（アーキテクチャ・開発プロセスの検討、ADR作成、技術文書作成）を支援するエージェントスキル集。

- `archi-survey`: 要件をもとに調査・議論を行い、検討結果を `docs/survey/` に文書化する
- `archi-adr`: 決定事項をMADR形式のADRとして `docs/adr/` に書き出す（`docs/survey/` の検討資料から導くほか、小さな決定は単独で議論から記録まで行う）
- `archi-design`: `docs/adr/` の決定事項を方式設計書・開発プロセスなどの技術文書として `docs/design/` へ反映する

3つのスキルは `survey → adr → design` の順に連携するワークフローを想定している。各ステップは独立したスキルとして人間が都度呼び出し、ステップの合間にレビューを挟む。

成果物（`docs/`）は、このスキルをインストールした先の各プロジェクトリポジトリ側に作られる。このリポジトリ自体はスキルの配布のみを目的とし、成果物は含まない。

### 設計方針: 議論を終えてからADRを書く

`archi-survey` で調査・議論を尽くし、合意に達した結論を `archi-adr` でADRに記録する。ADRを `proposed` で起票してから議論を始める構成ではない。

ADRの原典（[Michael Nygard](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)）もMADRも、`proposed` を「ステークホルダーがまだ合意していない」という状態表示としてのみ定義しており、議論の進め方は規定していない。どちらの構成も一般的な選択肢であり、本スキル集は次の理由で前者を採っている。

1. **ADRを短く保つため**: 議論の全過程をADRに載せると肥大化する。詳細な調査結果と議論の経緯は `docs/survey/` に置き、ADRからはリンクで参照する（[Martin Fowler](https://www.martinfowler.com/bliki/ArchitectureDecisionRecord.html) の "Keep the ADR short and to the point - typically a single page. If there's supporting material, link to it." に沿う）
2. **セッションをまたぐため**: エージェントとの対話は中断・再開される。`docs/survey/` の検討資料は、次のセッションの `archi-adr` が文脈を再構築するための入力になる

議論の器と決定の記録を別文書に分ける構成には[GOV.UK Design Systemの実例](https://github.com/alphagov/govuk-design-system-architecture/blob/main/proposals/001-use-rfcs-and-adrs-to-discuss-proposals-and-record-decisions.md)がある（RFCで議論し、ADRで決定を記録する）。

ただし小さな決定まで検討資料を要求するのは過剰なため、`archi-adr` 単独で議論から記録まで行う経路も用意してある。選択肢が3つ以上ある、不可逆性が高い、非機能要件がトレードオフする、外部技術の比較が必要——といった検討では `archi-survey` から始める。

チームメンバーによるレビューを要する場合は、ADRを `proposed` のままプルリクエストに出し、合意後に `accepted` へ更新する運用も取れる。

## Claude Codeでのインストール

```
/plugin marketplace add backpaper0/cc-archi
/plugin install cc-archi@cc-archi
```

インストール後は以下のように呼び出す。

```
/cc-archi:archi-survey
/cc-archi:archi-adr
/cc-archi:archi-design
```

## GitHub Copilotでのインストール

[vercel-labs/skills](https://github.com/vercel-labs/skills) の CLI（`npx skills`）を使う。

```
npx skills add backpaper0/cc-archi --skill archi-survey -a github-copilot
npx skills add backpaper0/cc-archi --skill archi-adr -a github-copilot
npx skills add backpaper0/cc-archi --skill archi-design -a github-copilot
```

## リポジトリ構成

- `.claude-plugin/`: Claude Codeプラグイン／マーケットプレイスのマニフェスト（`plugin.json` / `marketplace.json`）
- `skills/`: スキル本体（`SKILL.md` + `templates/`）。Claude Codeプラグインと `vercel-labs/skills` CLI の両方がこの構成をそのまま読み込む
- `.claude/skills/`: このリポジトリ自体のメンテナンス用ローカルスキル（`bump-version`）。配布物には含まれない
