# backend-project-structure-skill
A skill for Go and FastAPI project structure quick buildup
---
name: backend-project-structure
description: 团队后端项目结构与工程规范（Go + Gin / Python FastAPI）。当用户搭建新的后端服务、新增业务模块、生成脚手架、组织目录结构、定义统一响应/错误码、配置 IAM 认证中间件、设置数据库与配置加载，或询问"后端应该怎么放代码/目录怎么分层/响应格式长什么样"时，务必使用本 skill。涉及 Go 后端、Gin、GORM、PostgreSQL、FastAPI、AI/Agent/RAG 服务的目录分层、命名约定、安全规范时也应触发——即使用户没有明确说"规范"或"skill"。
---

# 后端项目结构规范

本 skill 沉淀团队后端工程的目录结构、分层职责、统一响应、认证与安全规范。目的是让任何人（或 Claude）新建服务、新增模块时产出的代码风格一致、可维护、可审计。

## 适用判断：先选技术栈

团队有两套后端模板，先判断当前任务属于哪一类，再读对应的参考文件：

- **Go + Gin 后端** —— 常规业务服务（用户、订单、商品、支付等 CRUD + 业务逻辑）。
  详见 [references/go-backend.md](references/go-backend.md)。
- **Python FastAPI 后端** —— AI 服务、Agent 服务、RAG 服务等。
  详见 [references/python-fastapi.md](references/python-fastapi.md)。

只读你需要的那一份；两套共享下面的「跨栈通用规范」。

## 核心原则

这些原则解释了"为什么"这样分层，理解它们比死记目录更重要：

1. **分层单向依赖**。请求从 `handler → service → mapper → 数据库` 单向流动。handler 只做请求校验和 DTO 转换，service 承载业务规则与事务，mapper 只碰数据库。这样每层可独立测试、替换。
2. **一个业务模块 = 一个目录**。模块自包含（entity / mapper / service / dto / handler），跨模块协作只通过 service 接口，避免目录间隐式耦合。
3. **依赖在装配层手动注入**。由 router 层显式组装 `Mapper(db) → ServiceImpl(mapper) → Handler(service)`，依赖关系一眼可见，便于替换 mock 做测试。
4. **配置外置、密钥走环境变量**。代码里不硬编码任何配置项，敏感信息（密钥、token）只通过环境变量读取，支持 dev/test/prod 多环境。
5. **认证统一委托 IAM**。业务服务不自己解析 JWT，而是调用 IAM 的 token introspection，拿回 subject/roles/permissions，集中管理身份与权限。
6. **失败要早**。启动时校验数据库结构与实体定义是否一致，把"字段不一致/缺字段/类型不符"这类错误挡在上线前，而不是运行时才暴露。

## 跨栈通用规范

### 统一响应格式

所有接口返回结构化响应，前端/调用方可统一处理。每个响应都带 `request_id`，便于全链路追踪。

Go（Gin）成功响应：

```json
{
  "code": 200,
  "message": "success",
  "data": {},
  "timestamp": 1716931200,
  "request_id": "a1b2c3d4e5f6"
}
```

错误响应把 `code` 换成业务错误码（如 `4001`）、`message` 换成错误描述、`data` 为 `null`。

Python（FastAPI）用 Pydantic 模型 `APIResponse` / `ErrorResponse` / `PaginatedResponse`，字段语义一致（见 Python 参考文件）。

错误码集中管理，按业务域拆文件（`codes/users.go`、`codes/products.go`…），消息同理（`messages/<domain>.go`），不要把错误码散落在各处。

### 路由命名

统一格式 `/api/<version>/<module>/<action>`，例如：

```
/api/v1/users/create
/api/v1/users/detail
/api/v1/orders/cancel
```

### 安全规范（强约束，因为关乎线上安全）

- **认证**：全部接入 IAM，用 token introspection 校验访问令牌，支持过期校验与 refresh token rotation，用 IAM 的 roles/permissions 做 RBAC。
- **密码**：禁止明文存储，必须 salt + hash，算法用 argon2 或 bcrypt。
- **数据保护**：所有输入在 API 边界校验；数据库访问只用 ORM 或 prepared statement，**禁止拼接 SQL 字符串**；每个请求带 request id；加限流中间件防滥用。
- **基础设施**：数据库不直连公网；内部服务只走内网；对外服务统一经反向代理或 Cloudflare Tunnel；开启访问日志与错误日志。

## 用法

- **新建服务**：按对应参考文件的目录树搭骨架，先把 `config/` + 启动流程 + 统一响应 + 中间件跑通，再加业务模块。
- **新增业务模块**：在 `pkg/<module>/`（Go）下按 entity/mapper/service/impl/dto/handler 五件套创建，并在 router 层注册装配链。
- **审查/重构**：对照核心原则检查是否有跨层调用、硬编码配置、本地解析 JWT、拼接 SQL 等违规。
