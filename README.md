# Personal Engineering Skills

調査、実装、レビュー、見積もり、文書整理で使う個人用スキル集です。特定の業務、会社、フレームワーク、開発環境に依存する規則を取り除き、利用先のプロジェクト規約に合わせて使える形にしています。

初めて使う場合は[個人設定の導入手順](guides/setup.md)から、[記入済みの共通設定](config/AGENTS.md)を一項目ずつ試せます。

## 構成

| 配置 | 役割 |
| --- | --- |
| `skills/` | 実際に呼び出すスキル。各フォルダを単独でコピーできる |
| `skills/*/references/` | そのスキルが必要に応じて読む補助資料。同じフォルダで配布する |
| `templates/` | プロジェクトに合わせて編集してから採用する雛形 |
| `guides/` | 人が構成や運用を理解するための説明 |
| `scripts/validate_package.py` | 構成、内部リンク、名前、混入禁止情報の簡易検査 |

スキルからパッケージ直下の共有資料を必須参照させていません。一つだけインストールしても参照先が欠けない構成です。

## スキル一覧

| スキル | 用途 |
| --- | --- |
| [bug-triage](skills/bug-triage/SKILL.md) | 期待値、再現条件、原因、修正案の整理 |
| [code-review](skills/code-review/SKILL.md) | 差分と要件を照合し、具体的な不具合・回帰を指摘 |
| [backend-implementation](skills/backend-implementation/SKILL.md) | API、保存、整合性、副作用を含む実装 |
| [task-analysis](skills/task-analysis/SKILL.md) | 要件調査、影響範囲、意思決定の整理 |
| [pre-implementation-matrix](skills/pre-implementation-matrix/SKILL.md) | 実装・回帰・移行・復旧の対応表 |
| [software-effort-estimation](skills/software-effort-estimation/SKILL.md) | 前提と仕様パターンに基づく工数見積もり |
| [issue-commit-message](skills/issue-commit-message/SKILL.md) | 差分に基づく課題付きコミットメッセージ |
| [markdown-document-governance](skills/markdown-document-governance/SKILL.md) | 現在仕様、変更計画、履歴の配置・整理 |
| [context-handoff](skills/context-handoff/SKILL.md) | 作業フェーズの境界で必要最小限の引継ぎ |
| [codex-estimate](skills/codex-estimate/SKILL.md) | Codex利用を前提に人の実働と経過時間を見積もる |
| [backlog-timeline](skills/backlog-timeline/SKILL.md) | 関連課題・Slack・Gitを機能別に照合し、訂正と未決を整理 |
| [private-research](skills/private-research/SKILL.md) | 個人の調査資料をGit管理外に整理 |
| [sdd-workflow](skills/sdd-workflow/SKILL.md) | 受入条件の確認から検証・履歴化までを段階別に進める |
| [independent-review](skills/independent-review/SKILL.md) | 成果物の独立レビューと修正後の再確認 |
| [tool-selection](skills/tool-selection/SKILL.md) | 目的、費用、情報の扱いからツールとスキルを選定 |

## SDDとAI駆動開発

[実践ガイド](guides/sdd-ai/README.md)では、予約取消を例に、要望を受入条件とテストに落とし込む流れを紹介します。[OpenSpecの使い方](guides/sdd-ai/openspec.md)と[スキルの導入・動作確認](guides/sdd-ai/skills-guide.md)も参照できます。

見積もりの前提をチームの慣習に合わせたい場合は `$software-effort-estimation`、普段からCodexを使う場合は `$codex-estimate` を指定します。

まずは[よくある失敗と改善例](guides/ai-development-lessons.md)から、困っていることを一つ選びます。毎回の依頼に共通する好みは[個人設定の雛形](templates/personal-agents.md)、繰り返す不具合は[ハーネスと回帰防止](guides/regression-prevention.md)を参照してください。

## 利用方法

必要なスキルのフォルダを、利用するCodex環境のスキル配置先へフォルダごとコピーします。例えば `skills/bug-triage/` を配置し、`$bug-triage` を指定して調査を依頼できます。`references/` と `agents/` も一緒にコピーしてください。設定された配置先は利用環境で確認してください。

[AGENTS.md.template](templates/AGENTS.md.template) は新規プロジェクト用の雛形です。利用先の既存 `AGENTS.md` と照合し、必要な項目を採用します。このファイルを置くだけではプロジェクト指示書として有効になりません。

[SDD運用ガイド](guides/spec-driven-development.md) と変更文書の雛形は、仕様の確認・計画・実装を分けたいプロジェクトで任意に採用します。既存の運用を一律に置き換えません。

## 検査

パッケージのルートで実行します。

```sh
python3 scripts/validate_package.py
```

この検査は実環境でのスキル動作や公開権限を保証するものではありません。採用後は、実際の依頼に対する動作を確認して改善してください。

## 配布範囲

このディレクトリを独立したGitリポジトリの内容として扱えます。元資料、バックアップ、システム付属スキル、キャッシュ、個別課題の資料は含めません。ライセンスは未設定です。再配布条件は、所有者が公開時に決めてください。

抽出・変更方針は [再利用と保守](guides/reuse-and-maintenance.md) を参照してください。
