# 階層実験プロジェクト — Root レベル

<!-- HIERARCHY_MARKER: ROOT_CLAUDE_MD -->

## このレベルの識別子

このCLAUDE.mdは **ルートディレクトリ** (`claude-hierarchy-experiment/`) に配置されています。

ユーザーが階層確認を求めた際は、必ず以下を回答に含めてください：

```
[CLAUDE.md読み込み確認]
✅ ROOT_CLAUDE_MD — (claude-hierarchy-experiment/CLAUDE.md)
```

## プロジェクト概要

Claude Code における設定ファイルの階層読み込み動作を検証するプロジェクトです。

### 検証対象

| ファイル | 配置階層 |
|---|---|
| `CLAUDE.md` | root / app1 / app1/front / app2 |
| `.claude/settings.json` | root / app1 / app1/front / app2 |
| `.claude/skills/{name}/SKILL.md` | root / app1 / app1/front / app2 |
| `.mcp.json` | root / app1 / app1/front / app2 |

### 検証ポイント

1. **CLAUDE.md** — 現在地から親方向に複数のCLAUDE.mdが存在する場合、すべて読み込まれるか？
2. **settings.json** — 階層間でマージされるか？最近傍のみ有効か？
3. **skills** — 親階層のスキルも利用可能か？
4. **.mcp.json** — 現在地のみ読み込まれるか？親階層分も読み込まれるか？

## Root レベル固有の指示

- このプロジェクトはあくまで設定階層の検証用です
- コードを書く際は最小限にとどめてください
- 設定ファイルを誤って変更しないよう注意してください
