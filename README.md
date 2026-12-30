## 张龙 · gragon

![Java](https://img.shields.io/badge/Java-8%20%7C%2017%20%7C%2021-1f4e79?style=flat-square)
![Spring](https://img.shields.io/badge/Spring_Boot_%2F_Cloud-backend-2d6a4f?style=flat-square)
![Energy IoT](https://img.shields.io/badge/Energy_IoT-MQTT_%C2%B7_Modbus_%C2%B7_VPP-334155?style=flat-square)
![Location](https://img.shields.io/badge/Shenzhen-China-475569?style=flat-square)

高级 Java 后端 / 能源物联网云平台交付工程师，11 年 Java 后端研发与端到端系统交付经验，现居深圳。

近 4 年专注新能源与物联网云平台（户用/工商业储能、BMS、充电站、虚拟电厂 VPP），带过 10+ 人研发团队（含嵌入式），擅长设备协议接入、多品牌硬件与厂商云 API 适配、生产部署及线上疑难排障；日常结合 Claude Code / Codex 进行工程提效与自动化验收。

---

### 核心技术栈

| 方向 | 常用技术与实践 |
| --- | --- |
| **Java 后端** | Java 8 / 17 / 21、Spring Boot、Spring Cloud、MyBatis-Plus / Flex、RuoYi-Vue-Plus、Sa-Token、OIDC / JWT / Webhook |
| **数据与中间件** | MySQL（执行计划 / 索引与慢查询调优）、PostgreSQL、TimescaleDB、Redis / Redisson、RabbitMQ、MinIO |
| **物联网与能源** | MQTT、Modbus RTU / TCP、RS485、WebSocket、SSE；多品牌逆变器 / 储能云 API 抽象与硬件联调；了解 IEC-104 |
| **运维与工程** | Linux 线上排障（日志 / 线程堆栈 / 内存）、Docker / Compose、Nginx、K3s、Vue 3 + Element Plus、大模型 HTTP API 集成 |

---

### 代表项目与开源工具

> 任职期间的公司生产代码不在此公开；下面均为个人独立构建并开源的代表作品（新能源物联网平台 + AI 工程工具链 + 端侧工具）。

| 项目 | 技术栈 | 一句话说明 |
| --- | --- | --- |
| **[energy-ems-v2](https://github.com/ZDragon17/energy-ems-v2)** | Java 21 / Spring Boot / Vue 3 | **源枢能源管理平台（AGPL-3.0）**：储能/光储充电站一站式运营平台，覆盖 MQTT/Modbus/IEC-104/OCPP 接入、TimescaleDB 遥测落库、真实计费账单闭环、三级告警责任链、VPP 结算与多租户隔离 |
| **[dsh-agent-pack](https://github.com/ZDragon17/dsh-agent-pack)** | JavaScript | 多 Agent CLI 蜂群/狼群编排调度台（DSH 插件）：真实探活、实测能力路由、verify/fix 闭环、异源复审与任务账本逐字续跑 |
| **[oh-my-llm](https://github.com/ZDragon17/oh-my-llm)** | TypeScript | 多后端 Agentic 编程 CLI：兼容 OpenAI / Anthropic 双协议，危险操作默认拒绝，内置会话、沙箱与后台任务 |
| **[oh-my-claude](https://github.com/ZDragon17/oh-my-claude)** | Shell | 基于中国传统文化隐喻设计的 Claude Code 多角色编排插件（5 ★） |
| **[claude-config](https://github.com/ZDragon17/claude-config)** | Rules / Workflow | 跨 Agent（Claude Code / Codex）通用规则与护栏体系：危险操作硬卡点、上下文守卫与 Loop Engineering 实践 |
| **[jump-rope-kids](https://github.com/ZDragon17/jump-rope-kids)** | Kotlin | 免费、无广告、纯离线的儿童 Android 跳绳计数器，基于 CameraX 与 MediaPipe Pose 端侧姿态识别 |

---

### 工程习惯

- **先定边界再写代码**：把接口契约、权限校验与异常路径放在动手之前，少靠事后救火。
- **编译过不等于可用**：改动以可复现测试、真实数据与线上日志为验收依据，拒绝拍脑袋结论。
- **AI 做杠杆，人握卡尺**：用多模型与编程 Agent 放大交付效率，靠独立验证、异源复审与人工卡点守住底线。

---

<sub>其余历史公开仓库多为早期技术调研与源码学习 fork。欢迎交流 Java 后端、能源物联网云平台架构与 AI 工程落地实践。</sub>
