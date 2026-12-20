# 架构文档

## 模块

### HTTP 接口

- **职责**：对外提供 F-001、F-002 的 HTTP 接口。
- **依赖**：短链服务。
- **公开接口契约**：
  - 创建短链：`POST /links`。请求体为 `{"url": "..."}`，成功响应体为 `{"code": "...", "shortUrl": "..."}`。
  - 访问短链：`GET /{code}`。
  - 错误响应体：`{"error": "..."}`。
  - `shortUrl`：`${PUBLIC_BASE_URL}/${code}`。

### 短链服务

- **职责**：原始 URL 校验与短链记录管理。
- **依赖**：PostgreSQL。
- **公开接口契约**：
  - `create(url: string): Promise<Link>`：校验并创建短链记录，写入 `links` 表。校验失败时抛出 `InvalidUrlError` 或 `UrlTooLongError`。短码冲突时重新生成。
  - `resolve(code: string): Promise<string | null>`：返回未过期短码对应的原始 URL。未命中或已过期返回 `null`。无写入副作用。

## 数据模型

### 短链记录 Link

- **字段**：
  - `code`：短码。
  - `url`：原始 URL。
  - `expiresAt`：过期时间。
  - `createdAt`：创建时间。
- **约束**：`code` 为主键。过期记录保留，不删除。
- **生命周期**：创建时写入。`expiresAt` 为创建后 365 天，当前时间大于或等于 `expiresAt` 时视为过期。
- **存储位置**：PostgreSQL `links` 表。

## 跨模块约定

- **错误处理**：`InvalidUrlError` 与 `UrlTooLongError` 由 HTTP 接口按 F-001 映射为错误响应。未预期异常返回 500。
- **配置**：`PUBLIC_BASE_URL` 为短链前缀。`DATABASE_URL` 指向 PostgreSQL。
- **部署**：服务无状态，不在进程内保存请求状态或缓存。
- **性能**：短码查询命中主键索引，连接池复用数据库连接（Q-001）。

## 选型

| 技术 | 版本 | 依据 |
| --- | --- | --- |
| Node.js | 22.x | 异步 I/O 适合高并发 HTTP 服务 |
| TypeScript | 5.x | 静态类型约束模块接口 |
| Fastify | 4.x | 低开销的 HTTP 框架 |
| PostgreSQL | 15.x | 支持唯一约束与索引查询 |
