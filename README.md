# Wiki-Flow

![Next.js 15](https://img.shields.io/badge/Next.js-15-black?logo=next.js)
![React 19](https://img.shields.io/badge/React-19-61DAFB?logo=react)
![TypeScript 5](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript)
![Tailwind CSS 4](https://img.shields.io/badge/Tailwind-4-06B6D4?logo=tailwindcss)
![Prisma 6](https://img.shields.io/badge/Prisma-6-2D3748?logo=prisma)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker)
[![AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue)](LICENSE)

把分散的 Markdown 笔记整理成一个可浏览、可讨论的知识库。可以先导入单篇 `.md` 或一批 `.zip` 文章，再用树形分类整理目录、用标签串联主题，最后决定哪些文章公开、哪些需要访问码、哪些仅供私下查看。

[本地启动](#本地启动) · [Docker 部署](#docker-部署) · [数据模型](prisma/schema.prisma) · [English](#english)

## 本地启动

推荐首次使用从这里开始。准备好 Git、Node.js 22 和 npm：

```bash
git clone https://github.com/Panda-995/Wiki-Flow.git
cd Wiki-Flow
npm ci
if [ ! -e .env ]; then cp .env.example .env; fi
```

编辑 [环境变量模板](.env.example) 复制出的 `.env`。**请先替换示例密钥和密码，再初始化数据库。**

| 配置 | 说明 |
| --- | --- |
| `DATABASE_URL` | 本地可用 `file:./dev.db`，相对路径从 Prisma schema 所在目录计算 |
| `AUTH_SECRET`、`ENCRYPTION_KEY` | 分别用于会话和凭据加密，使用两个独立随机值并妥善备份 |
| `AUTH_URL`、`NEXT_PUBLIC_APP_URL` | 本地使用 `http://localhost:3000`，部署后改为实际访问地址 |
| `ADMIN_SEED_PASSWORD`、`EDITOR_SEED_PASSWORD` | 初始化管理员和编辑账号时使用，必须设置不同的强密码 |
| `AUTH_RESEND_KEY`、`RESEND_API_KEY`、`EMAIL_FROM` | 使用邮件登录或发信时按服务商配置 |

```bash
npm run db:generate
npm run db:push
npm run db:seed
npm run dev
```

打开 [登录页](http://localhost:3000/login)，使用 `admin@wikiflow.dev` 和刚设置的管理员密码进入[管理后台](http://localhost:3000/admin)。编辑账号为 `editor@wikiflow.dev`。

> [种子脚本](prisma/seed.ts) 会写入示例数据，并更新同名种子账号的密码。它适合新库初始化，不是每次启动都要执行的命令。

## 发布第一篇文章

1. 先导入一篇包含图片、表格或公式的 Markdown，检查渲染效果。批量导入前先核对图片路径。
2. 添加分类和标签，设置公开、访问码保护或私有权限。用未登录窗口确认访客实际能看到的内容。
3. 通过文章评论收集补充意见，站点层面的反馈可以放在[留言板](http://localhost:3000/guestbook)。需要查看文章之间的联系时，打开[知识图谱](http://localhost:3000/graph)。

## Docker 部署

[Compose 文件](docker/compose.yml) 默认使用 `ghcr.io/panda-995/wiki-flow:latest`，将命名卷挂载至 `/data`，数据库路径为 `/data/wikiflow.db`。

**新卷不会自动建表。** [运行镜像](docker/Dockerfile) 直接执行 `node server.js`。首次部署可先按上文生成并初始化本地数据库，停止本地服务，再把数据库复制到空卷。以下示例使用默认本地路径 `prisma/dev.db`，请勿用于覆盖已有站点：

```bash
docker compose --env-file .env -f docker/compose.yml run --rm --no-deps -T app sh -c 'set -C; cat > /data/wikiflow.db' < prisma/dev.db
docker compose --env-file .env -f docker/compose.yml up -d
docker compose --env-file .env -f docker/compose.yml ps
```

如果提示文件已存在，请停止导入并先核对原数据库。访问 [localhost:3000](http://localhost:3000) 检查登录与文章列表。迁移或升级前，停止写入并备份数据卷和密钥；后台导出的 JSON 不等于整个站点的备份。

## 开发入口

- [页面与接口](src/app)：Next.js 15、React 19 和 TypeScript。
- [服务端操作](src/actions) 与 [工具函数](src/lib)：文章操作、认证及配置等逻辑。
- [Prisma](prisma)：SQLite 模型与种子数据。修改模型后请先在开发库验证变更。

## English

Wiki-Flow is a self-hosted Markdown knowledge base with categories, tags, access controls, comments and a knowledge graph. Use Node.js 22 and npm. Run `npm ci`, copy `.env.example` to `.env`, and replace all placeholder secrets and seed passwords before continuing.

For a **new** SQLite database, run `npm run db:generate`, `npm run db:push`, `npm run db:seed` and `npm run dev` in that order. Sign in at [localhost:3000/login](http://localhost:3000/login) with `admin@wikiflow.dev` and your configured administrator password. Seeding again updates the seed accounts’ passwords.

The Docker runtime expects an initialized SQLite database at `/data/wikiflow.db`. Back up existing data before migrating or upgrading.

## 许可证 / License

[AGPL-3.0](LICENSE)

---

## Support | 支持

如果这个项目对你有帮助，欢迎赞赏支持！

<p align="center">
  <img src=".github/赞赏码.png" width="200" alt="赞赏码">
  <br>
  <sub>赞赏码</sub>
</p>
