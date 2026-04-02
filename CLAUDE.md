# baccano-ai-plugins - AI Coding 插件库

本项目是私有 AI 编程工具插件库，用于管理和分发适配 Claude Code、Codebuddy 等 AI coding 工具的插件和配置。

## 项目结构说明

- `plugins/` - 插件核心目录
  - `prompts/` - 可复用的提示词模板
  - `mcp-servers/` - MCP (Model Context Protocol) 服务器配置
  - `hooks/` - 自动化钩子脚本
- `docs/` - 使用文档和指南
- `examples/` - 示例配置和使用案例

## 开发约定

1. 每个插件应包含独立的 README 说明用途和使用方法
2. 配置文件使用 JSON 或 YAML 格式
3. 脚本使用 TypeScript/JavaScript 或 Python 编写