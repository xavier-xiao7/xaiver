<p align="center">
  <img src="assets/xaiver-logo.png" width="520" alt="XAIver flying-squirrel logo">
</p>

# XAIver

**你的独立 AI 伙伴，由 Xavier 的本地 Codex 工作流提供支持。**

XAIver 是一个小范围协作工作台：受邀用户可以在网页里发起 Chat 或 Work 对话、上传文件、查看处理状态，并在任务完成后直接下载结果。Xavier 的电脑暂时离线时，消息会排队，恢复连接后继续处理。

[打开 XAIver](https://app.xaiver.site) · [版本公告](ANNOUNCEMENT.zh-CN.md) · [路线图](ROADMAP.md) · [联系 RatMouse & Co.](https://www.ratmouse.tech/)

## 最新版本

**0.2.0 Codex Parity Update** 已发布：XAIver 现在补强了联网能力、Codex 风格插件/技能提示、文件上传与拖拽、输出文件回传、持续对话、Markdown 回复、普通用户引导和管理员审计。查看 [版本公告](ANNOUNCEMENT.zh-CN.md)。

## 初心

XAIver 来自一个很现实的痛点：想稳定、透明地使用 Codex、Claude Code 这类先进 AI 工具越来越难，尤其对中国用户而言更是如此。很多人只能尝试各种中转站，但又很难确认最后实际调用的模型、文件如何被处理、结果是否可靠。

XAIver 探索的是另一种方式：通过可信本地主机和文件/消息传递，把 Xavier 管理的本地 Codex 工作流开放给获批朋友使用。网页端负责提交需求、上传文件、展示状态和下载结果；真正的处理发生在 Xavier 的受控本地环境里。

## 核心体验

- **Chat 与 Work 分离**：聊天、分析与建议使用 Chat；需要生成或修改文件时使用 Work。
- **Codex 风格能力入口**：Work 支持选择或输入 `@Presentations`、`@PDF`、`@Documents` 等能力提示。
- **文件闭环**：支持回形针上传、拖拽上传、图片预览、结果文件回传与对话内下载。
- **离线队列**：主机离线时仍可提交任务，恢复后继续处理。
- **账号与额度**：账号需要管理员审批，并有独立额度。
- **本地执行**：任务由 Xavier 管理的本地 Codex 环境处理，浏览器不会获得主机凭据。

## 如何开始

1. 打开 [app.xaiver.site](https://app.xaiver.site) 并注册账号。
2. 等待管理员审批。
3. 新建 Chat 或 Work 对话，按需上传文件并发送任务。
4. 在对话中查看状态、回复和输出文件。

XAIver 当前是 MVP，不是开放注册的托管式 SaaS。可用性取决于本地主机、网络和上游模型状态。

## 参与 XAIver

- 在 [Issues](https://github.com/xavier-xiao7/xaiver/issues) 提交问题或功能建议。
- 在 [Discussions](https://github.com/xavier-xiao7/xaiver/discussions) 分享想法、用例和体验反馈。
- 安全问题请按 [安全策略](SECURITY.md) 私下报告。

当前公开仓库是 XAIver 的产品、公告和社区中心。应用源码由团队私有维护，本仓库暂不接受应用源码 Pull Request，也没有授予复制或再分发私有应用源码的许可。

## English Summary

XAIver is an invite-only collaboration workspace backed by Xavier's locally managed Codex workflow. Users can hold Chat or Work conversations, select Codex-style capabilities, upload files, queue tasks while the host is offline, and download generated artifacts when processing completes.

This public repository is the product and community hub. The application source is privately maintained.

## Team

Developed by [RatMouse & Co.](https://www.ratmouse.tech/).
