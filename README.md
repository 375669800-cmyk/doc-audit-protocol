# Doc Audit Protocol（文档审计协议）

一套用于**长文档、执行手册、SOP、科研方案**的多视角并行审计与多轮收敛方法论。
核心解决两个问题：

1. 一个上下文里塞多个审查角度会注意力稀释，缺陷越审越浅。
2. 「每轮换角度找新缺陷」与「连续零缺陷收尾」互相打架，收敛判据永远达不到。

本仓库给出协议文本、可直接复制的 Agent Prompt、无子代理时的手工跑法，以及一个已脱敏的真实案例。

## 仓库结构

```
methodology/
  01-parallel-audit-protocol.md   多子代理并行审计协议（通用版）
  02-manual-review-standard.md    执行手册/落地核验标准（通用版）
  03-agent-agnostic-prompt.md     可直接复制到任意 Agent 的纯 Markdown Prompt
  04-manual-five-seats.md         无 subagent 时手工跑五席的方法
case-study/
  README.md                       脱敏案例：紫贻贝拍摄执行手册
  defect-taxonomy-examples.md     六类缺陷的真实命中示例（脱敏）
LICENSE-methodology.md             方法论文本许可证（CC BY-SA 4.0）
LICENSE-code                       脚本文本许可证（MIT）
```

## 两条许可证边界

| 内容 | 许可证 | 理由 |
|---|---|---|
| `methodology/`、`case-study/`、README 中的方法论文本 | CC BY-SA 4.0 | 方法论是知识成果，允许分享改编，要求署名与相同方式共享 |
| 脚本、Prompt 模板中的可执行代码片段 | MIT | 代码希望被自由复用、嵌入工具链 |

两份许可证全文随仓库附带。引用方法论请标注来源与许可证；改编方法论需以 CC BY-SA 4.0 同协议发布。

## 依赖与环境

**协议本身与工具无关。** 它只要求：能把文档读成带页码/段号的文本、能并行开多个独立审查上下文、能在改稿后回读并跑校验。

仓库提供的 `03-agent-agnostic-prompt.md` 是纯 Markdown，不依赖任何特定 Agent 平台、插件或脚本。把它连同待审文档一起交给任意支持长上下文的 Agent 即可。

若在某 harness 中运行（原实现基于 DSH）：技能文件放在用户级技能目录，靠多子代理工具与 AGENTS.md 注入驱动。clone 本仓库**不会**自动获得这些运行时能力；想复现完整自动化，需自行提供等价的多上下文与文件读写工具。

## 快速开始

1. 读 `methodology/01-parallel-audit-protocol.md`：理解两种模式、五维度、大小循环。
2. 读 `methodology/02-manual-review-standard.md`：理解六类缺陷与每步四件。
3. 把 `methodology/03-agent-agnostic-prompt.md` 的全文贴给 Agent，附上待审文档。
4. 没有子代理能力时，按 `methodology/04-manual-five-seats.md` 手工分五轮审。
5. 看 `case-study/` 了解协议在真实长手册上如何落地。

## 设计约定（写死）

- **先大循环后小循环**：Blocker/Major 全清零才进小循环；两条都清零才整体收尾。
- **零命中门槛**：大档（Blocker/Major）必须为零；Minor 发现当轮必须改并记录，但不单独触发循环。
- **每条缺陷可定位**：必须带原文片段 + 页码或段号，定位不到不报。
- **数字实算**：圈数×角度×堆栈、明细相加、章节标题、全书合计四层必须全等。
- **对抗透镜常开**：每个候选结论追加一次反向追问，防确认偏误与摘樱桃。
