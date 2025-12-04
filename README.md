# MirrorMcp

基于 MCP 协议的 Android 设备镜像与控制工具，实现 AI Agent 对 Android 设备的自动化操作。

## 📋 项目简介

MirrorMcp 是一个 Python 实现的 Android 设备控制工具，支持通过 MCP（Model Context Protocol）协议被 AI 工具（如 Cursor）调用，实现 Android 设备的自动化操作。

### 核心功能

- ✅ **设备管理** - 连接、断开、状态查询
- ✅ **输入控制** - 点击、滑动、文本输入、按键事件
- ✅ **截图功能** - 全屏截图、区域截图
- ✅ **UI 解析** - 获取 UI 树、元素查找、OCR 识别
- ✅ **Mirroring** - 实时视频流、录屏
- ✅ **应用管理** - 启动、停止、应用列表
- ✅ **MCP 集成** - 可直接被 Cursor 等 AI 工具调用

## 🎯 控制方式

### 当前方案：ADB 命令控制

MirrorMcp 目前使用 **ADB（Android Debug Bridge）命令**来控制 Android 设备，无需在设备上安装任何应用。

#### 实现原理

```
Python 代码
    ↓
ADB 命令执行 (adb shell input tap x y)
    ↓
Android 系统 InputManager
    ↓
设备响应
```

#### 使用的 ADB 命令

- `input tap x y` - 点击
- `input swipe x1 y1 x2 y2 duration` - 滑动
- `input text "text"` - 文本输入
- `input keyevent keycode` - 按键事件
- `screencap -p` - 截图
- `uiautomator dump` - 获取 UI 树

#### 优点

- ✅ **无需安装应用** - 不需要在设备上安装任何应用
- ✅ **权限要求低** - 只需要 USB 调试权限
- ✅ **开箱即用** - 配置简单，用户体验好
- ✅ **实现简单** - 纯 Python 实现，无需 Android 开发
- ✅ **性能好** - 直接系统调用，延迟低

#### 使用要求

- Android 设备需要开启 **USB 调试**
- 通过 USB 或 TCP 连接到电脑
- 授权 USB 调试权限

### 未来计划：AccessibilityService 增强（可选）

为了提供更强大的功能，未来可能会支持 **AccessibilityService** 作为可选增强功能。

#### 功能增强

- 🔄 更详细的 UI 信息获取
- 🔄 系统事件监听
- 🔄 更细粒度的控制能力

#### 实现方式

- 需要安装 Android 应用（可选）
- 需要用户授权无障碍服务
- 作为 ADB 方案的补充，用户可选择使用

**注意：** AccessibilityService 功能仍在规划中，当前版本仅支持 ADB 方案。

## 🏗️ 技术架构

```
┌─────────────────────────────────────────┐
│         API Layer (FastAPI)             │
│  - REST API                              │
│  - MCP Server                            │
│  - WebSocket (实时流)                    │
└──────────────┬──────────────────────────┘
               │
┌──────────────▼──────────────────────────┐
│      Service Layer (业务逻辑)            │
│  - DeviceService / InputService          │
│  - MirrorService / UIService             │
│  - AppService / OCREngine                │
└──────────────┬──────────────────────────┘
               │
┌──────────────▼──────────────────────────┐
│      Core Layer (核心功能)               │
│  - DeviceManager / ADBExecutor           │
│  - InputController / StreamManager       │
│  - UIParser                              │
└──────────────┬──────────────────────────┘
               │
┌──────────────▼──────────────────────────┐
│      Adapter Layer (适配层)              │
│  - ADBAdapter / StreamAdapter            │
│  - DeviceAdapter (厂商适配)              │
└──────────────┬──────────────────────────┘
               │
┌──────────────▼──────────────────────────┐
│      Android Device (ADB)                │
└──────────────────────────────────────────┘
```

详细架构设计请参考 [ARCHITECTURE.md](./ARCHITECTURE.md)

## 📚 文档

- [PRD_V2.md](./PRD_V2.md) - 产品需求文档（优化版）
- [ARCHITECTURE.md](./ARCHITECTURE.md) - 架构设计文档
- [PRD_ANALYSIS.md](./PRD_ANALYSIS.md) - PRD 分析与优化建议

## 🚀 快速开始

### 安装

```bash
# 克隆项目
git clone https://github.com/yourusername/MirrorMcp.git
cd MirrorMcp

# 安装依赖
pip install -r requirements.txt
```

### 配置

1. 确保 Android 设备已开启 USB 调试
2. 连接设备到电脑
3. 运行 `adb devices` 确认设备已连接

### 使用

```python
from mirrormcp import MirrorMcp

# 初始化
mcp = MirrorMcp()

# 列出设备
devices = await mcp.list_devices()

# 连接设备
await mcp.connect(devices[0]['id'])

# 点击
await mcp.tap(devices[0]['id'], 100, 200)

# 截图
screenshot = await mcp.screenshot(devices[0]['id'])

# 获取 UI 树
ui_tree = await mcp.get_ui_tree(devices[0]['id'])
```

## 🔧 开发状态

项目正在开发中，当前阶段：

- ✅ PRD 和架构设计完成
- 🚧 核心功能开发中
- 📋 详细功能列表请参考 [PRD_V2.md](./PRD_V2.md)

## 📝 TODO

- [ ] 研究 AccessibilityService 作为可选增强功能的实现方案
- [ ] 设计 AccessibilityService 的架构和接口（作为 ADB 方案的补充）
- [ ] 实现 AccessibilityService Android 应用（可选功能）
- [ ] 集成 AccessibilityService 到主项目（支持 ADB 和 AccessibilityService 两种模式）
- [ ] 编写 AccessibilityService 的使用文档和配置说明

## 📄 许可证

MIT License

## 🤝 贡献

欢迎贡献！请查看 [CONTRIBUTING.md](./CONTRIBUTING.md)（待创建）了解详情。

---

**注意：** 本项目仍在开发中，API 可能会有变化。
