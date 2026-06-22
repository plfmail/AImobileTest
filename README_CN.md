---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: c493e645fbae5ac215cc8f69df2be424_934380bc6d2711f1a0095254002afed2
    ReservedCode1: 3CJT/XwRq3xJjZ14n+PkFQXzSSqyzrPg660NBBCst73XGOpvu/HAZmQ/UeasANpmnGMKFVZByfj5bATIJCpzTUUzNpRnWGuv30KsRcX4k25L0HzhjubWAqZGE/dXUj7QEg4bqHzWGqlq+NVPoyVA00SHFypaJs5tWltD48+eNPtQDrsa9071k7rhwGA=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: c493e645fbae5ac215cc8f69df2be424_934380bc6d2711f1a0095254002afed2
    ReservedCode2: 3CJT/XwRq3xJjZ14n+PkFQXzSSqyzrPg660NBBCst73XGOpvu/HAZmQ/UeasANpmnGMKFVZByfj5bATIJCpzTUUzNpRnWGuv30KsRcX4k25L0HzhjubWAqZGE/dXUj7QEg4bqHzWGqlq+NVPoyVA00SHFypaJs5tWltD48+eNPtQDrsa9071k7rhwGA=
---

# Mobile Tester Agent（移动测试智能体）

[![Kotlin](https://img.shields.io/badge/Kotlin-2.3.0-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![JDK](https://img.shields.io/badge/JDK-21-007396?logo=openjdk&logoColor=white)](https://adoptium.net)
[![Ktor](https://img.shields.io/badge/Ktor-3.1.3-087CFA?logo=ktor&logoColor=white)](https://ktor.io)
[![Koog](https://img.shields.io/badge/Koog-1.0.0-FF6F00)](https://docs.koog.ai)
[![Gradle](https://img.shields.io/badge/Gradle-8.11+-02303A?logo=gradle&logoColor=white)](https://gradle.org)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)](https://vitejs.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/maikotrindade/mobile-tester-agent/pulls)

面向 **Android、iOS 和 React Native** 的 AI 驱动 UI 测试自动化 —— 用自然语言编写测试场景，让由 [Koog](https://docs.koog.ai) 驱动的 LLM 智能体操控真实设备或模拟器。

![ai-agentic-mobile-tester (1)](https://github.com/user-attachments/assets/2042cf29-4207-4959-a6c1-e5d0c7d7e373)

---

## 快速开始

**前置条件：** JDK 21、Android Platform Tools（`adb`）、Node 18+（用于仪表盘）、一个 LLM API Key（DeepSeek、Gemini、Claude、OpenRouter 或本地 Ollama）。

```bash
# 1. 配置环境变量
cp .env.example .env          # 然后至少填入一个 LLM Key 和 HOME_PATH

# 2. 一键启动：后端（:8080）+ 仪表盘（:5173）+ 打开浏览器
./start.sh

# —— 或者分别启动 ——
./gradlew run                                  # 仅后端
cd web && npm install && npm run dev           # 仅仪表盘
```

触发一个测试场景：

```bash
curl -X POST http://localhost:8080/run-test \
  -H "Content-Type: application/json" \
  -d '{
    "goal": "验证登录流程",
    "packageName": "com.example.myapp",
    "steps": [
      "点击登录",
      "输入用户名 test@example.com",
      "输入密码 hunter2",
      "点击提交",
      "验证个人资料页面可见"
    ]
  }'
```

> `packageName` 是待测应用的平台原生标识符 —— Android 包名、iOS Bundle ID 或 React Native 应用的 Bundle。由调用方提供（或在仪表盘的 **设置 → 应用标识符** 字段中设置）；没有硬编码的默认值。

完整教程：[docs/getting-started.md](docs/getting-started.md)。

---

## 架构

Kotlin/Ktor 服务器接收测试场景，Koog `AIAgent` 逐步推理，平台感知的工具层操控目标设备。

```mermaid
flowchart LR
    U[用户] -->|编写场景| FE[Web 仪表盘<br/>React + Vite]
    FE -->|POST /run-test| API[Ktor HTTP API]
    API --> AGENT[MobileTestAgent<br/>Koog AIAgent]
    AGENT <-->|推理| LLM[(LLM<br/>DeepSeek / Gemini /<br/>Claude / OpenRouter / Ollama)]
    AGENT -->|工具调用| TOOLS[MobileTestTools<br/>平台感知层]
    TOOLS --> AND[Android<br/>设备 / 模拟器]
    TOOLS --> IOS[iOS<br/>设备 / 模拟器]
    TOOLS --> RN[React Native<br/>运行在 Android 或 iOS 上]
    AGENT -->|结果| API
    API -->|JSON| FE
    FE -.->|场景| FS[(Firebase Firestore)]
```

详细设计文档位于 [docs/](docs/)：

| 文档 | 涵盖内容 |
|------|----------|
| [架构设计](docs/architecture.md) | 运行时拓扑、请求生命周期、模块图 |
| [入门指南](docs/getting-started.md) | 前置条件、环境变量、首次测试运行 |
| [HTTP API](docs/api.md) | `POST /run-test`、`POST /stop-test`、`POST /config` 的请求体与错误处理 |
| [AI 智能体](docs/ai-agent.md) | 策略图、系统提示词、LLM 执行器 |
| [工具目录](docs/tools.md) | 完整的 `MobileTestTools` 目录及 ADB/UiAutomator 工具说明 |
| [前端（Web）](docs/frontend.md) | React 19 + Vite 仪表盘、主题、国际化、Firestore |
| [依赖清单](docs/dependencies.md) | 后端与前端使用的所有第三方库 |

---

## 参考资料

* [Koog 文档](https://docs.koog.ai) — 驱动 LLM ↔ 工具循环的智能体框架
* [使用 Koog 和 Kotlin 构建 AI 移动测试智能体](https://maikotrindade.com/ai/kotlin/android/development/agents/2025/08/19/building-agentic-ai-mobile-tester-koog-kotlin.html) — 本项目背后的博客文章
* [mobile-tester-agent-sample-app](https://github.com/maikotrindade/mobile-tester-agent-sample-app) — 用于测试的示例 Android 应用
* [如何真正测试自主 AI 智能体](https://maikotrindade.com/ai-agents/testing/2026/05/20/testing-autonomous-ai-agents.html)

---

## 许可证

基于 [MIT License](LICENSE) 发布。© 2026 Maiko Trindade。
*（内容由AI生成，仅供参考）*
