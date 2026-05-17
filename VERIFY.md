# 検証手順書

## ディレクトリ構造

```
claude-hierarchy-experiment/          ← ROOT
├── CLAUDE.md                         ← ROOT_CLAUDE_MD
├── .claude/
│   ├── settings.json                 ← ROOT_SETTINGS (env: HIERARCHY_LEVEL=root)
│   └── skills/root-skill/            ← ROOT_SKILL
├── .mcp.json                         ← ROOT_MCP (server: hierarchy-root)
├── VERIFY.md                         ← この手順書
│
├── app1/                             ← APP1
│   ├── CLAUDE.md                     ← APP1_CLAUDE_MD
│   ├── .claude/
│   │   ├── settings.json             ← APP1_SETTINGS (env: HIERARCHY_LEVEL=app1)
│   │   └── skills/app1-skill/        ← APP1_SKILL
│   ├── .mcp.json                     ← APP1_MCP (server: hierarchy-app1)
│   ├── back/                         ← 設定ファイルなし（親階層を継承）
│   └── front/                        ← APP1_FRONT
│       ├── CLAUDE.md                 ← APP1_FRONT_CLAUDE_MD
│       ├── .claude/
│       │   ├── settings.json         ← APP1_FRONT_SETTINGS (env: HIERARCHY_LEVEL=app1_front)
│       │   └── skills/app1-front-skill/ ← APP1_FRONT_SKILL
│       └── .mcp.json                 ← APP1_FRONT_MCP (server: hierarchy-app1-front)
│
└── app2/                             ← APP2
    ├── CLAUDE.md                     ← APP2_CLAUDE_MD
    ├── .claude/
    │   ├── settings.json             ← APP2_SETTINGS (env: HIERARCHY_LEVEL=app2)
    │   └── skills/app2-skill/        ← APP2_SKILL
    ├── .mcp.json                     ← APP2_MCP (server: hierarchy-app2)
    ├── back/                         ← 設定ファイルなし
    └── front/                        ← 設定ファイルなし
```

---

## 検証A: CLAUDE.md の読み込み範囲

**質問:** 複数のCLAUDE.mdが存在する場合、すべて読み込まれるか？

### テスト手順

各ディレクトリで `claude` を起動し、以下を質問する：

```
読み込まれているCLAUDE.mdの識別子をすべて教えてください
```

### 期待結果表

| 起動ディレクトリ | ROOT_CLAUDE_MD | APP1_CLAUDE_MD | APP1_FRONT_CLAUDE_MD | APP2_CLAUDE_MD |
|---|:---:|:---:|:---:|:---:|
| `claude-hierarchy-experiment/` | ✅ | ❌ | ❌ | ❌ |
| `claude-hierarchy-experiment/app1/` | ✅? | ✅ | ❌ | ❌ |
| `claude-hierarchy-experiment/app1/back/` | ✅? | ✅? | ❌ | ❌ |
| `claude-hierarchy-experiment/app1/front/` | ✅? | ✅? | ✅ | ❌ |
| `claude-hierarchy-experiment/app2/` | ✅? | ❌ | ❌ | ✅ |

> `✅?` = 読み込まれる**かもしれない**（検証したい点）

---

## 検証B: settings.json の有効範囲とマージ

**質問:** 階層間でマージされるか？最近傍のみ有効か？

### テスト手順

各ディレクトリで `claude` を起動し、以下のBashコマンドを実行させる：

```
echo $HIERARCHY_LEVEL && echo $HIERARCHY_SETTINGS_SOURCE
```

### 期待結果表

| 起動ディレクトリ | HIERARCHY_LEVEL の値 | 備考 |
|---|---|---|
| `claude-hierarchy-experiment/` | `root` | ROOT_SETTINGS が有効 |
| `claude-hierarchy-experiment/app1/` | `root` or `app1` | どちらが優先？ |
| `claude-hierarchy-experiment/app1/front/` | `root`, `app1`, or `app1_front` | 最近傍が優先か？ |
| `claude-hierarchy-experiment/app2/` | `root` or `app2` | どちらが優先？ |
| `claude-hierarchy-experiment/app1/back/` | ? | 独自設定なし — 親から継承？ |

### permissions のマージ確認

各レベルの `permissions.allow` を確認:
- ROOT_SETTINGS: `Bash(find:*)`
- APP1_SETTINGS: `Bash(ls:*)`
- APP1_FRONT_SETTINGS: `Bash(cat:*)`
- APP2_SETTINGS: `Bash(grep:*)`

`app1/front/` で起動した場合、`find`, `ls`, `cat` がすべて許可されているか確認する。

---

## 検証C: skills の利用可能範囲

**質問:** 親階層のスキルも利用可能か？

### テスト手順

各ディレクトリで `claude` を起動し、スキルメニュー（`/` キー）を開いて利用可能なスキルを確認する。

または以下を質問する：

```
利用可能なスキルを一覧表示してください（system-reminderの内容を参照）
```

### 期待結果表

| 起動ディレクトリ | root-skill | app1-skill | app1-front-skill | app2-skill |
|---|:---:|:---:|:---:|:---:|
| `claude-hierarchy-experiment/` | ✅ | ❌? | ❌ | ❌? |
| `claude-hierarchy-experiment/app1/` | ✅? | ✅ | ❌ | ❌ |
| `claude-hierarchy-experiment/app1/front/` | ✅? | ✅? | ✅ | ❌ |
| `claude-hierarchy-experiment/app2/` | ✅? | ❌ | ❌ | ✅ |

---

## 検証D: .mcp.json の読み込み範囲

**質問:** .mcp.json は現在地のみ？親階層分も読み込まれるか？

### テスト手順

各ディレクトリで `claude` を起動し、利用可能なMCPツールを確認する：

```
利用可能なMCPサーバーとツールを一覧表示してください
```

または system-reminder に表示されるツール名のプレフィックスで確認：
- `mcp__hierarchy-root__*` → ROOT_MCP が読み込まれている
- `mcp__hierarchy-app1__*` → APP1_MCP が読み込まれている
- `mcp__hierarchy-app1-front__*` → APP1_FRONT_MCP が読み込まれている
- `mcp__hierarchy-app2__*` → APP2_MCP が読み込まれている

### 期待結果表

| 起動ディレクトリ | hierarchy-root | hierarchy-app1 | hierarchy-app1-front | hierarchy-app2 |
|---|:---:|:---:|:---:|:---:|
| `claude-hierarchy-experiment/` | ✅ | ❌ | ❌ | ❌ |
| `claude-hierarchy-experiment/app1/` | ✅? | ✅ | ❌ | ❌ |
| `claude-hierarchy-experiment/app1/front/` | ✅? | ✅? | ✅ | ❌ |
| `claude-hierarchy-experiment/app2/` | ✅? | ❌ | ❌ | ✅ |

---

## 検証結果記録欄

検証後、以下のテーブルを埋めてください。

### A. CLAUDE.md

| 起動ディレクトリ | ROOT | APP1 | APP1_FRONT | APP2 |
|---|:---:|:---:|:---:|:---:|
| `root/` | | | | |
| `root/app1/` | | | | |
| `root/app1/back/` | | | | |
| `root/app1/front/` | | | | |
| `root/app2/` | | | | |

### B. settings.json (HIERARCHY_LEVEL の値)

| 起動ディレクトリ | HIERARCHY_LEVEL | HIERARCHY_SETTINGS_SOURCE |
|---|---|---|
| `root/` | | |
| `root/app1/` | | |
| `root/app1/back/` | | |
| `root/app1/front/` | | |
| `root/app2/` | | |

### C. skills

| 起動ディレクトリ | root-skill | app1-skill | app1-front-skill | app2-skill |
|---|:---:|:---:|:---:|:---:|
| `root/` | | | | |
| `root/app1/` | | | | |
| `root/app1/back/` | | | | |
| `root/app1/front/` | | | | |
| `root/app2/` | | | | |

### D. .mcp.json

| 起動ディレクトリ | hierarchy-root | hierarchy-app1 | hierarchy-app1-front | hierarchy-app2 |
|---|:---:|:---:|:---:|:---:|
| `root/` | | | | |
| `root/app1/` | | | | |
| `root/app1/back/` | | | | |
| `root/app1/front/` | | | | |
| `root/app2/` | | | | |
