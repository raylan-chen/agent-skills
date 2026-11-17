# 方法结构与可读性约定（可迁移）

> **本文件与具体业务、框架、语言无关**，可整份拷贝到任意项目的 `.trellis/spec/`（或团队工程规范目录）复用。
> 落地时只需改「示例伪代码」的语法风格（若需要），规则正文不必改。

## 目标

让编排型 / 流程型主方法**一眼可读**：先做什么、再做什么、最后做什么；避免细节堆叠、无效抽函数、过深嵌套。

## 四条核心规则

1. **主流程分层**：主方法只表达阶段；阶段用注释标出；实质逻辑可下沉到具名子函数。
2. **注释要有、编号慎用**：保留适度注释（做什么 / 为何）；**不要**默认用 `step 1/2/3`（增删步骤易失效），改用稳定动词短语（如「补齐参数」「拉取一页」「汇总结果」）。
3. **子函数有门槛**：1～2 行、无复用、抽出去也不更清晰 → **不抽**。
4. **缩进尽量 ≤ 3 层**：更深则卫语句早返回 / `continue` / `break`，或抽子函数。

---

## 主流程层次

### 要求

- 编排型入口（同步任务、请求处理、批处理主循环等）应能在约一屏内看清阶段顺序。
- 每个阶段用 **动词短语行内注释** 标出意图（可含策略、边界、失败语义）。

### 示例（伪代码，语法可按语言改写）

```text
function syncWindow(param):
    // 补齐默认参数
    resolved = resolveParam(param)

    // 按游标分页处理，直到结束或不可恢复失败
    state = start(resolved)
    while state.hasMore():
        // 拉取一页；失败则中止本轮（补偿策略另述）
        page = pullPageOrAbort(state)
        if page is null:
            break
        // 本页逐条落库；单条失败跳过，不阻断整轮
        persistPage(state, page)
        // 推进游标；无下一页则结束
        if not advanceCursor(state, page):
            break

    // 汇总计数并返回
    return finish(state)
```

### 避免

- 默认使用 `// step 1` / `// step 2`（编号会过期）。
- 把映射、校验、IO、持久化细节全部堆在主方法且无阶段注释。

### 注释写什么

| 写 | 不写 |
|----|------|
| 阶段意图、策略、边界（事务外 IO、失败跳过等） | 复述下一行调用（`// call foo`） |
| 为何早返回 / 为何某种成功码 | 大段重复已有文档/Javadoc 的内容 |

---

## 子函数粒度

| 情况 | 做法 |
|------|------|
| 有独立意图、会被复用、或抽走后主流程更扁 | **抽**具名函数（名称即阶段） |
| 仅 1～2 行、无复用、名字也说不清额外意图 | **不抽**，留在主流程 + 注释 |
| 只为「假装分层」包一层 `isXxx()` / `failYyy()` | **禁止**；内联 |
| 夹取/换算微逻辑（行数夹取、页码换算偏移） | ≥2 处复用才抽辅助函数；单处使用内联 |

### Wrong

```text
if not isConfigured():
    return failMissing()

function isConfigured():
    return config.baseUrl is not empty
```

### Correct

```text
// 配置门禁：未配置则失败返回，避免空跑
if config.baseUrl is empty:
    log.error("baseUrl missing")
    return Fail("config invalid")
```

---

## 嵌套深度（缩进）

### 要求

- 单个函数内缩进尽量 **不超过 3 层**（从函数体算起）。
- 超过时优先：
  1. **卫语句 / 早返回**（循环内用 `continue` / `break`）
  2. **抽子函数** 移出内层块

### Wrong

```text
if order != null:
    if order.code is not empty:
        if order.items != null:
            // ...
```

### Correct

```text
if order is null:
    return
if order.code is empty:
    return
if order.items is null:
    return
// ...
```

---

## Wrong vs Correct（总览）

| Wrong | Correct |
|-------|---------|
| 主方法无阶段注释、细节堆叠 | 动词短语注释 +（必要时）具名阶段函数 |
| `step 1` / `step 2` 随需求改编号 | `补齐参数` / `拉取一页` 等稳定文案 |
| 为 1 行判断抽 `isXxx()` | 主流程内联 + 一行意图注释 |
| 四层以上 `if` 嵌套 | 早返回 / 抽函数压到 ≤ 3 层 |

---

## Review / 自检清单

- [ ] 不看子函数实现，能否说出主流程阶段顺序？
- [ ] 阶段注释是否为稳定动词短语（非 step 编号）？
- [ ] 是否存在无复用的 1～2 行子函数可内联？
- [ ] 是否存在超过约 3 层缩进、可用卫语句压平的块？
- [ ] **循环内是否逐条打 DB？** 应改为循环外 / 批量 IO（见 `backend/database-guidelines.md`）

---

## 迁移到其他项目

1. 拷贝本文件到目标仓库（建议路径：`.trellis/spec/guides/method-structure.md` 或团队统一的 conventions 目录）。
2. 在该仓库的 spec / 指南索引中加一条链接。
3. 若团队使用非类 C 风格语言，仅替换文中伪代码示例即可；四条核心规则保持不变。
