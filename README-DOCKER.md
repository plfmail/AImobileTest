# Docker 容器化部署指南（Windows + 宿主机 ADB Server）

## 架构

```
┌──────────────────────────────────────────────┐
│  Windows 宿主机                               │
│                                              │
│  adb -a -P 5037 nodaemon server  ← TCP:5037  │
│       │ USB                                   │
│  ┌────▼─────┐  ┌─────────┐                   │
│  │ 手机 1    │  │ 手机 2   │  ...             │
│  └──────────┘  └─────────┘                   │
│                                              │
│  ┌────────────────────────────────────┐      │
│  │  Docker Container                  │      │
│  │  ANDROID_ADB_SERVER_ADDRESS=       │      │
│  │    host.docker.internal            │      │
│  │       │                            │      │
│  │  adb client ──TCP:5037──► 宿主机   │      │
│  │  Ktor server :8080                 │      │
│  └────────────────────────────────────┘      │
└──────────────────────────────────────────────┘
```

## 前置条件

| 组件 | 版本要求 | 说明 |
|------|---------|------|
| Docker Desktop | 最新 | WSL2 后端 |
| Android Platform Tools | 最新 | `adb.exe` 必须在 PATH 中 |
| USB 连接的 Android 设备 | — | 已开启 USB 调试 |

## 快速启动

```powershell
cd F:\项目管理\mobile-tester-agent-main

# 1. 配置 API Key（仅首次）
copy .env.example .env
notepad .env   # 填入至少一个 LLM API Key

# 2. 一键启动
.\start-docker.ps1
```

> 首次执行策略限制时运行：`Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`

## 手动启动（分步）

```powershell
# Step 1: 启动宿主机 ADB Server（TCP 模式）
adb kill-server
adb -a -P 5037 nodaemon server

# 另开一个终端↓

# Step 2: 确认设备在线
adb -P 5037 devices

# Step 3: 构建 & 启动容器
docker compose up -d --build

# Step 4: 验证容器内 ADB 联通
docker exec mobile-tester-agent adb devices

# Step 5: 打开前端
start http://localhost:5173
```

## 关闭 & 清理

```powershell
# 停止容器
docker compose down

# 恢复 ADB 为 USB 模式（可选）
adb kill-server
adb start-server
```

## 如果容器内 ADB 看不到设备

```powershell
# 检查防火墙：放行 TCP 5037
netsh advfirewall firewall add rule name="ADB-Server" dir=in action=allow protocol=TCP localport=5037

# 检查 ADB server 是否正在监听
netstat -an | findstr "5037"

# 重启 ADB server
adb kill-server
adb -a -P 5037 nodaemon server
```

## 环境变量说明

| 变量 | 值 | 作用 |
|------|-----|------|
| `ANDROID_ADB_SERVER_ADDRESS` | `host.docker.internal` | 容器内 adb 客户端连接宿主机 |
| `ANDROID_ADB_SERVER_PORT` | `5037` | ADB 服务端口 |
| `HOME_PATH` | `/app/output`（容器内） | 截图/录屏输出目录，映射到 `./output/` |

## 文件结构

```
新增/修改的文件：
├── Dockerfile          ← 运行时安装 android-tools-adb
├── docker-compose.yml  ← 添加 ADB 环境变量 + extra_hosts + 卷挂载
├── start-docker.ps1    ← Windows 一键启动脚本（新增）
├── README-DOCKER.md    ← 本文档（新增）
└── output/             ← 截图/录屏输出目录（自动创建）
```
