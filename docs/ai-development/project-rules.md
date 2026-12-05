# プロジェクトルール

## プロジェクト方針

AIによるソフトウェア開発工程の自動化・効率化を進め、開発ナレッジの蓄積と再利用を通じて継続的に品質を高める。

個人開発で使える小規模な基盤から始め、技術検証を優先して段階的に機能を拡張する。重要な判断の権限は、[共通 foundation.md 第5節](https://github.com/marlelt/ai-development-common/blob/main/foundation.md#5-判断権限) に従う。

## 初期の技術方針

- Go、Docker、Codex CLI、Git・GitHubを使用する。
- GoはMacへ直接インストールせず、Docker上で実行する。
- 最初に、GoからCodex CLIを実行・制御する仕組みを検証する。
- その他の技術は、必要性と検証結果に応じて導入する。

## Git・GitHub運用

Issue単位の開発フローは、[共通 workflow.md](https://github.com/marlelt/ai-development-common/blob/main/workflow.md) に従う。

- ブランチ名は `feature/{作業内容}` とし、Issue番号は含めない。
- コミットメッセージはConventional Commits形式とし、説明部分は日本語で記述する。例は `docs: プロジェクトルールを追加`。
- Pull Requestには、共通版を反映した [テンプレート](../../.github/pull_request_template.md) を使う。マージは原則としてSquash and Mergeとし、最終判断は人間が行う。

### GitHub Label

Issueの作成時と作業開始時に、作業内容に対応するLabelを確認する。該当する `area` がなければ、`area` の指定は省略できる。

| Label | 用途 |
| --- | --- |
| `area:backend` | Goによる処理、Codex CLIの実行・制御 |
| `area:ci` | GitHub Actionsによるビルドやテストの自動化 |
| `area:frontend` | 利用者向けの画面に関する作業がある場合 |
| `area:infra` | Docker、開発環境の構築 |
| `size:S` | 0.5人日 |
| `size:M` | 1人日 |
| `size:L` | 2人日 |
| `size:XL` | 4人日以上 |
| `type:bug` | バグ修正 |
| `type:docs` | ドキュメント |
| `type:feature` | 新機能 |
| `type:infra` | Docker、環境整備 |
| `type:refactor` | 機能や振る舞いを変えない既存コードの改善 |
| `type:test` | テスト |

## 費用・セキュリティ

- 原則として追加費用が発生しない方法を優先し、既存の契約、利用可能なクレジット、無料利用枠を活用する。
- 追加費用が発生するサービスやAPIの利用が必要な場合は、事前に人間へ相談する。相談時には、利用目的、必要性、想定利用量、費用の目安、代替手段を提示する。
- 契約プランの変更や追加契約で費用を抑えられる場合は、それらの選択肢も比較する。
- 追加費用が発生するサービスやAPIは、人間の承認を得てから利用する。未承認の有料APIへの自動切り替えは禁止する。
- AIによる権限の拡大は禁止する。
- 認証情報や秘密情報をリポジトリへ登録しない。

## 共通ルールの参照

Codexは [AGENTS.md](../../AGENTS.md) の作業開始手順に従う。ChatGPTで共通ルールを参照する場合は、[共通 workflow.md 第27.1節](https://github.com/marlelt/ai-development-common/blob/main/workflow.md#271-リポジトリ側のai開発基盤) に従う。
