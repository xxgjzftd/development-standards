# 工程约定

## 技术栈

| 类别 | 技术 | 版本 |
| --- | --- | --- |
| 语言 | TypeScript | 5.x |
| 运行时 | Node.js | 22.x |
| Web 框架 | Fastify | 4.x |
| 数据库 | PostgreSQL | 15.x |
| 包管理 | pnpm | 9.x |
| 测试工具 | Vitest | 2.x |

## 命名

- **目录**：kebab-case。
- **文件**：kebab-case，单元测试文件与源文件同名并以 `.test.ts` 结尾。
- **代码标识符**：类型用 `PascalCase`，函数与变量用 `camelCase`，常量用 `UPPER_SNAKE_CASE`。

## 开发命令

| 命令 | 用途 |
| --- | --- |
| `pnpm build` | 构建 |
| `pnpm lint` | 静态检查 |
| `pnpm test:unit` | 单元测试 |
| `pnpm test:system` | 系统测试 |
| `pnpm format` | 格式化 |

## 提交规范

- **格式**：`type(scope): 标题`。
- **类型词表**：`feat`、`fix`、`docs`、`refactor`、`test`、`chore`。
- **标题语言与长度**：中文，不超过 50 个字符。
- **正文要求**：说明变更原因与影响，不重复标题。
- **关联编号**：正文末尾写 `关联 F-001` 或 `关联 Q-001`。

## 规则例外

无。
