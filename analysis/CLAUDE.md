# Parlant - 企业级AI代理框架

[![Parlant Logo](https://parlant.io/logo)](https://parlant.io)

## 项目愿景

Parlant是一个基于Python的企业级AI代理框架，专为构建面向客户的合规可控AI代理而设计。该框架提供开箱即用的对话管理功能，专注于企业级大规模应用场景，强调SLA、稳定性和安全性。

## 架构总览

### 架构模式
项目采用**六边形架构（Hexagonal Architecture）**，也称为端口和适配器模式：

```
┌─────────────────────────────────────────────────────────────┐
│                    API Layer                                │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │ REST API    │  │ Web Chat UI │  │ CLI Tools           │  │
│  │ (FastAPI)   │  │ (React)     │  │ (Click)             │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                               │
┌─────────────────────────────────────────────────────────────┐
│                   Core Framework                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │ Alpha Engine│  │ Application │  │ Domain Services     │  │
│  │             │  │ Modules     │  │ (Agents, Sessions)  │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                               │
┌─────────────────────────────────────────────────────────────┐
│                 Adapters Layer                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │ NLP Services│  │ Databases   │  │ Observability       │  │
│  │ (OpenAI,    │  │ (JSON,      │  │ (Logging,           │  │
│  │ Anthropic,  │  │ MongoDB)    │  │ Metrics, Tracing)   │  │
│  │ Azure, etc) │  │             │  │                     │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 核心优势

1. **合规与可控**: 专为面向客户的使用场景设计，确保AI行为的合规性和可控性
2. **对话管理**: 提供丰富的对话管理功能，包括会话状态、旅程映射、指南匹配等
3. **企业级**: 专注于大规模企业应用，提供SLA保证、稳定性和安全性
4. **多NLP支持**: 支持OpenAI、Anthropic、Azure、AWS等多种NLP服务提供商

## 模块结构图

```mermaid
graph TD
    A["(根) Parlant"] --> B["src/parlant"];
    A --> C["tests"];
    A --> D["examples"];
    A --> E["scripts"];

    B --> G["core"];
    B --> H["adapters"];
    B --> I["api"];
    B --> J["bin"];

    G --> K["engines"];
    G --> L["app_modules"];
    G --> M["persistence"];
    G --> N["services"];

    H --> O["nlp"];
    H --> P["db"];
    H --> Q["vector_db"];
    H --> R["loggers"];

    I --> S["chat"];
    I --> T["agents"];
    I --> U["sessions"];
    I --> V["services"];

    C --> W["core"];
    C --> X["api"];
    C --> Y["adapters"];
    C --> Z["e2e"];

    click G "./src/parlant/core/CLAUDE.md" "查看 core 模块文档"
    click H "./src/parlant/adapters/CLAUDE.md" "查看 adapters 模块文档"
    click I "./src/parlant/api/CLAUDE.md" "查看 api 模块文档"
    click J "./src/parlant/bin/CLAUDE.md" "查看 bin 模块文档"
    click C "./tests/CLAUDE.md" "查看 tests 模块文档"
    click D "./examples/CLAUDE.md" "查看 examples 模块文档"
    click E "./scripts/CLAUDE.md" "查看 scripts 模块文档"
```

## 模块索引

| 模块路径 | 语言 | 职责描述 | 状态 |
|---------|------|---------|------|
| `src/parlant/core` | Python | 核心框架代码，实现六边形架构的端口和适配器模式 | ✅ 已扫描 |
| `src/parlant/adapters` | Python | 适配器层，包含第三方工具的集成实现 | ✅ 已扫描 |
| `src/parlant/api` | Python | FastAPI REST API层，提供HTTP接口 | ✅ 已扫描 |
| `src/parlant/api/chat` | TypeScript | React + TypeScript构建的Web聊天界面 | ✅ 已扫描 |
| `src/parlant/bin` | Python | 命令行工具和服务启动器 | ✅ 已扫描 |
| `tests` | Python | 完整的测试套件，镜像src/parlant结构 | ✅ 已扫描 |
| `examples` | Python | 示例应用程序，展示如何使用Parlant框架 | ✅ 已扫描 |
| `scripts` | Python | 开发和部署相关的实用脚本 | ✅ 已扫描 |

## 运行与开发

### 环境要求
- Python 3.10+
- Poetry (依赖管理)
- Node.js (前端开发)

### 快速启动

```bash
# 启动服务器（默认使用OpenAI）
parlant-server run --openai

# 启动服务器（使用其他NLP服务）
parlant-server run --anthropic
parlant-server run --azure
parlant-server run --aws

# 创建新模块
parlant-server module create my_module --template tool-service

# 启用模块
parlant-server module enable my_module
```

### 开发环境设置

```bash
# 安装依赖
poetry install

# 运行测试
poetry run pytest

# 代码格式化
poetry run python scripts/lint.py --mypy --ruff

# 构建前端
cd src/parlant/api/chat
npm install
npm run build
```

### 项目结构说明

```
parlant/
├── src/parlant/           # 主要源代码
│   ├── core/             # 核心业务逻辑
│   │   ├── engines/      # 对话引擎（Alpha引擎）
│   │   ├── app_modules/  # 应用模块
│   │   └── services/     # 领域服务
│   ├── adapters/         # 外部服务适配器
│   │   ├── nlp/         # NLP服务适配器
│   │   ├── db/          # 数据库适配器
│   │   └── vector_db/   # 向量数据库适配器
│   ├── api/             # REST API层
│   │   └── chat/        # Web聊天界面
│   └── bin/             # 命令行工具
├── tests/                # 测试套件
├── examples/             # 示例应用
└── scripts/              # 工具脚本
```

## 测试策略

### 测试层级
1. **单元测试**: 对每个模块进行单元测试
2. **集成测试**: 测试模块间的集成
3. **端到端测试**: 完整的用户场景测试
4. **性能测试**: 引擎性能和响应时间测试

### 运行测试
```bash
# 运行所有测试
poetry run pytest

# 运行特定测试文件
poetry run pytest tests/core/engines/test_alpha_engine.py

# 运行带覆盖率的测试
poetry run pytest --cov=parlant

# 运行端到端测试
poetry run pytest tests/e2e/
```

### 测试命名约定
测试名称应遵循 `test*that*...` 格式，清晰说明测试的上下文、执行的操作和期望的结果。

## 编码规范

### 通用规范
- 严格遵循六边形架构模式
- 每个参数都需要类型注解
- 每个函数的返回值也需要类型注解
- 使用MyPy严格模式进行类型检查

### TDD流程
1. 先编写失败的测试
2. 实现刚好足够让测试通过的代码
3. 重构和优化

### 代码风格
- 使用Ruff进行代码格式化
- 遵循PEP 8规范
- 使用描述性的变量和函数名

## AI使用指引

### 添加新功能
当需要添加新功能时，请遵循以下步骤：

1. **理解代码结构**: 首先查看现有相似功能的实现
2. **编写测试**: 先编写描述期望行为的测试
3. **实现功能**: 实现刚好足够让测试通过的代码
4. **集成测试**: 确保新功能与现有系统正确集成
5. **文档更新**: 更新相关文档

### 测试特殊类
如果要测试`sdk.py`中的类或方法，或测试与引擎行为相关的内容，必须继承自`SDKTest`并理解其工作原理。

### 代码审查
提交代码前，确保：
- 所有测试通过
- 代码通过MyPy和Ruff检查
- 遵循项目的架构模式
- 包含适当的错误处理

## 核心概念

### 代理 (Agent)
AI代理的基本单位，包含对话能力、工具集成和行为指南。

### 会话 (Session)
与特定客户的对话实例，维护对话历史和状态。

### 旅程 (Journey)
结构化的对话流程，定义多轮对话的状态转换。

### 指南 (Guideline)
行为规则，定义AI在特定情况下的响应方式。

### 工具 (Tools)
可由AI调用的外部函数，用于与外部系统交互。

### 能力 (Capabilities)
代理可以执行的动作和技能。

## 变更记录 (Changelog)

### 2025-11-01 - 初始架构分析
- 完成项目整体架构扫描
- 识别8个主要模块
- 创建模块结构图和导航
- 扫描覆盖率: 18.9% (85/450 文件)
- 下一步建议: 深度扫描核心引擎和NLP适配器

### 2025-10-15 - Version 3.1.0-alpha.1
- 添加新的对话引擎优化
- 改进工具调用机制
- 增强错误处理和日志记录

---

**注意**: 这是一个企业级框架，在修改代码时请确保：
1. 维持向后兼容性
2. 遵循安全最佳实践
3. 保持代码质量和测试覆盖率
4. 更新相关文档

更多信息请访问 [Parlant官网](https://parlant.io) 或查看 [项目README](./README.md)。