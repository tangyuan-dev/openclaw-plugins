# 🔌 OpenClaw 精选插件

自动化、工作流、效率工具 | 开箱即用

[![Star](https://img.shields.io/github/stars/tangyuan-dev/openclaw-plugins?style=social)](https://github.com/tangyuan-dev/openclaw-plugins/stargazers)
[![License](https://img.shields.io/github/license/tangyuan-dev/openclaw-plugins)](LICENSE)

> 让 OpenClaw 更强大

## 📦 目录

- [🧰 自动化工具](#-自动化工具)
- [🔄 工作流](#-工作流)
- [📊 数据处理](#-数据处理)
- [🛠️ 开发者工具](#-开发者工具)
- [🎨 创意工具](#-创意工具)

---

## 🧰 自动化工具

| 插件 | 描述 | 状态 |
|------|------|------|
| [auto-email](./plugins/auto-email/) | 邮件自动回复 | 🚧 开发中 |
| [auto-scheduler](./plugins/auto-scheduler/) | 定时任务调度 | ✅ 已完成 |
| [auto-backup](./plugins/auto-backup/) | 文件自动备份 | 🚧 开发中 |

## 🔄 工作流

| 插件 | 描述 | 状态 |
|------|------|------|
| [notion-sync](./plugins/notion-sync/) | Notion 同步 | ✅ 已完成 |
| [github-actions](./plugins/github-actions/) | GitHub Actions 触发 | ✅ 已完成 |
| [feishu-bot](./plugins/feishu-bot/) | 飞书机器人 | ✅ 已完成 |

## 📊 数据处理

| 插件 | 描述 | 状态 |
|------|------|------|
| [csv-processor](./plugins/csv-processor/) | CSV 处理 | ✅ 已完成 |
| [json-transformer](./plugins/json-transformer/) | JSON 转换 | 🚧 开发中 |
| [data-visualizer](./plugins/data-visualizer/) | 数据可视化 | 🚧 开发中 |

## 🛠️ 开发者工具

| 插件 | 描述 | 状态 |
|------|------|------|
| [git-helper](./plugins/git-helper/) | Git 助手 | ✅ 已完成 |
| [api-tester](./plugins/api-tester/) | API 测试 | 🚧 开发中 |
| [code-formatter](./plugins/code-formatter/) | 代码格式化 | 🚧 开发中 |

## 🎨 创意工具

| 插件 | 描述 | 状态 |
|------|------|------|
| [meme-generator](./plugins/meme-generator/) | 表情包生成 | 🚧 开发中 |
| [image-watermark](./plugins/image-watermark/) | 图片水印 | 🚧 开发中 |

---

## 🚀 快速开始

```bash
# 安装插件
openclaw plugin install auto-scheduler

# 配置
openclaw config set auto-scheduler.enabled true

# 使用
openclaw task "每天早上 9 点提醒我开会"
```

---

## 🤝 贡献

欢迎提交插件！

1. 在 `plugins/` 下创建目录
2. 添加 `README.md` 和代码
3. 提交 PR

详见 [CONTRIBUTING.md](./CONTRIBUTING.md)

---

## 📋 要求

- Node.js 18+
- OpenClaw 1.0+
- 遵循插件开发规范

详见 [PLUGIN_GUIDE.md](./PLUGIN_GUIDE.md)

---

**⭐ Star 支持，持续更新！**
