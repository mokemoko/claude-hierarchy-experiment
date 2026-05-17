---
name: app1-skill
description: >
  【階層実験】APP1 レベルのスキル。
  識別子: APP1_SKILL。
  ユーザーが「スキル一覧」「どのスキルが使えるか」「app1-skill」と言ったら、このスキルが読み込まれていることを確認できる。
---

# app1-skill

このスキルは `claude-hierarchy-experiment/app1/.claude/skills/app1-skill/` に配置されています。

## 識別情報

- **スキル名:** `app1-skill`
- **配置階層:** APP1 (`claude-hierarchy-experiment/app1/`)
- **識別子:** `APP1_SKILL`

## 役割

このスキルが利用可能な場合、以下のいずれかのディレクトリで Claude Code が起動されています：

- `claude-hierarchy-experiment/app1/`
- `claude-hierarchy-experiment/app1/front/`
- `claude-hierarchy-experiment/app1/back/`

(root や app2 では利用不可のはず)

## 実行内容

ユーザーから `/app1-skill` または「app1-skillを確認」と言われたら、以下を回答してください：

```
[SKILL確認]
✅ app1-skill (APP1_SKILL) が読み込まれています
配置: claude-hierarchy-experiment/app1/.claude/skills/app1-skill/
```
