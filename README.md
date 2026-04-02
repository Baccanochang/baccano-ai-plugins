# baccano-ai-plugins

baccano 私有 AI 编程工具插件市场，用于管理和分发适配 Claude Code 的插件。

## 插件列表

| 插件                                       | 描述                     | 命令             |
| ------------------------------------------ | ------------------------ | ---------------- |
| [baccano-complex-dev](./baccano-complex-dev/) | 简化版复杂需求开发工作流 | `/complex-dev` |

## 安装方式

### 方式一：从市场安装

```bash
claude /plugin install https://github.com/Baccanochang/baccano-ai-plugins
```

### 方式二：本地安装

将插件目录复制到本地，然后：

```bash
claude --plugin-dir ./baccano-complex-dev
```

## 目录结构

```
baccano-ai-plugins/
├── baccano-complex-dev/           # 插件目录
│   ├── plugin.json           # 插件清单
│   ├── commands/             # 命令定义
│   ├── workflows/            # 工作流资源
│   └── README.md             # 插件说明
├── .claude/                  # Claude Code 本地配置（不提交）
├── _bmad/                    # BMAD 模块（参考）
├── docs/                     # 文档
├── examples/                 # 示例
└── README.md                 # 市场说明
```

## 开发新插件

参考 [Claude Code 插件开发文档](https://code.claude.com/docs/zh-CN/plugins-reference)。

每个插件需要：

1. `plugin.json` - 插件清单（必需）
2. `commands/` - 命令目录（可选）
3. `skills/` - 技能目录（可选）
4. `agents/` - 子代理目录（可选）
5. `hooks/hooks.json` - 钩子配置（可选）
6. `.mcp.json` - MCP服务器配置（可选）

## 相关文档

- [Claude Code 插件参考](https://code.claude.com/docs/zh-CN/plugins-reference)
- [发现和安装插件](https://code.claude.com/docs/zh-CN/discover-plugins)
- [插件市场](https://code.claude.com/docs/zh-CN/plugin-marketplaces)
