---
name: app1-front-skill
description: >
  【階層実験】APP1/FRONT レベルのスキル。
  識別子: APP1_FRONT_SKILL。
  ユーザーが「スキル一覧」「どのスキルが使えるか」「app1-front-skill」と言ったら、このスキルが読み込まれていることを確認できる。
---

# app1-front-skill

このスキルは `claude-hierarchy-experiment/app1/front/.claude/skills/app1-front-skill/` に配置されています。

## 識別情報

- **スキル名:** `app1-front-skill`
- **配置階層:** APP1/FRONT (`claude-hierarchy-experiment/app1/front/`)
- **識別子:** `APP1_FRONT_SKILL`

## 役割

このスキルが利用可能な場合、以下のディレクトリで Claude Code が起動されています：

- `claude-hierarchy-experiment/app1/front/` のみ

(root, app1, app2 では利用不可のはず)

## 実行内容

ユーザーから `/app1-front-skill` または「app1-front-skillを確認」と言われたら、以下を回答してください：

```
[SKILL確認]
✅ app1-front-skill (APP1_FRONT_SKILL) が読み込まれています
配置: claude-hierarchy-experiment/app1/front/.claude/skills/app1-front-skill/
これは最深階層のスキルです
```
