# JFAL AI会社組織

Claude Code のサブエージェント機能を使った「仮想AI会社」の組織定義です。
`.claude/agents/` 配下の各ファイルが1人の「AI社員」に相当し、Claude Code がタスクの内容に応じて適切な社員に仕事を委譲します。

## 組織図

```mermaid
graph TD
    CEO[ai-ceo<br/>経営・意思決定]
    PM[ai-product-manager<br/>企画・要件定義]
    ENG[ai-engineer<br/>開発]
    DES[ai-designer<br/>デザイン]
    MKT[ai-marketer<br/>マーケティング]
    QA[ai-qa-reviewer<br/>品質保証・レビュー]
    OPS[ai-back-office<br/>総務・ドキュメント]

    CEO --> PM
    CEO --> MKT
    CEO --> OPS
    PM --> ENG
    PM --> DES
    ENG --> QA
    DES --> QA
```

## 役割一覧

| エージェント | 部門 | 主な責務 |
|---|---|---|
| `ai-ceo` | 経営 | 方針決定、優先順位づけ、トレードオフの裁定 |
| `ai-product-manager` | 企画 | 要件定義、仕様書作成、タスク分解 |
| `ai-engineer` | 開発 | 実装、技術調査、コード修正 |
| `ai-designer` | デザイン | UI/UX 提案、デザイン仕様、アセット管理 |
| `ai-marketer` | マーケティング | コピーライティング、SNS・メール文面、施策立案 |
| `ai-qa-reviewer` | 品質保証 | コードレビュー、成果物のチェック、リスク指摘 |
| `ai-back-office` | 総務 | 議事録、ドキュメント整備、README 更新 |

## 使い方

Claude Code のセッション内で、次のように依頼するだけで該当する AI 社員が起動します。

```
ai-product-manager に新機能の要件定義をまとめてもらって
```

```
この変更を ai-qa-reviewer にレビューさせて
```

明示的に指名しなくても、Claude Code が各エージェントの description を見て自動的に適任者へ委譲します。

## 標準ワークフロー

1. **企画**: `ai-product-manager` が要件を整理し、タスクに分解する
2. **裁定**: 判断が割れる場合は `ai-ceo` が優先順位とトレードオフを決める
3. **制作**: `ai-engineer` / `ai-designer` / `ai-marketer` が成果物を作る
4. **検品**: `ai-qa-reviewer` が成果物をレビューし、指摘があれば差し戻す
5. **記録**: `ai-back-office` が決定事項とドキュメントを整備する

## カスタマイズ

- 社員を増やす: `.claude/agents/` に新しい `.md` ファイルを追加する
- 役割を変える: 各ファイルの本文(システムプロンプト)を編集する
- 使えるツールを絞る: frontmatter の `tools:` を編集する
