# Go + Gin 后端结构

适用于常规业务服务（用户、订单、商品、支付等）。技术栈：Gin + GORM + PostgreSQL。

## 目录树

```
Project/
├── config/              # YAML 配置文件
├── docs/                # Swagger 自动生成文档
├── internal/
│   ├── apis/            # HTTP handlers：请求校验、调用 service、返回 DTO
│   ├── common/          # 通用响应、错误码、消息、枚举
│   ├── config/          # 配置加载：Go struct + YAML unmarshal
│   ├── database/        # GORM 初始化、连接池、日志适配
│   ├── logger/          # 自定义日志，支持日志等级过滤
│   ├── middleware/      # Auth、CORS、日志、限流、请求追踪
│   ├── routers/         # 路由注册、API 定义、依赖注入
│   ├── schema_validator/# 数据库结构与实体一致性校验
│   └── utils/           # ID 生成、安全工具、密码加密等
├── pkg/                 # 业务领域层
│   └── <module>/
│       ├── entity/      # 数据库模型，GORM struct
│       ├── mapper/      # 数据库操作，GORM 查询
│       ├── service/     # Service 接口定义
│       │   └── impl/    # 业务逻辑实现
│       ├── dto/         # 请求 / 响应结构体
│       └── handler/     # HTTP handler
└── main.go
```

## 配置目录 `config/`

按职责拆分配置文件：

```
config/
├── app.yml          # 应用名称、版本、模式、端口、日志等级、时区
├── database.yml     # 数据库连接、连接池参数
├── security.yml     # Snowflake 节点、IAM 配置
├── cors.yml         # 允许的 origin、method、header
└── <domain>.yml     # 业务域配置，例如 ai、email、stripe
```

规范：代码中不得硬编码配置项；支持 dev/test/prod 多环境；敏感信息通过环境变量读取，例如配置里写 `client_secret_env: IAM_CLIENT_SECRET`，代码中用 `os.Getenv()` 取值。

## 通用模块 `internal/common`

存放所有模块共享的结构、错误码、消息和枚举。

### 统一响应

```go
type Response struct {
    Code      int         `json:"code"`
    Message   string      `json:"message"`
    Data      interface{} `json:"data,omitempty"`
    Timestamp int64       `json:"timestamp"`
    RequestID string      `json:"request_id"`
}
```

### 错误码 / 消息组织

```
internal/common/
├── codes/
│   ├── http.go          # HTTP 状态码映射
│   ├── common.go        # 系统错误、数据错误
│   ├── users.go         # 用户模块错误码
│   ├── products.go      # 商品模块错误码
│   └── <domain>.go      # 其他业务模块错误码
└── messages/
    ├── common.go        # 通用消息
    └── <domain>.go      # 业务模块消息
```

## 路由模块 `internal/routers`

路由统一使用结构化 API 定义：

```go
type APIDefinition struct {
    Path        string
    Method      string
    Handler     gin.HandlerFunc
    Group       string
    Description string
    RequireAuth bool
    Middleware  []gin.HandlerFunc
    Tags        []string
    Version     string
}
```

### 注册与依赖装配

依赖由 router 层手动组装，关系一眼可见：

```
Mapper(db)
    ↓
ServiceImpl(mapper)
    ↓
Handler(service)
    ↓
APIDefinition(handler)
```

### 命名规范

`/api/<version>/<module>/<action>`，例如 `/api/v1/users/create`、`/api/v1/orders/cancel`。

## 中间件模块 `internal/middleware`

### IAM 认证

业务服务不本地解析 JWT，统一委托 IAM：

```
Client Request
    ↓
Backend Middleware
    ↓
IAM /tokens/introspect
    ↓
Return subject_id / roles / permissions / status
    ↓
Store in Gin Context
```

写入 Gin Context：

```go
c.Set("subject_id", subjectID)
c.Set("iam_roles", roles)
c.Set("iam_permissions", permissions)
```

权限检查：

```go
security.HasPermission(c, "permission_code")
```

## 数据库模块 `internal/database`

PostgreSQL + GORM。

DSN 格式：

```
host=%s user=%s password=%s dbname=%s port=%d sslmode=disable TimeZone=%s
```

连接池配置：

```yaml
max_idle_conns: 10
max_open_conns: 100
max_lifetime_hours: 1
max_idle_time_minutes: 10
```

日志适配：自定义 logger 需适配 GORM logger interface，使数据库日志接入项目统一日志系统。

## 数据库结构校验 `internal/schema_validator`

服务启动时校验「数据库表结构 ↔ Go Entity 定义」是否一致。目标：

- 防止实体字段与数据库字段不一致
- 提前发现缺失字段、类型不匹配、索引不一致
- 避免运行时才暴露数据库结构错误

## 业务领域层 `pkg/`

业务核心层。原则：**一个业务模块 = 一个目录**（如 `users/`、`products/`、`orders/`）。

每个模块内部结构：

```
<module>/
├── entity/        # GORM model，对应数据库表
├── mapper/        # 数据库 CRUD 操作
├── service/       # Service 接口
│   └── impl/      # Service 实现
├── dto/           # Request / Response DTO
└── handler/       # HTTP Handler
```

### Service 接口模式

```go
type XxxService interface {
    Create(ctx context.Context, entity *Entity) error
    GetByID(ctx context.Context, id string) (*Entity, error)
    Update(ctx context.Context, entity *Entity) error
    DeleteByID(ctx context.Context, id string) error

    // 高阶业务操作
}
```

Service 层负责：业务规则判断、数据一致性控制、事务管理、调用其他业务模块或外部服务、返回明确的业务错误。

## 服务启动流程

```go
func main() {
    // 1. 核心初始化：config → logger → timezone → snowflake generator
    initCore()

    // 2. 基础设施初始化：database → schema validator
    initInfrastructure()
    defer database.Close()

    // 3. HTTP 服务启动：gin → middleware → routes → listen
    startHTTPServer()
}
```

启动顺序：

```
读取配置 → 初始化日志 → 设置时区 → 初始化 Snowflake
→ 连接数据库 → 校验数据库结构 → 注册中间件 → 注册路由 → 启动 HTTP Server
```
