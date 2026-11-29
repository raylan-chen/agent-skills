# 本地目录、开发环境与多根工作区规范

用于规划本机开发根目录、工作区三段式布局、短命名策略、多根 `.code-workspace` 以及 Windows/Git 环境避坑。所有路径示例均为通用模板，落地时按实际盘符与项目替换。

## 1. 本机开发根目录分层

建议在独立数据盘建立统一的开发根目录（如 `<dev-root>/`），将环境、缓存、配置与代码清晰分离，方便备份、换机迁移和排障：

```text
<dev-root>/
├── env/          # 运行时与工具链（jdk/、maven/、node/、python/ 等，支持多版本并存）
├── cache/        # 依赖与构建缓存（maven/、pnpm-store/、npm/、gradle/ 等，避免塞满系统盘）
├── conf/         # 公共配置模板（IDE 代码风格、检查规则、脱敏配置样例）
├── data/         # 本地数据库/中间件持久化数据（不纳入代码仓库）
├── tools/        # 独立绿色工具与 CLI
├── backup/       # 历史迁移与旧环境备份（非日常工作目录）
└── workspace/
    ├── work/     # 公司业务工作区（独立 Git 身份，通过 ~/.gitconfig includeIf 隔离）
    ├── personal/ # 个人项目与通用个人 Skills 仓
    └── lab/      # 临时调研、第三方联调样本与实验代码
```

- 在 `_home/docs/local-env.md` 中只记录**环境路径事实、构建顺序红线与工具链注意事项**；实际编译版本与依赖坐标一律以各仓库 `pom.xml` / `package.json` 为准，不把易变版本号写死在文档中。
- 个人本机绝对路径（如 Maven 可执行路径、`settings.xml`）放在 IDE 全局 User Settings，不留在 `_home/.vscode/settings.json`。

## 2. 工作区三段式布局与短命名原则

### 顶层目录布局

```text
<dev-root>/workspace/<org>/
├── _home/                   # 第 1 位（_h）：Home Repo 控制中心（独立私有 Git 仓）
├── _ref-common/             # 第 2 位（_r）：公司公共组件源码（默认只读，排查底层依赖）
├── _ref-teams/              # 第 3 位（_r）：其他团队项目源码与参考 PRD（严格只读参考）
├── <product>-common/        # 以下全为本组可写业务仓，全小写 kebab-case 平铺
├── <product>-user/
├── <product>-platform-be/
├── <product>-platform-fe/
├── <product>-wo-be/
├── <product>-wo-admin/
└── <product>-wo-customer/
```

- **排序稳定性**：`_home`（`_h`）永远排在 `_ref-*`（`_r`）和字母开头的业务仓之前，无论以后新增什么首字母的业务项目都不会与参考目录穿插。
- **不嵌套子仓**：业务仓作为 `_home` 同级目录各自维护独立 Git 历史，避免 Git submodule 的额外复杂度。

### 业务仓本地短命名原则

当远端仓名不统一、存在拼写错误或全称过长（超过 ~22 字符易在 IDE 侧边栏截断）时，本地目录可统一规范化命名：

1. **统一全小写 kebab-case**：无空格、无中文，对终端、脚本与 Agent 最友好。
2. **业务前缀聚类**：同产品线统一前缀（如 `<product>-`），高频长词适度缩写（如 `work-order` → `wo`）。
3. **角色后缀对称**：
   - 前后端成对时用简洁对称后缀：`-be` / `-fe`（或 `-api` / `-web`）；
   - 多端区分优先按**角色**而非技术形态命名：如 `-be` / `-admin` / `-customer`（优于混用 `-admin` 与 `-h5`）；
   - 仅单端存在的服务无需冗余后缀（如 `<product>-user` 不必写 `<product>-user-backend`）。
4. **单向映射**：本地目录名与远端仓名的对应关系**只登记在 `_home/docs/repos.md`**，严禁把本地短名写进业务仓的 Git 文档或脚本。

## 3. 多根工作区双配置（解决沙箱与检索摩擦）

仅单开 `_home` 时，文件系统沙箱访问 `../<repo>` 容易反复拦截，且 IDE 全局搜索与 LSP 覆盖不到业务仓；直接打开父目录 `workspace/<org>` 又会把几十个 `_ref-*` 仓库的源码与异质 `AGENTS.md` 混入检索和上下文。

推荐在 `_home/` 下维护两份使用相对路径的 `.code-workspace`（均纳入 Git 追踪）：

1. **`<org>.code-workspace`（日常默认）**：
   - `folders` 仅挂载 `_home`（`.`）+ 本组全部可写业务仓（`../<repo>`）；
   - `settings.search.exclude` 排除 `**/node_modules`、`**/target`、`**/dist`、`outputs/**`。
2. **`<org>-with-refs.code-workspace`（排查上游依赖/联调时按需打开）**：
   - 在主配置基础上追加 `../_ref-common` 与 `../_ref-teams`；
   - 仅设只读保护还不够——若不排除后台索引，IDE 仍会对参考目录下的几十个子仓启动文件监听、Git 轮询和 Maven/Java 自动导入编译。建议同时配齐 5 组防误改与防资源占用配置：

```json
{
  "settings": {
    "files.readonlyInclude": {
      "../_ref-common/**": true,
      "../_ref-teams/**": true
    },
    "files.watcherExclude": {
      "**/node_modules/**": true,
      "**/target/**": true,
      "**/dist/**": true,
      "**/_ref-common/**": true,
      "**/_ref-teams/**": true
    },
    "search.exclude": {
      "**/node_modules": true,
      "**/target": true,
      "**/dist": true,
      "outputs/**": true,
      "**/_ref-common/**": true,
      "**/_ref-teams/**": true
    },
    "java.import.exclusions": [
      "**/node_modules/**",
      "**/.metadata/**",
      "**/archetype-resources/**",
      "**/META-INF/maven/**",
      "**/_ref-common/**",
      "**/_ref-teams/**"
    ],
    "git.repositoryScanMaxDepth": 0
  }
}
```

- **原理解释**：活跃业务仓与 `_home` 位于工作区顶层（深度 0），而 `_ref-*` 内各参考仓的 `.git` 位于下一级目录（深度 1）；设 `git.repositoryScanMaxDepth: 0` 刚好只跟踪本组仓库，自动忽略全部参考子仓；全局搜索默认跳过 `_ref-*`，真需检索参考仓时在搜索框手动指定目录即可。
- **IntelliJ IDEA 场景**：不直接打开工作区父目录，按单仓打开目标业务项目；若确需挂入 `_ref-*` 对照源码，将其标为 `Excluded`（或关闭 Maven 自动导入），避免全量建索引。

## 4. Windows 与 Git 协作避坑

- **统一 UTF-8 编码**：PowerShell 读写含中文的 Markdown、JSON 或脚本时显式指定 `-Encoding UTF8`。
- **多身份 Git 配置与沙箱**：当 `~/.gitconfig` 通过 `includeIf` 引入了工作专用配置（如 `~/.gitconfig-work`）时，严格文件系统沙箱内的 `git` 命令可能触发该文件权限拒绝；只读预览 `.gitignore` / 追踪集合时可用临时环境变量隔离全局配置，真实 `git add`/`commit` 需使用包含真实作者信息的正常环境执行。
- **跨仓依赖构建顺序**：修改上游公共库仓后，必须先本地执行安装（如 `mvn install`），再构建或测试下游业务仓；本地开发验证严禁执行推送远端制品库命令（如 `mvn deploy`）。
- **包管理器不混用**：按各前端仓实际 lockfile 区分 `pnpm` / `npm` / `yarn`，并在 `docs/local-env.md` 中标明。
