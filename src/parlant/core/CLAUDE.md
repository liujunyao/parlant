[根目录](../../../CLAUDE.md) > [src](../../) > [parlant](../) > **core**

# Core Framework - 核心框架模块

## 模块职责

Core模块是Parlant框架的核心业务逻辑层，实现了六边形架构中的核心领域逻辑。该模块包含AI代理的对话引擎、应用模块、领域服务和数据持久化等核心组件。

## 模块结构

```
src/parlant/core/
├── agents.py                 # 代理实体和服务
├── sessions.py               # 会话管理
├── application.py            # 应用程序上下文
├── app_modules/              # 应用模块
│   ├── agents.py            # 代理应用模块
│   ├── sessions.py          # 会话应用模块
│   ├── services.py          # 服务应用模块
│   ├── guidelines.py        # 指南应用模块
│   ├── journeys.py          # 旅程应用模块
│   ├── capabilities.py      # 能力应用模块
│   ├── canned_responses.py  # 预设响应应用模块
│   ├── context_variables.py # 上下文变量应用模块
│   ├── customers.py         # 客户应用模块
│   ├── glossary.py          # 词汇表应用模块
│   ├── evaluations.py       # 评估应用模块
│   ├── relationships.py     # 关系应用模块
│   └── tags.py              # 标签应用模块
├── engines/                  # 对话引擎
│   └── alpha/               # Alpha对话引擎
│       ├── engine.py        # 引擎主类
│       ├── message_generator.py # 消息生成器
│       ├── hooks.py         # 引擎钩子
│       ├── guideline_matching/ # 指南匹配
│       ├── tool_calling/    # 工具调用
│       └── ...             # 其他引擎组件
├── services/                 # 领域服务
│   ├── indexing/           # 索引服务
│   └── tools/              # 工具服务
├── persistence/             # 数据持久化
├── common/                  # 通用组件
└── emissions.py             # 事件发射
```

## 入口与启动

### 主要入口文件
- **`application.py`**: 应用程序的主要入口点，定义了Application类作为所有应用模块的容器
- **`agents.py`**: 代理的核心逻辑实现
- **`sessions.py`**: 会话管理的核心实现

### 核心类说明

#### Application类
```python
class Application:
    def __init__(
        self,
        agent_module: AgentModule,
        session_module: SessionModule,
        service_module: ServiceModule,
        # ... 其他模块
    ) -> None:
        self.agents = agent_module
        self.sessions = session_module
        # ...
```

Application类作为依赖注入容器，整合了所有应用模块。

## 对外接口

### 核心接口
1. **Agent相关接口**
   - `AgentStore`: 代理存储和管理
   - `Agent`: 代理实体定义

2. **Session相关接口**
   - `SessionStore`: 会话存储和管理
   - `Session`: 会话实体定义

3. **引擎接口**
   - `Engine`: 对话引擎抽象接口
   - `AlphaEngine`: Alpha引擎的具体实现

### API模式
所有核心接口都遵循以下模式：
- Store接口用于数据持久化
- Entity接口定义领域实体
- Module接口提供应用层服务

## 关键依赖与配置

### 内部依赖
- 依赖`lagom`容器进行依赖注入
- 使用`asyncio`进行异步处理
- 集成OpenTelemetry进行可观测性

### 外部依赖
- NLP服务（通过适配器层）
- 数据库存储（通过适配器层）
- 向量数据库（通过适配器层）

### 配置要求
- 需要配置NLP服务提供商
- 需要配置数据存储后端
- 需要配置日志和监控系统

## 数据模型

### 核心实体
1. **Agent**: AI代理的基本定义
   - id: 唯一标识符
   - name: 代理名称
   - description: 代理描述
   - max_engine_iterations: 最大引擎迭代次数

2. **Session**: 对话会话
   - id: 会话ID
   - customer_id: 客户ID
   - agent_id: 代理ID
   - creation_utc: 创建时间

3. **Guideline**: 行为指南
   - condition: 触发条件
   - action: 执行动作
   - tools: 相关工具列表

4. **Journey**: 对话旅程
   - states: 状态定义
   - transitions: 状态转换
   - conditions: 触发条件

### 存储策略
- 使用JSON文件作为默认存储（开发环境）
- 支持MongoDB作为生产环境存储
- 向量数据使用ChromaDB或内存存储

## 测试与质量

### 测试结构
```
tests/core/
├── conftest.py              # 测试配置和fixtures
├── test_application.py      # 应用程序测试
├── test_agents.py          # 代理测试
├── test_sessions.py        # 会话测试
├── engines/
│   └── alpha/              # Alpha引擎测试
├── stable/                 # 稳定特性测试
└── unstable/               # 实验性特性测试
```

### 测试策略
- **单元测试**: 每个核心组件都有对应的单元测试
- **集成测试**: 测试组件间的集成
- **特性测试**: 使用BDD风格的特性测试
- **性能测试**: 引擎性能和并发测试

### 质量工具
- **MyPy**: 严格类型检查
- **Ruff**: 代码格式化和linting
- **Pytest**: 测试框架
- **Coverage**: 测试覆盖率

## 常见问题 (FAQ)

### Q: 如何添加新的应用模块？
A: 创建新的模块类，继承相应的基类，并在Application类中添加依赖注入配置。

### Q: Alpha引擎的工作原理是什么？
A: Alpha引擎通过指南匹配、工具调用和消息生成等步骤，实现智能对话管理。

### Q: 如何扩展对话引擎？
A: 实现Engine接口，或者继承AlphaEngine并重写特定方法。

### Q: 数据迁移如何处理？
A: 使用bin/prepare_migration.py工具进行数据迁移。

## 相关文件清单

### 核心文件
- `src/parlant/core/application.py` - 应用程序主类
- `src/parlant/core/agents.py` - 代理核心逻辑
- `src/parlant/core/sessions.py` - 会话核心逻辑
- `src/parlant/core/engines/alpha/engine.py` - Alpha对话引擎

### 应用模块
- `src/parlant/core/app_modules/agents.py` - 代理应用模块
- `src/parlant/core/app_modules/sessions.py` - 会话应用模块
- `src/parlant/core/app_modules/guidelines.py` - 指南应用模块

### 测试文件
- `tests/core/conftest.py` - 测试配置
- `tests/core/test_application.py` - 应用程序测试
- `tests/core/engines/alpha/` - 引擎测试

## 变更记录 (Changelog)

### 2025-11-01 - 模块文档创建
- 完成core模块的结构分析
- 识别关键组件和接口
- 创建模块文档和导航

### 2025-10-15 - Alpha引擎优化
- 改进指南匹配算法
- 优化工具调用机制
- 增强错误处理

---

**注意事项**:
- 修改核心引擎时需要充分测试
- 遵循六边形架构原则
- 保持向后兼容性
- 及时更新相关测试