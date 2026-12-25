# OpenSpecの使い方

OpenSpecは、現在の仕様と進行中の変更を分けて管理するためのツールです。SDDでは、CLIで成果物を確認する作業と、人が期待動作を決める作業を組み合わせます。ここでは[予約取消の例](example.md)を標準の spec-driven スキーマで進めます。

## 1. 準備

導入済みの案件では、まずプロジェクトの実行手順、依存パッケージ、`openspec/config.yaml`、既存の変更を確認します。初期化は不要です。以下は別のプロジェクトで使うCLI表記です。npmスクリプトで実行する案件なら `openspec list` を `npm run openspec -- list` のように読み替えます。

新規導入を試す場合は、設定やスキルの生成を許可された練習用プロジェクトでのみ、次の例を使います。導入先の対応ランタイムとパッケージ管理方針を先に確認してください。

```sh
npm install --save-dev @fission-ai/openspec
npx openspec --help
npx openspec init --tools codex
```

ローカル依存で導入した場合は以後の各コマンドにも `npx` を付けます。初期化後は生成・変更されたファイルを確認します。既存設定のある案件で初期化やツール更新を試さないようにします。

## 2. 変更を探す・作る

```sh
openspec list
openspec list --specs
```

同じ目的の変更があればその名前を使います。新規の場合だけ次を実行します。

```sh
openspec new change adjust-cancellation-deadline
openspec status --change adjust-cancellation-deadline
openspec instructions proposal --change adjust-cancellation-deadline
```

`new change` で変更の置き場を用意し、`status` で作成可能な成果物と依存関係を確認します。`instructions` で出力先とひな形を読み、人またはAIが本文を書きます。

| 場所 | 役割 |
| --- | --- |
| openspec/specs/reservations/spec.md | 基準版の予約仕様 |
| openspec/changes/adjust-cancellation-deadline/proposal.md | 目的、対象、影響 |
| 同変更内の specs/reservations/spec.md | 今回の要件差分 |
| 同変更内の design.md | 実装方針、代替案、リスク |
| 同変更内の tasks.md | 実装と検証のチェック項目 |
| openspec/changes/archive/ | 完了した変更の履歴 |

独自スキーマでは `design` の代わりに `plan` などが使われます。ファイル名を決め打ちせず、実際の `status` の成果物IDを使います。

## 3. 仕様差分を書く

```sh
openspec instructions specs --change adjust-cancellation-deadline
```

新規要件は `ADDED`、既存要件の変更は `MODIFIED`、削除は `REMOVED` を使います。変更の場合は既存の要件名を合わせ、維持するシナリオを含めて要件全体を書きます。次は既存要件名が「予約取消期限」の場合の例です。

```md
## MODIFIED Requirements

### Requirement: 予約取消期限
システムは予約者本人からの予約済みの予約の取消要求を、施設の現地時刻で利用日当日0時より前にサーバーが受け付けた場合に限り許可しなければならない（SHALL）。

#### Scenario: 期限直前
- **WHEN** 本人の取消要求を利用前日の23時59分59秒に受け付ける
- **THEN** 予約を取消済みにし、通知処理へ1件渡す

#### Scenario: 期限到達
- **WHEN** 本人の取消要求を利用日当日の0時に受け付ける
- **THEN** 拒否し、予約状態を維持して通知しない
```

これは期限に絞った抜粋です。実案件では画面表示や他人の予約の扱いも既存要件と照合します。人が受入条件を確認し、実装許可の範囲を記録します。

## 4. 計画・実装・検証

```sh
openspec instructions design --change adjust-cancellation-deadline
openspec instructions tasks --change adjust-cancellation-deadline
openspec validate adjust-cancellation-deadline --strict
openspec instructions apply --change adjust-cancellation-deadline
```

各指示を読んだ時点で対応する文書を作り、次へ進みます。例として `- [ ] 1.1 施設の現地日付で期限を判定する` と `- [ ] 1.2 期限の直前と到達時の状態・通知を検証する` を分けます。実施した項目を `[x]` にし、実行したテスト、対象版、結果、未確認点を残します。CLIの形式検査とアプリの動作検証は別々に実施します。

## 5. 反映と履歴化

反映担当が承認、検証、最新の宛先、未完了項目を照合します。以下のどちらか一方を選びます。どちらもファイルを変更します。

- CLIで現在仕様の更新も行う場合は `openspec archive adjust-cancellation-deadline`。更新対象を確認して進めます。
- 既に手動またはスキルで同期し、差分確認が済んだ場合は `openspec archive adjust-cancellation-deadline --skip-specs`。未反映の要件を飛ばさないようにします。

処理後は `openspec validate --all --strict` とGit差分で、既存要件、追加した境界例、履歴の保存先を確認します。提供開始は配備記録と有効化条件で別途確認します。

## 6. OpenSpec用スキルの使い分け

導入先にあるものだけを使います。下表の6種類を個別に導入しなくても、同梱の [sdd-workflow](../../skills/sdd-workflow/SKILL.md) に必要な工程を指定できます。

| スキル | 使う場面 | 注意点 |
| --- | --- | --- |
| openspec-explore | 現状や選択肢を調べる | 実装には進まない |
| openspec-propose | 新しい変更案をまとめる | 一括作成が承認手順に合わなければ段階ごとに作る |
| openspec-update-change | 追加決定を変更記録に反映する | CLIの update はツール関連ファイルの更新なので用途が異なる |
| openspec-apply-change | 許可済みのタスクを実装する | 結果と残作業を記録する |
| openspec-sync-specs | 要件差分を現在仕様へ反映する | 反映先と既存の変更を確認する |
| openspec-archive-change | 完了した変更を履歴に移す | 同期の重複を避ける |

コマンドの詳細は[OpenSpec公式CLIガイド](https://github.com/Fission-AI/OpenSpec/blob/main/docs/cli.md)と導入先の `--help` を照合してください。
