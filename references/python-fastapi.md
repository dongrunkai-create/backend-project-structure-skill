# Python FastAPI 后端结构

适用于 AI 服务、Agent 服务、RAG 服务等 Python 后端。

## 目录树

```
Project/
├── config/              # YAML 配置文件
├── api/
│   ├── router.py        # APIRouterManager，统一注册路由
│   └── routers/
│       ├── v1/          # 版本化路由 /api/v1/*
│       │   ├── agents.py
│       │   ├── chat.py
│       │   ├── health.py
│       │   ├── tools.py
│       │   └── knowledge.py
│       └── agents_router.py  # 旧版兼容路由 /api/*
├── shared/
│   ├── config/          # Pydantic BaseSettings 配置模型
│   ├── utils/
│   │   ├── response.py  # 统一 APIResponse / ErrorResponse
│   │   └── validation.py
│   ├── exceptions.py
│   └── logging_config.py
├── middleware/
│   └── request_context.py  # 从 Go 后端 Header 提取用户上下文
├── my_agent/            # LangChain Agent 实现
│   ├── base_agent.py
│   ├── deepseek_agent.py
│   ├── tool_agent.py
│   └── multi_agent_manager.py
├── rag/                 # RAG 服务：向量数据库与检索逻辑
├── main.py              # FastAPI app、lifespan、uvicorn
└── requirements.txt
```

## 关键约定

- **配置**：用 Pydantic `BaseSettings` 模型加载，配置文件放 `config/`，敏感信息走环境变量。与 Go 端一致，代码中不硬编码。
- **路由**：版本化路由放 `api/routers/v1/*`，由 `api/router.py` 的 `APIRouterManager` 统一注册；旧版兼容路由走 `agents_router.py`（`/api/*`）。
- **用户上下文**：FastAPI 服务通常在 Go 后端之后，由 `middleware/request_context.py` 从 Go 后端透传的 Header 中提取用户上下文（subject/roles 等），不重复做 token introspection。
- **统一异常与日志**：`shared/exceptions.py` 统一异常类型，`shared/logging_config.py` 统一日志配置。

## 统一响应格式

### 成功响应

```python
class APIResponse(BaseModel, Generic[T]):
    success: bool = True
    data: Optional[T] = None
    message: str = ""
    timestamp: datetime
    request_id: Optional[str] = None
```

示例：

```json
{
  "success": true,
  "data": {},
  "message": "",
  "timestamp": "2026-05-28T22:00:00Z",
  "request_id": "a1b2c3d4e5f6"
}
```

### 错误响应

```python
class ErrorResponse(BaseModel):
    success: bool = False
    error: str
    error_code: Optional[str] = None
    details: Optional[Dict[str, Any]] = None
    timestamp: datetime
    request_id: Optional[str] = None
```

### 分页响应

```python
class PaginatedResponse(BaseModel):
    success: bool = True
    data: List[Any] = []
    total: int = 0
    page: int = 1
    page_size: int = 20
    total_pages: int = 0
    has_next: bool = False
    has_prev: bool = False
```
