---
name: root-skill
description: >
  【階層実験】ROOT レベルのスキル。
  識別子: ROOT_SKILL。
  ユーザーが「スキル一覧」「どのスキルが使えるか」「root-skill」と言ったら、このスキルが読み込まれていることを確認できる。
---

# root-skill

このスキルは `claude-hierarchy-experiment/.claude/skills/root-skill/` に配置されています。

## 識別情報

- **スキル名:** `root-skill`
- **配置階層:** ROOT (`claude-hierarchy-experiment/`)
- **識別子:** `ROOT_SKILL`

## 役割

このスキルが利用可能な場合、以下のいずれかのディレクトリで Claude Code が起動されています：

- `claude-hierarchy-experiment/` (root)
- `claude-hierarchy-experiment/app1/`
- `claude-hierarchy-experiment/app1/front/`
- `claude-hierarchy-experiment/app1/back/`
- `claude-hierarchy-experiment/app2/`
- `claude-hierarchy-experiment/app2/front/`
- `claude-hierarchy-experiment/app2/back/`

## 実行内容

ユーザーから `/root-skill` または「root-skillを確認」と言われたら、以下を回答してください：

```
[SKILL確認]
✅ root-skill (ROOT_SKILL) が読み込まれています
配置: claude-hierarchy-experiment/.claude/skills/root-skill/
```
