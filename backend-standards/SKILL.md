---
name: backend-standards
description: >
  后端开发规范技能。当编写后端代码、设计 API、数据库操作、服务端架构、代码审查、重构时自动应用此规范。
  覆盖项目结构、API 设计、数据库规范、错误处理、日志、中间件、性能优化、安全、部署。
  适用于 Node.js（Express/Koa/Fastify）后端项目。
---

# Node.js 后端开发规范

## 概述

本技能定义了 Node.js 后端项目的开发规范，确保服务端代码质量、稳定性和可维护性。
当执行后端编码任务时，遵循以下规范。遇到规范冲突时，以项目已有约定优先。

---

## 1. 编码风格

### 1.1 命名规范

| 类型 | 风格 | 示例 |
|------|------|------|
| 文件名 | kebab-case | `user-service.js`、`auth-middleware.ts` |
| 变量/函数 | camelCase | `getUserById()`、`isTokenValid` |
| 常量 | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT`、`DEFAULT_PAGE_SIZE` |
| 类 | PascalCase | `UserController`、`RedisClient`、`JwtService` |
| 环境变量 | UPPER_SNAKE_CASE | `DB_HOST`、`REDIS_URL`、`JWT_SECRET` |
| 路由路径 | kebab-case，复数名词 | `/api/users`、`/api/battle-records` |
| 数据库表名 | snake_case，复数 | `user_accounts`、`battle_records` |
| 数据库列名 | snake_case | `created_at`、`updated_by` |
| 中间件 | camelCase | `authGuard`、`rateLimiter` |

### 1.2 注释规范

```typescript
/**
 * 创建新的对战记录
 *
 * @param userId - 发起对战用户 ID
 * @param heroData - 参战英雄数据
 * @param options - 对战配置选项
 * @returns 创建的对战记录，含对战 ID
 * @throws {ValidationError} 英雄数据校验失败时抛出
 */
async function createBattleRecord(
  userId: string,
  heroData: HeroData,
  options?: BattleOptions
): Promise<BattleRecord> {
```

- 所有导出函数必须有 JSDoc
- 对外暴露的 API 接口函数必须描述参数、返回值、异常
- 复杂业务逻辑加行内注释，说明"为什么这么做"
- TODO 用标准格式：`// TODO: 待办内容 - by 谁 - 日期`
- 模块入口文件顶部加模块功能概述

### 1.3 通用编码原则

- **单一职责**：一个函数只做一件事，超过 60 行考虑拆分
- **防御性编程**：所有外部输入（请求参数、数据库返回、第三方 API 响应）必须校验
- **早返回**：异常情况先处理，主逻辑放在最后
- **避免硬编码**：配置项、阈值、超时时间提取到配置文件或环境变量
- **禁止同步阻塞**：文件操作、加解密等必须用异步版本，禁止 `fs.readFileSync` 在请求处理中使用
- **优先使用 const**，需要重新赋值用 let，禁用 var

---

## 2. 项目结构

### 2.1 标准 Node.js 后端

```
project/
├── src/
│   ├── routes/              # 路由定义：只做参数校验和请求转发
│   │   ├── index.ts         # 路由汇总
│   │   ├── user.routes.ts
│   │   └── battle.routes.ts
│   ├── controllers/         # 控制器：参数提取、响应格式化
│   │   ├── user.controller.ts
│   │   └── battle.controller.ts
│   ├── services/            # 业务逻辑层：核心业务、流程编排
│   │   ├── user.service.ts
│   │   ├── battle.service.ts
│   │   └── ai-enhanced.service.ts
│   ├── middleware/           # 中间件：鉴权、限流、日志、CORS
│   │   ├── auth.middleware.ts
│   │   ├── rate-limiter.middleware.ts
│   │   └── error-handler.middleware.ts
│   ├── models/              # 数据模型 / ORM Entity
│   │   ├── user.model.ts
│   │   └── battle-record.model.ts
│   ├── repositories/        # 数据访问层：封装数据库操作（可选）
│   │   └── user.repository.ts
│   ├── validators/          # 参数校验 Schema（Joi/Zod）
│   │   ├── user.validator.ts
│   │   └── battle.validator.ts
│   ├── utils/               # 工具函数：纯函数，无副作用
│   │   ├── hash.ts
│   │   ├── jwt.ts
│   │   └── formatter.ts
│   ├── config/              # 配置集中管理
│   │   ├── index.ts
│   │   ├── database.ts
│   │   └── redis.ts
│   ├── types/               # TypeScript 类型定义
│   │   ├── api.types.ts
│   │   └── common.types.ts
│   └── app.ts / server.ts   # 入口文件
├── migrations/              # 数据库迁移文件
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/
├── scripts/                 # 部署/运维脚本
├── .env.example             # 环境变量模板（提交）
├── .env                     # 环境变量（不提交）
├── tsconfig.json
├── package.json
└── Dockerfile
```

### 2.2 分层职责

| 层级 | 职责 | 不做什么 |
|------|------|---------|
| routes | 定义路由、绑定中间件、校验参数 | 不写业务逻辑，不操作数据库 |
| controllers | 提取 req 参数、调用 service、格式化 res | 不写核心业务逻辑 |
| services | 核心业务逻辑、流程编排、事务管理 | 不直接操作 req/res 对象 |
| repositories | 封装数据库查询，返回领域对象 | 不处理业务规则 |
| middleware | 鉴权、日志、限流、错误统一处理 | 不处理业务 |
| models | 定义数据结构和 ORM 映射 | 不写业务方法 |
| validators | 参数 Schema 定义和校验函数 | 不返回 HTTP 响应 |
| utils | 纯函数工具 | 不访问数据库、不调外部 API |

### 2.3 请求处理流程

```
Request
  → middleware (auth → rate-limiter → logger)
  → routes (URL 匹配 → 参数校验)
  → controller (提取参数 → 调用 service)
  → service (业务逻辑 → 调用 repository/外部 API)
  → repository (数据库查询)
  → service (结果处理)
  → controller (格式化响应)
  → Response
```

---

## 3. API 设计

### 3.1 API 规范

统一使用 POST 方法，操作语义体现在 URL 路径中：

```
POST   /api/user/list            # 列表查询
POST   /api/user/detail          # 详情查询
POST   /api/user/create          # 创建
POST   /api/user/update          # 更新
POST   /api/user/delete          # 删除
```

**子资源：**
```
POST   /api/user/battle-records/list      # 用户的战绩列表
POST   /api/user/battle-records/create    # 为用户创建对战
```

### 3.2 统一响应格式

```typescript
// 成功 - 单条数据
{
  code: 200,
  message: "success",
  data: { id: "u_123", name: "Player1" }
}

// 成功 - 列表数据
{
  code: 200,
  message: "success",
  data: {
    list: [{ id: "u_123", name: "Player1" }, ...],
    pagination: {
      page: 1,
      pageSize: 20,
      total: 156,
      totalPages: 8
    }
  }
}

// 业务错误
{
  code: 400,
  message: "参数错误: heroId 不能为空",
  data: null
}

// 权限错误
{
  code: 403,
  message: "无权限访问该资源",
  data: null
}

// 系统错误
{
  code: 500,
  message: "服务内部错误",
  data: null
}
```

### 3.3 HTTP 状态码使用

| 状态码 | 使用场景 |
|--------|---------|
| 200 | 请求成功（GET/PUT/PATCH/DELETE） |
| 201 | 创建成功（POST） |
| 204 | 操作成功，无返回内容 |
| 400 | 参数校验失败 |
| 401 | 未登录 / Token 无效 |
| 403 | 无权限访问 |
| 404 | 资源不存在 |
| 409 | 资源冲突（重复创建等） |
| 429 | 请求过于频繁 |
| 500 | 服务内部错误 |
| 502 | 上游服务不可用 |
| 503 | 服务维护中 |

### 3.4 分页与排序

```typescript
// 请求参数
interface PaginationParams {
  page?: number       // 页码，默认 1
  pageSize?: number   // 每页条数，默认 20，最大 100
  sortBy?: string     // 排序字段
  sortOrder?: 'asc' | 'desc'  // 默认 desc
}

// 响应中的 pagination
interface PaginationMeta {
  page: number
  pageSize: number
  total: number
  totalPages: number
}
```

### 3.5 API 版本管理

- 版本号放在 URL 路径：`/api/v1/users`、`/api/v2/battles`
- 旧版本 API 必须有明确的废弃时间通知和迁移文档
- 不兼容变更升级大版本，兼容扩展不升级版本

---

## 4. 数据库规范

### 4.1 表设计

```sql
-- 命名规范示例
CREATE TABLE battle_records (
  id            VARCHAR(32)  PRIMARY KEY,       -- 业务主键，UUID 或雪花 ID
  user_id       VARCHAR(32)  NOT NULL,
  hero_id       VARCHAR(32)  NOT NULL,
  battle_type   VARCHAR(20)  NOT NULL DEFAULT '1v1',
  result        VARCHAR(10)  NOT NULL,          -- 'win' | 'lose' | 'draw'
  score         INT          NOT NULL DEFAULT 0,
  metadata      JSONB,                          -- 扩展字段用 JSON
  created_at    TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at    TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP,
  
  -- 索引
  INDEX idx_br_user_id (user_id),
  INDEX idx_br_created_at (created_at),
  -- 组合索引：最常用的查询组合
  INDEX idx_br_user_battle_type (user_id, battle_type)
);
```

- 主键使用业务无关的唯一标识（UUID / 雪花 ID），不用自增 ID
- 每张表必须有 `created_at` 和 `updated_at`
- 金额用整数存分（`INT`），不用浮点数
- 布尔值用 `TINYINT(1)` 或 `BOOLEAN`，不用字符串
- 扩展字段用 JSONB（PostgreSQL）/ JSON 类型，为其取名 `metadata` 或 `extra_data`
- 索引按实际查询场景添加，避免过多索引

### 4.2 查询规范

```typescript
// ✅ 推荐：参数化查询，防 SQL 注入
const rows = await db.query(
  'SELECT id, name FROM users WHERE email = ?',
  [email]
)

// ✅ 推荐：指定查询字段，不用 SELECT *
const rows = await db.query(
  'SELECT id, name, avatar FROM users WHERE status = ? LIMIT ? OFFSET ?',
  [status, limit, offset]
)

// ❌ 禁止：字符串拼接 SQL
const rows = await db.query(`SELECT * FROM users WHERE email = '${email}'`)

// ❌ 禁止：SELECT * 在业务查询中
const rows = await db.query('SELECT * FROM users')
```

- 必须使用参数化查询，禁止字符串拼接
- 查询明确指定需要的字段，不用 `SELECT *`
- 大表查询必须加 LIMIT，列表查询必须分页
- 批量操作使用事务

### 4.3 ORM 使用

```typescript
// ✅ 推荐：TypeORM / Prisma 时避免 N+1
const users = await prisma.user.findMany({
  where: { status: 'active' },
  include: { battleRecords: true },  // 一次 JOIN 查出关联数据
  take: 20,
  skip: 0,
})

// ❌ 避免：循环查询数据库
for (const user of users) {
  user.records = await db.query('SELECT * FROM battle_records WHERE user_id = ?', [user.id])
}
```

- ORM 不能替代对 SQL 的理解，复杂查询用原生 SQL 或 Query Builder
- 警惕 N+1 查询问题，关联数据用 JOIN 或 eager loading
- 生产环境关闭 ORM 的自动同步（synchronize: true），使用 migration

### 4.4 Migration

```
migrations/
├── 001_create_users_table.sql
├── 002_create_battle_records_table.sql
├── 003_add_index_on_battle_records.sql
└── 004_alter_users_add_avatar_column.sql
```

- 每次 Schema 变更写 migration 文件，编号递增
- Migration 必须可逆（up 和 down）
- Migration 禁止包含业务数据变更，只做 DDL
- 执行前在测试环境验证

---

## 5. 错误处理

### 5.1 错误分类

```typescript
// 自定义错误类
class AppError extends Error {
  constructor(
    public statusCode: number,
    public code: string,
    message: string
  ) {
    super(message)
    this.name = 'AppError'
  }
}

// 业务错误示例
class ValidationError extends AppError {
  constructor(message: string) {
    super(400, 'VALIDATION_ERROR', message)
  }
}

class NotFoundError extends AppError {
  constructor(resource: string) {
    super(404, 'NOT_FOUND', `${resource} 不存在`)
  }
}

class UnauthorizedError extends AppError {
  constructor(message = '未授权访问') {
    super(401, 'UNAUTHORIZED', message)
  }
}
```

### 5.2 统一错误处理中间件

```typescript
// 放在所有路由之后
function errorHandler(err: Error, req: Request, res: Response, next: NextFunction) {
  if (err instanceof AppError) {
    return res.status(err.statusCode).json({
      code: err.statusCode,
      message: err.message,
      data: null,
    })
  }

  // 未知错误
  console.error(`[Error] ${req.method} ${req.path}: ${err.message}`, err.stack)
  res.status(500).json({
    code: 500,
    message: process.env.NODE_ENV === 'production'
      ? '服务内部错误'
      : err.message,
    data: null,
  })
}
```

### 5.3 核心原则

- **永远不要吞掉异常**：catch 块至少打日志，要么重抛，要么返回降级结果
- **错误要有上下文**：`throw new Error('数据库查询失败')` → `throw new Error(`查询XXX失败: ${err.message}`)`
- **区分业务错误和系统错误**：业务错误抛 AppError 带状态码，系统错误抛普通 Error
- **生产环境不暴露内部错误细节**：返回统一兜底文案，详细错误只记日志
- **优雅降级**：第三方服务不可用时提供 fallback，不让整个请求失败

### 5.4 Service 层错误处理

```typescript
// ✅ 推荐：服务层错误处理
async function getUserStats(userId: string): Promise<UserStats> {
  try {
    const stats = await statsRepo.getByUserId(userId)
    if (!stats) {
      throw new NotFoundError('用户战绩')
    }
    return stats
  } catch (err) {
    if (err instanceof AppError) throw err
    console.error(`[UserService] 获取战绩失败: userId=${userId}, ${err.message}`)
    throw new Error('获取用户战绩失败')
  }
}
```

---

## 6. 日志规范

### 6.1 日志级别

| 级别 | 用途 | 示例 |
|------|------|------|
| `info` | 正常流程节点、关键操作 | 服务启动、请求完成、数据变更 |
| `warn` | 可恢复的异常、降级 | 第三方 API 重试、缓存未命中 |
| `error` | 不可恢复的错误 | 数据库连接失败、API Key 无效 |

### 6.2 日志格式

```typescript
// 推荐使用结构化日志 (pino / winston)
logger.info({
  module: 'BattleService',
  action: 'createBattle',
  heroId: 'h_456',
  duration: 120,
  msg: '对战创建成功'
})

// 对应输出
// [2026-05-06 14:23:45] INFO [BattleService] 对战创建成功  heroId=h_456 duration=120ms
```

### 6.3 关键日志点

- [ ] 服务启动/关闭（端口、环境、PID）
- [ ] 每个 HTTP 请求（method、path、statusCode、duration）
- [ ] 外部 API 调用（URL、耗时、成功/失败）
- [ ] 数据库慢查询（> 200ms）
- [ ] 数据变更（创建/更新/删除，记录 ID）
- [ ] 降级切换（原因、从哪个服务切到哪个服务）
- [ ] 异常错误（含 stack trace）

### 6.4 日志原则

- 生产环境不打 request body（可能含敏感数据）
- 敏感信息脱敏：密码、Token、身份证号、手机号
- 日志中不要记录超过 1KB 的数据
- 使用成熟的日志库（pino / winston），不用 console.log 打生产日志

---

## 7. 中间件

### 7.1 鉴权中间件

```typescript
async function authGuard(req: Request, res: Response, next: NextFunction) {
  const token = req.headers.authorization?.replace('Bearer ', '')
  
  if (!token) {
    throw new UnauthorizedError('缺少认证 Token')
  }

  try {
    const payload = jwt.verify(token, JWT_SECRET)
    req.user = payload
    next()
  } catch (err) {
    throw new UnauthorizedError('Token 无效或已过期')
  }
}
```

### 7.2 请求日志中间件

```typescript
function requestLogger(req: Request, res: Response, next: NextFunction) {
  const start = Date.now()
  
  res.on('finish', () => {
    const duration = Date.now() - start
    logger.info({
      method: req.method,
      path: req.path,
      statusCode: res.statusCode,
      duration,
      msg: `${req.method} ${req.path} ${res.statusCode} ${duration}ms`
    })
  })

  next()
}
```

### 7.3 中间件原则

- 中间件按顺序组成管道：鉴权 → 限流 → 日志 → 路由处理 → 错误处理
- 每个中间件只做一件事
- 中间件不应当直接返回响应（错误处理中间件除外）

---

## 8. 安全规范

### 8.1 认证与授权

- JWT 过期时间：accessToken ≤ 2h，refreshToken ≤ 7d
- 密码用 bcrypt / argon2 哈希，加 salt，禁止明文存储
- 敏感操作（修改密码、删除数据）必须二次确认
- 按资源做权限校验（RBAC），不仅仅校验登录状态

### 8.2 防御常见攻击

| 攻击类型 | 防御手段 |
|---------|---------|
| SQL 注入 | 参数化查询或 ORM |
| XSS | 输出编码，API 返回 JSON 时设置 `Content-Type: application/json` |
| CSRF | Cookie 设置 SameSite=Strict |
| 暴力破解 | 登录接口加限流（如 5 次/分钟/用户） |
| DDoS | 全局限流 + CDN 层防护 |
| SSRF | 校验用户提供的 URL，禁止访问内网地址 |

### 8.3 敏感数据处理

```typescript
// ✅ 正确：环境变量读取密钥
const JWT_SECRET = process.env.JWT_SECRET
if (!JWT_SECRET) throw new Error('JWT_SECRET 未设置')

// ❌ 禁止：代码中硬编码密钥
const JWT_SECRET = 'my-secret-key-123'
```

- 所有密钥、API Key、数据库密码用环境变量
- `.env` 加入 `.gitignore`，提供 `.env.example` 模板
- 日志中禁止打印 Token、密码、用户手机号/身份证
- 响应中禁止返回密码 hash、内部错误堆栈

### 8.4 依赖安全

- 定期运行 `npm audit`，及时修复高危漏洞
- 锁定依赖版本（package-lock.json 提交到仓库）
- 减少非必要依赖，优先使用社区活跃维护的包

---

## 9. 性能优化

### 9.1 数据库层面

- 查询只取需要的字段，避免 `SELECT *`
- 列表查询必须分页，大表加合理索引
- 使用连接池管理数据库连接，避免每次请求新建连接
- 复杂报表查询用只读副本

### 9.2 缓存策略

| 场景 | 缓存方案 | TTL |
|------|---------|-----|
| 热点数据（配置、字典） | Redis / 内存 | 数据不更新则不过期 |
| 用户 Session | Redis | 按登录态有效期 |
| API 响应缓存 | Redis | 按业务需求（5s-60s） |
| 计算结果缓存 | 内存 Map | 60s-300s |
| 数据库查询缓存 | Redis | 30s-120s |

### 9.3 异步处理

- 耗时操作（发邮件、生成报表、图片处理）用消息队列异步处理
- API 请求处理中不阻塞等待非关键操作
- 批量操作使用 `Promise.all` 并发执行，控制并发数（建议 ≤ 10）

### 9.4 Node.js 特优化

- **集群模式**：利用多核 CPU（PM2 cluster 或 Node.js cluster）
- **内存**：监控堆内存使用，大数组/缓存设置上限避免内存泄漏
- **事件循环**：避免长时间同步操作阻塞事件循环，CPU 密集任务用 worker_threads
- **超时控制**：所有外部请求（HTTP、数据库）必须设置超时

```typescript
// ✅ 并发控制示例
import pLimit from 'p-limit'

const limit = pLimit(10)
const tasks = ids.map(id => limit(() => fetchData(id)))
const results = await Promise.all(tasks)
```

---

## 10. 环境与配置

### 10.1 配置管理

```typescript
// src/config/index.ts
export const config = {
  server: {
    port: parseInt(process.env.PORT || '3000'),
    nodeEnv: process.env.NODE_ENV || 'development',
  },
  db: {
    host: process.env.DB_HOST || 'localhost',
    port: parseInt(process.env.DB_PORT || '5432'),
    database: process.env.DB_NAME || 'mydb',
    pool: { min: 2, max: 10 },
  },
  redis: {
    url: process.env.REDIS_URL || 'redis://localhost:6379',
  },
  jwt: {
    secret: process.env.JWT_SECRET!,
    expiresIn: process.env.JWT_EXPIRES_IN || '2h',
  },
}

// 启动时校验必需配置
function validateConfig() {
  if (!config.jwt.secret) throw new Error('JWT_SECRET 未设置')
  if (!config.db.host) throw new Error('DB_HOST 未设置')
}
```

### 10.2 环境变量

```bash
# .env.example（提交到仓库）
NODE_ENV=development
PORT=3000
DB_HOST=localhost
DB_PORT=5432
DB_NAME=mydb
REDIS_URL=redis://localhost:6379
JWT_SECRET=change-me
JWT_EXPIRES_IN=2h
```

- 环境变量按环境区分：development / staging / production
- 生产环境配置由运维/CI 注入，不存文件
- 配置启动时全量校验，缺少必需配置直接报错终止启动

---

## 11. 测试

### 11.1 测试分层

| 层级 | 工具 | 说明 |
|------|------|------|
| 单元测试（utils/services） | Vitest / Jest | 纯函数、业务逻辑 |
| 集成测试（API） | Supertest + Vitest | 请求→路由→控制器→服务→数据库 |
| E2E | 视项目而定 | 完整用户流程 |

### 11.2 测试原则

```typescript
// 集成测试示例
describe('POST /api/users', () => {
  it('should create user and return 201', async () => {
    const res = await request(app)
      .post('/api/users')
      .send({ name: 'test-user', email: 'test@example.com' })
    
    expect(res.status).toBe(201)
    expect(res.body.data.name).toBe('test-user')
  })

  it('should return 400 when name is missing', async () => {
    const res = await request(app)
      .post('/api/users')
      .send({ email: 'test@example.com' })
    
    expect(res.status).toBe(400)
  })
})
```

- 每次 API 变更必须有对应的集成测试
- 工具函数（格式化、校验、加密）必须有单元测试
- 测试数据库不要用生产数据库，每个测试用例独立
- Mock 只用于不可控的外部依赖（第三方 API），不 mock 自己的数据库

---

## 12. 部署与运维

### 12.1 进程管理

- 使用 PM2 或 Docker 管理进程，配置自动重启
- 优雅停机：SIGTERM 时停止接收新请求，等待已有请求完成再退出
- 健康检查端点：`GET /health` 返回 200

### 12.2 监控

- API 错误率（>1% 告警）
- API 响应时间（P50/P95/P99）
- 数据库连接池使用率
- 内存/CPU 使用率
- 第三方 API 调用成功率

### 12.3 Dockerfile 模板

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build

FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY package*.json ./
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

---

## 使用方式

当执行以下任务时，自动应用本规范：
1. 创建新项目/模块 → 按项目结构分层设计
2. 设计 API → 遵循 RESTful 规范、统一响应格式
3. 数据库操作 → 遵循命名/查询/索引规范
4. 编写代码 → 遵循分层职责、错误处理、日志规范
5. 代码审查 → 按本规范逐项检查
6. 部署上线 → 遵循环境配置、监控规范

需要前端规范时，查看 `frontend-standards` 技能。
