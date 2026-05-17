# claude-hierarchy-experiment

Claude Code における設定ファイルの階層読み込み動作を検証するプロジェクト。

> 検証バージョン: **Claude Code v2.1.139**  
> 検証日: 2026-05-17  
> 方法: 各ディレクトリで `claude -p` によるサブセッション起動

---

## リポジトリ概要

各階層ディレクトリに `CLAUDE.md` / `.claude/settings.json` / `.claude/skills/` / `.mcp.json` を配置し、
起動ディレクトリによってどの設定が読み込まれるかを実測した。

```
claude-hierarchy-experiment/          ← ROOT
├── CLAUDE.md
├── .claude/
│   ├── settings.json                 env: HIERARCHY_LEVEL=root
│   └── skills/root-skill/
├── .mcp.json                         server: hierarchy-root
│
├── app1/                             ← APP1
│   ├── CLAUDE.md
│   ├── .claude/
│   │   ├── settings.json             env: HIERARCHY_LEVEL=app1
│   │   └── skills/app1-skill/
│   ├── .mcp.json                     server: hierarchy-app1
│   ├── back/                         ← 設定ファイルなし
│   └── front/                        ← APP1/FRONT
│       ├── CLAUDE.md
│       ├── .claude/
│       │   ├── settings.json         env: HIERARCHY_LEVEL=app1_front
│       │   └── skills/app1-front-skill/
│       └── .mcp.json                 server: hierarchy-app1-front
│
└── app2/                             ← APP2（app1の兄弟）
    ├── CLAUDE.md
    ├── .claude/
    │   ├── settings.json             env: HIERARCHY_LEVEL=app2
    │   └── skills/app2-skill/
    ├── .mcp.json                     server: hierarchy-app2
    ├── back/                         ← 設定ファイルなし
    └── front/                        ← 設定ファイルなし
```

---

## 検証結果サマリー

### 読み込み方式の比較

| 設定ファイル | 読み込み方式 | 親階層へ遡るか | マージされるか |
|---|---|:---:|:---:|
| `CLAUDE.md` | 再帰的スタック | ✅ | ✅ 全て連結 |
| `.claude/settings.json` | CWD のみ | ❌ | ❌ |
| `.claude/skills/` | 再帰的スタック | ✅ | ✅ 全て集約 |
| `.mcp.json` | 再帰的スタック | ✅ | ✅ 全て集約 |

**settings.json だけが例外的に「CWD の1ファイルのみ」という挙動を示した。**  
CLAUDE.md / skills / .mcp.json の3つは同一の再帰スタック方式で動作する。

### A. CLAUDE.md — CWD から親方向へ再帰的にすべて読み込まれる

| 起動ディレクトリ | ROOT | APP1 | APP1_FRONT | APP2 |
|---|:---:|:---:|:---:|:---:|
| `root/` | ✅ | ❌ | ❌ | ❌ |
| `root/app1/` | ✅ | ✅ | ❌ | ❌ |
| `root/app1/back/` | ✅ | ✅ | ❌ | ❌ |
| `root/app1/front/` | ✅ | ✅ | ✅ | ❌ |
| `root/app2/` | ✅ | ❌ | ❌ | ✅ |

### B. settings.json — CWD の `.claude/settings.json` のみ有効、親へは遡らない

| 起動ディレクトリ | HIERARCHY_LEVEL | 固有フラグ |
|---|---|---|
| `root/` | `root` | `HIERARCHY_ROOT=true` |
| `root/app1/` | `app1` | `HIERARCHY_APP1=true` |
| `root/app1/back/` | *(未設定)* | *(なし)* |
| `root/app1/front/` | `app1_front` | `HIERARCHY_APP1_FRONT=true` |
| `root/app2/` | `app2` | `HIERARCHY_APP2=true` |

### C. skills — CLAUDE.md と同じく再帰的に集約される

| 起動ディレクトリ | root-skill | app1-skill | app1-front-skill | app2-skill |
|---|:---:|:---:|:---:|:---:|
| `root/` | ✅ | ❌ | ❌ | ❌ |
| `root/app1/` | ✅ | ✅ | ❌ | ❌ |
| `root/app1/back/` | ✅ | ✅ | ❌ | ❌ |
| `root/app1/front/` | ✅ | ✅ | ✅ | ❌ |
| `root/app2/` | ✅ | ❌ | ❌ | ✅ |

### D. .mcp.json — CLAUDE.md と同じく再帰的に読み込まれる

| 起動ディレクトリ | hierarchy-root | hierarchy-app1 | hierarchy-app1-front | hierarchy-app2 |
|---|:---:|:---:|:---:|:---:|
| `root/` | ✅ | ❌ | ❌ | ❌ |
| `root/app1/` | ✅ | ✅ | ❌ | ❌ |
| `root/app1/back/` | ✅ | ✅ | ❌ | ❌ |
| `root/app1/front/` | ✅ | ✅ | ✅ | ❌ |
| `root/app2/` | ✅ | ❌ | ❌ | ✅ |

---

## 検証詳細

### 検証A: CLAUDE.md の読み込み範囲

**質問:** 複数のCLAUDE.mdが存在する場合、すべて読み込まれるか？

#### テスト手順

各ディレクトリで `claude` を起動し、以下を質問する：

```
読み込まれているCLAUDE.mdの識別子をすべて教えてください
```

---

### 検証B: settings.json の有効範囲とマージ

**質問:** 階層間でマージされるか？最近傍のみ有効か？

#### テスト手順

各ディレクトリで `claude` を起動し、以下のBashコマンドを実行させる：

```
env | grep HIERARCHY_ | sort
```

#### permissions のマージ確認

各レベルの `permissions.allow`:
- ROOT_SETTINGS: `Bash(find:*)`
- APP1_SETTINGS: `Bash(ls:*)`
- APP1_FRONT_SETTINGS: `Bash(cat:*)`
- APP2_SETTINGS: `Bash(grep:*)`

`app1/front/` で起動した場合、`find`, `ls`, `cat` がすべて許可されているか確認する。

---

### 検証C: skills の利用可能範囲

**質問:** 親階層のスキルも利用可能か？

#### テスト手順

各ディレクトリで `claude` を起動し、スキルメニュー（`/` キー）を開いて確認する。

または以下を質問する：

```
利用可能なスキルを一覧表示してください（system-reminderの内容を参照）
```

---

### 検証D: .mcp.json の読み込み範囲

**質問:** .mcp.json は現在地のみ？親階層分も読み込まれるか？

#### テスト手順

各ディレクトリで `claude` を起動し、利用可能なMCPツールを確認する：

```
利用可能なMCPサーバーとツールを一覧表示してください
```

system-reminder のツール名プレフィックスで確認：
- `mcp__hierarchy-root__*` → ROOT_MCP が読み込まれている
- `mcp__hierarchy-app1__*` → APP1_MCP が読み込まれている
- `mcp__hierarchy-app1-front__*` → APP1_FRONT_MCP が読み込まれている
- `mcp__hierarchy-app2__*` → APP2_MCP が読み込まれている
