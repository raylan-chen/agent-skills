---
name: format-code
description: 按仓库可读性约定对 Java 代码做行为不变的结构重排——注解与声明分行（消灭 @TableField("x") private String x; 式同行堆积）、主流程阶段注释、压缩嵌套、内联无意义微函数。Use whenever the user asks to 格式化/整理/排版/清理代码、"format this class/method"、修复注解堆积、让方法符合 method-structure 约定——即使只说"格式化一下"也要触发。不做 spotless 式 token 级格式化。
---

对 Java 代码做**行为不变的结构级排版与可读性重构**。它针对本仓库两类高频问题：

1. **声明堆积**：注解、Javadoc、字段声明挤在一行（反例原型：`KomsaidWdtSnInoutDO`）。
2. **方法结构混乱**：主流程细节堆叠、`step 1/2/3` 编号注释、无意义的 1～2 行子函数、嵌套过深。

这不是 spotless / google-java-format 式的 token 格式化——不调缩进宽度、不排 import 顺序，只做结构级修复。

## 边界（先读，再动手）

- **只做行为不变的改动**：拆行、移动行、加/改注释、卫语句压平（条件取反必须布尔等价）、内联私有微函数（见规则 B3）。
- **不改**：标识符、公共 API 签名、注解参数值、逻辑、异常语义、import 顺序。
- **发现但不动手**，写进最终报告的"未处理"一节：循环内逐条 DB IO（改批量属行为变更）、需要改逻辑才能修的坏味道。这些另行开任务处理。
- 用户指定了文件/类/方法就只改指定范围；邻近问题只列入报告，不顺手改。

## 流程

1. Read 目标代码，判断类型：
   - 纯数据类（DO / DTO / VO）→ 只用规则集 A。
   - 含编排型逻辑（同步任务、请求处理、批处理主循环）→ 先完整读 [references/method-structure.md](references/method-structure.md)（约定的权威全文，与本文冲突时以它为准），再用 A + B。
2. 逐条应用规则。
3. 输出报告：按规则列改动点 + "发现但未处理"清单。

## 规则集 A：声明排版（数据类必用）

每个声明独占一个"块"：Javadoc（若有）最上 → 每个注解独占一行 → 声明独占一行。逻辑分组之间空一行。

### Wrong（真实反例：KomsaidWdtSnInoutDO）

```java
@TableId(value = "id", type = IdType.AUTO) private Long id;
@TableField("warehouse_type") private String warehouseType;
/** 旺店通销售出库单号，连接 KomsaidWdtStockoutDO.orderNo。 */
@TableField("order_no") private String orderNo;
```

### Correct

```java
@TableId(value = "id", type = IdType.AUTO)
private Long id;

/** 旺店通销售出库单号，连接 KomsaidWdtStockoutDO.orderNo。 */
@TableField("order_no")
private String orderNo;
```

要点：

- 多个注解各占一行，类上的 `@Getter` / `@Setter` / `@TableName` 同理。
- Javadoc 永远在注解之上，保持原文不改写。
- 无注解的声明（如 `serialVersionUID`）原样保留，不强行加空行；仅在逻辑分组（主键 / 业务字段 / 审计字段）之间空一行。

## 规则集 B：方法结构（编排型代码必用）

四条核心规则（全文见 references/method-structure.md）：

1. **主流程分层**：主方法只表达阶段；每个阶段一行**动词短语**注释（「补齐参数」「拉取一页」「汇总结果」）；实质逻辑下沉到具名子函数，函数名即阶段名。目标是约一屏内看清阶段顺序。
2. **注释要有、编号慎用**：禁用 `// step 1/2/3`（增删步骤即失效），换成稳定动词短语。注释写阶段意图、策略、边界（事务外 IO、单条失败跳过等），不写复述下一行调用的废话。
3. **子函数有门槛**：1～2 行、无复用、抽出去也不更清晰 → 不抽；已有这类私有微函数（如一行的 `isXxx()` / `failYyy()`）且调用点仅 1～2 处 → **内联回主流程 + 一行意图注释**。内联前确认它是 private 且没有被方法引用、反射或 AOP 切面点名。
4. **嵌套尽量 ≤ 3 层**（从函数体算起）：更深则优先卫语句早返回（循环内用 `continue` / `break`），其次抽子函数。条件取反时逐条核对布尔等价，宁可不动也不改语义。

### Wrong → Correct（嵌套压平，摘自约定文档）

```java
// Wrong：层层下钻
if (order != null) {
    if (order.getCode() != null) {
        if (order.getItems() != null) {
            // ...
        }
    }
}
```

```java
// Correct：卫语句早返回
if (order == null) {
    return;
}
if (order.getCode() == null) {
    return;
}
if (order.getItems() == null) {
    return;
}
// ...
```

## 自检清单（改完对照）

- [ ] 是否还有 `@Anno(...) private Type field;` 式同行堆积？
- [ ] 不看子函数实现，能否说出主流程阶段顺序？
- [ ] 阶段注释是稳定动词短语，无 step 编号残留？
- [ ] 无"1～2 行、无复用"的子函数残留？
- [ ] 缩进是否全部 ≤ 3 层？
- [ ] 报告里是否列出了"发现但未处理"（循环逐条 DB IO 等）？

## 报告格式

改动摘要按规则分组（A 声明排版：N 处；B4 嵌套压平：M 处……），随后列"发现但未处理"。若代码已符合约定，直接说明并停手——不要为了产出改动而制造改动。
