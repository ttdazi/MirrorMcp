# 架构设计文档

## 📐 系统架构概览

### 整体架构图

```
┌─────────────────────────────────────────────────────────────┐
│                     客户端层 (Client Layer)                   │
├─────────────────────────────────────────────────────────────┤
│  Cursor (MCP)  │  Python SDK  │  REST API  │  WebSocket     │
└────────────┬──────────────────┬──────────────┬──────────────┘
             │                  │              │
             ▼                  ▼              ▼
┌─────────────────────────────────────────────────────────────┐
│                    API 网关层 (API Gateway)                  │
├─────────────────────────────────────────────────────────────┤
│  FastAPI Server                                             │
│  ├── REST Endpoints                                         │
│  ├── MCP Server (SSE/WebSocket)                            │
│  ├── WebSocket Server (实时流)                              │
│  └── 认证与授权                                              │
└────────────┬────────────────────────────────────────────────┘
             │
┌────────────▼────────────────────────────────────────────────┐
│                  服务层 (Service Layer)                       │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │DeviceService │  │InputService  │  │MirrorService │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │UIService     │  │AppService    │  │OCREngine     │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└────────────┬────────────────────────────────────────────────┘
             │
┌────────────▼────────────────────────────────────────────────┐
│                   核心层 (Core Layer)                         │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────────────────────────────────────────────┐   │
│  │           DeviceManager (设备管理器)                  │   │
│  │  - 设备连接池                                          │   │
│  │  - 设备状态管理                                        │   │
│  │  - 自动重连                                            │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │           ADBExecutor (ADB执行器)                      │   │
│  │  - 命令执行队列                                        │   │
│  │  - 结果解析                                            │   │
│  │  - 错误处理                                            │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │        InputController (输入控制器)                    │   │
│  │  - 坐标转换                                            │   │
│  │  - 事件序列化                                          │   │
│  │  - 多指触控                                            │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │         StreamManager (流媒体管理器)                   │   │
│  │  - H.264编码                                          │   │
│  │  - 帧缓冲                                              │   │
│  │  - 多路流管理                                          │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │           UIParser (UI解析器)                          │   │
│  │  - XML解析                                            │   │
│  │  - JSON转换                                            │   │
│  │  - 元素查找                                            │   │
│  └──────────────────────────────────────────────────────┘   │
└────────────┬────────────────────────────────────────────────┘
             │
┌────────────▼────────────────────────────────────────────────┐
│                  适配层 (Adapter Layer)                       │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ ADBAdapter   │  │StreamAdapter │  │DeviceAdapter │     │
│  │ (USB/TCP)    │  │(H.264/FFmpeg)│  │(厂商适配)     │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└────────────┬────────────────────────────────────────────────┘
             │
┌────────────▼────────────────────────────────────────────────┐
│                  Android 设备层                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 🏗️ 模块详细设计

### 1. API 层 (API Layer)

#### 1.1 FastAPI Server

**职责：**
- 提供 RESTful API
- 处理 HTTP 请求/响应
- 请求验证和错误处理
- API 文档自动生成

**关键组件：**
```python
# src/mirrormcp/api/server.py
from fastapi import FastAPI, WebSocket
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI(
    title="MirrorMcp API",
    version="1.0.0",
    description="AI-Controlled Android Mirroring & Input Controller"
)

# CORS 配置
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

**API 路由结构：**
```
/api/v1/
  ├── /devices          # 设备管理
  │   ├── GET /         # 列出设备
  │   ├── POST /{id}/connect  # 连接设备
  │   └── DELETE /{id}  # 断开设备
  ├── /input            # 输入控制
  │   ├── POST /tap
  │   ├── POST /swipe
  │   └── POST /input_text
  ├── /screenshot       # 截图
  │   ├── GET /{device_id}
  │   └── POST /{device_id}/region
  ├── /ui               # UI解析
  │   ├── GET /{device_id}/tree
  │   └── POST /{device_id}/find
  ├── /mirroring        # 流媒体
  │   ├── POST /{device_id}/start
  │   ├── DELETE /{device_id}/stop
  │   └── GET /{device_id}/stream
  └── /apps             # 应用管理
      ├── GET /{device_id}
      └── POST /{device_id}/launch
```

#### 1.2 MCP Server

**职责：**
- 实现 Model Context Protocol
- 提供工具调用接口
- SSE/WebSocket 通信

**实现方式：**
```python
# src/mirrormcp/api/mcp_server.py
from mcp import Server
from mcp.types import Tool, TextContent

class MirrorMcpServer:
    def __init__(self):
        self.server = Server("mirrormcp")
        self._register_tools()
    
    def _register_tools(self):
        """注册所有MCP工具"""
        tools = [
            Tool(
                name="list_devices",
                description="列出所有连接的Android设备",
                inputSchema={...}
            ),
            Tool(
                name="tap",
                description="在指定坐标点击",
                inputSchema={...}
            ),
            # ... 更多工具
        ]
        self.server.list_tools = lambda: tools
```

#### 1.3 WebSocket Server

**职责：**
- 实时视频流传输
- 设备状态推送
- 双向通信

---

### 2. 服务层 (Service Layer)

#### 2.1 DeviceService

**职责：**
- 设备连接管理
- 设备状态查询
- 设备信息获取

**接口定义：**
```python
class DeviceService:
    async def list_devices(self) -> List[DeviceInfo]:
        """列出所有设备"""
        
    async def connect(self, device_id: str) -> DeviceConnection:
        """连接设备"""
        
    async def disconnect(self, device_id: str) -> None:
        """断开设备"""
        
    async def get_info(self, device_id: str) -> DeviceInfo:
        """获取设备信息"""
        
    async def get_screen_size(self, device_id: str) -> ScreenSize:
        """获取屏幕尺寸"""
```

#### 2.2 InputService

**职责：**
- 输入事件封装
- 坐标转换
- 事件序列化

**接口定义：**
```python
class InputService:
    async def tap(self, device_id: str, x: int, y: int) -> Result:
        """点击"""
        
    async def swipe(
        self, 
        device_id: str, 
        x1: int, y1: int, 
        x2: int, y2: int, 
        duration: int = 300
    ) -> Result:
        """滑动"""
        
    async def input_text(self, device_id: str, text: str) -> Result:
        """输入文本"""
        
    async def key_event(self, device_id: str, keycode: int) -> Result:
        """按键事件"""
```

#### 2.3 MirrorService

**职责：**
- 流媒体管理
- 视频编码
- 帧处理

**接口定义：**
```python
class MirrorService:
    async def start_stream(
        self, 
        device_id: str, 
        quality: str = "medium"
    ) -> StreamInfo:
        """启动流媒体"""
        
    async def stop_stream(self, device_id: str) -> None:
        """停止流媒体"""
        
    async def get_frame(self, device_id: str) -> Frame:
        """获取当前帧"""
        
    async def record(
        self, 
        device_id: str, 
        duration: int, 
        output_path: str
    ) -> Result:
        """录屏"""
```

#### 2.4 UIService

**职责：**
- UI树获取
- 元素查找
- 选择器解析

**接口定义：**
```python
class UIService:
    async def get_ui_tree(self, device_id: str) -> UITree:
        """获取UI树"""
        
    async def find_element(
        self, 
        device_id: str, 
        selector: Selector
    ) -> Optional[UIElement]:
        """查找元素"""
        
    async def wait_for_element(
        self, 
        device_id: str, 
        selector: Selector, 
        timeout: int = 10
    ) -> UIElement:
        """等待元素出现"""
```

#### 2.5 AppService

**职责：**
- 应用管理
- 应用信息获取
- 应用控制

**接口定义：**
```python
class AppService:
    async def list_apps(self, device_id: str) -> List[AppInfo]:
        """列出应用"""
        
    async def launch_app(
        self, 
        device_id: str, 
        package: str
    ) -> Result:
        """启动应用"""
        
    async def get_current_activity(
        self, 
        device_id: str
    ) -> ActivityInfo:
        """获取当前Activity"""
```

#### 2.6 OCREngine

**职责：**
- OCR识别
- 文本提取
- 多引擎支持

**接口定义：**
```python
class OCREngine:
    def __init__(self, engine: str = "tesseract"):
        """初始化OCR引擎"""
        
    async def recognize(
        self, 
        image: Image, 
        languages: List[str] = ["en"]
    ) -> OCRResult:
        """识别文本"""
        
    async def recognize_region(
        self, 
        image: Image, 
        region: Region, 
        languages: List[str]
    ) -> OCRResult:
        """识别区域文本"""
```

---

### 3. 核心层 (Core Layer)

#### 3.1 DeviceManager

**职责：**
- 设备连接池管理
- 设备状态监控
- 自动重连机制

**实现要点：**
```python
class DeviceManager:
    def __init__(self):
        self._devices: Dict[str, DeviceConnection] = {}
        self._connection_pool: ConnectionPool = ConnectionPool()
        self._health_checker: HealthChecker = HealthChecker()
    
    async def connect(self, device_id: str) -> DeviceConnection:
        """连接设备（支持连接池复用）"""
        if device_id in self._devices:
            return self._devices[device_id]
        
        connection = await self._connection_pool.acquire(device_id)
        self._devices[device_id] = connection
        
        # 启动健康检查
        self._health_checker.monitor(device_id, connection)
        
        return connection
    
    async def disconnect(self, device_id: str) -> None:
        """断开设备"""
        if device_id in self._devices:
            connection = self._devices.pop(device_id)
            await connection.close()
            await self._connection_pool.release(device_id)
```

**连接池设计：**
- 最大连接数限制
- 连接复用
- 超时管理
- 自动清理

#### 3.2 ADBExecutor

**职责：**
- ADB命令执行
- 结果解析
- 错误处理
- 命令队列

**实现要点：**
```python
class ADBExecutor:
    def __init__(self, device_id: str):
        self.device_id = device_id
        self._command_queue: asyncio.Queue = asyncio.Queue()
        self._executor: ThreadPoolExecutor = ThreadPoolExecutor()
    
    async def execute(
        self, 
        command: str, 
        timeout: int = 30
    ) -> CommandResult:
        """执行ADB命令"""
        # 命令验证（白名单检查）
        if not self._is_safe_command(command):
            raise SecurityError(f"Dangerous command: {command}")
        
        # 添加到队列
        future = asyncio.Future()
        await self._command_queue.put((command, future, timeout))
        
        # 等待执行结果
        return await future
    
    def _is_safe_command(self, command: str) -> bool:
        """检查命令安全性"""
        dangerous_patterns = [
            'rm -rf', 'format', 'dd if=', 
            'mkfs', 'fdisk', 'wipe'
        ]
        return not any(pattern in command for pattern in dangerous_patterns)
```

**命令队列设计：**
- 异步执行
- 超时控制
- 重试机制
- 结果缓存

#### 3.3 InputController

**职责：**
- 输入事件生成
- 坐标转换
- 多指触控

**实现要点：**
```python
class InputController:
    def __init__(self, device_id: str, screen_size: ScreenSize):
        self.device_id = device_id
        self.screen_size = screen_size
        self._adb = ADBExecutor(device_id)
    
    async def tap(self, x: int, y: int) -> Result:
        """点击"""
        # 坐标验证
        if not self._is_valid_coordinate(x, y):
            raise ValueError(f"Invalid coordinates: ({x}, {y})")
        
        # 执行点击
        command = f"input tap {x} {y}"
        return await self._adb.execute(command)
    
    async def swipe(
        self, 
        x1: int, y1: int, 
        x2: int, y2: int, 
        duration: int = 300
    ) -> Result:
        """滑动"""
        command = f"input swipe {x1} {y1} {x2} {y2} {duration}"
        return await self._adb.execute(command)
    
    async def input_text(self, text: str) -> Result:
        """输入文本"""
        # 转义特殊字符
        escaped_text = self._escape_text(text)
        command = f"input text '{escaped_text}'"
        return await self._adb.execute(command)
```

#### 3.4 StreamManager

**职责：**
- 视频流管理
- H.264编码
- 帧缓冲

**实现要点：**
```python
class StreamManager:
    def __init__(self, device_id: str):
        self.device_id = device_id
        self._stream_process: Optional[Process] = None
        self._frame_buffer: asyncio.Queue = asyncio.Queue(maxsize=10)
        self._quality: str = "medium"
    
    async def start_stream(self, quality: str = "medium") -> StreamInfo:
        """启动流媒体"""
        self._quality = quality
        
        # 启动screenrecord进程
        self._stream_process = await self._start_screenrecord()
        
        # 启动帧读取任务
        asyncio.create_task(self._read_frames())
        
        return StreamInfo(
            device_id=self.device_id,
            stream_url=f"ws://localhost:8000/stream/{self.device_id}",
            quality=quality
        )
    
    async def _read_frames(self):
        """读取视频帧"""
        while self._stream_process:
            frame = await self._decode_frame()
            if not self._frame_buffer.full():
                await self._frame_buffer.put(frame)
    
    async def get_frame(self) -> Optional[Frame]:
        """获取当前帧"""
        try:
            return await asyncio.wait_for(
                self._frame_buffer.get(), 
                timeout=1.0
            )
        except asyncio.TimeoutError:
            return None
```

**流媒体实现方案：**

1. **方案A：使用screenrecord + FFmpeg**
   ```bash
   adb shell screenrecord --bit-rate 8000000 --time-limit 3600 /sdcard/stream.mp4
   # 实时读取并转码
   ```

2. **方案B：使用scrcpy的流（需要逆向）**
   - 复用scrcpy的编码逻辑
   - 提取H.264流

3. **方案C：使用minicap（需要root）**
   - 高性能截图
   - 实时帧流

**推荐：方案A（兼容性最好）**

#### 3.5 UIParser

**职责：**
- XML解析
- JSON转换
- 元素查找

**实现要点：**
```python
class UIParser:
    def __init__(self, device_id: str):
        self.device_id = device_id
        self._adb = ADBExecutor(device_id)
        self._cache: Optional[UITree] = None
        self._cache_time: Optional[datetime] = None
    
    async def get_ui_tree(self, use_cache: bool = True) -> UITree:
        """获取UI树"""
        # 检查缓存（1秒内有效）
        if use_cache and self._cache:
            if (datetime.now() - self._cache_time).seconds < 1:
                return self._cache
        
        # 执行uiautomator dump
        await self._adb.execute("uiautomator dump /sdcard/window_dump.xml")
        
        # 拉取XML文件
        xml_content = await self._pull_xml()
        
        # 解析XML
        tree = self._parse_xml(xml_content)
        
        # 更新缓存
        self._cache = tree
        self._cache_time = datetime.now()
        
        return tree
    
    def _parse_xml(self, xml_content: str) -> UITree:
        """解析XML为UITree"""
        root = ET.fromstring(xml_content)
        return self._parse_node(root)
    
    def _parse_node(self, node: ET.Element) -> UIElement:
        """递归解析节点"""
        bounds = self._parse_bounds(node.get("bounds", ""))
        
        return UIElement(
            text=node.get("text", ""),
            resource_id=node.get("resource-id", ""),
            class_name=node.get("class", ""),
            bounds=bounds,
            clickable=node.get("clickable", "false") == "true",
            children=[self._parse_node(child) for child in node]
        )
    
    async def find_element(
        self, 
        selector: Selector
    ) -> Optional[UIElement]:
        """查找元素"""
        tree = await self.get_ui_tree()
        return self._search_tree(tree, selector)
    
    def _search_tree(
        self, 
        element: UIElement, 
        selector: Selector
    ) -> Optional[UIElement]:
        """递归搜索树"""
        if self._match_selector(element, selector):
            return element
        
        for child in element.children:
            result = self._search_tree(child, selector)
            if result:
                return result
        
        return None
```

---

### 4. 适配层 (Adapter Layer)

#### 4.1 ADBAdapter

**职责：**
- ADB协议封装
- USB/TCP连接
- 设备差异适配

**实现要点：**
```python
class ADBAdapter:
    def __init__(self, device_id: str):
        self.device_id = device_id
        self._connection_type = self._detect_connection_type()
    
    def _detect_connection_type(self) -> ConnectionType:
        """检测连接类型"""
        if ":" in self.device_id:
            return ConnectionType.TCP
        return ConnectionType.USB
    
    async def execute_command(self, command: str) -> str:
        """执行ADB命令"""
        full_command = f"adb -s {self.device_id} {command}"
        process = await asyncio.create_subprocess_shell(
            full_command,
            stdout=asyncio.subprocess.PIPE,
            stderr=asyncio.subprocess.PIPE
        )
        stdout, stderr = await process.communicate()
        
        if process.returncode != 0:
            raise ADBError(f"Command failed: {stderr.decode()}")
        
        return stdout.decode()
```

#### 4.2 StreamAdapter

**职责：**
- 视频流适配
- 编码参数配置
- 帧格式转换

#### 4.3 DeviceAdapter

**职责：**
- 厂商ROM适配
- Android版本差异处理
- 功能降级

**实现要点：**
```python
class DeviceAdapter:
    def __init__(self, device_info: DeviceInfo):
        self.device_info = device_info
        self._manufacturer = device_info.manufacturer
        self._android_version = device_info.android_version
    
    def adapt_command(self, command: str) -> str:
        """适配命令（处理厂商差异）"""
        # MIUI特殊处理
        if self._manufacturer == "Xiaomi":
            return self._adapt_miui_command(command)
        
        # ColorOS特殊处理
        if self._manufacturer == "OPPO":
            return self._adapt_coloros_command(command)
        
        return command
    
    def _adapt_miui_command(self, command: str) -> str:
        """MIUI命令适配"""
        # MIUI可能需要特殊权限
        if "uiautomator" in command:
            return f"su -c '{command}'"
        return command
```

---

## 🔄 数据流设计

### 1. 设备连接流程

```
Client Request
    │
    ▼
API Layer (FastAPI)
    │
    ▼
DeviceService
    │
    ▼
DeviceManager
    │
    ├─► 检查连接池
    │
    ├─► 创建新连接
    │
    ├─► ADBAdapter.connect()
    │
    ├─► 验证设备
    │
    └─► 返回连接对象
```

### 2. 输入事件流程

```
Client: tap(x, y)
    │
    ▼
InputService.tap()
    │
    ├─► 坐标验证
    │
    ├─► InputController.tap()
    │
    ├─► ADBExecutor.execute("input tap x y")
    │
    ├─► ADBAdapter执行命令
    │
    └─► 返回结果
```

### 3. 截图流程

```
Client: screenshot(device_id)
    │
    ▼
ScreenshotService.screenshot()
    │
    ├─► ADBExecutor.execute("screencap -p")
    │
    ├─► 获取二进制数据
    │
    ├─► 转换为PIL Image
    │
    ├─► Base64编码
    │
    └─► 返回JSON响应
```

### 4. UI树获取流程

```
Client: get_ui_tree(device_id)
    │
    ▼
UIService.get_ui_tree()
    │
    ├─► 检查缓存
    │
    ├─► ADBExecutor.execute("uiautomator dump")
    │
    ├─► ADBAdapter.pull("/sdcard/window_dump.xml")
    │
    ├─► UIParser.parse_xml()
    │
    ├─► 转换为JSON
    │
    └─► 返回UITree
```

### 5. 流媒体流程

```
Client: start_stream(device_id)
    │
    ▼
MirrorService.start_stream()
    │
    ├─► StreamManager.start()
    │
    ├─► 启动screenrecord进程
    │
    ├─► 创建帧读取任务
    │
    ├─► FFmpeg解码H.264
    │
    ├─► 帧缓冲队列
    │
    └─► WebSocket推送帧
```

---

## 🗄️ 数据模型设计

### 核心数据模型

```python
# src/mirrormcp/models/device.py
from pydantic import BaseModel
from typing import Optional, List
from enum import Enum

class DeviceStatus(str, Enum):
    ONLINE = "online"
    OFFLINE = "offline"
    UNAUTHORIZED = "unauthorized"

class DeviceInfo(BaseModel):
    id: str
    status: DeviceStatus
    model: Optional[str] = None
    manufacturer: Optional[str] = None
    android_version: Optional[str] = None
    screen_width: Optional[int] = None
    screen_height: Optional[int] = None
    sdk_version: Optional[int] = None

class ScreenSize(BaseModel):
    width: int
    height: int
    density: float

# src/mirrormcp/models/ui.py
class UIElement(BaseModel):
    text: str
    resource_id: str
    class_name: str
    bounds: List[int]  # [x1, y1, x2, y2]
    clickable: bool
    children: List['UIElement'] = []

class UITree(BaseModel):
    root: UIElement
    timestamp: float

class Selector(BaseModel):
    text: Optional[str] = None
    resource_id: Optional[str] = None
    class_name: Optional[str] = None
    bounds: Optional[List[int]] = None

# src/mirrormcp/models/result.py
class Result(BaseModel):
    success: bool
    data: Optional[dict] = None
    error_code: Optional[str] = None
    message: Optional[str] = None
```

---

## 🔒 安全设计

### 1. 命令白名单

```python
ALLOWED_COMMANDS = [
    "input tap",
    "input swipe",
    "input text",
    "input keyevent",
    "screencap",
    "uiautomator dump",
    "pm list packages",
    "dumpsys window",
    "am start",
    "am force-stop",
    # ... 更多安全命令
]

DANGEROUS_PATTERNS = [
    "rm -rf",
    "format",
    "dd if=",
    "mkfs",
    "fdisk",
    "wipe",
    "erase"
]
```

### 2. 输入验证

- 坐标范围检查
- 文本长度限制
- 特殊字符转义
- 命令注入防护

### 3. 权限管理

- API密钥认证
- 设备访问控制
- 操作日志记录

---

## 📊 性能优化策略

### 1. 异步并发

- 所有I/O操作使用async/await
- 设备操作并行执行
- 连接池复用

### 2. 缓存策略

- UI树缓存（1秒）
- 设备信息缓存（5分钟）
- 截图缓存（可选）

### 3. 资源管理

- 及时释放连接
- 流媒体资源清理
- 临时文件自动删除

### 4. 批处理

- ADB命令批处理
- 批量截图
- 批量元素查找

---

## 🧪 测试策略

### 1. 单元测试

- 每个Service独立测试
- Mock ADB响应
- 覆盖率 ≥ 80%

### 2. 集成测试

- 真实设备/模拟器测试
- 端到端流程测试
- 多设备并发测试

### 3. 性能测试

- 延迟测试
- 并发压力测试
- 内存泄漏检测

---

## 📦 部署方案

### 1. 本地开发

```bash
pip install -e .
python -m mirrormcp.api.server
```

### 2. Docker部署

```dockerfile
FROM python:3.10-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "-m", "mirrormcp.api.server"]
```

### 3. PyPI发布

```bash
python -m build
twine upload dist/*
```

---

## 🔄 扩展性设计

### 1. 插件系统

```python
class Plugin:
    def register(self, app: FastAPI):
        """注册插件到应用"""
        pass

class OCRPlugin(Plugin):
    def register(self, app: FastAPI):
        app.add_api_route("/ocr/custom", self.custom_ocr)
```

### 2. 配置驱动

- YAML配置文件
- 环境变量支持
- 动态配置更新

### 3. 多语言支持

- 国际化（i18n）
- 多语言OCR
- 错误消息本地化

---

## 📝 总结

这个架构设计提供了：

1. ✅ **清晰的分层** - API/Service/Core/Adapter
2. ✅ **模块化设计** - 高内聚低耦合
3. ✅ **异步并发** - 高性能处理
4. ✅ **可扩展性** - 插件化、配置驱动
5. ✅ **安全性** - 命令白名单、输入验证
6. ✅ **可测试性** - 易于单元测试和集成测试

该架构可以支持：
- MCP集成（Cursor）
- REST API
- Python SDK
- Web前端
- 多设备并发

