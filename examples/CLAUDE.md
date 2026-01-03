[根目录](../../CLAUDE.md) > **examples**

# Examples - 示例应用程序

## 模块职责

Examples模块包含了使用Parlant框架构建实际应用程序的完整示例。这些示例展示了如何创建AI代理、定义工具、设置对话旅程和行为指南，是学习和理解框架最佳实践的重要资源。

## 模块结构

```
examples/
├── healthcare.py              # 医疗保健AI代理示例
├── travel_voice_agent.py      # 旅行代理语音助手示例
└── [更多示例文件...]
```

## 入口与启动

### 示例文件说明

#### healthcare.py - 医疗保健AI代理
**功能**: 模拟医疗保健机构的AI助手，帮助患者预约挂号、查询化验结果等

**启动方式**:
```bash
python examples/healthcare.py
```

**主要功能**:
- 医疗预约安排
- 化验结果查询
- 保险公司信息
- 领域术语管理

#### travel_voice_agent.py - 旅行代理语音助手
**功能**: 模拟旅行代理机构的AI助手，帮助客户预订机票、查询预订状态等

**启动方式**:
```bash
python examples/travel_voice_agent.py
```

**主要功能**:
- 航班预订
- 预订状态查询
- 目的地信息
- 旅行政策咨询

## 对外接口

### 示例应用程序接口
每个示例都展示了以下Parlant框架的核心接口：

1. **代理创建接口**
   ```python
   agent = await server.create_agent(
       name="Agent Name",
       description="Agent description"
   )
   ```

2. **工具定义接口**
   ```python
   @tool
   async def function_name(context: ToolContext, param: type) -> ToolResult:
       # 工具实现
   ```

3. **旅程创建接口**
   ```python
   journey = await agent.create_journey(
       title="Journey Title",
       description="Journey description",
       conditions=["Trigger conditions"]
   )
   ```

4. **指南创建接口**
   ```python
   await agent.create_guideline(
       condition="Trigger condition",
       action="Action to take",
       tools=[tool_list]
   )
   ```

## 关键依赖与配置

### 依赖要求
- `parlant.sdk`: Parlant框架SDK
- `asyncio`: 异步编程支持
- `datetime`: 时间处理
- 其他Python标准库

### 配置要求
- 需要配置NLP服务（OpenAI、Anthropic等）
- 需要相应的API密钥和权限设置

### 环境变量
根据使用的NLP服务，可能需要设置：
- `OPENAI_API_KEY`: OpenAI API密钥
- `ANTHROPIC_API_KEY`: Anthropic API密钥
- 其他服务提供商的API密钥

## 数据模型

### 医疗保健示例数据模型
- **预约信息**: 时间、医生、科室
- **化验结果**: 报告内容、预后信息
- **保险信息**: 提供商列表、联系方式
- **医生信息**: 专长、坐诊时间

### 旅行代理示例数据模型
- **航班信息**: 航班号、时间、价格
- **预订信息**: 确认号、乘客信息
- **目的地信息**: 可选目的地、特色
- **政策信息**: 取消政策、行李规定

## 测试与质量

### 测试方法
1. **手动测试**: 直接运行示例文件
2. **交互测试**: 通过Web界面或API进行交互
3. **场景测试**: 测试各种对话场景和边界情况

### 质量标准
- 代码应该清晰易懂
- 注释应该充分详细
- 错误处理应该完善
- 用户体验应该友好

## 常见问题 (FAQ)

### Q: 如何运行这些示例？
A: 确保安装了Parlant框架和相应的依赖，然后直接运行Python文件。

### Q: 如何修改示例以适应自己的需求？
A: 可以复制示例文件，然后根据具体业务需求修改工具、旅程和指南。

### Q: 示例中使用的数据是真实的吗？
A: 不是，所有数据都是模拟的，仅用于演示目的。

### Q: 如何添加新的示例？
A: 创建新的Python文件，遵循现有示例的结构和模式。

### Q: 示例中使用的NLP服务可以更换吗？
A: 可以，通过修改启动参数或配置来更换NLP服务提供商。

## 最佳实践

### 1. 代理设计
- **清晰的职责定义**: 每个代理应该有明确的功能范围
- **友好的描述**: 提供清晰的代理描述和功能说明
- **合适的命名**: 使用有意义且易于理解的代理名称

### 2. 工具设计
- **单一职责**: 每个工具应该只做一件事
- **清晰的接口**: 定义清晰的输入参数和返回值
- **错误处理**: 包含适当的错误处理和边界情况

### 3. 旅程设计
- **线性主路径**: 设计清晰的主要对话流程
- **异常处理**: 考虑各种异常情况和用户输入
- **状态管理**: 合理设计对话状态和转换条件

### 4. 指南设计
- **具体条件**: 使用具体明确的触发条件
- **精确动作**: 定义清晰可执行的动作
- **工具集成**: 合理集成相关工具

## 示例扩展指南

### 创建新的示例
1. **定义业务场景**: 明确要解决的具体问题
2. **设计工具集合**: 确定需要的外部工具和API
3. **规划对话流程**: 设计主要和异常对话路径
4. **编写指南规则**: 定义各种情况下的行为规则
5. **测试和优化**: 进行全面测试并持续优化

### 示例模板
```python
import parlant.sdk as p
import asyncio
from datetime import datetime

# 定义工具
@p.tool
async def tool_function(context: p.ToolContext, param: type) -> p.ToolResult:
    # 工具实现
    pass

# 添加领域术语
async def add_domain_glossary(agent: p.Agent) -> None:
    # 术语定义
    pass

# 创建对话旅程
async def create_journey(server: p.Server, agent: p.Agent) -> p.Journey:
    # 旅程实现
    pass

async def main() -> None:
    async with p.Server() as server:
        agent = await server.create_agent(
            name="Agent Name",
            description="Agent description"
        )

        await add_domain_glossary(agent)
        await create_journey(server, agent)

        # 添加指南
        await agent.create_guideline(
            condition="condition",
            action="action",
            tools=[tool_function]
        )

if __name__ == "__main__":
    asyncio.run(main())
```

## 相关文件清单

### 示例文件
- `examples/healthcare.py` - 医疗保健AI代理
- `examples/travel_voice_agent.py` - 旅行代理语音助手

### 配置文件
- `parlant.toml` - Parlant配置文件（可选）
- 环境变量配置文件（.env）

### 相关文档
- `../src/parlant/core/CLAUDE.md` - 核心框架文档
- `../src/parlant/adapters/CLAUDE.md` - 适配器层文档
- `../../README.md` - 项目总体说明

## 变更记录 (Changelog)

### 2025-11-01 - 模块文档创建
- 完成examples模块的结构分析
- 创建示例应用文档
- 提供最佳实践指南

### 2025-10-15 - 示例更新
- 更新医疗保健示例，添加更多功能
- 改进旅行代理示例的用户体验
- 优化错误处理和日志记录

### 2025-09-30 - 新示例添加
- 添加旅行代理语音助手示例
- 改进医疗保健示例的对话流程
- 增强示例的可读性和可维护性

---

**注意事项**:
- 示例代码仅供学习和参考
- 生产环境使用时需要进行充分的测试和安全评估
- 定期更新示例以反映框架的最新功能和最佳实践