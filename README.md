# OpenClaw 配置备份

## 备份信息

- **备份日期**: 2026-03-09
- **当前版本**: 2026.3.2
- **备份位置**: ~/.openclaw/

## 包含文件

- openclaw.json - 主配置文件
- credentials/ - 凭证目录
- workspace/ - 工作区目录

## 升级信息

- **最新版本**: 2026.3.7
- **注意**: 2026.3.7 存在已知问题 (Issue #39586)，升级后所有工具调用失败

## 升级命令

```bash
# 推荐：使用安装脚本升级
curl -fsSL https://openclaw.ai/install.sh | bash

# 或使用 npm
npm install -g openclaw@latest

# 升级后运行诊断
openclaw doctor

# 重启 Gateway
openclaw gateway restart
```

## 回滚命令

```bash
# 回滚到指定版本
npm install -g openclaw@2026.3.2
```
