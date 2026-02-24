# codex-review

[OpenAI Codex CLI](https://github.com/openai/codex) MCP サーバー経由でプランファイルをレビューする Claude Code スキルです。

**Human-in-the-loop** レビュープロセスを実装：Codex がプランをレビューし、Claude がフィードバックを評価し、最終判断はあなたが行います。

## 前提条件

- [Claude Code](https://github.com/anthropics/claude-code) がインストール済み
- [Codex CLI](https://github.com/openai/codex) MCP サーバーが設定済み

## インストール

```shell
/plugin marketplace add wabi1318/codex-review-skill
/plugin install codex-review@codex-review-marketplace
```

## 使い方

1. プランモードに入り、プランを作成する
2. `/codex-review` を実行する

このスキルは以下を実行します：
1. 現在のプランファイルを読み取り
2. プランからファイルパスやリソース参照を抽出
3. Codex MCP にプランを送信しレビューを実行（`read-only` サンドボックス）
4. 各指摘を評価（採用 / 却下 / 要確認）
5. 採用した指摘をプランに反映

## 仕組み

レビュープロンプトは Codex に以下の構造化されたプロセスに従うよう指示します：

1. **意図を理解する** — レビュー前に、プランが解決しようとしている問題と期待される成果を把握する
2. **整合性と回帰リスクを確認する** — 見落としているファイル・依存関係・既存機能を壊す変更がないか特定する
3. **より良いアプローチを提案する** — より簡潔・安全な代替案があれば提案する

各指摘には**根拠**と**無視した場合のリスク**が含まれ、情報に基づいた意思決定を可能にします。

## 設定

このスキルはデフォルトで以下の Codex MCP パラメータを使用します：

| パラメータ | 値 | 理由 |
|-----------|-------|--------|
| `sandbox` | `read-only` | レビューは読み取り専用。ファイル変更なし |
| `approval-policy` | `never` | ヘッドレス実行。対話的な承認なし |
| `model` | `gpt-5.3-codex` | プランレビュー向けの高い推論能力 |

変更する場合は、インストール後に `skills/codex-review/SKILL.md` を編集してください。

## ライセンス

MIT
