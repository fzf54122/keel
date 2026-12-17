# ⛵ Keel

**从一个能跑起来的示例开始写 FastAPI 服务。**

Keel 生成的项目自带 JWT 登录、角色权限和审计日志。跟着示例模块，用熟悉的 DRF 风格 ViewSet 写接口，用 SQLAlchemy 2.x 异步读写数据。

[产品页](https://fzf54122.github.io/keel/) · [创建项目](#一键创建项目) · [业务扩展](#业务扩展) · [English](README.en.md) · [作品集](https://fzf54122.github.io/)

## 业务代码放在哪里？

Keel 用 [Facet](https://github.com/fzf54122/facet)（`fast_generic_api`）处理通用增删改查。新业务放进 `application/modules/`，各模块共享同一套基础设施。

```text
common/                 脚手架能力（可复用）
application/modules/    业务模块（按领域长）
conf/                   配置（不写业务）
```

业务只认这几个名字：

```python
from common.core.response import KeelResponse
from common.core.service import KeelService
from common.core.viewsets import KeelViewSet
from application.db.base import KeelModel

return KeelResponse(data=user, msg="ok")
```

---

## 一键创建项目

用成熟工具 [Copier](https://copier.readthedocs.io/) 从本脚手架生成业务项目：自动改名、表前缀、随机密钥、`.env`，可选去掉 demo / Celery。

```bash
# 推荐：无需全局安装（--trust 允许执行生成后 rebrand 脚本）
uvx --from copier copier copy --trust gh:fzf54122/keel my-api

# 或已安装 copier
copier copy --trust gh:fzf54122/keel my-api

# 非交互（全默认）
uvx --from copier copier copy --trust --defaults \
  --data project_name=my-api \
  gh:fzf54122/keel my-api

# 本地调试脚手架时
make new name=my-api dest=../my-api
```

| 问题 | 默认 | 说明 |
| --- | --- | --- |
| `project_name` | （必填） | 包名 / docker / `PROJECT_NAME` |
| `app_title` | 由项目名推导 | OpenAPI / `APP_TITLE` |
| `table_prefix` | `{project}_` | 表前缀 |
| `author_name` / `author_email` | developer@… | `pyproject.toml` 作者 |
| `include_demo` | true | 是否保留 `/api/items/` |
| `include_celery` | true | 是否保留 jobs / Celery |
| `use_postgres` | true | 默认 Postgres；false 则 SQLite |

生成后：

```bash
cd my-api
uv sync --group dev   # 或: pip install -e ".[dev]"
make run-reload
```

- 业务模块：`make module name=order`
- 脚手架升级回灌：在业务项目根目录执行 `copier update`

---

## 快速启动（直接跑本仓库）

```bash
git clone git@github.com:fzf54122/keel.git
cd keel
cp .env.example .env
pip install -e ".[dev]"   # 或: uv sync --group dev
make run-reload
```

| | |
| --- | --- |
| Docs | http://127.0.0.1:8000/docs |
| Health | http://127.0.0.1:8000/health |
| 默认超管 | `admin` / `AdminPass123`（立刻改掉） |

可选依赖：

```bash
make docker-up       # postgres + redis
make celery-worker   # 异步任务 worker
make celery-beat     # 定时调度
```

任务接口：`POST /api/jobs/add/` · `GET /api/jobs/{task_id}/`

第一次启动会自动：建表（开发模式）→ 种菜单/角色/超管 → 同步 API 权限表。  
打开 Docs，先打 `POST /api/auth/login/`，再玩 `/api/items/`。

---

## 已有能力

| 层 | 内容 |
| --- | --- |
| 骨架 | `create_app`、中间件、异常、限流、日志、审计 |
| 数据 | SQLAlchemy async、Alembic 目录、表前缀 `keel_` |
| 权限 | User / Role / Menu / Api / Dept + JWT |
| 示例 | `/api/items/` 最小 CRUD |
| 规范 | `KeelResponse` · `KeelService` · `KeelViewSet` · `KeelModel` |

常用接口：

| 模块 | 路径 |
| --- | --- |
| 登录 | `POST /api/auth/login/` |
| 当前用户 | `GET /api/auth/me/` |
| 用户 / 角色 / 菜单 | `/api/users/` `/api/roles/` `/api/menus/` |
| API 同步 | `POST /api/apis/refresh/` |
| Demo | `/api/items/` |

---

## 业务扩展

生成模块：`make module name=order`


别在 `common/` 里塞业务。新能力按模块长：

```text
application/modules/<name>/
├── apis/            # ViewSet / 路由
├── models/          # SQLAlchemy 模型
├── serializers/     # 入参 / 出参
└── services/        # 业务动作
```

三步挂上去：

1. 在模块里写好 `apis` / `models` / `serializers` / `services`
2. 路由汇总进 [`application/apis.py`](application/apis.py)
3. 模型登记进 [`application/models/__init__.py`](application/models/__init__.py)（给 Alembic / `create_all` 看见）

约定尽量简单：

- 响应：`return KeelResponse(data=..., msg="...")`
- 模型：继承 `KeelModel`
- 服务：继承 `KeelService`
- 接口：继承 `KeelViewSet`（uuid / 分页 / 鉴权 / SQLAlchemy 已内置）
- 鉴权：`DependAuth` / `DependPermisson`（本地可 `DISABLE_AUTH=true`）

---

## 配置上线

完整变量见 [`.env.example`](.env.example)。真正常改的只有这些：

| 变量 | 干嘛的 |
| --- | --- |
| `DATABASE_URL` | 库连接（默认 SQLite 可跑） |
| `SECRET_KEY` | JWT 密钥（≥ 32） |
| `REDIS_URL` | 缓存 / token 黑名单（挂了会降级） |
| `AUTO_CREATE_TABLES` | 开发自动建表；生产改 `false` |
| `BOOTSTRAP_ADMIN_*` | 首启超管 |
| `REDIS_REQUIRED` | Redis 挂了是否硬失败（默认降级） |

本地可以偷懒：

```bash
AUTO_CREATE_TABLES=true
```

上生产前至少做这几件事：

1. `DEBUG=false`，换掉默认超管密码和 `SECRET_KEY`
2. `AUTO_CREATE_TABLES=false`，改用 Alembic：

```bash
make revision m="init"
make migrate
```

3. `DATABASE_URL` 指到 PostgreSQL（或你的目标库）
4. 按需启用 Redis，收紧 `CORS_ORIGINS`

测试：

```bash
make test
# 或
pytest -q
```

---

更多：`docs/ERROR_CODES.md` · `docs/REDIS.md`

## 库的分工

```text
fast_generic_api   库：ViewSet / Mixin / Backend
keel               应用：规范、RBAC、工程化、模块骨架
```

一个负责「怎么写接口」，一个负责「项目怎么立起来」。  
Keel **用**它，不 **叫**它的名字。

---

## 鸣谢

| | 项目 | 角色 |
| --- | --- | --- |
| ⚙️ | [fast_generic_api](https://github.com/fzf54122/facet) | CRUD 引擎 |
| ⚡ | [FastAPI](https://fastapi.tiangolo.com/) | 异步 Web 骨架 |
| 🗄️ | [SQLAlchemy](https://www.sqlalchemy.org/) · [Alembic](https://alembic.sqlalchemy.org/) | ORM · 迁移 |
| 🎯 | [Django REST framework](https://www.django-rest-framework.org/) | ViewSet 手感的源头 |

<div align="center">

龙骨立好了。剩下的，交给你的业务。

有用的话，给 [Keel](https://github.com/fzf54122/keel) 和 [fast_generic_api](https://github.com/fzf54122/facet) 各一颗 ⭐

<br/>

[Issues](https://github.com/fzf54122/keel/issues) · [License](LICENSE)

</div>