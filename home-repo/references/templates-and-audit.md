# Home Repo 骨架模板与审查清单

在搭建新 Home Repo 或对存量工作区做架构评审时，按需选用对应模板与检查项。

## 1. `_home` 标准目录结构

```text
_home/
├── AGENTS.md                        # 总控入口：目录表、读写边界、活跃仓速查、构建红线、通用约定
├── .gitignore                       # 在首次 commit 前收口临时文件、大体积二进制与敏感配置
├── skills-lock.json                 # 可选：外部共享 Skills 的版本锁定清单
├── <org>.code-workspace             # 日常多根工作区（仅本组仓）
├── <org>-with-refs.code-workspace   # 扩展多根工作区（含只读 _ref-*）
├── .agents/
│   └── skills/                      # 跨仓共享 Skills（遵守 .agents 规范，由 harness 自动发现）
├── docs/
│   ├── README.md                    # 文档目录索引与维护原则
│   ├── architecture.md              # 跨仓全景拓扑、端口/存储、账户域与跨仓术语边界
│   ├── repos.md                     # 全量本地目录 ↔ 远端 Git 地址映射与操作边界
│   ├── local-env.md                 # 本机工具链、缓存目录、构建与编码事实
│   ├── frontend-guidelines.md       # 可选：跨仓前端/专项共通工程基线（不与仓内 linter 冲突）
│   ├── agents/                      # 可选：外部工程 Skills 适配器（issue-tracker.md / domain.md）
│   └── <exception-repo>/            # 可选：显式例外托管的单仓文档（仅用于不污染老仓历史场景）
├── requirements/                    # 跨仓需求与第三方接口资料（仅追踪轻量文本，大附件进 .gitignore）
├── tooling/                         # 跨仓只读巡检脚本与辅助工具（如 check-workspace.ps1）
├── outputs/                         # 一次性分析产出与导出表格（.gitignore 忽略）
└── tmp/                             # 本地临时草稿（.gitignore 忽略）
```

> 原则：不预建空壳目录（如尚未有跨仓方案前不建空 `plans/`）；若不使用 Claude Code，无需创建 `CLAUDE.md` 或 `.claude/`。

## 2. `.gitignore` 基线模板

```gitignore
# 临时文件与本地草稿
tmp/
.scratch/
*.tmp
*.bak
*.log

# 一次性分析产出与表格导出
outputs/

# requirements/ 下的大体积二进制与交互原型附件（仅追踪 .md / .json / .sql 等轻量文本）
requirements/**/*.png
requirements/**/*.jpg
requirements/**/*.jpeg
requirements/**/*.gif
requirements/**/*.webp
requirements/**/*.pdf
requirements/**/*.html
requirements/**/*.xlsx
requirements/**/*.xls
requirements/**/*.docx
requirements/**/*.doc
requirements/**/*.pptx
requirements/**/*.zip

# 本地克隆的临时仓库或 worktree
repos/
worktrees/

# 敏感配置与密钥
.env
.env.*
!.env.example
*.pem
*.key
*.crt
*.ovpn
secrets/

# IDE 与编辑器配置
.idea/
.vscode/
*.iml
.DS_Store
Thumbs.db

# 缓存与依赖
node_modules/
.cache/
__pycache__/
```

## 3. `AGENTS.md` 编写与裁剪要点

控制在精炼篇幅（通常 60～90 行），包含以下核心区块：

1. **目录结构表**：只列真实存在的目录/关键文件及其追踪策略（Git 追踪 / 文本追踪附件忽略 / `.gitignore` 忽略）。
2. **协作路由原则**：
   - 读写边界（本组可写 / `_ref-common` 默认只读 / `_ref-teams` 严格只读）；
   - 项目约束优先（进仓先读目标仓 `AGENTS.md`）；
   - 单一事实来源（写明任何显式例外托管的仓）；
   - 禁止把本机目录组织泄漏到业务仓；
   - 不嵌套业务代码；
   - 渐进式披露指针（指向 `docs/architecture.md`、`docs/repos.md`）。
3. **活跃仓库速查表**：仅列本组可读写仓（相对路径、技术栈、一句话职责、协作入口链接）；参考仓清单折叠进 `docs/repos.md`。
4. **跨仓依赖与构建红线**：上游构建顺序、禁止远端发布、依赖排查顺序、工具链文档链接。
5. **通用协作约定**：中文沟通与注释原则、代码可读性、跨仓契约同步、**业务仓文档债顺手清理**（结合只读巡检脚本，不为此专门批量切分支）、UTF-8 编码、以运行事实为准。
6. **可选 `## Agent skills` 指针**：仅在启用外部工程 Skills 适配器时追加 2~4 行指针指向 `docs/agents/`。

**反模式禁区**：
- 不在 `AGENTS.md` 写“共 N 个仓库 / M 个 Skills”等硬编码计数；
- 不重复手写 `.agents/skills/` 技能总表；
- 不在 `docs/architecture.md` 写死易变的 MQ Topic、事件枚举或阶段性过渡方案，只写高层职责、联动关系与权威出处链接。

## 4. 外部工程 Skills 适配守则（`docs/agents/`）

若引入 Matt Pocock 等外部工程套件并生成 `docs/agents/` 适配器：

- **`docs/agents/issue-tracker.md`**：
  - 开头显式声明**非强制全流程**（可按需单点选用 `code-review`、`grilling`、`tdd` 等，不强绑全流水线）；
  - 明确本地 Spec 查找顺序：用户指定路径 → 目标业务仓 `docs/` 与 `changelog` → `_home/requirements/` → `_home/.scratch/<feature-slug>/`；
  - 明确规定 `.scratch/` **只允许建在 `_home/.scratch/`**，禁止在同级业务仓内创建。
- **`docs/agents/domain.md`**：
  - 跨仓术语看 `_home/docs/architecture.md`，单仓术语看目标仓既有 `CONTEXT.md` / `AGENTS.md` / `docs/rules/`；
  - 不另建重复的 `GLOSSARY.md`，不重命名业务仓既有 `CONTEXT.md`；跨仓 ADR 仅在确有不可逆架构权衡时懒创建于 `_home/docs/adr/`。

## 5. 只读巡检脚本（`tooling/check-workspace.*`）建议检查项

1. **本组仓库存在性**：核对所有活跃业务仓目录是否存在，以及是否配备 `AGENTS.md`。
2. **业务仓本机路径泄漏**：扫描业务仓 `AGENTS.md`、`README.md` 与 `docs/rules/project/` 是否残留旧目录名或本机路径（如 `../_ref-*`、`_home/`、本机盘符绝对路径、历史重组前的旧父目录名）。
3. **跨仓团队规范基线一致性**：比对多个同技术栈业务仓共享只读规范目录（如 `docs/rules/team/`）的文件集与 SHA256 哈希，识别缺失文件与内容分叉。

## 6. 日常增量更新同步矩阵

执行 `_home` 增量维护时，按变更类型核对联动文件与必跑校验，避免“只改一处、其余漂移”：

| 变更类型 | 必须同步检查/更新的文件 | 变更后必跑校验 |
| --- | --- | --- |
| **新增 / 下线 / 重命名活跃业务仓** | `AGENTS.md`（路由表 + 构建顺序）、`docs/repos.md`、`docs/architecture.md`、`docs/local-env.md`、`docs/agents/domain.md`、`*.code-workspace`、`tooling/check-workspace.*` | 全仓旧名扫描（0 残留）+ Markdown 断链 + Workspace JSON 校验 + `check-workspace` |
| **新增 / 移除只读参考仓（`_ref-*`）** | `docs/repos.md`（远程地址与分类）；若涉及包管理器差异补 `docs/local-env.md` | Markdown 断链校验 |
| **更新跨仓架构联动或术语边界** | `docs/architecture.md`；核对是否写了易变底层实现细节 | Markdown 断链校验 |
| **新增 / 更新跨仓专项基线文档**（如前端/安全/构建基线） | 新文档本身 + `docs/README.md` 登记 + `AGENTS.md` 1 行入口指针 | 先核对各业务仓真实配置（防冲突）+ Markdown 断链校验 |
| **重拉 / 增删共享 Skills** | `.agents/skills/` + `skills-lock.json` + 按需核对 `docs/agents/*` 适配器（不在 `AGENTS.md` 抄技能表） | 扫描 Skills 断链依赖与跨平台命令兼容性 |
| **调整 `.gitignore` 或新增 `requirements/` 资料** | `.gitignore` + `requirements/README.md`（若有新专题目录） | `git ls-files --others --exclude-standard` 预览追踪集合体积与扩展名（0 二进制/临时目录泄漏） |
| **调整 IDE 排除项或工作区设置** | `<org>.code-workspace` / `<org>-with-refs.code-workspace` | JSON 语法校验 + 挂载目录存在性校验 |

## 7. 上帝视角评审与 Commit 前验收清单

对存量或新建 Home Repo 执行评审/交付验收时，逐项核查并如实报告结果：

- [ ] **Git 纯度**：待提交文件全为轻量文本/必要矢量图；`outputs/`、`.scratch/`、`.vscode/`、`tmp/` 与大体积二进制/原型附件均已被 `.gitignore` 正确排除。
- [ ] **敏感信息**：扫描 AK/SK、私钥、Token、密码、内网凭据，确认为 0 命中。
- [ ] **无断链与无旧路径**：全量核心文档的相对路径链接、标题锚点 0 断链；0 旧目录名或已删文件残留引用。
- [ ] **工作区可用**：`.code-workspace` JSON 语法有效，所有挂载目录存在，`_ref-*` 配有只读保护。
- [ ] **Skills 可用**：检查已安装 Skills 无断链依赖（缺失前置配置或脚本）、无平台不兼容命令（如 Windows 下硬编码 macOS `open`）、无无用薄壳重复；`skills-lock.json` 与磁盘状态一致。
- [ ] **巡检通过**：只读巡检脚本可正常执行，并区分“本次已修复”与“留待后续进业务仓顺手清理”的存量债。
