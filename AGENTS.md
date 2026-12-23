# YXHelper 官网开发规范

开始开发前读取：

1. [通用 Agent 规则](https://github.com/yao-Hub/codex-standards/blob/main/AGENTS.md)
2. [编码原则](https://github.com/yao-Hub/codex-standards/blob/main/docs/CODING_PRINCIPLES.md)
3. [前端原则](https://github.com/yao-Hub/codex-standards/blob/main/docs/FRONTEND_PRINCIPLES.md)
4. [提交与发布原则](https://github.com/yao-Hub/codex-standards/blob/main/docs/DELIVERY_PRINCIPLES.md)

本文件只记录 YXHelper 官网专属内容；与通用原则冲突时以本文件为准。

## 项目范围

- 仓库：[yao-Hub/yxhelper-portal](https://github.com/yao-Hub/yxhelper-portal)
- 技术形态：单页静态官网，生产目录 `/var/www/yxhelper-portal`
- 生产地址：`https://yxhelper.com/`
- 官网只展示当前在线版本和可下载附件，不提供管理后台入口。

## 页面约束

- 数据来源为 `GET /api/games`，页面不读取离线版本附件。
- 管理员配置的页面描述必须保留换行，使用 `white-space: pre-line`。
- 下载按钮按接口返回的平台、安装方式和文件名展示，不硬编码产品版本。
- 用户内容通过 `textContent` 渲染，不使用不可信 HTML。
- 不增加用户不需要的详情说明、管理入口或上传入口。

## 验证

- 修改后检查桌面与移动端布局、空数据状态、接口失败状态和下载链接。
- 部署前备份现有静态文件，部署后检查线上 HTML、样式和 `/api/games`。
- 只有用户明确要求时才提交 GitHub 或部署生产服务器。
