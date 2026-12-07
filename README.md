# Business Flow Impact Docs

一个用于梳理现有业务流程和盘点需求改动点的 Codex skill。每个流程先分行列出触发入口，再给出代码位置、建议改造片段和简短备注。

复制本仓库中的 `SKILL.md`、`agents/` 和 `examples/` 到项目的 `.agents/skills/business-flow-impact-docs/`，然后在 Codex 中提出类似请求：

> 先核对代码，梳理订单取消和退款的现有流程，并给出改造片段。把最终版 Markdown 保存到需求文档同目录。

## 示例

[订单取消与退款流程](examples/order-cancellation.md)展示了总体流程、分行的触发入口，以及按文件和方法组织的改造片段。
