---
name: multi-agent
description: 多智能体协作系统，支持开发模式和文档模式，测试驱动开发，置信度评估与智能体自适应优化，自动创建智能体目录结构
license: MIT
compatibility: opencode
metadata:
  modes: "dev,doc"
  tdd: "true"
  agents_dir: ".multi-agent"
  agents: "requirement-analyzer,interface-designer,test-engineer,coder,auditor,doc-writer"
  version: "3.0"
---

# 多智能体协作 Skill

基于多智能体协作的代码开发和文档生成系统。**首次调用时自动创建智能体目录结构**。

## 初始化检查

**启动时自动检查并创建智能体结构：**

```bash
# 检查 .multi-agent 目录是否存在
if [ ! -d ".multi-agent" ]; then
  # 创建所有智能体目录和文件
  mkdir -p .multi-agent/{requirement-analyzer,interface-designer,test-engineer,coder,code-analyzer,api-parser,format-reference,doc-writer,auditor}/cache
  
  # 创建 prompt.md 和 output-schema.json
  for agent in requirement-analyzer interface-designer test-engineer coder code-analyzer api-parser format-reference doc-writer auditor; do
    # 创建 prompt.md（包含智能体指令）
    # 创建 output-schema.json（输出格式定义）
    touch .multi-agent/$agent/cache/.gitkeep
  done
fi
```

**必须确保每个智能体可被加载：**
- `.multi-agent/{agent}/prompt.md` 必须存在
- `.multi-agent/{agent}/cache/` 目录必须存在
- `.multi-agent/{agent}/output-schema.json` 可选但建议有

**加载验证：**
使用 glob 工具检查：
```
glob pattern: ".multi-agent/*/prompt.md"
```

如果缺失，立即创建后再继续任务。

## 模式选择

启动时必须明确模式：
- **开发模式**: `multi-agent dev [功能描述]`
- **文档模式**: `multi-agent doc [文档主题]`

---

## 开发模式（测试驱动开发 TDD）

**流程: 需求 → 接口 → 测试（先写） → 编码（后写） → 审计**

> **重要**: 测试用例必须在编码前完成，遵循 TDD 原则

### 步骤1: requirement-analyzer（需求理解）【强制】

**不可跳过，充分理解用户意图**

使用 Task 工具询问用户：

```
问题清单：
1. 功能核心目标是什么？
2. 输入输出边界？
3. 与现有系统如何交互？
4. 性能/安全约束？
5. 用户场景有哪些？
6. 不确定的地方？
```

**有待确认问题必须先问用户**，使用 question 工具向用户确认，确认后再继续。

输出缓存到 `.multi-agent/requirement-analyzer/cache/{name}-requirement.json`

### 步骤2: interface-designer（接口设计）

使用 Task 工具设计接口，输出到 `.multi-agent/interface-designer/cache/{name}-interface.json`

### 步骤3: test-engineer（先写测试）【强制】

**编码前必须完成测试用例**

使用 Task 工具编写测试：
- 每个接口至少 3 个测试用例（正常、异常、边界）
- 测试覆盖率目标 ≥80%
- 输出到 `tests/{name}_test.ets`

**测试未写完禁止进入编码阶段**

### 步骤4: coder（后写编码）

使用 Task 工具实现代码：
- 根据测试用例编写实现
- 实现完成后运行测试验证
- 测试未通过返回步骤4修改

### 步骤5: auditor（审计与自适应优化）【强制】

**质量把关 + 智能体优化**

使用 Task 工具审计并评估：

```json
{
  "评估维度": {
    "需求覆盖": "是否完整实现需求",
    "测试通过率": "测试执行结果",
    "代码质量": "lint/typecheck",
    "智能体表现": "各智能体输出质量评分"
  },
  "智能体评分": {
    "requirement-analyzer": { "score": 0-100, "issues": [] },
    "interface-designer": { "score": 0-100, "issues": [] },
    "test-engineer": { "score": 0-100, "issues": [] },
    "coder": { "score": 0-100, "issues": [] }
  },
  "优化建议": [
    {
      "agent": "智能体名",
      "action": "add|modify|remove",
      "reason": "优化原因",
      "content": "修改内容"
    }
  ]
}
```

**处理规则:**

| 条件 | 动作 |
|------|------|
| 整体置信度 < 80 | 使用 question 工具向用户确认处理方式 |
| 某智能体评分 < 70 | 修改该智能体 prompt.md，记录到 cache |
| 测试未通过 | 返回 coder 修改 |
| 需求覆盖不足 | 返回 requirement-analyzer 补充 |

**智能体自适应优化:**
- 审计结果缓存到 `.multi-agent/auditor/cache/{name}-audit.json`
- 若智能体表现差，自动修改其 `prompt.md`
- 修改记录写入 `.multi-agent/auditor/cache/{name}-agent-updates.json`

---

## 文档模式

**流程: 需求 → 代码分析 → 接口解析 → 生成 → 审计**

### 步骤1: requirement-analyzer（需求理解）【强制】

使用 Task 工具询问用户：
- 文档主题？
- 目标读者？
- 文档类型？
- 输入来源？

**不确定的内容使用 question 工具确认**

### 步骤2-4: 代码分析、接口解析、格式提取

并行执行，结果缓存到各自 `.multi-agent/*/cache/` 目录。

### 步骤5: doc-writer（文档生成）

整合生成文档，添加置信度标记。

### 步骤6: auditor（审计与自适应优化）【强制】

评估各章节置信度，评估智能体表现：

| 置信度 | 处理 |
|--------|------|
| ≥ 80 | 通过 |
| 60-79 | 标记 `[?]`，使用 question 工具向用户确认 |
| < 60 | 必须修改或删除 |

**智能体评分低于 70 时自动优化该智能体**

---

## 置信度标记

| 标记 | 来源 | 置信度 | 处理 |
|------|------|--------|------|
| `[API]` | 接口文档 | 95-100 | 无需确认 |
| `[CODE]` | 代码分析 | 80-94 | 无需确认 |
| `[REF]` | 参考文档 | 80-94 | 无需确认 |
| `[推断]` | 推断 | 60-79 | 标记 `[?]`，向用户确认 |
| `[?]` | 不确定 | < 60 | 必须确认或删除 |

**置信度低于 80 时，使用 question 工具向用户提供选项确认**

---

## 智能体目录结构

**Skill 自动创建，无需手动配置**

```
.multi-agent/
├── requirement-analyzer/
│   ├── prompt.md          # 必须存在（自动创建）
│   ├── output-schema.json # 可选
│   └── cache/             # 缓存目录（自动创建）
│       └── .gitkeep
├── interface-designer/
│   ├── prompt.md
│   └── cache/
├── test-engineer/
│   ├── prompt.md
│   └── cache/
├── coder/
│   ├── prompt.md
│   └── cache/
├── code-analyzer/
│   ├── prompt.md
│   ├── output-schema.json
│   └── cache/
├── api-parser/
│   ├── prompt.md
│   ├── output-schema.json
│   └── cache/
├── format-reference/
│   ├── prompt.md
│   └── cache/
├── doc-writer/
│   ├── prompt.md
│   └── cache/
└── auditor/
    ├── prompt.md          # 包含智能体优化能力
    ├── output-schema.json
    └── cache/
        ├── {name}-audit.json       # 审计结果
        └── {name}-agent-updates.json # 智能体修改记录
```

**加载检查流程:**
```
1. glob ".multi-agent/*/prompt.md" 检查所有智能体
2. 缺失则立即创建对应的 prompt.md
3. glob ".multi-agent/*/cache/.gitkeep" 检查缓存目录
4. 缺失则立即创建 cache 目录
5. 确保所有智能体可被正确加载后再执行任务
```

---

## 使用示例

**开发模式（TDD）:**
```
multi-agent dev 实现用户认证模块
→ requirement-analyzer（询问确认需求）
→ interface-designer（设计接口）
→ test-engineer（先写测试）
→ coder（后写代码，运行测试）
→ auditor（评估质量，优化智能体）
```

**文档模式:**
```
multi-agent doc 应用浮窗开发指导
代码: window_window_manager
接口: interface.diff
→ requirement-analyzer（确认文档目标）
→ 并行分析代码、解析接口
→ doc-writer（生成文档）
→ auditor（评估置信度，低置信度向用户确认）
```

---

## 安装与分享

**安装:**
```
.opencode/skills/multi-agent/
├── SKILL.md
└── README.md
```

**验证加载:**
```
/skill multi-agent
```

**分享:**
提交到 Git 仓库，团队自动可用

---

## 注意事项

1. **自动初始化** - 首次调用自动创建 `.multi-agent/` 目录和所有智能体
2. **加载验证** - 每次调用前检查智能体是否存在，缺失则创建
3. **需求理解不可跳过** - 必须先确认需求再继续
4. **TDD 强制执行** - 测试先写，编码后写
5. **审计强制执行** - 质量把关 + 智能体优化
6. **低置信度向用户确认** - 使用 question 工具
7. **智能体自适应优化** - 表现差时自动修改 prompt
8. **缓存持久化** - 所有结果写入 `.multi-agent/*/cache/` 目录