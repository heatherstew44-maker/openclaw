# OpenClaw + Feishu 飞书配置工作流

## 概述

本文档记录了在 Linux 环境下配置 OpenClaw 连接飞书聊天机器人的完整工作流程。

## 环境信息

- **操作系统**: Linux (deepin)
- **OpenClaw 版本**: 2026.3.2
- **飞书机器人 App ID**: cli_a9adae27fb38dbc0
- **飞书机器人 Bot ID**: ou_6bbb9326f061ba49e544ebde298e229e

## 前置条件

1. OpenClaw 已安装并运行
2. 飞书开放平台账号和已创建的飞书应用
3. 飞书应用具备以下权限:
   - `im:message` - 消息相关权限
   - `im:message:send_as_bot` - 发送消息权限
   - `im:chat.members:bot_access` - 群组成员访问权限

## 配置步骤

### 1. 检查 OpenClaw 状态

```bash
# 查看 Gateway 状态
openclaw gateway status

# 查看已配置的通道
openclaw channels list

# 查看已安装的插件
openclaw plugins list
```

### 2. 配置飞书凭证

编辑 `~/.openclaw/openclaw.json`，添加飞书配置:

```json
{
  "plugins": {
    "entries": {
      "feishu": {
        "enabled": true
      }
    }
  },
  "channels": {
    "feishu": {
      "enabled": true,
      "accounts": {
        "main": {
          "appId": "cli_xxx",
          "appSecret": "xxx"
        }
      }
    }
  }
}
```

### 3. 重启 Gateway

```bash
openclaw gateway restart
```

### 4. 验证连接状态

```bash
# 查看通道列表
openclaw channels list

# 查看日志
openclaw logs --follow
```

### 5. 用户配对

用户发送消息给机器人后，机器人会返回配对码。管理员批准配对:

```bash
# 查看配对请求
openclaw pairing list

# 批准配对
openclaw pairing approve feishu <配对码>
```

## 常见问题排查

### 问题: Gateway 显示 "accounts.default is missing"

解决: 这是警告信息，不影响功能。也可在配置中添加 `accounts.default` 字段。

### 问题: 机器人无法接收消息

检查清单:
1. 飞书应用已在飞书开放平台发布
2. 已配置事件订阅 (Event Subscription)
3. 已启用长连接 (WebSocket) 模式
4. 已添加事件 `im.message.receive_v1`

### 问题: 机器人无法发送消息

检查清单:
1. 确认应用有 `im:message:send_as_bot` 权限
2. 确认应用已发布并通过审核

## 相关文件位置

- 配置文件: `~/.openclaw/openclaw.json`
- 日志文件: `/tmp/openclaw/openclaw-YYYY-MM-DD.log`
- Gateway 服务: systemd (user)

## 参考文档

- [OpenClaw Feishu 文档](https://docs.openclaw.ai/channels/feishu)
- [飞书开放平台](https://open.feishu.cn/)
