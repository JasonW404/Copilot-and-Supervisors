# ✅ 最优实现（基于 SubAgent）

| 角色              | 实现方式                     |
| ----------------- | ---------------------------- |
| Orchestrator      | **主 Agent（带 subagents）** |
| Plan + SPEC Agent | **SubAgent（偏文档型）**     |
| Test Impl. Agent  | **SubAgent（测试专用）**     |
| Proj. Impl. Agent | **SubAgent（代码专用）**     |


# 🧠 一、什么时候用 SubAgent

SubAgent 适合：

* ✔ 强角色隔离（你有）
* ✔ 不同能力边界（你有）
* ✔ 多阶段工作流（你有）
* ✔ 需要“思维隔离”（你明确提到了）

👉 你的设计是 **SubAgent 的标准 use case**


# 🧩 二、每个 Agent 应该用什么实现？

## 1️⃣ Orchestrator

👉 用：

* ✅ **Agent**
* ✅ `agents` 字段（注册 subagents）
* ✅ `tools: ["agent"]`（必须）

📌 配置重点：

```json
{
  "agents": ["plan-spec", "test-impl", "proj-impl"],
  "tools": ["agent"]
}
```

## 2️⃣ Plan Agent (SPEC-style)

👉 用：

* ✅ **SubAgent**
* ✅ **Instruction（强约束）**
* ❌ 不需要 MCP
* ❌ 不需要 Hooks（可选）

📌 原因：

* 不涉及代码执行
* 风险低
* 主要是“思维控制”

## 3️⃣ Test Impl. Agent

👉 用：

* ✅ **SubAgent**
* ✅ **Instruction**
* ✅ **MCP（测试执行）**
* ✅ **Hooks（强约束）**

📌 必须 Hook：

```text
禁止写 src/
只允许写 tests/
```

## 4️⃣ Proj. Impl. Agent

👉 用：

* ✅ **SubAgent**
* ✅ **Instruction**
* ✅ **MCP（代码执行 / 测试运行）**
* ✅ **Hooks**

📌 必须 Hook：

```text
禁止写 tests/
只允许写 src/
```

# 🧠 三、你需要加的两个关键点（非常重要）

## 1️⃣ SubAgent 上下文裁剪（否则爆 token）

默认问题：

> SubAgent 可能继承 Orchestrator 全上下文

👉 你必须在 Orchestrator prompt 里明确：

```text
When invoking subagents:
- ONLY pass minimal required context
- DO NOT include full conversation history
```

## 2️⃣ 禁止 SubAgent 自调用（防递归失控）

除非你真的需要：

```json
"agents": []
```

👉 对子 Agent 禁止再调用其他 agent

# 🧠 五、推荐结构（最终版）

```text
Orchestrator Agent
   ├── SubAgent: plan-spec
   ├── SubAgent: test-impl
   └── SubAgent: proj-impl
```

每个 SubAgent：

| Agent     | 配置                      |
| --------- | ------------------------- |
| plan-spec | instruction               |
| test-impl | instruction + MCP + hooks |
| proj-impl | instruction + MCP + hooks |

# 🔁 六、你的流程

```mermaid
flowchart TD

%% ===== User Input =====
UD[User Description]

%% ===== Orchestrator Layer =====
UD --> O[Orchestrator]
O --> C{Select Subagent}

%% ===== Subagents =====
C -->|Unclear Requirements| P[Plan Agent]
C -->|Need Test Implementation| T[Test Impl Agent]
C -->|Need Project Implementation| D[Proj Impl Agent]

%% ===== Artifacts Layer =====
subgraph Planning
P --> SPEC_IN[docs/inprogress/SPEC.md]
P --> SPEC_DONE[docs/.../SPEC.md]
end

subgraph Testing
T --> TEST_DRAFT["tests/ (pseudocode)"]
T --> TEST_REAL["tests/ (real code)"]
end

subgraph Implementation
D --> SRC[src/]
end

%% ===== Main Pipeline =====
SPEC_IN -.-> TEST_DRAFT -.-> SRC -.-> TEST_REAL

%% ===== Validation Loop (NEW) =====
TEST_REAL -->|Run Tests| V{Tests Passed?}

V -->|Yes| SPEC_DONE
V -->|No| D

%% ===== Feedback Loop =====
UD -.-> SPEC_IN

%% ===== Final State =====
SPEC_DONE -->|All specs implemented & tests passed| END[Task Finished]
```
