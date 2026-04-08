---
name: github-bookmark
description: "GitHub 项目收藏夹：收藏、整理、分类 GitHub 项目到统一 Markdown 文件。当用户发送 GitHub 链接并说'记录'、'收藏'、'归档'时触发，也可直接发送 GitHub URL 自动识别。"
risk: safe
---

# GitHub 项目收藏夹（github-bookmark）

将你在网上看到的 GitHub 项目统一收藏到一个 Markdown 文件，方便查阅和回溯。

---

## 触发条件

**自动触发**（用户不需要说特定命令）：
- 用户消息中包含 GitHub 链接（`github.com/xxx/xxx`）且上下文暗示收藏/记录/归档
- 用户说"记录这个项目"、"收藏这个"、"归档这个" + GitHub URL
- 用户批量发送多个 GitHub URL

**不触发**：
- 用户说"安装这个项目"（走安装流程）
- 用户只是提到某个项目名但没有收藏意图

---

## 收藏夹文件路径

**重要**：在 SKILL.md 同级目录下配置 `config.txt`，内容为收藏夹 Markdown 文件的绝对路径。

```
# config.txt 示例
/Users/yourname/Documents/GitHub项目收藏夹.md
```

> 如果 config.txt 不存在，首次运行时会提示用户配置。如果收藏夹文件不存在，自动创建。

---

## 工作流程

### 步骤 1：解析 GitHub URL

从用户消息中提取所有 GitHub URL，格式：
- `https://github.com/owner/repo`
- `https://github.com/owner/repo/`（带尾部斜杠）
- `github.com/owner/repo`（无协议前缀）

如果用户只发了项目名（如 `vercel/next.js`），也当作 GitHub 项目处理。

### 步骤 2：去重检查（快速过滤）

**在获取任何 GitHub 信息之前，先做去重检查，避免浪费 API 调用。**

```bash
grep "github.com/owner/repo" "$(cat ~/.claude/skills/github-bookmark/config.txt)"
```

如果已存在：
- 告诉用户"这个项目已经在收藏夹里了"
- 询问是否要更新信息（如 Stars 数量变化）
- **如果用户不需要更新，直接结束流程，不执行后续步骤**

如果不存在：继续执行步骤 3。

### 步骤 3：获取项目信息

使用 `gh` CLI 获取项目详情：

```bash
gh repo view owner/repo --json name,description,stargazerCount,owner,updatedAt,createdAt
```

如果 `gh` 不可用或获取失败，使用 Scrapling 抓取 README：
- 抓取 `https://github.com/owner/repo` 的 README 内容
- 从中提取项目描述和关键信息

### 步骤 4：自动分类

根据项目关键词自动判断分类：

| 分类 | 判断关键词 |
|------|-----------|
| **MCP 服务器** | mcp, model context protocol, mcp-server |
| **Claude Code 插件** | claude-code-plugin, claude plugin |
| **Claude Code 技能** | claude-code-skill, skill |
| **CLI 工具** | cli, command-line, terminal tool |
| **AI/ML 工具** | ai, ml, llm, gpt, deep-learning, machine-learning |
| **前端框架/组件** | react, vue, nextjs, svelte, angular, ui-component, css |
| **后端/DevOps** | server, api, docker, kubernetes, nginx, database |
| **移动端/跨平台** | flutter, react-native, swift, kotlin, ios, android |
| **开发工具** | editor, ide, linter, formatter, debugger |
| **安全工具** | security, pentest, vulnerability, ctf |
| **学习资源/教程** | awesome, tutorial, course, roadmap, interview |
| **灵感参考/设计** | design, ui/ux, figma, theme, template |
| **数据分析/可视化** | data, analytics, visualization, chart |
| **其他** | 不匹配以上任何分类 |

**分类优先级**：如果项目匹配多个分类，按以下优先级选择第一个：
1. MCP 服务器
2. Claude Code 插件
3. Claude Code 技能
4. CLI 工具
5. 其他按匹配度选择

**用户可覆盖**：如果用户明确说了分类，以用户指定的为准。

### 步骤 5：检查安装状态

在写入前，检查项目是否已安装到本机，用于在汇总表中标注安装状态。

#### 安装状态检测方法

按以下优先级依次检查：

| 检查方式 | 命令 | 适用范围 |
|----------|------|----------|
| **全局 Skills** | `ls ~/.agents/skills/` | 通过 `skills add -g` 安装的技能 |
| **NPM 全局** | `npm list -g --depth=0` | Node.js CLI 工具 |
| **PIPX** | `pipx list --short` | Python CLI 工具 |
| **Homebrew** | `brew list` | macOS 原生工具 |

#### 判断规则

1. 匹配 `owner/repo` 名称
2. 检查 `npm` / `pipx` / `brew` 中是否有对应包
3. 如果项目的**任何子组件**已安装，也算已安装

#### 标记规则

- **已安装** → 在汇总表的项目名后追加 `` `已安装` `` 标签
- **未安装** → 不添加任何标签

### 步骤 6：写入收藏夹

将项目信息追加到收藏夹文件的**对应分类**下。

#### 汇总表（文件顶部，每次新增项目后更新）

在文件顶部的「项目汇总」表格末尾追加一行：

```markdown
| 序号 | 项目名 | ⭐ | 简介 | 来源 | 录入时间 |
|------|--------|-----|------|------|----------|
| N | [项目名（中文别名）](GitHub URL) `已安装`（如已安装） | xxx | 一句话简介 | [GitHub](URL) 或 [X](URL) | YYYY-MM-DD |
```

**来源字段规则**：
- 用户直接给 GitHub 地址 → `[GitHub](项目URL)`
- 用户从 X/Twitter 文章看到 → `[X](文章URL)`
- 用户从微信公众号看到 → `[微信公众号](文章URL)`

#### 单个项目格式（固定表格卡片）

**铁律：表格结构固定 9 行，所有字段必须存在，缺失数据用 `—` 填充，不可省略任何行。**

```markdown
### [项目名（中文别名）](https://github.com/owner/repo)

| 字段 | 详情 |
|------|------|
| 📝 简介 | 从 GitHub description 提取/翻译的一句话说明 |
| 🎯 定位 | 产品类型定位 |
| 💡 功能作用 | 详细功能说明，解决什么问题 |
| ⭐ Stars / 👤 创作者 | xxx / [creator-name](https://github.com/creator-name) |
| ⭐ 收藏原因 | 用户的原始描述或根据项目特点的说明 |
| 📅 创建 / 更新 / 录入 | YYYY-MM-DD / YYYY-MM-DD / YYYY-MM-DD |
| 🔧 安装指令 | `具体命令`（如不适用写 `—`） |
| 🔄 更新指令 | `具体命令`（如不适用写 `—`） |
| 🏷️ 标签 | `tag1`, `tag2`, `tag3`, `tag4` |

---
```

#### 批量收藏格式

批量时先紧凑列出所有项目，再逐个展开详细卡片：

```markdown
### 批量收藏概览

- **[项目A](url)** — 一句话描述 | ⭐ xxx
- **[项目B](url)** — 一句话描述 | ⭐ xxx

---

（下方按固定表格卡片格式逐个展开）
```

### 步骤 7：确认输出

完成后向用户确认：
- 显示已收藏的项目摘要（名称、分类、Stars、安装状态）
- 如果有分类不确定的项目，询问用户确认分类

---

## 特殊场景

### 用户附带评论
如果用户收藏时附带了评论（如"这个项目的 UI 做得很好"），将评论写入"收藏原因"字段。

### 来源文章
如果用户说"从某某文章看到的"，在汇总表的「来源」列记录来源平台和链接。

### 只想看收藏
如果用户说"看看收藏夹"、"我的 GitHub 收藏"，直接读取并展示收藏夹内容摘要，不写入。

### 想要分类统计
如果用户说"收藏夹统计"，统计各分类项目数量，展示表格。

### 想要搜索
如果用户说"搜一下我收藏的 xxx"，在收藏夹文件中搜索关键词，返回匹配结果。

---

## 使用示例

| 用户说 | 技能动作 |
|--------|---------|
| "记录这个项目 https://github.com/xxx/yyy" | 获取信息 → 分类 → 写入 |
| "收藏 https://github.com/a/b，这个做得很棒" | 获取信息 + 附加评论 → 写入 |
| "帮我整理这几个：url1, url2, url3" | 批量获取 → 批量写入 |
| "这个项目归到 AI 工具类" | 强制分类写入 |
| "看看我的收藏" | 读取展示 |
| "收藏夹统计" | 统计展示 |
