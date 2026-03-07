# Handy

[![Discord](https://img.shields.io/badge/Discord-%235865F2.svg?style=for-the-badge&logo=discord&logoColor=white)](https://discord.com/invite/WVBeWsNXK4)

**一款免费、开源、可扩展的语音转文字应用，完全离线运行。**

Handy 是一款跨平台桌面应用，提供简单且注重隐私的语音转录功能。按下快捷键，开口说话，文字就会出现在任意文本框中。整个过程在你自己的电脑上完成，无需将任何信息发送到云端。

## 为什么选择 Handy？

Handy 的诞生是为了填补真正开源、可扩展的语音转文字工具的空白。正如 [handy.computer](https://handy.computer) 所述：

- **免费**：辅助工具应该人人可用，而不是被付费墙挡在门外
- **开源**：携手共建。为自己扩展 Handy，共同贡献更大的价值
- **隐私**：你的声音留在你的电脑上。无需将音频发送到云端即可获得转录
- **简洁**：一个工具，一件事。转录你说的话，输入到文本框中

Handy 不是要成为最好的语音转文字应用——而是要成为最容易 Fork 的那一个。

## 工作原理

1. **按下**可配置的键盘快捷键来开始/停止录音（或使用按住说话模式）
2. **说话**，在快捷键激活时说出你的话
3. **松开**，Handy 使用 Whisper 处理你的语音
4. **获取**转录的文字，直接粘贴到你正在使用的任何应用中

整个过程完全在本地完成：

- 使用 Silero 的 VAD（语音活动检测）过滤静音
- 转录使用你选择的模型：
  - **Whisper 模型**（Small/Medium/Turbo/Large），支持 GPU 加速
  - **Parakeet V3** —— CPU 优化模型，性能出色，支持自动语言检测
- 支持 Windows、macOS 和 Linux

## 快速开始

### 安装

1. 从 [发布页面](https://github.com/cjpais/Handy/releases) 或 [官网](https://handy.computer) 下载最新版本
   - **macOS**：也可通过 [Homebrew cask](https://formulae.brew.sh/cask/handy) 安装：`brew install --cask handy`
2. 安装应用
3. 启动 Handy 并授予必要的系统权限（麦克风、辅助功能）
4. 在设置中配置你偏好的键盘快捷键
5. 开始转录！

### 开发环境搭建

详细的构建说明（包括各平台特定要求），请参阅 [BUILD.md](BUILD.md)。

## 架构

Handy 是一个 Tauri 应用，结合了：

- **前端**：React + TypeScript，使用 Tailwind CSS 构建设置界面
- **后端**：Rust，负责系统集成、音频处理和机器学习推理
- **核心库**：
  - `whisper-rs`：本地 Whisper 模型语音识别
  - `transcription-rs`：CPU 优化的 Parakeet 模型语音识别
  - `cpal`：跨平台音频 I/O
  - `vad-rs`：语音活动检测
  - `rdev`：全局键盘快捷键和系统事件
  - `rubato`：音频重采样

### 调试模式

Handy 内置高级调试模式，用于开发和故障排查。按下以下快捷键开启：

- **macOS**：`Cmd+Shift+D`
- **Windows/Linux**：`Ctrl+Shift+D`

### 命令行参数

Handy 支持命令行参数来控制正在运行的实例和自定义启动行为。这些参数在所有平台（macOS、Windows、Linux）上都可用。

**远程控制参数**（通过单实例插件发送给已运行的实例）：

```bash
handy --toggle-transcription    # 开启/关闭录音
handy --toggle-post-process     # 开启/关闭带后处理的录音
handy --cancel                  # 取消当前操作
```

**启动参数：**

```bash
handy --start-hidden            # 启动时不显示主窗口
handy --no-tray                 # 启动时不显示系统托盘图标
handy --debug                   # 启用调试模式，输出详细日志
handy --help                    # 显示所有可用参数
```

参数可以组合使用，适用于自动启动场景：

```bash
handy --start-hidden --no-tray
```

> **macOS 提示：** 当 Handy 作为应用包安装时，直接调用二进制文件：
>
> ```bash
> /Applications/Handy.app/Contents/MacOS/Handy --toggle-transcription
> ```

## 已知问题和当前限制

本项目正在积极开发中，存在一些[已知问题](https://github.com/cjpais/Handy/issues)。我们相信对当前状态保持透明：

### 主要问题（需要帮助）

**Whisper 模型崩溃：**

- Whisper 模型在某些系统配置上会崩溃（Windows 和 Linux）
- 并非影响所有系统——问题取决于具体配置
  - 如果你遇到崩溃且是开发者，请帮助修复并提供调试日志！

**Wayland 支持（Linux）：**

- 对 Wayland 显示服务器的支持有限
- 需要安装 [`wtype`](https://github.com/atx/wtype) 或 [`dotool`](https://sr.ht/~geb/dotool/) 才能正确输入文本（安装方法见下方 [Linux 注意事项](#linux-注意事项)）

### Linux 注意事项

**文本输入工具：**

为了在 Linux 上可靠地输入文本，请安装适合你显示服务器的工具：

| 显示服务器 | 推荐工具  | 安装命令                                             |
| ---------- | --------- | ---------------------------------------------------- |
| X11        | `xdotool` | `sudo apt install xdotool`                           |
| Wayland    | `wtype`   | `sudo apt install wtype`                             |
| 两者兼容   | `dotool`  | `sudo apt install dotool`（需要 `input` 用户组权限） |

- **X11**：安装 `xdotool`，用于直接输入和剪贴板粘贴快捷键
- **Wayland**：安装 `wtype`（推荐）或 `dotool`，使文本输入正常工作
- **dotool 设置**：需要将用户添加到 `input` 组：`sudo usermod -aG input $USER`（然后注销并重新登录）

没有这些工具，Handy 会回退到 enigo，在 Wayland 上兼容性可能有限。

**其他注意事项：**

- **运行库依赖 (`libgtk-layer-shell.so.0`)**：
  - Handy 在 Linux 上链接 `gtk-layer-shell`。如果启动失败并报错 `error while loading shared libraries: libgtk-layer-shell.so.0`，请安装对应发行版的运行时包：

    | 发行版        | 需要安装的包          | 示例命令                               |
    | ------------- | --------------------- | -------------------------------------- |
    | Ubuntu/Debian | `libgtk-layer-shell0` | `sudo apt install libgtk-layer-shell0` |
    | Fedora/RHEL   | `gtk-layer-shell`     | `sudo dnf install gtk-layer-shell`     |
    | Arch Linux    | `gtk-layer-shell`     | `sudo pacman -S gtk-layer-shell`       |

  - 如果在 Ubuntu/Debian 上从源码编译，可能还需要 `libgtk-layer-shell-dev`。

- 录音覆盖层在 Linux 上默认禁用（`覆盖层位置：无`），因为某些合成器会将其视为活动窗口。当覆盖层可见时，它可能会抢夺焦点，导致 Handy 无法将文本粘贴回触发转录的应用中。如果你仍然启用覆盖层，请注意基于剪贴板的粘贴可能会失败或粘贴到错误的窗口。
- 如果你在使用应用时遇到问题，设置环境变量 `WEBKIT_DISABLE_DMABUF_RENDERER=1` 运行可能会有帮助
- **全局键盘快捷键（Wayland）：** 在 Wayland 上，系统级快捷键必须通过桌面环境或窗口管理器配置。使用 [命令行参数](#命令行参数) 作为自定义快捷键的命令。

  **GNOME：**
  1. 打开 **设置 > 键盘 > 键盘快捷键 > 自定义快捷键**
  2. 点击 **+** 按钮添加新快捷键
  3. 将 **名称** 设置为 `切换 Handy 转录`
  4. 将 **命令** 设置为 `handy --toggle-transcription`
  5. 点击 **设置快捷键** 并按下你想要的组合键（如 `Super+O`）

  **KDE Plasma：**
  1. 打开 **系统设置 > 快捷键 > 自定义快捷键**
  2. 点击 **编辑 > 新建 > 全局快捷键 > 命令/URL**
  3. 命名为 `切换 Handy 转录`
  4. 在 **触发器** 选项卡中设置你想要的组合键
  5. 在 **动作** 选项卡中将命令设置为 `handy --toggle-transcription`

  **Sway / i3：**

  添加到配置文件（`~/.config/sway/config` 或 `~/.config/i3/config`）：

  ```ini
  bindsym $mod+o exec handy --toggle-transcription
  ```

  **Hyprland：**

  添加到配置文件（`~/.config/hypr/hyprland.conf`）：

  ```ini
  bind = $mainMod, O, exec, handy --toggle-transcription
  ```

- 你也可以通过 Unix 信号在 Handy 外部管理全局快捷键，这让 Wayland 窗口管理器或其他热键守护进程保留按键绑定所有权：

  | 信号      | 动作               | 示例                   |
  | --------- | ------------------ | ---------------------- |
  | `SIGUSR2` | 切换转录           | `pkill -USR2 -n handy` |
  | `SIGUSR1` | 切换带后处理的转录 | `pkill -USR1 -n handy` |

  Sway 配置示例：

  ```ini
  bindsym $mod+o exec pkill -USR2 -n handy
  bindsym $mod+p exec pkill -USR1 -n handy
  ```

  `pkill` 这里只是发送信号——不会终止进程。

### 平台支持

- **macOS（Intel 和 Apple Silicon）**
- **x64 Windows**
- **x64 Linux**

### 系统要求/建议

以下是在你的机器上运行 Handy 的建议。如果不满足系统要求，应用性能可能会下降。我们正在努力提升各种计算机和硬件上的性能。

**Whisper 模型：**

- **macOS**：M 系列 Mac、Intel Mac
- **Windows**：Intel、AMD 或 NVIDIA GPU
- **Linux**：Intel、AMD 或 NVIDIA GPU
  - Ubuntu 22.04、24.04

**Parakeet V3 模型：**

- **仅 CPU 运行** —— 可在各种硬件上运行
- **最低要求**：Intel Skylake（第 6 代）或同等 AMD 处理器
- **性能**：在中端硬件上约 5 倍实时速度（在 i5 上测试）
- **自动语言检测** —— 无需手动选择语言

## 路线图与活跃开发

我们正在积极开发多项功能和改进。欢迎贡献代码和反馈！

### 进行中

**调试日志：**

- 添加调试日志写入文件功能，帮助诊断问题

**macOS 键盘改进：**

- 支持 Globe 键作为转录触发器
- 重写 macOS 的全局快捷键处理，可能也涉及其他操作系统

**可选的数据分析：**

- 收集匿名使用数据以帮助改进 Handy
- 隐私优先，明确的用户主动选择

**设置重构：**

- 清理和重构日趋臃肿混乱的设置系统
- 实现更好的设置管理抽象

**Tauri Commands 清理：**

- 抽象和组织 Tauri 命令模式
- 研究 tauri-specta 以提升类型安全性和组织性

## 故障排查

### 手动安装模型（适用于使用代理或网络受限的用户）

如果你在代理、防火墙后或在受限网络环境中，Handy 无法自动下载模型，你可以手动下载并安装。以下 URL 可以从任何浏览器公开访问。

#### 第 1 步：找到应用数据目录

1. 打开 Handy 设置
2. 导航到 **关于** 部分
3. 复制显示的"应用数据目录"路径，或使用快捷键：
   - **macOS**：`Cmd+Shift+D` 打开调试菜单
   - **Windows/Linux**：`Ctrl+Shift+D` 打开调试菜单

典型路径为：

- **macOS**：`~/Library/Application Support/com.pais.handy/`
- **Windows**：`C:\Users\{用户名}\AppData\Roaming\com.pais.handy\`
- **Linux**：`~/.config/com.pais.handy/`

#### 第 2 步：创建模型目录

在应用数据目录中，如果不存在 `models` 文件夹，则创建一个：

```bash
# macOS/Linux
mkdir -p ~/Library/Application\ Support/com.pais.handy/models

# Windows (PowerShell)
New-Item -ItemType Directory -Force -Path "$env:APPDATA\com.pais.handy\models"
```

#### 第 3 步：下载模型文件

从以下链接下载你需要的模型：

**Whisper 模型（单个 .bin 文件）：**

- Small（487 MB）：`https://blob.handy.computer/ggml-small.bin`
- Medium（492 MB）：`https://blob.handy.computer/whisper-medium-q4_1.bin`
- Turbo（1600 MB）：`https://blob.handy.computer/ggml-large-v3-turbo.bin`
- Large（1100 MB）：`https://blob.handy.computer/ggml-large-v3-q5_0.bin`

**Parakeet 模型（压缩包）：**

- V2（473 MB）：`https://blob.handy.computer/parakeet-v2-int8.tar.gz`
- V3（478 MB）：`https://blob.handy.computer/parakeet-v3-int8.tar.gz`

#### 第 4 步：安装模型

**Whisper 模型（.bin 文件）：**

直接将 `.bin` 文件放入 `models` 目录：

```
{应用数据目录}/models/
├── ggml-small.bin
├── whisper-medium-q4_1.bin
├── ggml-large-v3-turbo.bin
└── ggml-large-v3-q5_0.bin
```

**Parakeet 模型（.tar.gz 压缩包）：**

1. 解压 `.tar.gz` 文件
2. 将**解压后的目录**放入 `models` 文件夹
3. 目录名称必须完全如下：
   - **Parakeet V2**：`parakeet-tdt-0.6b-v2-int8`
   - **Parakeet V3**：`parakeet-tdt-0.6b-v3-int8`

最终结构应该如下：

```
{应用数据目录}/models/
├── parakeet-tdt-0.6b-v2-int8/     （目录，包含模型文件）
│   ├── （模型文件）
│   └── （配置文件）
└── parakeet-tdt-0.6b-v3-int8/     （目录，包含模型文件）
    ├── （模型文件）
    └── （配置文件）
```

**重要提示：**

- Parakeet 模型的解压目录名**必须**与上面所示完全一致
- Whisper 模型的 `.bin` 文件不要重命名——使用下载 URL 中的原始文件名
- 放置文件后，重启 Handy 以检测新模型

#### 第 5 步：验证安装

1. 重启 Handy
2. 打开 设置 → 模型
3. 你手动安装的模型现在应该显示为"已下载"
4. 选择你想使用的模型并测试转录

### 自定义 Whisper 模型

Handy 可以自动发现放置在 `models` 目录中的自定义 Whisper GGML 模型。这对于想使用微调或社区模型（不在默认模型列表中）的用户很有用。

**使用方法：**

1. 获取 GGML `.bin` 格式的 Whisper 模型（例如从 [Hugging Face](https://huggingface.co/models?search=whisper%20ggml)）
2. 将 `.bin` 文件放入你的 `models` 目录（路径见上文）
3. 重启 Handy 以发现新模型
4. 模型将出现在模型设置页面的"自定义模型"部分

**重要提示：**

- 社区模型由用户提供，可能无法获得故障排查支持
- 模型必须是有效的 Whisper GGML 格式（`.bin` 文件）
- 模型名称由文件名派生（例如 `my-custom-model.bin` → "My Custom Model"）

### 如何贡献

1. **查看现有问题**：[github.com/cjpais/Handy/issues](https://github.com/cjpais/Handy/issues)
2. **Fork 仓库** 并创建功能分支
3. **在目标平台上充分测试**
4. **提交 Pull Request**，附上清晰的变更说明
5. **加入讨论** —— 联系 [contact@handy.computer](mailto:contact@handy.computer)

我们的目标是创建一个既实用又能成为他人构建基础的工具——一个模式良好、简洁的代码库，服务于社区。

## 赞助商

<div align="center">
  感谢赞助商的支持，让 Handy 的发展成为可能：
  <br><br>
  <a href="https://wordcab.com">
    <img src="sponsor-images/wordcab.png" alt="Wordcab" width="120" height="120">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/epicenter-so/epicenter">
    <img src="sponsor-images/epicenter.png" alt="Epicenter" width="120" height="120">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://boltai.com?utm_source=handy">
    <img src="sponsor-images/boltai.jpg" alt="Bolt AI" width="120" height="120">
  </a>
</div>

## 相关项目

- **[Handy CLI](https://github.com/cjpais/handy-cli)** —— 最初的 Python 命令行版本
- **[handy.computer](https://handy.computer)** —— 项目网站，包含演示和文档

## 许可证

MIT 许可证 - 详见 [LICENSE](LICENSE) 文件。

## 致谢

- **Whisper** by OpenAI 提供的语音识别模型
- **whisper.cpp 和 ggml** 提供了优秀的跨平台 Whisper 推理/加速
- **Silero** 提供了出色的轻量级 VAD
- **Tauri** 团队提供的优秀 Rust 应用框架
- **社区贡献者** 帮助让 Handy 变得更好

---

_"你对语音转文字工具的搜索可以在这里结束——不是因为 Handy 已经完美，而是因为你可以让它对你而言变得完美。"_
