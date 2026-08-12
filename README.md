# InterviewGuide - 智能 AI 面试平台

<div align="center">

基于 Spring AI 构建的智能面试与 RAG 知识库系统，覆盖简历分析、模拟面试、知识库问答、语音面试和多模型配置。

[![Java](https://img.shields.io/badge/Java-25-E76F00?logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1.0-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Spring AI](https://img.shields.io/badge/Spring%20AI-2.0.0-6DB33F)](https://spring.io/projects/spring-ai)
[![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?logo=postgresql&logoColor=white)](https://github.com/pgvector/pgvector)
[![License](https://img.shields.io/badge/License-AGPL--3.0-blue)](LICENSE)

[快速开始](#快速开始) · [核心功能](#核心功能) · [技术亮点](#技术亮点) · [项目结构](#项目结构)

</div>

## 项目简介

InterviewGuide 是一个面向求职训练场景的 AI 应用项目。用户可以上传 PDF、DOCX 或 TXT 简历，由系统异步完成内容提取和 AI 分析；也可以进行文字/语音模拟面试、管理个人知识库，并基于知识库进行 RAG 问答和专项面试。

项目采用前后端分离架构，后端负责业务编排、AI 调用、异步任务和数据持久化，前端提供简历、面试、知识库及模型设置等交互页面。

## 核心功能

- **简历分析**：多格式上传、Apache Tika 内容提取、SHA-256 去重、异步 AI 分析与 PDF 报告导出。
- **模拟面试**：Skill 驱动出题、多方向面试、智能追问、分批评估和结构化报告。
- **RAG 知识库**：文档分块、1024 维向量化、pgvector HNSW 索引、Query Rewrite 和动态 TopK/minScore。
- **知识库专项面试**：根据知识库异步生成题目，支持题库管理、容量校验、作答和统一评估。
- **异步任务**：基于 Redis Stream 处理简历分析、知识库向量化和面试评估，支持状态流转与失败重试。
- **语音面试**：WebSocket 实时通信，接入 DashScope ASR/TTS，支持实时字幕、暂停恢复和流式回答。
- **多模型配置**：支持 DashScope、Kimi、DeepSeek、GLM、LM Studio 等 OpenAI 兼容 Provider。
- **面试日程**：解析面试邀请并提供日历、状态和提醒管理。

## 技术亮点

### 1. 稳定的结构化 AI 输出

封装统一的 `StructuredOutputInvoker`，集中处理模型 JSON 解析失败、错误信息回填和修复型重试，避免各业务模块重复实现重试逻辑。

### 2. 可调节的 RAG 检索策略

使用 PostgreSQL + pgvector 统一存储业务数据和向量数据。检索前结合对话上下文进行 Query Rewrite，并根据查询长度动态调整 TopK 和 minScore，过滤低相关内容，降低无关上下文对生成结果的干扰。

### 3. Redis Stream 异步处理

抽象 Producer/Consumer 模板，将耗时的 LLM 和向量化任务移出同步请求链路。接口快速返回任务状态，消费者负责执行、重试和更新处理结果。

### 4. 多格式文件安全处理

基于 Apache Tika 检测并解析 PDF、DOCX、TXT 文件，结合 MIME、扩展名、内容清洗、大小限制和 SHA-256 哈希，减少伪造文件、解析噪音和重复 AI 调用。

### 5. 长面试记录分批评估

将长面试记录按批次评估，再执行总结归并；单个批次失败时使用降级结果，避免一次模型调用失败导致整份报告不可用。

## 系统架构

```mermaid
flowchart LR
  U[React 前端] -->|HTTP / SSE / WebSocket| B[Spring Boot 后端]
  B --> DB[(PostgreSQL + pgvector)]
  B --> R[(Redis / Redis Stream)]
  B --> S[(RustFS / S3)]
  B --> AI[DashScope / OpenAI 兼容模型]
  R --> W[异步消费者]
  W --> DB
  W --> S
  W --> AI
```

## 技术栈

| 层级 | 技术 |
| --- | --- |
| 后端 | Java 25、Spring Boot 4.1、Spring AI 2.0、Spring Data JPA |
| 数据 | PostgreSQL 16、pgvector、Flyway、Redis、Redisson |
| AI/RAG | DashScope、OpenAI 兼容接口、HNSW、Query Rewrite |
| 文件 | Apache Tika、RustFS/S3、iText 8 |
| 前端 | React 18、TypeScript 5.6、Vite 5、Tailwind CSS 4 |
| 工程 | Gradle 9、Docker Compose、Swagger/OpenAPI、Actuator |

## 快速开始

### 环境要求

- JDK 25（Gradle Toolchain 可自动下载）
- Docker Desktop
- Node.js 18+
- pnpm 10.26.2（可通过 Corepack 使用）

### 1. 克隆项目

```bash
git clone https://github.com/ezgSEZF/SpringAI-RAG-.git
cd SpringAI-RAG-
```

### 2. 配置环境变量

复制根目录的 `.env.example` 为 `.env`，敏感信息只写入 `.env`，不要提交到 Git。

Windows PowerShell：

```powershell
Copy-Item .env.example .env
```

macOS/Linux：

```bash
cp .env.example .env
```

至少需要检查以下配置：

```dotenv
# 阿里云百炼 DashScope API Key
AI_BAILIAN_API_KEY=你的_API_Key

# 必须是固定的随机密钥，后续不要随意更换
APP_AI_CONFIG_ENCRYPTION_KEY=你的随机密钥

# 与 docker-compose.dev.yml 的默认值保持一致
POSTGRES_PASSWORD=123456
APP_STORAGE_ACCESS_KEY=rustfsadmin
APP_STORAGE_SECRET_KEY=rustfsadmin
```

PowerShell 生成 32 字节随机加密密钥：

```powershell
$bytes = New-Object byte[] 32
$rng = [Security.Cryptography.RandomNumberGenerator]::Create()
$rng.GetBytes($bytes)
[Convert]::ToBase64String($bytes)
$rng.Dispose()
```

将输出的完整字符串（包括末尾可能存在的 `=`）填入 `APP_AI_CONFIG_ENCRYPTION_KEY`。

### 3. 启动基础设施

启动 PostgreSQL + pgvector、Redis 和 RustFS：

```powershell
docker compose -f docker-compose.dev.yml up -d
docker compose -f docker-compose.dev.yml ps
```

正常情况下，三个容器都应显示为 `healthy`：

| 服务 | 地址 | 默认账号 | 默认密码 |
| --- | --- | --- | --- |
| PostgreSQL | `localhost:5432` | `postgres` | `123456` |
| Redis | `localhost:6379` | - | - |
| RustFS API | `http://localhost:9000` | `rustfsadmin` | `rustfsadmin` |
| RustFS 控制台 | `http://localhost:9001` | `rustfsadmin` | `rustfsadmin` |

数据库结构由 Flyway 在后端启动时自动迁移，pgvector 扩展和 `vector_store` 表不需要手动创建。

### 4. 启动后端

Windows PowerShell：

```powershell
.\gradlew.bat :app:bootRun
```

macOS/Linux：

```bash
./gradlew :app:bootRun
```

启动成功后访问：

- 健康检查：<http://localhost:8080/actuator/health>
- Swagger：<http://localhost:8080/swagger-ui.html>
- OpenAPI JSON：<http://localhost:8080/v3/api-docs>

### 5. 启动前端

打开新的终端：

```powershell
cd frontend
corepack enable
pnpm.cmd install
pnpm.cmd run dev
```

访问 <http://localhost:5173>。

如果 PowerShell 禁止执行 `pnpm.ps1`，使用上面的 `pnpm.cmd` 即可。

## 常用命令

```powershell
# 查看依赖容器状态
docker compose -f docker-compose.dev.yml ps

# 停止容器（保留数据卷）
docker compose -f docker-compose.dev.yml down

# 后端编译
.\gradlew.bat :app:compileJava

# 后端测试
.\gradlew.bat :app:test --no-daemon

# 前端构建
cd frontend
pnpm.cmd run build
```

> `docker compose ... down -v` 会删除数据库、Redis 和 RustFS 数据卷，请谨慎执行。

## 项目结构

```text
interview-guide/
├── app/
│   └── src/main/
│       ├── java/interview/guide/
│       │   ├── common/            # AI、异步、限流、配置和统一响应
│       │   ├── infrastructure/    # 文件、S3、Redis、导出和映射
│       │   └── modules/           # 简历、面试、知识库等业务模块
│       └── resources/
│           ├── db/migration/      # Flyway 数据库迁移
│           ├── prompts/           # StringTemplate Prompt 模板
│           └── skills/            # Skill 驱动的面试配置
├── frontend/                      # React 前端
├── docker-compose.dev.yml         # 本地开发依赖
├── docker-compose.yml             # 完整容器化部署
├── .env.example                   # 环境变量示例
└── README.md
```

## 效果展示

| 简历分析 | 模拟面试 |
| --- | --- |
| ![简历分析](https://oss.javaguide.cn/xingqiu/pratical-project/interview-guide/page-resume-upload-analysis.png) | ![模拟面试](https://oss.javaguide.cn/xingqiu/pratical-project/interview-guide/page-mock-interview.png) |

| 知识库管理 | RAG 问答 |
| --- | --- |
| ![知识库管理](https://oss.javaguide.cn/xingqiu/pratical-project/interview-guide/page-knowledge-base-management.png) | ![RAG 问答](https://oss.javaguide.cn/xingqiu/pratical-project/interview-guide/page-qa-assistant.png) |

## 常见问题

### 后端提示 `Connection to localhost:5432 refused`

确认 Docker Desktop 已启动，并检查 PostgreSQL 是否健康：

```powershell
docker compose -f docker-compose.dev.yml ps postgres
```

### 后端提示 `Port 8080 was already in use`

说明已有程序占用 8080 端口。可以关闭旧的后端进程，或者临时指定新端口：

```powershell
.\gradlew.bat :app:bootRun --args='--server.port=8081'
```

### 简历一直显示“分析中”

检查 Redis 容器是否健康，并查看后端日志中 Redis Stream Consumer 和模型调用是否报错。

### RustFS 上传失败

确认 `.env` 中的 `APP_STORAGE_ACCESS_KEY`、`APP_STORAGE_SECRET_KEY` 与 RustFS 登录凭证一致，并检查 `interview-guide` Bucket 是否能够自动创建。

## 开源说明

本仓库基于开源 InterviewGuide 项目进行学习和二次开发，感谢原项目作者及所有贡献者。请保留必要的版权与来源说明，不要将他人的工作错误表述为个人独立完成。

本项目采用 [GNU AGPL-3.0](LICENSE) 许可证。通过网络向用户提供修改后的服务时，需要按照许可证要求提供对应源代码。
