# agent-skills

个人日常探索与实践沉淀的 AI Coding Agent Skills 集合，兼容遵循 `.agents/skills` / `SKILL.md` 规范的 Agent Harness（如 Claude Code、Codex、Antigravity、Cursor 等）。

仓库包含两部分内容：
- **个人实践沉淀 Skills（8 个）**：围绕多仓库工作区管理、需求与原型可行性审查、项目文档与低熵活图谱治理、代码排版整理、已有 Web 界面降噪优化、存量链路无损重构、多视角评审修复闭环、开发自测与提测交接探索沉淀的中文工程技能。
- **精选引入的外部开源 Skills（19 个）**：收录自社区优秀开源 Skill 仓库，按需组合用于规划拆解、领域建模、TDD 实现、双轴代码审查、生产风险体检、克制编码、架构深化与可视化讲解。

---

## 技能总览

### 一、个人实践沉淀 Skills

| Skill | 定位与核心能力 | 参考来源 |
| --- | --- | --- |
| [`home-repo`](home-repo/SKILL.md) | 基于 Home Repo Pattern 全生命周期管理本地多仓库工作区（初始化/重构、日常增量同步、健康巡检与防本机路径泄漏） | [The Home Repo Pattern](https://www.aihero.dev/the-home-repo-pattern)、[mattpocock/skills](https://github.com/mattpocock/skills) |
| [`prototype-feasibility`](prototype-feasibility/SKILL.md) | 审查 AI 或人工原型及文字需求的业务价值、数据可得性与操作闭环，并按需整理功能清单、业务细则与技术方案 | 详见下方[方法论与文章参考](#方法论与文章参考)（3 篇） |
| [`dev-acceptance`](dev-acceptance/SKILL.md) | 设计验收用例、评估测试覆盖，或执行专项开发自测与需求验收并交付带证据的清单 | 详见下方[方法论与文章参考](#方法论与文章参考)（3 篇） |
| [`format-code`](format-code/SKILL.md) | 项目无关的代码排版、可读性整理与方法结构优化（含 Java、JS/TS/React、MyBatis XML、持久化映射专题），严格保持运行行为不变 | 工程实践沉淀（借鉴业界通用的代码整洁、可读性与语言规范智慧，无单一可追溯文献） |
| [`project-docs`](project-docs/SKILL.md) | 初始化和治理代码仓库开发文档，含目录入口规划、存量核对重构，以及面向高复杂核心链路的「主干图 + 源码/存储着陆表 + 高危规则局部放大」低熵活图谱指南（[`living-diagrams.md`](project-docs/references/living-diagrams.md)） | 工程实践沉淀，低熵活图谱与纯文本图上协作约定借鉴自 [`liupengfeiCk/arch-model`](https://github.com/liupengfeiCk/arch-model) |
| [`safe-refactor`](safe-refactor/SKILL.md) | 项目无关的存量函数、调用链与子系统诊断及语义无损重构（四维扫描与骨架归并、归零推演与复杂度四分账本、ROI 克制、现状实证、混合型 TDD、分批演进、真实边界回归与双向棘轮守卫） | 工程实践沉淀，借鉴 Michael Feathers、Martin Fowler、Fred Brooks / David Parnas / John Ousterhout 经典方法与 [`liupengfeiCk/arch-model`](https://github.com/liupengfeiCk/arch-model) |
| [`review-and-fix`](review-and-fix/SKILL.md) | 轻量多视角评审与自动修复闭环：按改动风险与大 Diff 规模路由多视角审查（优先复用 `code-review` / `ponytail-review`，亦可独立运行），执行源码本体真收敛核验、未上线分支零历史兼容检查、高危核心规则分级精审提示、落地修复、补齐保护测试与二次回归 | 编排复用 [`code-review`](code-review/SKILL.md)（`mattpocock/skills`）与 [`ponytail-review`](ponytail-review/SKILL.md)（`DietrichGebert/ponytail`），真收敛核验借鉴自 [`liupengfeiCk/arch-model`](https://github.com/liupengfeiCk/arch-model) |
| [`frontend-ui-refinement`](frontend-ui-refinement/SKILL.md) | 优化已有 Web 界面的视觉与交互（含信息过载原型选型前置、强调色预算、高频直显/低频收拢/空项压扁、去编码化与业务术语统一，以及分步表单/宽表列宽/卡片留白/下拉浮层/日期控件等复验场景 [`review-scenarios.md`](frontend-ui-refinement/references/review-scenarios.md)） | 工程实践沉淀；可访问性指引参考 [WAI-ARIA 单选下拉示例](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/examples/combobox-select-only/) 与 [WCAG 非文本对比度](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html) |

### 二、引入的外部开源 Skills

#### 1. 来自 [`mattpocock/skills`](https://github.com/mattpocock/skills)（14 个）

> 作者：Matt Pocock（[AI Hero](https://www.aihero.dev/)）  
> 仓库地址：<https://github.com/mattpocock/skills>

| 阶段 / 分类 | Skill | 定位与核心能力 | 调用方式 |
| --- | --- | --- | --- |
| 探索与规划 | [`wayfinder`](wayfinder/SKILL.md) | 将跨越多个会话的大型模糊需求规划为 Issue Tracker 上的决策地图（Map + Decision Tickets），逐步消除迷雾 | 显式调用 (`/wayfinder`) |
| 探索与规划 | [`grilling`](grilling/SKILL.md) | 沿着决策树逐题深度追问，每次只问一个问题并附推荐答案，直到达成共识 | 自动触发 / 显式调用 |
| 探索与规划 | [`grill-me`](grill-me/SKILL.md) | 启动 `/grilling` 深度访谈以打磨计划或设计 | 显式调用 (`/grill-me`) |
| 探索与规划 | [`grill-with-docs`](grill-with-docs/SKILL.md) | 联合调用 `grilling` 与 `domain-modeling`，在深度访谈的同时实时沉淀术语表与 ADR | 显式调用 (`/grill-with-docs`) |
| 领域与研究 | [`domain-modeling`](domain-modeling/SKILL.md) | 构建并持续打磨项目领域模型、通用语言术语表（`CONTEXT.md`）与架构决策记录（ADR） | 自动触发 / 显式调用 |
| 领域与研究 | [`research`](research/SKILL.md) | 启动后台子 Agent 面向一手权威来源（官方文档、源码、规范）调研并输出带引用的 Markdown 笔记 | 自动触发 / 显式调用 |
| 规格与拆解 | [`to-spec`](to-spec/SKILL.md) | 将当前会话上下文与代码库理解直接整理为结构化 Spec / PRD 并发布到 Issue Tracker | 显式调用 (`/to-spec`) |
| 规格与拆解 | [`to-tickets`](to-tickets/SKILL.md) | 将计划或 Spec 拆分为带阻塞依赖边（blocking edges）的垂直切片（tracer-bullet）任务工单 | 显式调用 (`/to-tickets`) |
| 实现与测试 | [`implement`](implement/SKILL.md) | 基于 Spec 或工单开展实现，在约定接缝处使用 `/tdd`，完成后调用 `/code-review` 并提交 | 显式调用 (`/implement`) |
| 实现与测试 | [`implement-spec`](implement-spec/SKILL.md) | 按任务依赖图并发调度多个工作树（worktree）子 Agent 落地整份 Spec，合并至集成分支并完成审查 | 显式调用 (`/implement-spec`) |
| 实现与测试 | [`tdd`](tdd/SKILL.md) | 测试驱动开发（Red → Green 循环），强调在预先约定的公共接缝（seam）处按垂直切片测试外部行为 | 自动触发 / 显式调用 |
| 审查与架构 | [`code-review`](code-review/SKILL.md) | 并发启动两个子 Agent，分别沿 **Standards**（仓库规范 + Fowler 代码坏味道基线）与 **Spec**（需求符合度）双轴审查变更 | 自动触发 / 显式调用 |
| 审查与架构 | [`codebase-design`](codebase-design/SKILL.md) | 深度模块（Deep Module）设计的统一术语表与原则（含 `DEEPENING.md` 与 `DESIGN-IT-TWICE.md`） | 自动触发 / 显式调用 |
| 审查与架构 | [`improve-codebase-architecture`](improve-codebase-architecture/SKILL.md) | 扫描代码库识别浅模块与深化机会，生成可视化 HTML 架构报告，并就选定候选项进入追问打磨 | 显式调用 (`/improve-codebase-architecture`) |

> **说明**：`wayfinder`、`to-spec`、`to-tickets`、`implement-spec`、`code-review` 等流程技能依赖工作区内的 Issue Tracker 配置（如 `docs/agents/issue-tracker.md`）。如需在本地完整使用其工单/追踪器集成，可参考上游仓库的 `setup-matt-pocock-skills` 或配合本仓库的 [`home-repo`](home-repo/SKILL.md) 适配器约定进行配置。

#### 2. 来自 [`humanlayer/skills`](https://github.com/humanlayer/skills)（1 个）

> 作者：HumanLayer  
> 仓库地址：<https://github.com/humanlayer/skills>

| Skill | 定位与核心能力 | 调用方式 |
| --- | --- | --- |
| [`show-me`](show-me/SKILL.md) | 用简洁图示替代大段文字解释当前主题：按场景选择伪代码、调用树、组件树、文件树、Mermaid 图、结构化 Diff 或独立 HTML 视图 | 显式调用 (`/show-me`) |

#### 3. 来自 [`unclebob/ub-mode`](https://github.com/unclebob/ub-mode)（1 个）

> 作者：Robert C. Martin（Uncle Bob）  
> 仓库地址：<https://github.com/unclebob/ub-mode>

| Skill | 定位与核心能力 | 配套质量门禁工具 |
| --- | --- | --- |
| [`ub-mode`](ub-mode/SKILL.md) | 以 **First Make it Work → Then Make it Right → Follow Practice** 为纲的精简工程原则集（含 Laziness Protocol、TDD、第一性原理重设计、根因修复、上下文守护与小步提交） | [`unclebob/crapper`](https://github.com/unclebob/crapper)（CRAP < 10）、[`unclebob/dryer`](https://github.com/unclebob/dryer)（重复度检测）、[`unclebob/mutator`](https://github.com/unclebob/mutator)（变异测试） |

#### 4. 来自 [`DietrichGebert/ponytail`](https://github.com/DietrichGebert/ponytail)（3 个）

> 作者：Dietrich Gebert  
> 仓库地址：<https://github.com/DietrichGebert/ponytail>（MIT）

| Skill | 定位与核心能力 | 调用方式 |
| --- | --- | --- |
| [`ponytail`](ponytail/SKILL.md) | “懒惰高级开发”编码模式（支持 `lite` / `full` / `ultra`）：优先复用现有代码与标准库、拒绝过度设计，同时保留边界校验、安全、错误处理与非平凡逻辑的小测试 | 自动触发 / 显式调用 |
| [`ponytail-review`](ponytail-review/SKILL.md) | 生产值班视角的变更质量审查（只读）：不只看 diff，强制追查调用方与数据流，按 Bug、安全/数据丢失、并发负载、缺测试、性能与精简 6 维输出四段式编号报告 | 自动触发 / 显式调用 |
| [`ponytail-audit`](ponytail-audit/SKILL.md) | 面向整仓或指定模块的健康度审计（只读）：梳理入口、核心链路与假设负载，输出按严重度排序的问题与可删冗余估算 | 自动触发 / 显式调用 |

---

## 常见组合工作流（按需选用）

各 Skill 均支持单点调用，不强制绑定整条流水线；常见组合方式如下：

1. **多仓日常开发交付链路（中文实践）**：
   `home-repo`（工作区与跨仓骨架） → `prototype-feasibility`（原型可行性审查 / 需求设计整理） → 业务编码 → `format-code`（可读性与排版整理） → `dev-acceptance`（按需设计验收用例、补齐覆盖或交付验收清单）
2. **Spec 驱动工程链路（Matt Pocock 工作流）**：
   `wayfinder` / `grill-me` / `grill-with-docs`（澄清与建模） → `to-spec`（产出规格） → `to-tickets`（垂直切片拆单） → `implement` / `implement-spec` + `tdd`（实现与测试） → `code-review`（双轴审查）
3. **架构治理与代码理解**：
   `improve-codebase-architecture` + `codebase-design` + `domain-modeling`（架构深化）；`ponytail-audit`（全仓/模块生产风险与冗余体检）；`ponytail-review`（变更调用链影响与线上风险审查，与 `code-review` 互补）；`show-me`（快速可视化梳理结构与调用链）；`ponytail` / `ub-mode`（克制编码与严格工程纪律约束）
4. **存量重构、评审修复与活文档沉淀闭环**：
   `safe-refactor`（四维诊断、骨架归并、归零拆账、混合型 TDD / 分批演进与棘轮守卫） → `review-and-fix`（里程碑深度风险复核 / 收官评审 + 源码真收敛核验、高危规则精审提示与二次回归） → `project-docs`（按需为高复杂核心链路沉淀两级缩放低熵活图谱与着陆表）

---

## 使用方式

1. **按需复制到 Agent Skills 目录**：将所需的单个或多个 Skill 目录（如 `home-repo/`、`dev-acceptance/`、`grill-me/`）复制到项目或全局的 `.agents/skills/`（或所使用工具对应的 skills 目录，如 `.claude/skills/`）。
2. **自动发现与显式调用**：
   - 未声明 `disable-model-invocation: true` 的 Skill 可由 Agent 根据任务上下文自动触发，也可直接点名使用；
   - 声明了 `disable-model-invocation: true` 的 Skill（如 `/grill-me`、`/to-spec`、`/to-tickets`、`/implement`、`/implement-spec`、`/improve-codebase-architecture`、`/wayfinder`、`/show-me` 等）需由用户显式调用触发。
3. **追踪外部 Skill 上游更新**：如需获取外部 Skill 的官方最新版本，可直接从对应原仓库安装或同步（例如 `npx skills add <owner>/<repo> --skill <name>`）。

---

## 外部来源、参考链接与致谢

### 外部开源 Skill 仓库

| 来源项目 | 作者 / 维护者 | 仓库链接 | 本仓库收录 / 关联的 Skill |
| --- | --- | --- | --- |
| **mattpocock/skills** | Matt Pocock (AI Hero) | <https://github.com/mattpocock/skills> | `code-review`、`codebase-design`、`domain-modeling`、`grill-me`、`grill-with-docs`、`grilling`、`implement`、`implement-spec`、`improve-codebase-architecture`、`research`、`tdd`、`to-spec`、`to-tickets`、`wayfinder`（共 14 个）；`home-repo` 亦参考其套件适配方式 |
| **humanlayer/skills** | HumanLayer | <https://github.com/humanlayer/skills> | `show-me`（1 个） |
| **unclebob/ub-mode** | Robert C. Martin (Uncle Bob) | <https://github.com/unclebob/ub-mode> | `ub-mode`（1 个）；配套工具：[`crapper`](https://github.com/unclebob/crapper)、[`dryer`](https://github.com/unclebob/dryer)、[`mutator`](https://github.com/unclebob/mutator) |
| **DietrichGebert/ponytail** | Dietrich Gebert | <https://github.com/DietrichGebert/ponytail> | `ponytail`、`ponytail-review`、`ponytail-audit`（共 3 个） |

### 外部 Agent Harness 收录

以下项目以完整 CLI / 工作区框架形态运行（需在目标仓库初始化目录与脚本，不适合作为独立 Skill 目录直接拷贝），仅在此作索引记录：

| 项目 | 作者 / 维护者 | 仓库与文档 | 定位与简要说明 |
| --- | --- | --- | --- |
| **mindfold-ai/Trellis** | Mindfold LLC (`mindfold-ai`) | [GitHub](https://github.com/mindfold-ai/Trellis) · [中文文档](https://docs.trytrellis.app/zh) | 开源多平台 AI 编码工程化框架（Agent Harness，AGPL-3.0）。通过 CLI（`npm install -g @mindfoldhq/trellis@latest`、`trellis init`）在仓库内沉淀 `.trellis/` 规范、任务上下文与跨会话记忆，以 Plan → Implement → Verify → Finish 闭环驱动 Coding Agent。 |

### 方法论与文章参考

个人实践沉淀的 Skills 在方法设计上吸收了以下公开文章的经验，并结合日常开发探索做了本地化裁剪：

| 参考文章 / 资料 | 链接 | 关联 Skill | 主要借鉴内容 |
| --- | --- | --- | --- |
| **The Home Repo Pattern** — Matt Pocock (AI Hero) | <https://www.aihero.dev/the-home-repo-pattern> | `home-repo` | 中央控制仓 + 平铺同级业务仓的多仓库 AI 协作骨架与演进模式 |
| **AI 10分钟写完代码，你2小时还在验？用验收Agent补上最后一公里** | <https://mp.weixin.qq.com/s/k2LwwM4-u0OnPKvQqwlAWw> | `dev-acceptance`、`prototype-feasibility` | 先明确预期与变更接口分析、用例预期校正、多层证据留痕、受限项标注与分阶段交接报告 |
| **How the Claude Code team thinks about verification** | <https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/> | `dev-acceptance`、`prototype-feasibility` | 以可验证的真实运行结果判断完成、性质/差分验证与检查本身的可信度 |
| **3 个月用Harness重构90万行旧项目：实战经验与踩坑总结** | <https://mp.weixin.qq.com/s/WK8AoYuk23T9yRJ0GPj4qQ> | `dev-acceptance`、`prototype-feasibility` | 验收标准前置、设计前复用检查、覆盖率不等于测试质量、增量变异与耗时控制、人工聚焦关键分歧 |
| **arch-model（架构驱动开发 ADD）** — `liupengfeiCk` | <https://github.com/liupengfeiCk/arch-model> | `safe-refactor`、`review-and-fix`、`project-docs` | 归零推演与复杂度四分账本、骨架指纹归并、阶段 2 源码本体真收敛核验（拦透传空壳与契约外影子状态）、低熵活图谱双反污染原则与 `%% @review` / `%% @reply` 纯文本图上协作协议（结合通用仓库与业务后端实践做了无看板/着陆表本地化裁剪） |

> 注：[`format-code`](format-code/SKILL.md)、[`project-docs`](project-docs/SKILL.md)、[`safe-refactor`](safe-refactor/SKILL.md) 与 [`review-and-fix`](review-and-fix/SKILL.md) 同样吸收了社区前人在代码整洁、文档治理、存量重构、评审修复与测试守卫等实践中的通用工程智慧，除上表及下方列出的参考项目与经典著作外无单一可一一对应的参考文献，在此一并致谢。

此外，仓库内部分工程 Skills 在内部还引用了以下经典软件工程著作与模式概念：
- **Fred Brooks** — *The Mythical Man-Month* / *No Silver Bullet*（本质复杂度 vs 偶发复杂度，见 [`safe-refactor`](safe-refactor/SKILL.md)）
- **David Parnas** — *On the Criteria To Be Used in Decomposing Systems into Modules*（按变化轴进行信息隐藏，见 [`safe-refactor`](safe-refactor/SKILL.md)）
- **Martin Fowler** — *Refactoring*（第 3 章代码坏味道基线，见 [`code-review`](code-review/SKILL.md)）及 Strangler Fig 渐进演进模式（见 [`safe-refactor`](safe-refactor/SKILL.md)）
- **John Ousterhout** — *A Philosophy of Software Design*（深度模块、Design It Twice，见 [`codebase-design`](codebase-design/SKILL.md)、[`DESIGN-IT-TWICE.md`](codebase-design/DESIGN-IT-TWICE.md) 与 [`safe-refactor`](safe-refactor/SKILL.md)）
- **Michael Feathers** — *Working Effectively with Legacy Code*（Seam 接缝与特征测试概念，见 [`codebase-design`](codebase-design/SKILL.md)、[`tdd`](tdd/SKILL.md) 与 [`safe-refactor`](safe-refactor/SKILL.md)）

---

### 版权与说明

本仓库中引入的所有外部开源 Skill，其著作权与许可协议均归原作者及对应上游仓库所有。本仓库仅作个人日常复用、工作区集成与学习归档；如需查阅上游许可、提交 Issue 或获取最新更新，请访问上述原始仓库链接。
