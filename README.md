# Personal Codex Skills

Codexに何度も伝えていた開発の手順を、必要なときに呼び出せる**15種類のスキル**にまとめました。日本語で使える依頼例、仕様駆動開発（SDD）の実践ガイド、個人設定のサンプルも収録しています。

[まず試す](#まず試す) · [目的別スキル一覧](#目的別スキル一覧) · [開発ガイド](#開発ガイド) · [個人設定とチーム設定](#個人設定とチーム設定)

## まず試す

「課題の最後に書かれた要望は、もう決定事項なのか？」を架空の例で確かめてみます。外部サービスへの接続や設定変更は不要です。

このリポジトリを取得してCodexで開き、次の文章を貼り付けます。

```text
skills/backlog-timeline/SKILL.md の手順で、次のメモだけを整理してください。
外部検索やファイルの変更は不要です。

水曜　担当者「代理での取消もできるようにしたい」
月曜　責任者「予約の取消は本人のみで承認します」
火曜　開発者「取消ボタンの文言を修正しました」

今の決定事項、提案、実装について確認できないことを分けてください。
```

**確認ポイント**　承認済みなのは「本人のみ」です。水曜の発言は提案で、火曜の文言修正だけでは実際の権限判定まで確認できません。

### 継続して使うには

1. 使いたいスキルのフォルダを一つ選びます。例は [skills/backlog-timeline/](skills/backlog-timeline/) です。
2. 同名の設定がないことを確認し、フォルダごと個人用の `$HOME/.agents/skills/` にコピーします。`agents/` や同梱の `references/` も残します。
3. Codexのスキル一覧で確認し、`$backlog-timeline この課題で後から訂正された条件を整理して` のように依頼します。

[導入方法と動作確認の例](guides/sdd-ai/skills-guide.md)も参照してください。実際の課題や会話を調べる際は、アクセスできる資料と許可された接続先の範囲で使います。

## 目的別スキル一覧

### 調査・見積もり

| やりたいこと | スキル |
| --- | --- |
| 要望から影響範囲と判断が必要な点を洗い出す | [task-analysis](skills/task-analysis/SKILL.md) |
| Backlog・Slack・Gitを横断して仕様変更の経緯を追う | [backlog-timeline](skills/backlog-timeline/SKILL.md) |
| 目的、費用、情報の扱いから道具を選ぶ | [tool-selection](skills/tool-selection/SKILL.md) |
| Codexを使う前提で人の実働と待ち時間を分ける | [codex-estimate](skills/codex-estimate/SKILL.md) |
| チームの見積もり基準に沿って複数の仕様案を比較する | [software-effort-estimation](skills/software-effort-estimation/SKILL.md) |

### 設計・実装・レビュー

| やりたいこと | スキル |
| --- | --- |
| 仕様の合意から実装、検証、現在仕様への反映まで段階別に進める | [sdd-workflow](skills/sdd-workflow/SKILL.md) |
| 実装前にテスト、移行、復旧の対応表を作る | [pre-implementation-matrix](skills/pre-implementation-matrix/SKILL.md) |
| APIやデータ保存の整合性、副作用を考慮して実装する | [backend-implementation](skills/backend-implementation/SKILL.md) |
| 不具合の再現条件、原因、修正案を整理する | [bug-triage](skills/bug-triage/SKILL.md) |
| コード差分を要件と照合し、既存機能への影響を調べる | [code-review](skills/code-review/SKILL.md) |
| 設計書や実装を別の視点から点検し、修正後に再確認する | [independent-review](skills/independent-review/SKILL.md) |

### 記録・引き継ぎ

| やりたいこと | スキル |
| --- | --- |
| CSV原本や個人の調査メモをGit管理外で整理する | [private-research](skills/private-research/SKILL.md) |
| 現在仕様、変更計画、過去の記録の置き場を整理する | [markdown-document-governance](skills/markdown-document-governance/SKILL.md) |
| 変更内容に合った課題番号付きコミットメッセージを作る | [issue-commit-message](skills/issue-commit-message/SKILL.md) |
| 次の担当者や新しいチャットに必要な情報を引き継ぐ | [context-handoff](skills/context-handoff/SKILL.md) |

## 開発ガイド

**「予約を前日まで取り消せるようにしたい」**。前日とは開始の24時間前でしょうか。それとも前日の深夜まででしょうか。[予約取消の記入例](guides/sdd-ai/example.md)では、こうした曖昧さを見つけ、受入条件とテストに落とし込む流れを紹介します。

| 目的 | 読むもの |
| --- | --- |
| 仕様駆動開発を始める | [SDDとAI駆動開発の実践ガイド](guides/sdd-ai/README.md) · [チームでの運用](guides/spec-driven-development.md) |
| 変更案を書いて試す | [OpenSpecの使い方](guides/sdd-ai/openspec.md) · [ひな形集](guides/sdd-ai/templates.md) · [AIへの依頼文](guides/sdd-ai/prompts.md) |
| 何度も同じ指示を出す手間を減らす | [よくある失敗と改善例](guides/ai-development-lessons.md) |
| 修正で既存機能が壊れるのを防ぐ | [ハーネスと回帰防止](guides/regression-prevention.md) |

## 個人設定とチーム設定

- **自分用**　[導入手順](guides/setup.md)を読み、[記入済みの共通設定](config/AGENTS.md)か[短い雛形](templates/personal-agents.md)から必要な項目を選びます。
- **チーム用**　[プロジェクト向け雛形](templates/AGENTS.md.template)を既存の規約と照合し、合意した内容だけを取り込みます。

このリポジトリを取得しただけでは、個人の設定やスキルはインストールされません。

## 保守と検査

変更後はリポジトリのルートで次を実行します。

```sh
python3 scripts/validate_package.py
```

スキルの構成、名前、内部リンク、一部のローカル固有情報の混入を検査します。実際の回答や公開してよい内容かどうかは別途確認してください。

[再利用と保守の方針](guides/reuse-and-maintenance.md) · ライセンスは未設定です。
