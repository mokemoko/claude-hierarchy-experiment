---
name: app2-skill
description: >
  【階層実験】APP2 レベルのスキル。
  識別子: APP2_SKILL。
  ユーザーが「スキル一覧」「どのスキルが使えるか」「app2-skill」と言ったら、このスキルが読み込まれていることを確認できる。
---

# app2-skill

このスキルは `claude-hierarchy-experiment/app2/.claude/skills/app2-skill/` に配置されています。

## 識別情報

- **スキル名:** `app2-skill`
- **配置階層:** APP2 (`claude-hierarchy-experiment/app2/`)
- **識別子:** `APP2_SKILL`

## 役割

このスキルが利用可能な場合、以下のいずれかのディレクトリで Claude Code が起動されています：

- `claude-hierarchy-experiment/app2/`
- `claude-hierarchy-experiment/app2/front/`
- `claude-hierarchy-experiment/app2/back/`

(root や app1 系では利用不可のはず)

## 実行内容

ユーザーから `/app2-skill` または「app2-skillを確認」と言われたら、以下を回答してください：

```
[SKILL確認]
✅ app2-skill (APP2_SKILL) が読み込まれています
配置: claude-hierarchy-experiment/app2/.claude/skills/app2-skill/
```
