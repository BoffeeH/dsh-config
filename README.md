# BoffeeH 的 DSH 配置

这是 BoffeeH 的个人 DSH（DeepSeek Harness）配置数据仓库，用来在新电脑上恢复常用的插件和设置。

## 目录

- `Config/sync.json`：同步清单，由“个人配置同步”插件（`@local/dsh-config-sync`）读取。

## 包含的内容

- 11 个白名单用户插件的启用状态与版本（自建插件带 Git 来源）
- 少量插件设置：智能体直播主题、上下文健康提醒的占用百分比开关、任务完成通知、插件市场索引
- DSH 设置：默认模型、思考强度、工作步骤展示、性能与用量、子代理模型、语言、主题、通知开关
- 余额鲸鱼挂件的外观、点击气泡与提示音设置

## 不包含的内容

密钥和登录态、历史会话、附件、`AGENTS.md` 与机器人工作区、微信登录与聊天内容、个人收货信息、Agents Anywhere、设备与 CUA 设置，以及鲸鱼用量账本、余额和历史记录。

## 说明

- 第一版插件只读取本仓库，不会自动写回或推送。
- 本仓库是配置数据仓库（Config）；插件代码在 [BoffeeH/dsh-plugins](https://github.com/BoffeeH/dsh-plugins)（Plugin）。
