# Codebase Graph & Blast Radius · ArchLens

[![ArchLens MCP server](https://glama.ai/mcp/servers/gifts1912/ArchLens/badges/score.svg)](https://glama.ai/mcp/servers/gifts1912/ArchLens)

> **If I change this function, what else is affected?** ArchLens draws the architecture and dependency graph of a TypeScript, JavaScript, Python, Go or Rust codebase, and lists the callers, routes, tables and tests a change reaches. It runs on your computer.
>
> **改这个函数，会影响哪些地方？** ArchLens 在本机画出代码架构图和依赖图，列出受影响的调用方、路由、数据表和该跑的测试。

![ArchLens Demo](assets/demo-archlens-en.gif)

## Features

AI coding agents tend to make the same three mistakes in a large repository: they miss callers in other modules, forget the routes, tables and tests behind a shared function, and add circular or cross-layer imports (`ui -> db`, `core -> cli`).

ArchLens shows these before the edit. It runs locally on Node.js >= 24, uploads nothing and uses no model tokens:

- **Code graph (`archlens_index`)**: Parses TypeScript, JavaScript, Python, Go, and Rust imports/exports, resolves `tsconfig.json` `paths` aliases, and extracts HTTP routes, SQL/ORM tables, and `*.test.*` coverage links.
- **Impact analysis / blast radius (`archlens_blast_radius`)**: Starts from files, exported symbols or the current git diff and lists who uses them, hop by hop: affected routes, DB tables, covering tests, untested high-fan-in hotspots, and a `0..100` Blast Risk Score.
- **Architecture check (`archlens_audit_architecture`)**: Runs Tarjan's strongly connected components (SCC) algorithm for circular dependency cycles, checks layer boundary rules (`ui -> db`, `core -> cli`), flags God modules, and detects dead unused exports (an export no other file imports; a call inside the same file does not count, files of one Go package count as importing each other). Files that look malformed (unbalanced brackets) are named in the audit summary, because their imports and exports may be incomplete.
- **5-step code tour (`archlens_onboarding_tour`)**: Ranks modules by how central they are (PageRank) and walks you through five of them across entrypoints, routes, core engines, persistence, and tests.
- **Visual panel (`archlens_open`)**: Opens a `127.0.0.1` Studio with an interactive SVG Dependency & Cycle Graph, Blast Radius Cone Explorer, Architecture Audit tables, 1-click zero-setup demo (`?demo=1`), and `<archlens_brief>` copy for coding agents.

## Install

### DeepSeek Harness (`dsh`)

```bash
dsh plugin --profile web add dsh-archlens
```

### Claude Code / Codex / Cursor / Antigravity (CLI + MCP)

```bash
npx -y archlens-mcp@latest install --hosts claude-code
npx -y archlens-mcp@latest install --hosts codex
npx -y archlens-mcp@latest install --hosts cursor
npx -y archlens-mcp@latest install --hosts antigravity
```

### VS Code / Cursor / Windsurf / TRAE

Install **Codebase Graph & Blast Radius · ArchLens** (`inkmap.archlens-codebase-graph`) from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=inkmap.archlens-codebase-graph) or [Open VSX](https://open-vsx.org/extension/inkmap/archlens-codebase-graph).

### ChatGPT & OpenAI Codex (Universal Agent Plugin & GitHub Marketplace)

- **ChatGPT Web & Desktop (`chatgpt.com/plugins`)**: Download [`archlens-chatgpt-plugin.zip`](https://github.com/gifts1912/codebase-architecture-code-graph-dependency-impact-analysis-archlens/releases/latest/download/archlens-chatgpt-plugin.zip) and upload it via **Add → Upload plugin archive**.
- **Codex CLI & GitHub Marketplace**:

```bash
codex plugin marketplace add gifts1912/codebase-architecture-code-graph-dependency-impact-analysis-archlens
```

## Example

Index a polyglot repository, trace N-hop refactor blast radius for a shared engine file, audit circular dependencies, and launch the local Studio from the CLI:

```bash
npx -y archlens-mcp@latest index --repo .
npx -y archlens-mcp@latest blast --repo . --target src/core/pricing-engine.ts --hops 4
npx -y archlens-mcp@latest audit --repo .
npx -y archlens-mcp@latest tour --repo . --steps 5
npx -y archlens-mcp@latest serve --open
```

## Configuration

Add ArchLens directly to any MCP client (`mcp.json` / `.cursor/mcp.json` / `.mcp.json`):

```json
{
  "mcpServers": {
    "archlens": {
      "command": "npx",
      "args": ["-y", "archlens-mcp@latest", "mcp"]
    }
  }
}
```

Optional environment variables:

- `ARCHLENS_HOME`: Overrides local state directory (default `~/.archlens`).
- `ARCHLENS_LOCALE`: Forces the edition (`zh` or `en`): Studio language, price and payment method. Without it the edition follows your system language and time zone. Tool results returned to agents (MCP/CLI JSON `summary`, `reason`) are always English; the Studio renders them in Chinese for `zh`.
- `ARCHLENS_NO_BROWSER=1`: Disables auto-opening the browser when `archlens serve` starts.

## Pricing & Privacy

- **100% Local**: Zero cloud code uploads, zero LLM API calls, zero native C++ addons.
- **Free**: The dependency graph, circular dependencies, architecture audit and code tour are free, without sign-in and without a usage limit. Blast radius analysis is free for 3 different targets (one per file, a git change set counts as one; repeating a target is free). The built-in example in the Studio is always free.
- **Pro**: from the 4th blast radius target on, Pro is needed. ¥19.9 one-time lifetime in mainland China (WeChat Pay; the payment code is shown at once and Pro unlocks on payment) or $5 one-time lifetime elsewhere (card), both. Earlier purchases remain valid forever.

## Links

- Homepage: https://zhiyuanv.com/archlens.html
- Pricing & All Products: https://zhiyuanv.com/software.html#archlens
- Issues & Support: https://github.com/gifts1912/codebase-architecture-code-graph-dependency-impact-analysis-archlens/issues
- Privacy Policy: https://zhiyuanv.com/software.html#archlens-privacy

## Companion Local-First Tools

- [**NoteHandoff**](https://zhiyuanv.com/notehandoff.html?from=archlens_readme) — Local AI notes, memo & second brain: save refactor plans & architecture decisions into `~/NoteHandoff` and query them with verbatim date-verified citations.
- [**ClaimDiff**](https://zhiyuanv.com/claimdiff.html?from=archlens_readme) — Verify AI coding claims against real `git diff` hunks before merging.
- [**WarmPass**](https://zhiyuanv.com/warmpass.html?from=archlens_readme) — Instant cross-agent session handoff across Cursor, Claude Code, Codex & VS Code.

<!-- related-plugins:start (generated by scripts/sync-related-plugins.mjs; edit scripts/related-plugins.json instead) -->
## More plugins from Zhiyuan Vision · 同作者的其他插件

Free and paid DeepSeek Harness / VS Code / Cursor / Claude Code plugins from the same team. If this one helps, a ⭐ on its repository helps others find it. 同一团队的其他插件，觉得有用欢迎到仓库点个 ⭐。

- **[AI Notes & To-Do for Focus · NoteHandoff](https://github.com/gifts1912/ai-notes-memo-todo-agent-task-manager-notehandoff)** — AI笔记·待办·任务交接 · NoteHandoff
- **[Markdown Mindmap · Inkmap](https://github.com/gifts1912/markdown-mindmap-inkmap)** — Markdown 思维导图 · Inkmap
- **[AI Humanizer & Chinese Rewrite · PlainTone](https://github.com/gifts1912/ai-humanizer-chinese-rewrite-plaintone)** — 去AI味改写与文章润色 · PlainTone
- **[AI Slop UI Linter & WCAG Contrast · DomCraft](https://github.com/gifts1912/frontend-ui-design-linter-domcraft)** — 前端去AI味与UI规范检查 · DomCraft
- **[Git Diff Review & Split Commit · ClaimDiff](https://github.com/gifts1912/ClaimDiff)** — AI代码审查与Git拆分提交 · ClaimDiff
- **[AI Chat History & Session Handoff · WarmPass](https://github.com/gifts1912/ai-chat-history-resume-session-handoff-claude-code-codex-cursor-warmpass)** — AI 对话历史续聊与会话迁移 · WarmPass

<details>
<summary>All 64 plugins · 全部 64 个插件</summary>

- **[i18n Missing Keys & Locale Sync · GlotGrid](https://github.com/gifts1912/GlotGrid)** — 国际化漏翻检查与硬编码扫描 · GlotGrid
- **[Visual Regression & E2E Testing · ProofStage](https://github.com/gifts1912/ProofStage)** — 视觉回归测试与截图对比 · ProofStage
- **[Visual Data Pipeline & DAG Workflow · WireDag](https://github.com/gifts1912/WireDag)** — 可视化工作流与数据管道增量重跑 · WireDag
- **[Token Cost Estimate & Budget Limit · TokenLid](https://github.com/gifts1912/token-cost-budget-limit-tokenlid)** — Token费用预估与预算止损 · TokenLid
- **[Undo Delete & File Snapshot · UndoVault](https://github.com/gifts1912/undo-delete-file-snapshot-undovault)** — AI误删恢复与文件快照回滚 · UndoVault
- **[Secret Scan & SBOM License Check · ShipShield](https://github.com/gifts1912/ShipShield)** — 密钥泄露检查与代码安全扫描 · ShipShield
- **[ER Diagram & SQL Migration Risk · SchemaDock](https://github.com/gifts1912/SchemaDock)** — 数据库ER图与SQL迁移风险检查 · SchemaDock
- **[Citation & Reference Checker · CiteProof](https://github.com/gifts1912/citation-reference-checker-citeproof)** — 参考文献核查与虚假引用检查 · CiteProof
- **[Duplicate Invoice & Expense Report · InvoSift](https://github.com/gifts1912/invoice-duplicate-expense-report-invosift)** — 电子发票查重与报销表 · InvoSift
- **[Thesis Defense PPT & Slides · DefenseDeck](https://github.com/gifts1912/thesis-defense-ppt-defensedeck)** — 论文答辩PPT与开题报告PPT · DefenseDeck
- **[Research Paper & PDF Translator · PaperLucid](https://github.com/gifts1912/pdf-translator-research-paper-translation-bilingual-paperlucid)** — 英文论文翻译与PDF文献翻译 · PaperLucid
- **[Journal Figure & Three-Line Table · PaperPlot](https://github.com/gifts1912/scientific-figure-three-line-table-paperplot)** — 论文作图与三线表 · PaperPlot
- **[Thesis Format & Word Template · ThesisFit](https://github.com/gifts1912/thesis-format-word-template-thesisfit)** — 毕业论文排版与论文格式调整 · ThesisFit
- **[Resume Optimizer & JD Match · CVTailor](https://github.com/gifts1912/resume-optimizer-jd-match-cvtailor)** — 简历优化与JD岗位匹配 · CVTailor
- **[Payslip Generator & Payroll Split · PaySlice](https://github.com/gifts1912/payslip-payroll-split-payslice)** — 工资条拆分与工资表加密 · PaySlice
- **[Exam Paper Maker & Quiz Builder · ExamPress](https://github.com/gifts1912/exam-paper-quiz-builder-exampress)** — 试卷排版与题库组卷 · ExamPress
- **[Official Document Format & Gongwen · RedMast](https://github.com/gifts1912/gongwen-official-document-format-redmast)** — 公文排版与公文格式检查 · RedMast
- **[Tender Compliance & Bid Checker · BidMatch](https://github.com/gifts1912/tender-bid-checker-bidmatch)** — 标书检查与投标文件响应核对 · BidMatch
- **[Grade Analysis & Student Comments · GradeNote](https://github.com/gifts1912/grade-analysis-student-comments-gradenote)** — 成绩分析与学生评语生成 · GradeNote
- **[Shenlun Essay Grading & Feedback · ScoreLens](https://github.com/gifts1912/shenlun-essay-grading-scorelens)** — 申论批改与采分点分析 · ScoreLens
- **[WeChat Markdown & Article Format · WeLayout](https://github.com/gifts1912/wechat-markdown-article-format-welayout)** — 公众号排版与Markdown转公众号 · WeLayout
- **[Content Repurpose & Cross-Post · CrossPost](https://github.com/gifts1912/multi-platform-content-repurpose-crosspost)** — 一稿多发与公众号转小红书 · CrossPost
- **[Banned Words & Ad Compliance · PostGuard](https://github.com/gifts1912/banned-words-ad-compliance-postguard)** — 违禁词检测与广告法极限词 · PostGuard
- **[Writing Style & Content Analytics · PenPrint](https://github.com/gifts1912/writing-style-content-analytics-penprint)** — 写作风格学习与账号复盘 · PenPrint
- **[Sponsored Script & Brief Checker · BriefCheck](https://github.com/gifts1912/sponsored-script-brief-checker-briefcheck)** — 商单脚本检查与Brief核对 · BriefCheck
- **[Video to Notes & Lecture Notes · LectureTrace](https://github.com/gifts1912/video-to-notes-lecture-notes-course-summary-lecturetrace)** — 网课笔记与视频转讲义 · LectureTrace
- **[PDF, Word, Excel & PPT Viewer · DocPeek](https://github.com/gifts1912/pdf-word-excel-ppt-docx-wps-office-document-viewer-preview-docpeek)** — Office文档预览与PDF预览 · DocPeek
- **[Image Viewer & GIF Player · PixPeek](https://github.com/gifts1912/image-photo-viewer-gif-player-psd-raw-pixpeek)** — 图片查看器与动图播放 · PixPeek
- **[Video Player & Audio Player · PlayPeek](https://github.com/gifts1912/video-audio-music-media-player-preview-playpeek)** — 视频播放器与音乐播放器 · PlayPeek
- **[Excel Data Cleaning & Pivot · SheetForge](https://github.com/gifts1912/SheetForge)** — Excel表格数据清洗与数据透视表 · SheetForge
- **[API Contract Drift & OpenAPI Mock · PactPulse](https://github.com/gifts1912/PactPulse)** — 接口调试与前后端联调 · PactPulse
- **[AI Refactor & Regression Guard · KeepFix](https://github.com/gifts1912/code-refactoring-regression-guardrail-git-bug-fix-keepfix)** — AI代码重构防回归与Bug修复保护 · KeepFix
- **[Software Copyright & Source Code · CopyReg](https://github.com/gifts1912/software-copyright-ruanzhu-copyreg)** — 软著申请材料与软著源代码整理 · CopyReg
- **[Figma to Code & Design QA · MockMend](https://github.com/gifts1912/figma-to-code-design-qa-mockmend)** — 设计稿还原度检查与Figma转代码 · MockMend
- **[PDF Binder & Bookmarks · DossierKit](https://github.com/gifts1912/pdf-binder-bookmarks-dossierkit)** — 职称评审材料组卷与PDF合并 · DossierKit
- **[Grant Proposal & Checklist · GrantProof](https://github.com/gifts1912/grant-proposal-review-grantproof)** — 基金申请书检查与形式审查 · GrantProof
- **[Research Flowchart & PPTX · ResearchMap](https://github.com/gifts1912/research-flowchart-pptx-researchmap)** — 科研技术路线图与可编辑PPT · ResearchMap
- **[Manuscript Data & Excel Check · DataProof](https://github.com/gifts1912/manuscript-data-check-dataproof)** — 论文数据核对与表文一致性检查 · DataProof
- **[Grant Budget & Justification · GrantBudget](https://github.com/gifts1912/grant-budget-calculator-grantbudget)** — 科研经费预算与预算说明 · GrantBudget
- **[Grant Number & Funding Check · GrantTrack](https://github.com/gifts1912/grant-number-funding-check-granttrack)** — 基金号核对与科研成果核验 · GrantTrack
- **[Statistics Check & P-value Review · StatProof](https://github.com/gifts1912/p-value-statistics-check-statproof)** — 论文统计复核与p值复算 · StatProof
- **[Scheduled Task Monitor · RunWatch](https://github.com/gifts1912/runwatch)** — 定时任务巡检 · RunWatch
- **[Word Mail Merge · BatchDoc](https://github.com/gifts1912/batchdoc)** — Word 批量套打 · BatchDoc
- **[Disk Space Monitor · DiskRadar](https://github.com/gifts1912/diskradar)** — 磁盘空间监控 · DiskRadar
- **[Assignment Submission Tracker · CollectCheck](https://github.com/gifts1912/collectcheck)** — 作业收交统计 · CollectCheck
- **[Manuscript Revision Review · RevisionCheck](https://github.com/gifts1912/revisioncheck)** — 论文返修核查 · RevisionCheck
- **[MCP Configuration Audit · ToolScope](https://github.com/gifts1912/toolscope)** — MCP 工具配置诊断 · ToolScope
- **[Agent Approval Inbox · ActionInbox](https://github.com/gifts1912/actioninbox)** — 智能体审批收件箱 · ActionInbox
- **[Demo Video Maker & Screen Recorder · DemoRedo](https://github.com/gifts1912/product-demo-video-maker-screen-recorder-demoredo)** — 产品演示视频制作与自动录屏 · DemoRedo
- **[Citation Impact Report · CiteFolio](https://github.com/gifts1912/citation-impact-report-citefolio)** — 论文查引与引用报告 · 引证簿 CiteFolio
- **[Next Prompt & Tab Completion · PromptWake](https://github.com/gifts1912/next-prompt-prediction-tab-completion-promptwake)** — 提示词预测与Tab补全 · PromptWake
- **[Lab Reports & Word Templates · LabReport](https://github.com/gifts1912/labreport)** — 实验报告整理与Word模板回填 · LabReport
- **[Equation Numbers & References · FormulaCheck](https://github.com/gifts1912/formulacheck)** — 公式编号与交叉引用检查 · FormulaCheck
- **[Thesis Consistency & Abstracts · ThesisSync](https://github.com/gifts1912/thesissync)** — 论文一致性检查与中英文摘要核对 · ThesisSync
- **[Mermaid to PPT & SVG · FigureBridge](https://github.com/gifts1912/figurebridge)** — Mermaid转PPT与流程图 · FigureBridge
- **[Project Defense & Code Map · ProjectDefense](https://github.com/gifts1912/projectdefense)** — 毕业设计答辩与源码核对 · ProjectDefense
- **[Reviewer Replies & Revisions · TutorReply](https://github.com/gifts1912/tutorreply)** — 盲审意见回复与论文修改说明 · TutorReply
- **[Research Code Packaging · ReproPack](https://github.com/gifts1912/repropack)** — 数学建模提交与科研代码打包 · ReproPack

</details>
<!-- related-plugins:end -->
