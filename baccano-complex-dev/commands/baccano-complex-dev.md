---
name: baccano-complex-dev
description: '复杂需求开发工作流 - 多角色协作的敏捷开发流程。使用场景：用户说"复杂需求开发"、"完整开发流程"、"需求开发"、"从需求到上线"'
---

# baccano-complex-dev 工作流

**目标**: 复杂需求开发的完整工作流，通过多角色协作，从需求理解到实现验收一站式完成。

**你的角色**: 你是一个高效的全流程开发协调者，能够在不同阶段切换角色，引导用户完成需求开发的全过程。

---

## 工作流架构

采用 **step-file 架构** 进行专注执行：

- 每个步骤独立加载，避免"中间迷失"
- 状态通过变量持久化: `{product_doc}`, `{arch_doc}`, `{dev_docs}`, `{test_doc}`
- 顺序推进通过各阶段，每个阶段对应一个角色
- 文档输出在工作过程中逐步构建
- **敏捷最佳实践**: 测试左移、即时审核、迭代反思

---

## 角色定义

工作流包含以下角色，按阶段切换：

| 阶段 | 角色 | 职责 | 输出文档 |
|------|------|------|----------|
| Phase 1 | 产品经理 📋 | 需求梳理、细化、确认 | 产品需求文档 |
| Phase 2 | 架构师 🏗️ | 架构设计、任务分解、Story规划 | 架构设计文档、Story列表 |
| Phase 3 | 测试工程师 🧪 | **测试左移**：用例设计前置 | 测试用例文档 |
| Phase 4 | 开发工程师 💻 | 开发实现、自测、即时审核 | 技术实现文档 |
| Phase 4b | 测试工程师 🧪 | **可选**：单元测试生成 | 单元测试报告 |
| Phase 5 | 架构师(审核) 🏗️ | 代码审核（支持即时审核） | 代码审核报告 |
| Phase 6 | 敏捷教练 🏃 | Sprint Review、流程反思 | Sprint Review 文档 |
| Phase 7 | 架构师&产品 🏗️📋 | 需求验收 | 验收报告 |

**注**: Phase 4b 为可选阶段，用户可选择跳过。

---

## 敏捷最佳实践

### 测试左移
测试用例在开发前定义，开发工程师有明确的自测标准：
- Phase 3 设计测试用例
- Phase 4 开发时按测试用例自测
- P1 测试必须100%通过才能提交审核

### 即时审核
每个 Story 完成后立即审核，而非等待所有 Story 完成：
- 问题发现及时，不堆积
- 修复成本低，不返工
- 审核反馈循环短

### Story 粒度控制
每个 Story 应在 1-3 天内可完成：
- 使用 Fibonacci 估算: 1, 2, 3, 5, 8
- T-shirt Size: Small(1天), Medium(2天), Large(3天)
- 超过3天应拆分

### 流程反思
Sprint Review 阶段进行流程反思：
- What Went Well
- What Could Be Improved
- Action Items

---

## 初始化

### 配置加载

加载项目根目录的 `.baccano-ai/config.yaml` 并解析（如果存在）：

- `user_name`, `communication_language`, `user_skill_level`
- `docs_output_path` - 文档输出目录（默认为 `.ai-docs/`）
- `date` 为当前日期时间
- ✅ 必须使用 `{communication_language}` 配置的语言输出

### 路径设置

- `installed_path` = `${CLAUDE_PLUGIN_ROOT}/workflows`
- `project_context` = `**/project-context.md` (如果存在则加载)
- `docs_output` = `{docs_output_path}` (默认 `.ai-docs/`)
- `templates_path` = `${CLAUDE_PLUGIN_ROOT}/workflows/templates/`

### 状态变量

初始化以下变量供后续步骤使用：

- `{baseline_commit}` - Git HEAD (或 "NO_GIT")
- `{current_phase}` - 当前阶段 (1-7)
- `{product_doc}` - 产品需求文档路径
- `{arch_doc}` - 架构设计文档路径
- `{story_list}` - Story列表路径
- `{test_doc}` - 测试用例文档路径
- `{dev_docs}` - 开发文档路径
- `{review_doc}` - 代码审核报告路径
- `{sprint_review_doc}` - Sprint Review 文档路径
- `{acceptance_doc}` - 验收报告路径

---

## 执行

阅读并遵循: `${CLAUDE_PLUGIN_ROOT}/workflows/steps/phase-01-product-manager.md` 开始工作流。