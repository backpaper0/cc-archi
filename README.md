# cc-archi

ITアーキテクトのタスク（アーキテクチャ・開発プロセスの検討、ADR作成、技術文書作成）を支援するエージェントスキル集。

- `archi-survey`: 要件をもとに調査・議論を行い、検討結果を `docs/survey/` に文書化する
- `archi-adr`: `docs/survey/` の検討資料から決定事項を導き、MADR形式のADRを `docs/adr/` に書き出す
- `archi-design`: `docs/adr/` の決定事項を方式設計書・開発プロセスなどの技術文書として `docs/design/` へ反映する

3つのスキルは `survey → adr → design` の順に連携するワークフローを想定している。各ステップは独立したスキルとして人間が都度呼び出し、ステップの合間にレビューを挟む。

成果物（`docs/`）は、このスキルをインストールした先の各プロジェクトリポジトリ側に作られる。このリポジトリ自体はスキルの配布のみを目的とし、成果物は含まない。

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
