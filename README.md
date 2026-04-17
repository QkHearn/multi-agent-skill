# 文档生成智能体系统

多智能体协作的文档生成框架。

## 智能体列表

| 智能体 | 职责 | 输入 | 输出 |
|--------|------|------|------|
| code-analyzer | 分析代码逻辑，缓存理解 | 代码文件 | 结构化代码摘要 |
| api-parser | 解析接口文档 | 接口文档 | 结构化接口信息 |
| format-reference | 提取格式规范 | 已有文档 | 格式规则 |
| doc-generator | 整合信息生成文档 | 依赖上述三者 | 最终文档 |
| auditor | 置信度评分，低置信度提示 | 生成的文档 | 评分 + 选项 |

## 依赖关系

```
code-analyzer ─┐
api-parser ────┼─→ doc-generator → auditor
format-ref ────┘
```

## 使用方式

1. 按依赖顺序调用智能体
2. code-analyzer 结果会缓存到 `cache/` 目录
3. auditor 低置信度时会标记 `[?]` 并提供选项