# AGENTS.md

## 作業開始時の確認

1. 対象Issueと [プロジェクトルール](docs/ai-development/project-rules.md) を読み、作業対象のリポジトリ、ブランチ、作業ツリーの状態を確認する。
2. 共通ルールの正本は [ai-development-common の GitHub `main` ブランチ](https://github.com/marlelt/ai-development-common/tree/main) とする。このリポジトリのルートから `../../ai-development-common/` にあるローカルクローンを参照し、ローカルの `main` のコミットIDがGitHubの `main` と一致することを確認する。一致したコミットの内容を参照する。
3. 共通リポジトリの `foundation.md` を確認する。作業内容に応じて、開発手順は `workflow.md`、依頼形式は `prompts.md`、レビュー観点は `review-checklist.md` の該当箇所を確認する。`knowledge/` の関連事例は、適用条件を現在の環境と照らし合わせる。

ローカルの `main` が古い場合や正本との一致を確認できない場合は、その状況を報告する。必要な文書を取得できない場合は、文書名と理由を報告し、その文書に依存する作業を保留する。旧版の利用やローカルの未コミット変更の扱いは、[共通 workflow.md 第27.1節](https://github.com/marlelt/ai-development-common/blob/main/workflow.md#271-リポジトリ側のai開発基盤) に従う。
