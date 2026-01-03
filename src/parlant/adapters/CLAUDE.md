[根目录](../../../CLAUDE.md) > [src](../../) > [parlant](../) > **adapters**

# Adapters Layer - 适配器层模块

## 模块职责

Adapters模块是Parlant框架的适配器层，实现了六边形架构中的端口和适配器模式。该模块负责与外部系统和服务进行集成，包括NLP服务、数据库、向量数据库、日志系统、监控指标和分布式追踪等。

## 模块结构

```
src/parlant/adapters/
├── nlp/                      # NLP服务适配器
│   ├── openai_service.py     # OpenAI服务适配器
│   ├── anthropic_service.py  # Anthropic服务适配器
│   ├── azure_service.py      # Azure OpenAI服务适配器
│   ├── aws_service.py        # AWS Bedrock服务适配器
│   ├── gemini_service.py     # Google Gemini服务适配器
│   ├── cerebras_service.py   # Cerebras服务适配器
│   ├── deepseek_service.py   # DeepSeek服务适配器
│   ├── together_service.py   # Together AI服务适配器
│   ├── litellm_service.py    # LiteLLM统一接口适配器
│   ├── ollama_service.py     # Ollama本地服务适配器
│   ├── hugging_face.py       # Hugging Face服务适配器
│   ├── common.py             # NLP服务通用接口
│   └── ...                  # 其他NLP服务适配器
├── db/                       # 数据库适配器
│   ├── json_file.py          # JSON文件存储适配器
│   ├── mongo_db.py           # MongoDB适配器
│   └── transient.py          # 内存临时存储适配器
├── vector_db/                # 向量数据库适配器
│   ├── chroma.py             # ChromaDB适配器
│   └── transient.py          # 内存向量数据库适配器
├── loggers/                  # 日志系统适配器
│   ├── opentelemetry.py      # OpenTelemetry日志适配器
│   └── websocket.py          # WebSocket日志适配器
├── meter/                    # 监控指标适配器
│   └── opentelemetry.py      # OpenTelemetry指标适配器
└── tracing/                  # 分布式追踪适配器
    └── opentelemetry.py      # OpenTelemetry追踪适配器
```

## 入口与启动

### 主要适配器类

#### NLP服务适配器
所有NLP服务适配器都实现以下通用接口：
```python
class NLPService:
    def __init__(self, logger: Logger, meter: Meter) -> None
    async def get_embedder(self) -> Embedder
    async def get_schematic_generator(self, schema: type) -> SchematicGenerator
    async def generate_completion(self, messages: list[Message]) -> str
```

#### 数据库适配器
数据库适配器实现数据持久化接口：
```python
class DocumentDatabase:
    async def create_document(self, collection: str, document: dict) -> str
    async def read_document(self, collection: str, document_id: str) -> dict
    async def update_document(self, collection: str, document_id: str, document: dict) -> None
    async def delete_document(self, collection: str, document_id: str) -> None
```

## 对外接口

### NLP服务接口

#### 支持的NLP服务提供商
1. **OpenAI**: GPT系列模型
2. **Anthropic**: Claude系列模型
3. **Azure OpenAI**: Azure托管的OpenAI服务
4. **AWS Bedrock**: Amazon的托管AI服务
5. **Google Gemini**: Google的生成式AI服务
6. **Cerebras**: Cerebras的AI推理服务
7. **DeepSeek**: DeepSeek的AI模型服务
8. **Together AI**: 多种开源模型的统一接口
9. **LiteLLM**: 多种LLM服务的统一接口
10. **Ollama**: 本地部署的开源模型
11. **Hugging Face**: Hugging Face模型服务

#### 使用示例
```python
# 使用OpenAI服务
from parlant.adapters.nlp.openai_service import OpenAIService

service = OpenAIService(logger, meter)
embedder = await service.get_embedder()
```

### 数据库接口

#### 支持的数据库类型
1. **JSON文件**: 轻量级文件存储（开发和测试）
2. **MongoDB**: 文档数据库（生产环境）
3. **内存存储**: 临时数据存储

### 向量数据库接口

#### 支持的向量数据库
1. **ChromaDB**: 开源向量数据库
2. **内存向量数据库**: 临时向量存储

### 可观测性接口

#### 日志系统
- **OpenTelemetry**: 结构化日志和分布式追踪
- **WebSocket**: 实时日志传输

#### 监控指标
- **OpenTelemetry**: 标准化指标收集

#### 分布式追踪
- **OpenTelemetry**: 请求链路追踪

## 关键依赖与配置

### NLP服务依赖
根据选择的NLP服务，需要安装相应的依赖包：

```bash
# OpenAI
pip install parlant[openai]

# Anthropic
pip install parlant[anthropic]

# Azure
pip install parlant[azure]

# AWS
pip install parlant[aws]

# Google Gemini
pip install parlant[gemini]

# 其他服务...
```

### 数据库依赖
```bash
# MongoDB支持
pip install parlant[mongo]

# ChromaDB支持
pip install parlant[chroma]
```

### 环境变量配置
```bash
# OpenAI
OPENAI_API_KEY=your_openai_api_key

# Anthropic
ANTHROPIC_API_KEY=your_anthropic_api_key

# Azure OpenAI
AZURE_API_KEY=your_azure_api_key
AZURE_ENDPOINT=your_azure_endpoint

# AWS Bedrock
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
AWS_REGION=your_aws_region

# MongoDB (可选)
MONGODB_URI=your_mongodb_connection_string
```

## 数据模型

### NLP服务数据模型
- **消息模型**: 标准化的对话消息格式
- **嵌入向量**: 文本向量化表示
- **生成请求**: 结构化的生成请求参数

### 数据库数据模型
- **文档模型**: 统一的JSON文档格式
- **集合模型**: 文档集合的组织结构
- **查询模型**: 标准化的查询接口

### 向量数据库数据模型
- **向量模型**: 高维向量数据
- **元数据模型**: 向量关联的元数据
- **相似度模型**: 向量相似度计算

## 测试与质量

### 测试结构
```
tests/adapters/
├── nlp/                      # NLP适配器测试
├── db/                       # 数据库适配器测试
├── vector_db/                # 向量数据库测试
└── ...
```

### 测试策略
- **单元测试**: 每个适配器的独立功能测试
- **集成测试**: 适配器与外部服务的集成测试
- **模拟测试**: 使用模拟对象测试适配器行为
- **性能测试**: 适配器性能和响应时间测试

### 质量保证
- **接口一致性**: 确保所有适配器实现统一接口
- **错误处理**: 完善的错误处理和恢复机制
- **配置验证**: 配置参数的验证和默认值处理

## 常见问题 (FAQ)

### Q: 如何添加新的NLP服务适配器？
A: 创建新的适配器类，实现NLPService接口，并添加到服务初始化器列表中。

### Q: 如何在不同环境间切换存储后端？
A: 通过配置或环境变量选择不同的数据库适配器。

### Q: 如何处理NLP服务的配额限制？
A: 适配器内置了重试和错误处理机制，可以处理临时性错误和配额限制。

### Q: 向量数据库的性能如何优化？
A: 可以根据数据规模选择合适的向量数据库，并调整索引和搜索参数。

### Q: 如何监控适配器的性能？
A: 使用OpenTelemetry适配器收集指标和追踪信息。

## 最佳实践

### 1. 适配器设计
- **接口一致性**: 所有适配器实现相同的接口
- **错误处理**: 统一的错误处理和重试机制
- **配置管理**: 灵活的配置和默认值处理

### 2. 性能优化
- **连接池**: 合理使用连接池管理外部连接
- **缓存策略**: 实现适当的缓存机制
- **批量操作**: 支持批量操作以提高效率

### 3. 可观测性
- **结构化日志**: 使用结构化日志记录关键事件
- **指标收集**: 收集关键性能指标
- **分布式追踪**: 实现端到端的请求追踪

## 扩展指南

### 添加新的NLP服务适配器
1. **创建适配器类**: 继承或实现NLPService接口
2. **实现核心方法**: 实现embedder、generator等核心方法
3. **添加配置支持**: 添加环境变量和配置支持
4. **注册适配器**: 将适配器添加到服务初始化器
5. **编写测试**: 编写完整的单元测试和集成测试

### 添加新的数据库适配器
1. **实现数据库接口**: 实现DocumentDatabase接口
2. **处理连接管理**: 实现连接池和错误处理
3. **添加迁移支持**: 支持数据迁移和版本升级
4. **性能优化**: 实现索引和查询优化

## 相关文件清单

### NLP适配器
- `src/parlant/adapters/nlp/common.py` - NLP服务通用接口
- `src/parlant/adapters/nlp/openai_service.py` - OpenAI适配器
- `src/parlant/adapters/nlp/anthropic_service.py` - Anthropic适配器

### 数据库适配器
- `src/parlant/adapters/db/json_file.py` - JSON文件存储
- `src/parlant/adapters/db/mongo_db.py` - MongoDB适配器

### 向量数据库适配器
- `src/parlant/adapters/vector_db/chroma.py` - ChromaDB适配器

### 可观测性适配器
- `src/parlant/adapters/loggers/opentelemetry.py` - OpenTelemetry日志
- `src/parlant/adapters/meter/opentelemetry.py` - OpenTelemetry指标
- `src/parlant/adapters/tracing/opentelemetry.py` - OpenTelemetry追踪

## 变更记录 (Changelog)

### 2025-11-01 - 模块文档创建
- 完成adapters模块的结构分析
- 识别所有适配器类型和接口
- 创建适配器文档和使用指南

### 2025-10-15 - 新适配器添加
- 添加DeepSeek和ModelScope服务适配器
- 改进LiteLLM适配器的兼容性
- 优化向量数据库性能

### 2025-09-30 - 可观测性增强
- 增强OpenTelemetry集成
- 改进日志格式和结构
- 添加更多性能指标

---

**注意事项**:
- 添加新适配器时需要保持接口一致性
- 充分测试适配器的错误处理和恢复能力
- 定期更新适配器以支持最新的外部服务API
- 关注适配器的性能影响和资源使用