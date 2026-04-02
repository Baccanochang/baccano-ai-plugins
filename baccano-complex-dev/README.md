# baccano-complex-dev - 复杂需求开发工作流

## 简介

`baccano-complex-dev` 是一个多角色协作的复杂需求开发工作流插件，采用敏捷最佳实践，从需求梳理到验收交付一站式完成。

## 特性

- **多角色协作**: 产品经理、架构师、测试工程师、开发工程师、敏捷教练角色切换
- **完整流程**: 覆盖需求梳理、架构设计、测试设计、开发实现、代码审核、流程反思、验收交付
- **测试左移**: 测试用例在开发前定义，开发工程师有明确的自测标准
- **单元测试生成**: 可选阶段，自动为已实现代码生成单元测试
- **即时审核**: 每个 Story 完成后立即审核，问题发现及时不堆积
- **Story粒度控制**: 遵循1-3天完成原则，超过应拆分
- **流程反思**: Sprint Review 阶段进行 Retrospective，持续改进
- **文档输出**: 自动生成产品需求文档、架构设计文档、Story列表、测试文档、技术文档、审核报告、Sprint Review文档、验收报告

## 工作流阶段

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

## 敏捷最佳实践

### 测试左移

```
传统模式: 需求 → 架构 → 开发 → 测试 → 验收
测试左移: 需求 → 架构 → 测试设计 → 开发(自测) → 审核 → 验收
```

**优势**:

- 验收标准前置，开发工程师知道"什么是完成"
- 减少返工，问题在设计阶段发现
- 自测有依据，P1测试必须100%通过

### 单元测试生成（可选）

```
开发完成后: 可选择生成单元测试
范围选择: 按Story / 按文件模块 / 全覆盖
```

**特点**:

- 自动检测项目测试框架（JUnit, Jest, pytest等）
- 生成正常路径、边界条件、异常处理测试
- 与 Phase 3 测试用例互补，不重复
- 生成的测试必须能运行通过

### 即时审核

```
传统模式: Story1 → Story2 → Story3 → 统一审核 → 修复
即时审核: Story1 → 审核 → Story2 → 审核 → Story3 → 审核
```

**优势**:

- 问题发现及时，不堆积
- 修复成本低，不返工
- 审核反馈循环短

### Story 粒度控制

| 粒度 | 时间 | Story Points | 说明 |
|------|------|--------------|------|
| Small | 1天 | 1-2 | 理想粒度 |
| Medium | 2天 | 3 | 可接受 |
| Large | 3天 | 5 | 需评估拆分 |
| 超大 | >3天 | 8+ | 必须拆分 |

## 使用方法

### 启动工作流

```bash
# 使用命令名称
baccano-complex-dev

# 或使用完整命令
/baccano-complex-dev:complex-dev
```

### 适用场景

- "复杂需求开发"
- "完整开发流程"
- "从需求到实现"
- "需求开发"

## 配置

可选配置文件路径: `.baccano-ai/config.yaml`

```yaml
user_name: "用户名"
communication_language: "中文"  # 或 "English"
user_skill_level: "senior"      # junior/mid/senior
docs_output_path: ".ai-docs/"   # 文档输出目录
```

## 目录结构

```
baccano-complex-dev/
├── .claude-plugin/
│   └── plugin.json          # 插件配置
├── commands/
│   └── baccano-complex-dev.md    # 主命令入口
├── workflows/
│   ├── workflow.md          # 工作流入口
│   ├── steps/
│   │   ├── phase-01-product-manager.md
│   │   ├── phase-02-architect.md
│   │   ├── phase-03-test-design.md
│   │   ├── phase-04-developer.md
│   │   ├── phase-04b-unit-test.md    # 可选：单元测试生成
│   │   ├── phase-05-code-review.md
│   │   ├── phase-06-final-review.md
│   │   └── phase-07-acceptance.md
│   └── templates/
│       ├── product-requirement-template.md
│       ├── architecture-template.md
│       └── story-list-template.md
└── README.md
```

## 输出文档

工作流完成后，会在 `.ai-docs/` 目录生成以下文档：

1. **产品需求文档** (`product-requirement-{title}.md`)
2. **架构设计文档** (`architecture-design.md`)
3. **Story列表** (`story-list.md`)
4. **测试用例文档** (`test-cases.md`)
5. **技术实现文档** (`tech-implementation.md`)
6. **单元测试报告** (`unit-test-report.md`) - 可选
7. **代码审核报告** (`code-review-report.md`)
8. **Sprint Review 文档** (`sprint-review.md`)
9. **验收报告** (`acceptance-report.md`)

## 与 BMAD 的关系

本插件参考了 BMAD Method 的 step-file 架构设计思想，但完全独立实现：

- 不依赖 BMAD 的配置文件路径
- 不依赖 BMAD 的 agent 定义
- 不依赖 BMAD 的 workflow 结构
- 所有内容独立设计，适配 baccano 项目
- 增加了敏捷最佳实践（测试左移、即时审核、流程反思）
- 新增可选单元测试生成阶段

## 版本

- v2.2.0 - 新增可选单元测试生成阶段（Phase 4b）
- v2.1.0 - 敏捷优化版本：测试左移、即时审核、Sprint Review
- v2.0.0 - 多角色协作版本，完整6阶段工作流
- v1.0.0 - 简化版单角色工作流

## 作者

baccano AI Team