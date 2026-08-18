# docs/ ディレクトリ構成

ITアーキテクトの検討〜文書化の成果物を格納する。`survey → adr → design` の順に一方向のワークフローで進める想定で、対応する3つのエージェントスキル（`.claude/skills/`）と1対1で対応している。

| ディレクトリ | 役割 | 対応スキル |
| --- | --- | --- |
| [`survey/`](survey/README.md) | 要件を起点にした調査・議論・検討の記録 | `archi-survey` |
| [`adr/`](adr/README.md) | 検討結果から導いた決定事項（Architecture Decision Record） | `archi-adr` |
| [`design/`](design/README.md) | ADRを反映した方式設計書・開発プロセスなどの技術文書 | `archi-design` |

## ワークフロー

1. **検討（survey）**: 要件をもとに徹底的な調査を行い、ユーザーと議論を尽くしたうえでアーキテクチャ・開発プロセスの方向性を `docs/survey/` に書き出す。
2. **決定（adr）**: survey文書から決定事項を抽出し、MADR形式で `docs/adr/` に書き出す。
3. **文書化（design）**: ADRの決定事項を方式設計書・開発プロセスなどの技術文書に反映し、`docs/design/` に書き出す（新規作成・既存文書の更新のいずれもあり得る）。

各ステップは独立したスキルとして人間が都度呼び出し、ステップの合間にレビューを挟む。
