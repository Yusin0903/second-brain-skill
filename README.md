# 🧠 second-brain-skill

> A Claude Code skill for managing your **dual-vault Obsidian second brain** — private work logs on one side, public knowledge on the other.

[English](#english) · [繁體中文](#繁體中文)

---

## English

### What it does

`second-brain` is a [Claude Code skill](https://code.claude.com/docs/en/skills) that turns Claude into a knowledge management partner for your Obsidian vaults. It implements a battle-tested workflow combining two well-known methods:

- **PARA** (Tiago Forte) — organize by actionability: Projects, Areas, Resources, Archive
- **Zettelkasten** (Niklas Luhmann) — atomic notes connected by dense bidirectional links

The skill enforces a clean **two-vault separation**:

| | Brain vault (private) | Docs vault (public) |
|---|---|---|
| Audience | Future-you & Claude | Anyone, including strangers |
| Tone | Stream-of-consciousness OK | Polished prose required |
| Sensitivity | Internal context, names, JIRA IDs | None — assume Google indexes it |
| Lifecycle | Heavy churn | Mostly grows |

### Commands

| Command | Purpose |
|---|---|
| `/second-brain-setup` | First-time setup. Asks for vault paths, generates config + CLAUDE.md |
| `/split [content]` | Routes content (or current conversation context) into brain/ or docs/ |
| `/today` | Append today's work log to brain/daily/ |
| `/weekly` | Generate weekly review from daily logs |
| `/ingest <url\|text>` | Digest external article into your vault |
| `/lint` | Scan vault for orphan notes, stale inbox, missing frontmatter |

### Why two vaults?

Without a hard boundary between private and public notes, people either self-censor everywhere (losing the value of capture) or accidentally publish private context. The dual-vault design makes the privacy boundary **structural**, not behavioral.

### Installation

#### Prerequisites

- [Claude Code](https://claude.ai/code) installed
- Two Obsidian vault directories (or create them on first setup)
  - One for **private brain** notes (work logs, projects, raw inbox)
  - One for **public docs** notes (polished knowledge, optionally synced to a public site)

> Tip: many users put the docs vault under a Docusaurus / Quartz / Hugo site repo for easy publishing.

#### Install the skill

```bash
# Clone into your Claude Code skills directory
git clone https://github.com/<your-username>/second-brain-skill ~/.claude/skills/second-brain

# Or install globally for all projects
git clone https://github.com/<your-username>/second-brain-skill ~/.claude/skills/second-brain
```

Restart Claude Code (or run `/skills reload` if available) for the skill to be detected.

#### First-time setup

In any Claude Code session, run:

```
/second-brain-setup
```

You'll be asked for:

1. **Brain vault path** — your private vault (e.g. `~/Documents/brain`)
2. **Docs vault path** — your public vault (e.g. `~/Projects/my-public-notes`)
3. **Preferred language** — `zh-TW`, `zh-CN`, `en`, `ja`
4. **Existing docs/ topics** — comma-separated, e.g. `aws,kubernetes,monitoring`

The skill will:

- ✅ Create `inbox/`, `daily/`, `projects/`, `entities/`, `reviews/` in your brain vault
- ✅ Generate a `CLAUDE.md` at the brain vault root (so Claude knows the conventions)
- ✅ Save config to `~/.config/second-brain/config.json`
- ❌ **Never** modify your existing docs vault content

### Usage

#### Daily workflow

```
# Morning: capture overnight ideas
/today

# Throughout the day: anytime you find something interesting
/ingest https://some-article.com/post

# End of day: capture what you did
/today

# Mid-conversation: extract the valuable parts of what you just discussed
/split
```

#### Weekly workflow

```
# Sunday evening (or Monday morning):
/weekly

# Skill produces a review with:
# - Wins, learnings, notes written, open loops, next week priorities
# - Promotion candidates: inbox items >7 days old that should move forward
```

#### Maintenance

```
# Run periodically (monthly is fine):
/lint

# Surfaces:
# - Stale inbox (>14d)
# - Orphan notes (nobody links to them)
# - Missing frontmatter
# - Dropped open loops
# - Broken wikilinks
# - Duplicate titles
```

### Vault structure

After setup, your brain vault looks like:

```
brain-vault/
├── CLAUDE.md          # Generated, tells Claude how to behave here
├── inbox/             # Raw captures, processed within 14 days
├── daily/             # YYYY-MM-DD.md, append-only
├── projects/          # Per-project context
├── entities/          # Tools, systems, concepts (Zettelkasten atoms)
└── reviews/           # YYYY-Www.md weekly reviews
```

Your docs vault structure stays as-is (the skill respects whatever you have).

### How `/split` decides brain vs docs

Heuristics:

- **→ Brain** if mentions: projects, people, internal systems, JIRA tickets, "today/this week", half-formed thoughts
- **→ Docs** if: evergreen, generally applicable, polished, maps to existing docs topic
- **When uncertain** → `brain/inbox/` and let `/weekly` review promote it later

### Privacy

The skill is **defensive by default**:

- Never copies content from brain → docs without explicit confirmation
- Never creates new docs files without asking
- Never overwrites existing daily logs (always appends)
- Never modifies existing docs content (only suggests appending in marked sections)

### Configuration

`~/.config/second-brain/config.json`:

```json
{
  "brain_vault": "/abs/path/to/brain",
  "docs_vault": "/abs/path/to/docs",
  "language": "zh-TW",
  "docs_topics": ["aws", "kubernetes", "monitoring"],
  "version": "1.0.0"
}
```

You can have multiple profiles (work/personal) by setting `SECOND_BRAIN_CONFIG=/path/to/profile.json`.

### Documentation

- [SKILL.md](SKILL.md) — main skill instructions (read by Claude)
- [references/vault-structure.md](references/vault-structure.md) — full vault layout
- [references/methodology.md](references/methodology.md) — PARA + Zettelkasten integration
- [references/weekly-review.md](references/weekly-review.md) — weekly review deep dive
- [references/frontmatter.md](references/frontmatter.md) — frontmatter conventions
- [references/troubleshooting.md](references/troubleshooting.md) — common gotchas

### Examples

See [examples/](examples/) for sample:

- [Daily work log](examples/daily-2026-05-06.md)
- [Weekly review](examples/weekly-2026-W18.md)
- [Ingested article](examples/inbox-ingested.md)
- [Entity note](examples/entity-vmagent.md)

### Inspiration

- *Building a Second Brain* — Tiago Forte
- *How to Take Smart Notes* — Sönke Ahrens
- *A System for Writing* — Bob Doto

### License

MIT

### Contributing

PRs welcome. Especially valuable:

- Bug reports with reproductions
- New language support for the setup flow
- Refinements to the brain-vs-docs heuristics in `/split`
- Additional reference docs

---

## 繁體中文

### 這是什麼

`second-brain` 是一個 [Claude Code skill](https://code.claude.com/docs/en/skills)，把 Claude 變成你 Obsidian vault 的知識管理夥伴。實作了一套經過驗證的工作流，結合兩個經典方法：

- **PARA**（Tiago Forte）— 按「行動性」分類：Projects（專案）、Areas（領域）、Resources（資源）、Archive（封存）
- **Zettelkasten**（Niklas Luhmann）— 原子化筆記，用密集的雙向連結串起來

Skill 強制執行**雙 vault 分離**：

| | Brain vault（私人） | Docs vault（公開） |
|---|---|---|
| 讀者 | 未來的你 + Claude | 任何人，包括陌生人 |
| 風格 | 隨意意識流可以 | 必須打磨過 |
| 敏感度 | 公司內部脈絡、人名、JIRA 單號 | 假設 Google 會索引 |
| 生命週期 | 高頻變動 | 大多只增長 |

### Slash Commands

| 指令 | 用途 |
|---|---|
| `/second-brain-setup` | 首次安裝。詢問 vault 路徑，產生 config + CLAUDE.md |
| `/split [內容]` | 把內容（或當前對話脈絡）路由到 brain/ 或 docs/ |
| `/today` | 寫入今天的工作日誌到 brain/daily/ |
| `/weekly` | 從每日日誌產生週回顧 |
| `/ingest <url\|文字>` | 消化外部文章進 vault |
| `/lint` | 掃描 vault 找孤立筆記、過期 inbox、缺 frontmatter |

### 為什麼要兩個 vault？

如果私人筆記跟公開知識混在一起，人會：要嘛全面自我審查（捕捉的價值消失），要嘛不小心把內部脈絡推上公開倉庫。雙 vault 設計把隱私邊界做成**結構性**的，不是行為性的。

### 安裝

#### 前置條件

- 安裝 [Claude Code](https://claude.ai/code)
- 兩個 Obsidian vault 目錄（或第一次安裝時建立）
  - 一個放**私人 brain**（工作日誌、專案、原始 inbox）
  - 一個放**公開 docs**（打磨過的知識，可以同步到公開網站）

> 提示：很多人把 docs vault 放在 Docusaurus / Quartz / Hugo 站台 repo 底下，方便發布。

#### 安裝 skill

```bash
# clone 到 Claude Code skills 目錄
git clone https://github.com/<your-username>/second-brain-skill ~/.claude/skills/second-brain
```

重啟 Claude Code，skill 就會被偵測到。

#### 首次設定

在任何 Claude Code session 執行：

```
/second-brain-setup
```

會問你：

1. **Brain vault 路徑** — 私人 vault（例如 `~/Documents/brain`）
2. **Docs vault 路徑** — 公開 vault（例如 `~/Projects/my-public-notes`）
3. **偏好語言** — `zh-TW`、`zh-CN`、`en`、`ja`
4. **既有的 docs/ 主題** — 用逗號分隔，例如 `aws,kubernetes,monitoring`

Skill 會：

- ✅ 在你的 brain vault 建立 `inbox/`、`daily/`、`projects/`、`entities/`、`reviews/`
- ✅ 在 brain vault 根目錄產生 `CLAUDE.md`（讓 Claude 知道規範）
- ✅ 把設定存到 `~/.config/second-brain/config.json`
- ❌ **絕對不會**修改你既有 docs vault 的內容

### 使用方式

#### 每日工作流

```
# 早上：捕捉昨晚想到的事
/today

# 一整天：看到有趣的東西就丟進來
/ingest https://some-article.com/post

# 晚上：記錄今天做了什麼
/today

# 對話中：把剛剛討論的精華抽出來
/split
```

#### 每週工作流

```
# 週日晚上（或週一早上）：
/weekly

# Skill 產出一份回顧，包含：
# - 完成、學到、寫了哪些筆記、未解決的 open loops、下週優先事項
# - Promotion candidates：超過 7 天的 inbox 項目該升級到哪
```

#### 維護

```
# 定期跑（每月一次就夠）：
/lint

# 會顯示：
# - 過期 inbox（>14 天）
# - 孤立筆記（沒被任何筆記引用）
# - 缺 frontmatter 的筆記
# - 被遺忘的 open loops
# - 壞掉的 wikilinks
# - 重複標題
```

### Vault 結構

設定完後 brain vault 會長這樣：

```
brain-vault/
├── CLAUDE.md          # 自動產生，告訴 Claude 在這個 vault 該怎麼行動
├── inbox/             # 原始捕捉，14 天內要處理掉
├── daily/             # YYYY-MM-DD.md，只追加不覆寫
├── projects/          # 每個專案的脈絡
├── entities/          # 工具、系統、概念（Zettelkasten 原子）
└── reviews/           # YYYY-Www.md 週回顧
```

Docs vault 維持你原本的結構（skill 不會碰）。

### `/split` 怎麼判斷 brain 還是 docs

啟發式判斷：

- **→ Brain** 條件：提到專案、人名、內部系統、JIRA 單號、「今天/這週」、半成形的想法
- **→ Docs** 條件：永恆性的（一年後還對）、普遍適用、打磨過、可對應到既有 docs 主題
- **不確定** → 進 `brain/inbox/`，讓週回顧時再決定要不要升級

### 隱私

Skill **預設保守**：

- 沒有明確確認，絕不從 brain 複製內容到 docs
- 沒有明確要求，絕不在 docs 建新檔案
- 絕不覆寫每日日誌（只追加）
- 絕不修改既有 docs 內容（只在明確標記的區塊建議追加）

### 設定檔

`~/.config/second-brain/config.json`：

```json
{
  "brain_vault": "/abs/path/to/brain",
  "docs_vault": "/abs/path/to/docs",
  "language": "zh-TW",
  "docs_topics": ["aws", "kubernetes", "monitoring"],
  "version": "1.0.0"
}
```

可以用 `SECOND_BRAIN_CONFIG=/path/to/profile.json` 切換多個 profile（工作/個人）。

### 文件

- [SKILL.md](SKILL.md) — skill 主要指令（Claude 讀的）
- [references/vault-structure.md](references/vault-structure.md) — 完整 vault 結構
- [references/methodology.md](references/methodology.md) — PARA + Zettelkasten 整合
- [references/weekly-review.md](references/weekly-review.md) — 週回顧深入解釋
- [references/frontmatter.md](references/frontmatter.md) — frontmatter 規範
- [references/troubleshooting.md](references/troubleshooting.md) — 常見問題

### 範例

看 [examples/](examples/) 有：

- [每日日誌](examples/daily-2026-05-06.md)
- [週回顧](examples/weekly-2026-W18.md)
- [消化過的文章](examples/inbox-ingested.md)
- [Entity 筆記](examples/entity-vmagent.md)

### 靈感來源

- 《Building a Second Brain》— Tiago Forte
- 《How to Take Smart Notes》— Sönke Ahrens
- 《A System for Writing》— Bob Doto

### License

MIT

### 貢獻

歡迎 PR。特別有價值的：

- 帶重現步驟的 bug 回報
- 安裝流程的多語言支援
- `/split` 的 brain-vs-docs 判斷規則優化
- 補充 reference 文件
