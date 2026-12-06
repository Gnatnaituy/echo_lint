# EchoLint 部署记录

> 本文件收录历次生产部署的详细记录（环境、数据迁移、验证结果、回滚点与遗留问题），按时间保留历史原貌。
> 2026-10-22 之前的条目为 **MySQL 8** 时代；此后为 PostgreSQL 17 + pgvector。当前状态见 [production-readiness.md](production-readiness.md)。
> 当前系统状态、验收清单与已知限制见 [production-readiness.md](production-readiness.md)。

---

## 部署记录（2026-10-20）

| 项 | 值 |
|---|---|
| 代码版本 | `main` @ `3d6dda9`（P1/P2 全部批次已合并并推送） |
| 服务器 | `root@<server-ip>`，部署目录 `<deploy-dir>` |
| 访问地址 | http://<server-ip>/ （HTTP/80；前端 nginx，后端仅 127.0.0.1:8082） |
| 管理员 | `admin`（密码在服务器 `<deploy-dir>/.env` 的 `APP_ADMIN_PASSWORD`） |
| 数据库 | `gx-mysql` 内 `echolint` 库；Flyway baseline v1；预置 191 词 |
| AI | DeepSeek 已加密落库（ProviderRegistry）；阿里云百炼待配置 `DASHSCOPE_API_KEY` |
| DB 备份 | `<deploy-dir>/backups/echolint-20261020-071045.sql.gz` |
| 镜像回滚 | `echolint-backend:rollback-20261020-071045`、`echolint-frontend:rollback-20261020-071045` |
| 验证 | 登录 200、匿名 API/上传 401、管理接口 200、容器 healthy、日志 0 ERROR、内存稳定（backend ~319MiB/512MiB） |

### 上线前仍需处理（P0/运维项，非 P1/P2 代码范围）

- **转写服务**：使用本机 whisper.cpp；需启动 `tools/whisper-server.sh --daemon` 并配置 `WHISPER_BASE_URL`/`WHISPER_API_KEY`，否则上传录音会转写失败（FAILED）。
  Linux 生产机额外前提（2026-11-03 补齐）：compose backend 已加 `extra_hosts: host.docker.internal:host-gateway`；
  宿主侧必须用 `WHISPER_HOST=0.0.0.0` 启动（脚本默认只绑 127.0.0.1，容器访问不到），且防火墙只放行
  Docker 网桥网段（whisper.cpp 无鉴权）。排障：`docker exec echolint-backend bash -c 'echo > /dev/tcp/host.docker.internal/9900 && echo REACHABLE'`；
  宿主机 `curl -s -o /dev/null -w '%{http_code}\n' -X POST http://127.0.0.1:9900/v1/audio/transcriptions -F file=@sample.wav -F model=whisper-1`。
- **HTTPS/域名**：当前 HTTP 明文、公网 80；建议域名 + 证书 + 反代，并把 `server.servlet.session.cookie.secure` 打开。
- **备份/监控**：本次为手工备份；建议 cron 每日 mysqldump + uploads 卷备份，接入 Prometheus 告警与日志轮转。
- **安全**：`APP_SECRET_KEY` 已配置，变更会导致已存供应商密文不可解密；管理员默认密码请首次登录后立即修改。

---

---

## 部署记录（2026-10-22，MySQL → PostgreSQL 正式切换）

| 项 | 值 |
|---|---|
| 代码版本 | `main` @ `9904bbc`（PostgreSQL/pgvector + RAG + 浅色分层界面） |
| 部署时间 | 2026-10-22 23:00–23:20（Asia/Shanghai），停机约 20 分钟 |
| 服务器 | `root@<server-ip>`，部署目录 `<deploy-dir>` |
| 访问地址 | http://<server-ip>/ （HTTP/80，nginx 1.31；前端 gzip + `/assets/` immutable 缓存） |
| 后端 | 仅 `127.0.0.1:8082`；健康检查 `/actuator/health` = `{"status":"UP"}` |
| 数据库 | PostgreSQL 17.11 + pgvector 0.8.7；容器 `echolint-postgres`，库/用户 `echolint`/`audit`，仅绑 `127.0.0.1:5433`，卷 `echolint_pg-data` |
| 迁移数据 | 13 张表 / 281 行（录音 9、流水线日志 37、审计 12、词库 191、知识 3、语料 8、AI 留痕 7、供应商 2、任务 8、复核 3、管理员 1）；逐行逐微秒校验一致 |
| 上传文件 | 沿用旧卷 `echolint_uploads`，9 条录音详情页音频 200 可播；新增 `echolint_knowledge-docs` 卷 |
| 旧库备份 | `<deploy-dir>/backups/echolint-mysql-20261022-230331.sql.gz`（16K，含 13 张表） |
| 回滚点 | 镜像 `echolint-backend:rollback-20261022-230331`、`echolint-frontend:rollback-20261022-230331`；旧 compose/.env/DEPLOY.md 在 `backups/*.mysql-20261022-230331*` |
| 验证 | 端到端冒烟 18/18：登录/登出、会话、录音列表 9、详情+音频、知识库 3、AI 留痕 7、审计、统计、RAG 设置、供应商列表；匿名 API/上传 401；重启后数据与 Flyway 历史不变；日志无 ERROR |

### 本次部署暴露的问题（已在 `docs/postgres-migration.md` §0 记录）

- **全新空库首次启动 Flyway V3 失败**：`V3__rag_embedding_1024.sql` 在 Hibernate 建表前 `UPDATE`
  业务表 → `relation "knowledge_entries" does not exist`，应用启动即崩。处理：首次启动临时
  `SPRING_FLYWAY_ENABLED=false` 建表，再恢复 Flyway 应用 V3（V1/V2/V3 全部 success）；未改动迁移文件。
- **pgloader 不支持 MySQL 8.4 认证**：QMynd 报 `MYSQL-UNSUPPORTED-AUTHENTICATION`，改用
  `tools/migrate_mysql_to_pg.py`（pymysql + psycopg2，281 行秒级搬完并做行数校验）。

### 2026-10-22 收尾补丁：复检队列分页

- 「人工复检 → 待复检」队列由「一次拉 100 条 + 前端筛选」改为**服务端分页**（10 条/页）：
  `GET /api/recordings` 新增 `unassigned` 参数（`assignedTo is null`），关键词/优先级/指派筛选全部下推服务端；
  队列底部显示「共 N 条」+ 翻页；复核完本页最后一条自动回退上一页；深链 `/review?id=N` 在目标不在当前页时按 id 拉详情。
- 测试：后端 **537** 项、前端 **135** 项（新增 `reviewQueue` 单测）全部通过；部署后接口冒烟通过
  （分页第 0/1 页、未指派 2 条、只看我的 1 条、关键词、优先级、组合筛选）。

### 上线后仍未处理（沿用旧状态，非本次部署范围）

- **转写未配置**：服务器无 whisper 服务，`WHISPER_BASE_URL` 指向不存在的 host.docker.internal:9900，
  上传录音会转写失败（FAILED）；需自建 whisper.cpp 或配置兼容 ASR。
  自建时的 Linux 前提：compose 的 `extra_hosts: host-gateway`（已补）负责让容器解析 host.docker.internal，
  但 whisper-server 默认只监听 127.0.0.1，必须用 `WHISPER_HOST=0.0.0.0` 启动并限制防火墙，否则即使宿主
  起了服务容器仍不可达（原记录归因于「服务不存在」，实际还有监听地址问题）。
- **RAG 未启用**：未配置 `DASHSCOPE_API_KEY`，`APP_RAG_ENABLED=false`；配密钥后可在设置页开启并全量重建索引。
- **HTTPS/域名**：仍为 HTTP 明文公网 80。
- **Flyway 10.10 对 PG 17 仅版本告警**（官方支持到 16），本次迁移正常执行，不影响功能。
- **备份/监控**：仍为手工备份；建议 cron 每日 `pg_dump` + uploads 卷备份。

---

## 部署记录（2026-10-23，前端 i18n 全站补全）

| 项 | 值 |
|---|---|
| 代码版本 | `main` @ `3f9a425`（内容页中英双语全站补全） |
| 部署时间 | 2026-10-23 12:42–12:44（Asia/Shanghai）；**仅前端**，后端/数据库未变，无停机 |
| 服务器 | `root@<server-ip>`，部署目录 `<deploy-dir>` |
| 访问地址 | http://<server-ip>/ |
| 变更范围 | 仅前端：替换 `<deploy-dir>/frontend/dist` → `docker compose build frontend && up -d frontend`；`nginx.conf`、后端、数据库均未改动 |
| 构建产物 | 本机 `npm run build`，入口 `assets/index-CTgObqZo.js`（旧入口 `assets/index-cGre2tOD.js`） |
| 回滚点 | 镜像 `echolint-frontend:rollback-20261023-124240`；旧 dist `backups/frontend-dist-20261023-124240.tgz` |
| 验证 | 线上入口 hash 与本地构建一致；frontend 容器 Up、nginx 无 error；API 同源代理匿名 401、backend healthy；Playwright 对公网入口做 15 条路由 EN 扫描：0 console/page error、0 raw key、中英切换正常（生产中文数据按约定保持原文） |

回滚命令（镜像已含旧 dist，直接回退镜像即可）：

    docker tag echolint-frontend:rollback-20261023-124240 echolint-frontend:deploy
    cd <deploy-dir> && docker compose up -d --force-recreate frontend

---

## 部署记录（2026-11-03，全量升级：审计 P0/P1/P2/P3 修复）

| 项 | 值 |
|---|---|
| 代码版本 | `main` @ `9ff8bb2` + **未提交工作区变更**（2026-11-03 审计修复：P0/P1 12 项 + P2/P3 42 项；含依赖升级与格式化） |
| 部署时间 | 2026-11-03 19:31–19:33（Asia/Shanghai）；后端/前端重建重启，PostgreSQL 未重建（无停机）；后端启动约 15s |
| 服务器 | `root@<server-ip>`，部署目录 `<deploy-dir>` |
| 访问地址 | http://<server-ip>/ |
| 变更范围 | 后端 jar（Spring Boot 3.3.5 → **3.5.16**，JRE21 运行 Java17 产物）、前端 dist（Vite 7 构建，入口 `assets/index-jNH0BYIu.js`）、`frontend/nginx.conf`（新增 5 个安全响应头 + CSP + 上传/音频代理优化）；服务器 compose/Dockerfile/内存限制保持原样 |
| 数据库 | Flyway 由 **v3 → v6**：应用 V4（pg_trgm/表达式索引 + corpus HNSW）、V5（pipeline_tasks 活动任务唯一索引）、V6（retention created_at 索引），执行 126ms；数据无变化（recordings 9 / app_user 1 / audit_logs 34） |
| 备份 | DB：`<deploy-dir>/backups/echolint-pg-20261103-193150.sql.gz`（16K）；配置/产物：`backups/docker-compose.20261103-193150.yml`、`backups/.env.20261103-193150`、`backups/artifacts-20261103-193150.tgz` |
| 回滚点 | 镜像 `echolint-backend:rollback-20261103-193150`、`echolint-frontend:rollback-20261103-193150` |
| 验证 | 容器 backend healthy（restarts=0）、frontend Up；日志 0 ERROR；`/actuator/health` UP、`/v3/api-docs` 200、Prometheus 8 个 `echolint_*` 业务指标；公网 `/` 200、`/login` 200、新入口 JS 200；匿名 API 401；安全响应头齐全（CSP/X-Frame/Referrer/Permissions/nosniff，`server_tokens off`）；管理员登录 200、`/api/auth/me` 200、`/api/users`、`/api/tasks`、录音 AI 留痕（ADMIN）200；错误口令第 5 次起 429；backend 内存约 326MiB/512MiB |
| 注意 | 会话纪元机制使**部署前所有登录会话立即失效**，用户需重新登录；空库首启 Flyway 顺序限制不变（本次为已有库升级，V4–V6 正常应用）；服务器无 whisper，上传录音仍会 FAILED |

回滚方式（应用层）：

    docker tag echolint-backend:rollback-20261103-193150 echolint-backend:deploy
    docker tag echolint-frontend:rollback-20261103-193150 echolint-frontend:deploy
    # 如需还原 nginx.conf/dist/jar，先从 artifacts-20261103-193150.tgz 解包回 <deploy-dir>/frontend、<deploy-dir>/backend
    cd <deploy-dir> && docker compose up -d --force-recreate backend frontend

数据库已应用 V4–V6（均为增量索引/约束，旧 jar 可兼容运行）；如需完全回退数据，使用上面的 pg_dump 备份恢复。

---

## 部署记录（2026-11-03 21:25，用户级菜单绑定）

| 项 | 值 |
|---|---|
| 代码版本 | `main` @ `1feb9eb` + **未提交工作区变更**（用户管理绑定菜单：MenuKey 枚举 / `app_user.menu_keys` / 用户管理 UI / 侧栏与路由菜单门禁） |
| 部署时间 | 2026-11-03 21:25–21:27（Asia/Shanghai）；后端/前端重建重启，PostgreSQL 未重建；backend 启动约 14.5s |
| 服务器 | `root@<server-ip>`，部署目录 `<deploy-dir>` |
| 访问地址 | http://<server-ip>/ |
| 变更范围 | 后端 jar（新增 `MenuKey` / `MenuOptionView` / `GET /api/users/menu-options` / `menuKeys` 字段 / 防锁死 409 / Flyway V7）；前端 dist（Vite 7 构建，入口 `assets/index-DeJkh4zL.js`）；服务器 compose/Dockerfile/nginx.conf/环境变量均未改动 |
| 数据库 | Flyway 由 **v6 → v7**（`V7__user_menu_binding.sql`，38ms）：`app_user` 新增 `menu_keys varchar(512)`（`NULL` = 不限制 = 跟随角色）；数据无变化，原有账号全部默认「全部菜单」，无需回填 |
| 备份 | DB：`<deploy-dir>/backups/echolint-pg-20261103-212514.sql.gz`（18K）；配置/产物：`backups/docker-compose.20261103-212514.yml`、`backups/.env.20261103-212514`、`backups/artifacts-20261103-212514.tgz`（86M，含旧 jar/dist/nginx.conf） |
| 回滚点 | 镜像 `echolint-backend:rollback-20261103-212514`、`echolint-frontend:rollback-20261103-212514` |
| 验证 | 容器 backend healthy（restarts=0）、frontend Up；日志 0 ERROR；公网 `/`、`/login`、`/users` 200，新入口 JS 200 且 hash 与本地构建一致；匿名 `/api/users`、`/api/recordings` 401；管理员登录 200、`/api/auth/me` 的 `menuKeys`=15、`/api/users/menu-options`=15 项（6 项 adminOnly）、`/api/users` 返回 `menuKeys`/`menuRestricted`；安全响应头（CSP/X-Frame/Referrer/nosniff）保持；backend 内存约 341MiB/512MiB |
| 注意 | 后端重启使部署前所有会话失效，用户需重新登录；菜单绑定只收窄前端导航/页面访问，接口权限仍按角色 URL 矩阵；服务器无 whisper 服务，上传录音仍会 FAILED |

回滚方式（应用层）：

    docker tag echolint-backend:rollback-20261103-212514 echolint-backend:deploy
    docker tag echolint-frontend:rollback-20261103-212514 echolint-frontend:deploy
    # 如需还原 jar/dist/nginx.conf，先从 artifacts-20261103-212514.tgz 解包回 <deploy-dir>/backend、<deploy-dir>/frontend
    cd <deploy-dir> && docker compose up -d --force-recreate backend frontend

数据库已应用 V7（仅加列，旧 jar 可兼容运行）；如需完全回退数据，使用上面的 pg_dump 备份恢复。


---

## 部署记录（2026-11-10 16:06，语音转写双 provider + 系统设置页重构）

| 项 | 值 |
|---|---|
| 代码版本 | `main` + **未提交工作区变更**（ASR 双 provider：本地 whisper.cpp + 阿里云百炼；系统设置页拆分为 5 个子页面；新增「语音转写」页） |
| 部署时间 | 2026-11-10 16:05–16:10（Asia/Shanghai）；后端/前端重建重启，PostgreSQL 未重建；backend 启动约 14s、Flyway 已处于 v7 无新迁移 |
| 访问地址 | https://www.ravooo.cn/settings（设置页子路由：`/screening` `/transcription` `/rag` `/notifications` `/runtime`） |
| 变更范围 | **后端**：新增 `com.echolint.asr` 包（`AsrSettingsService` / `LocalWhisperProvider` / `DashScopeAsrProvider` 等），`TranscriptionService` 改为按运行时配置分发；新增 `GET/PUT /api/settings/asr`、`POST /api/settings/asr/test`（仅 ADMIN）；配置落 `app_settings`、API Key 用 `SecretCipher` 加密、只回掩码。**前端**：`SettingsLayout` + 5 个子页 + 语音转写页（provider 切换/配置/连通性测试），`utils/asr.js` 归一化。 |
| 服务器侧 | 新增本地 whisper.cpp：`/opt/whisper.cpp`（OpenBLAS 编译）+ `ggml-small-q5_1`（181MB）+ systemd `whisper-server.service`（绑定 `172.22.0.1:9900`，`MemoryHigh=600M`/`MemoryMax=750M`/`OOMScoreAdjust=1000`/`Nice=10`，开机自启）；compose 给 backend 加 `extra_hosts: host.docker.internal:172.22.0.1` 与 ASR env 兜底（`ASR_TIMEOUT_SECONDS`/`DASHSCOPE_ASR_*`） |
| 转写默认方案 | 阿里云百炼 `qwen-audio-3.1-asr-flash-filetrans`（Key 由设置页写入、AES-GCM 加密存库，`apiKeySource=db`）；本地 whisper.cpp 保留为可选 provider，设置页一键切换、立即生效、重启保持 |
| 验证 | 两家 `/test` 均 ok（local 512ms / dashscope 592ms）；**真实录音端到端**：百炼 12s demo 2.77s 出稿（3 段、句级时间戳），本地 26s demo 18.6s 出稿（5 段）；设置重启后持久化（activeProvider=dashscope）；HTTPS `/settings/*` 全部 200；管理员 `GET /api/settings/asr` 200 且响应不含明文 Key；测试录音已删除 |
| 备份 | `<deploy-dir>/backups/deploy-20261110-160504/`：`app.jar`、`frontend-dist.tgz`、`docker-compose.yml`、`DEPLOY.md` |
| 回滚 | 应用层：还原备份 jar/dist 后 `docker compose up -d --force-recreate backend frontend`；仅切转写方案：在设置页把 provider 切回「本地 whisper.cpp」即可（无需回滚代码） |
| 注意 | 本地 whisper 常驻约 380–440MB（含 mmap 模型页），内存紧张时会被优先 OOM kill，不误伤 postgres/backend；百炼临时上传接口官方标注「100 QPS、勿用于高并发/生产」，结果 JSON 链接 24h、临时文件 48h，量大时应改用自有 OSS；`host.docker.internal` 显式映射到 compose 网关 `172.22.0.1`，若重建网络导致网段变化需同步调整 |

### 2026-11-10 16:22–16:25 修复轮（代码评审后重新部署）

评审发现并修复 1 个 Blocker + 3 个重要问题，随后重新构建部署 backend/frontend（PostgreSQL 未动）：

| 问题 | 修复 |
|---|---|
| 长录音结果 JSON 超过 WebClient 默认 256KB，整条转写失败 | 本地/百炼 WebClient 统一 `maxInMemorySize(32MB)`；新增 JDK `HttpServer` 假服务测试覆盖 >256KB 结果（3000 段） |
| 仅保存百炼 Key 就隐式切云 / 升级后配了 `DASHSCOPE_API_KEY` 自动切云 | 默认 provider 改 `local`；只有显式 `activeProvider` 才切换；未带 activeProvider 的 PUT 保持当前 provider 并显式落库防漂移 |
| 错误消息可能带出百炼临时 OSS 凭证（policy/signature/oss_access_key_id） | 错误只回 HTTP 状态 + `code/message/request_id`（OSS XML 仅白名单字段）或缺失字段名；原始响应只在 DEBUG 脱敏日志；补断言 |
| 双声道降级单路时云端只转 channel 0、另一侧静默丢失 | 降级前用 ffmpeg downmix 成 16k mono 再转写并记录 WARN；补 3 条降级路径单测 |
| 顺手 | `update` 加 `@Transactional`；本地探活 401/403 判「鉴权失败」；未知 `task_status` 快速失败；`SecurityMatrixTest` 补 PUT/POST 用例 |

- 测试：后端 714 → **731 tests 全绿**（净增 17）；前端 205 → **206 tests 全绿**
- 部署：备份 `backups/deploy-fix-20261110-162228/`；重建 backend/frontend 镜像并重启，Flyway 无新迁移
- 复验：`activeProvider=dashscope` 重启后保持；两家 `/test` 均 ok；真实录音端到端（百炼 15s 音频 5 段、本地 12s 音频 15.6s 出稿 1 段）；坏 upstream 错误消息不含凭证/响应体；`/settings/*` 深链 200；后端日志 0 ERROR
- 说明：生产库已显式存 `asr.provider=dashscope`，不受「默认 local」变更影响

### 2026-11-10 16:39–16:42 设置页二次重构（去重合并 + API Key 只存数据库）

| 项 | 值 |
|---|---|
| 变更 | **前端**：`/settings/screening` 由「当前生效 + 切换 + AI 供应商」三块合并为一张主卡片（状态行 + 供应商网格[可选中/编辑/新增/删除] + 模型 + 测试/保存），删除 `ActiveModelCard/ProviderRegistryCard/ProviderTestDialog`；`/settings/transcription` 合并为单卡（状态行 + provider 切换 + 仅选中 provider 配置 + 一组测试/保存）；`/settings/runtime` 移除全部 `*_API_KEY` 示例，改为「API Key 只存数据库」策略说明；RAG/通知合并重复说明块。**后端**：新增 `AsrKeyBootstrapRunner`，ASR 密钥运行时**只读 app_settings**（AES-GCM），环境变量仅首次启动引导一次（已有值不覆盖）；`GET/PUT /api/settings/asr` 删除 `apiKeySource/envHints` 字段。 |
| 测试 | 后端 731 → **735 tests 全绿**（+4：bootstrap 幂等/不覆盖/local 默认值/DB 故障不炸）；前端 206 → **209 tests 全绿**（+3：供应商网格合并）；lint/format/i18n/build 全绿 |
| 部署 | 备份 `backups/deploy-r2-20261110-163947/`；重建 backend/frontend 并重启，Flyway 无新迁移 |
| 密钥落库验证 | 首次启动日志「本地 whisper.cpp 的 API Key 已从环境变量 WHISPER_API_KEY 读取并加密落库（仅首次启动执行）」；`app_settings` 新增 `asr.local.api-key`（密文 44 字符），`asr.dashscope.api-key` 保持原值（updated_at 未变，未覆盖）；**再次重启 backend：无写入日志、两条密钥行时间戳不变** → 运行时确实只读 DB |
| 接口验证 | `GET /api/settings/asr` 字段仅 `activeProvider/timeoutSeconds/local/dashscope`，两 provider 均 `ready=true`、只回掩码（`****ocal` / `****LOOY`），不含 `apiKeySource/envHints`；两家 `/test` 均 ok |
| 端到端 | 百炼 9s demo → `COMPLIANT`、2 段、耗时 3.6s；`/settings/*` 深链 200，新入口 JS `assets/index-CcUZ47MT.js` 可访问，合并卡片与「API Key 只存数据库」文案已进入产物 |
| 说明 | `.env` 中的密钥类变量此后可删除（不会回退到 env）；修改密钥只能在系统设置页操作（加密落库、界面只显示掩码） |

### 2026-11-10 20:00–20:10 业务空间域名路径导致转写连通失败（排查与修复）

| 项 | 值 |
|---|---|
| 现象 | 设置页「测试连接」报 `调用异常: recvAddress(..) failed with error(-104): Connection reset by peer`，随后报 `HTTP 404: 响应为空`；正式转写不受影响（仍是旧地址） |
| 排查 | ① 后端日志确认到 `dashscope.aliyuncs.com:443` 连接被重置（瞬时网络层，重试即恢复）；② 用户把业务空间完整地址 `https://{workspace}.cn-beijing.maas.aliyuncs.com/api/v1` 填进了「服务地址」。后端会再拼 `/api/v1/uploads`，实际请求成 `/api/v1/api/v1/uploads` → 404 空响应。宿主机/容器直连该工作区域名均正常（无 key 返回 401），排除网络与域名问题 |
| 立即修复 | 通过设置接口把 `asr.dashscope.base-url` 修正为 `https://llm-….cn-beijing.maas.aliyuncs.com`（域名根）→ 测试连接 2/2 成功（~73ms），真实转写 18s demo → 4 段、耗时 4.1s |
| 代码加固 | 后端 `AsrSettingsService.normalizeDashScopeBaseUrl()`：保存与读取时把百炼 base-url 统一收敛为 `scheme://authority`（兼容历史库中的完整接口地址）；空响应错误提示补充「若为 HTTP 404，请检查服务地址是否为域名根、不要带 /api/v1」；前端提交前同样归一化 + 提示文案更正。新增单测：归一化 3 种输入 + 404 空响应提示 |
| 验证 | 后端 737 tests、前端 209 tests 全绿；部署后 PUT 带 `/api/v1` → GET 返回域名根；测试连接 + 端到端转写均正常 |

### 2026-11-10 20:15 录音上传失败（Network Error）排查

| 项 | 值 |
|---|---|
| 现象 | 录音管理页上传 4.62MB mp3 连续 3 次失败，列表显示「上传失败 / Network Error / 0%」，页面提示「1 个文件上传失败」 |
| 排查 | ① 宿主 nginx access log 中该用户会话**完全没有** `POST /api/recordings/upload`（只有 GET 轮询，均 200）→ 请求未到达服务器；② 该用户请求在 **20:04–20:08 完全中断**，20:08:49 出现 401（20:05–20:06 部署重启导致会话失效），20:08:52 重新登录；③ 服务端用 curl 走同一 HTTPS 路径上传合法 mp3 → **HTTP 202**、0.29s，前端 nginx/后端/体积限制（201m / 200MB）均正常；④ 部署窗口内容器重启，客户端网络同时中断，axios 无响应 → `Network Error` |
| 结论 | 非服务端故障：失败发生在客户端/网络层（请求未发出），时间点与部署重启窗口重叠；重启亦使内存会话失效（用户随后被 401 并重新登录） |
| 改进（已上线） | 上传新增「网络层失败自动重试一次」；错误原因细化（HTTP 状态 + 后端 message / 网络错误 / 超时，替代裸 `Network Error`）；修正上传上限文案（对话框/提示原写 25MB，实际 `MAX_UPLOAD_BYTES` 默认 200MB，改为按配置动态展示） |
| 验证 | 前端 210 tests、lint/format/i18n/build 全绿；线上新入口 JS 200、`recordings` 深链 200、错误文案已进产物 |
| 备份 | `backups/fe-r4-20261110-201542/`（前端 dist） |

### 2026-11-10 20:22 上传失败定位：`net::ERR_ACCESS_DENIED`（客户端本地拦截）

| 项 | 值 |
|---|---|
| 关键证据 | 浏览器控制台：`POST https://ravooo.cn/api/recordings/upload net::ERR_ACCESS_DENIED`。该错误由 Chrome 在**发出请求前**产生（本机扩展 / 安全软件 / VPN 代理 / 企业策略拦截），不是服务端响应；宿主 nginx 与前端容器日志中确实**没有任何**该请求 |
| 服务端复测 | 从服务器走公网 IP、HTTP/2 与 HTTP/1.1 分别上传 4.6MB 均到达后端（HTTP 202/400 取决于文件内容），说明 nginx、体积限制与链路均正常 |
| 结论 | 失败发生在用户本机网络栈：常见于安全 DLP 插件（如 Netskope / 深信服 / 奇安信等）、广告/隐私扩展、系统代理/VPN、Chrome 企业策略；小 GET/登录 POST 正常、仅带文件的 multipart POST 被拦 |
| 处理 | ① 指导用户用无痕窗口 / Safari / 手机热点 / 其它上传入口分别验证以定位拦截层；② 抓包（tcpdump，端口 443、用户 IP）持续监听用于确认「零包到达」；③ 顺手修复控制台 `favicon.svg 403`（静态文件权限 600 → Dockerfile 增加 `chmod -R a+rX`）；④ 网络错误提示补充「可能被浏览器插件/安全软件/VPN 代理拦截」 |
| 验证 | favicon 200、新入口 JS 200、上传错误文案已进产物；前端 210 tests、lint/format/i18n/build 全绿 |

### 2026-11-10 20:35 双声道对话 UI 改版

| 项 | 值 |
|---|---|
| 背景 | 双声道录音详情/复检页的「对话」双栏视图视觉偏平（气泡样式简单、左右两侧区分弱、时间戳像按钮） |
| 改版 | 改为聊天气泡式对话：左/右说话人彩色头像（品牌蓝 / 紫色渐变）+ 左右分列气泡；气泡内头部显示说话人 + 时间戳（hover 变品牌色、点击跳转）；同一说话人连续发言合并（隐藏重复头像、收紧间距）；播放中当前句加光环 + 呼吸点；图例改为左右两位说话人的「名片 + 双声道对话」分隔线；命中/AI 原句标记、点击跳转、自动滚动跟随等行为不变 |
| 兼容 | 仅作用于 `layout=dialogue`（双声道），单声道逐句列表样式不变；窄屏（≤560px）气泡放宽、头像缩小 |
| 验证 | 前端 212 tests、lint/format/i18n/build 全绿；线上入口 JS 200、`/recordings` 200、新文案已进产物 |

### 2026-11-10 21:00 三页模型配置界面对齐 + 知识增强 embedding 可切换

| 项 | 值 |
|---|---|
| 背景 | 复筛模型页为「状态行 + 供应商卡片网格 + 模型 + 测试/保存」；语音转写用分段切换器、知识增强 embedding 只读展示，交互与视觉不一致 |
| 前端 | 抽共享组件 `ConfigStatusBar.vue` / `ProviderCardGrid.vue` / `SettingsActionBar.vue`，复筛、转写、知识增强三页同构：统一当前生效状态行、供应商卡片（就绪/密钥掩码/停用灰显原因）、模型选择与底部「测试/保存并生效」；复筛页行为不变，转写页 provider 改卡片网格，知识增强 embedding 段支持选供应商/模型并保存，`embeddingChanged=true` 时提示「历史索引需要重建」并复用重建入口 |
| 后端 | RAG embedding 供应商/模型可运行时配置：新增 `RagEmbeddingSettingsResolver`，落库 `rag.embedding.provider/model`（DB 优先、env 兜底），`RagSettingsService` 视图/校验与 `RagEmbeddingClient` 实际调用统一使用解析值；`GET /api/settings/rag` embedding 段新增 providerId/model/source/models[]，`PUT` 支持 `embedding:{provider,model}` 并返回 `embeddingChanged`；校验未知/停用/未配 Key 供应商与 model 长度 |
| 验证 | 后端 735→**756 tests**、前端 212→**213 tests** 全绿；线上契约：GET embedding 新字段齐全，同值 PUT `embeddingChanged=false`，切 `text-embedding-v3` → true、切回 → true，未知供应商 400，`/settings/rag/test` 用解析值调用成功（维度 1024 / 23 tokens）；ASR 与复筛模型接口回归正常；三页深链 200、「重建索引」文案已进产物；后端 0 ERROR |
| 备份 | `backups/deploy-r5-20261110-205900/`（上一版 jar + 前端 dist） |
| 注意 | 切换 embedding 模型不会自动重建索引（维度/路径/超时仍由 yml 决定）；页面会提示管理员手动重建 |

### 2026-11-10 21:10 录音列表：方向独立列 + 完整通话时间 + 通话时长列

| 项 | 值 |
|---|---|
| 背景 | 通话方向原本挤在「通话时间」单元格里，时间只显示 MM-DD HH:mm，时长藏在文件名下方副标题 |
| 改动 | 录音管理表格：「方向」独立列（呼入 / 呼出 / 未知，chip 区分颜色）；「通话时间」改为完整 `YYYY-MM-DD HH:mm:ss`（列宽 170）；其后新增「通话时长」列（按分/秒展示）；文件名副标题移除时长避免重复 |
| 验证 | 前端 213 tests、lint/format/i18n/build 全绿；线上入口 JS 200、`/recordings` 200、新列文案已进产物；列表 API 字段方向/完整时间/时长均正常返回（INBOUND/OUTBOUND + 2026-10-20T12:15:32 + 9s） |

### 2026-11-10 21:20 声道列显示省略号（…）修复

| 项 | 值 |
|---|---|
| 现象 | 录音列表「声道」列的「单声道」后面出现三个点（省略号） |
| 原因 | 该列宽 88px，而表格单元格有全局 18px 左右内边距，可用宽度仅 52px；「单声道」chip 约 56px，内容溢出触发 Element Plus 单元格 `text-overflow: ellipsis` 显示「…」 |
| 修复 | 声道列加宽到 96px 并改用窄列样式（12px 内边距，可用 72px）；「方向」「通话时长」两列也统一加窄列样式与宽度（防止英文/长文案出现同类省略号） |
| 验证 | 线上中文界面真实浏览器截图确认「单声道」完整显示、无省略号；英文界面 "Mono" 正常；前端 213 tests / lint / format / i18n / build 全绿 |

### 2026-11-10 22:05 品牌 Logo 优化

| 项 | 值 |
|---|---|
| 背景 | 侧栏/登录页原用通用耳机图标（Headset），缺少品牌辨识度 |
| 改动 | 新品牌标识：圆角方块品牌渐变 + 白色声波（Echo）+ 薄荷绿对勾（Lint，代表合规稽核）；新增共享组件 `components/BrandMark.vue` 统一侧栏/登录页，`favicon.svg` 同步替换（16px 下仍可辨识） |
| 验证 | 线上真实浏览器截图确认登录页 42px、侧栏 34px 显示清晰；favicon 200；前端 213 tests / lint / format / build 全绿 |

### 2026-11-16 19:02 窄屏录音列表信息卡 + 抽屉无障碍修复

| 项 | 值 |
|---|---|
| 代码版本 | `main` @ `9847d24` + 未提交工作区变更（6 个前端文件，+433/−36） |
| 部署时间 | 2026-11-16 19:02–19:04（Asia/Shanghai）；仅重新构建前端镜像，容器整体重启约 30s |
| 服务器 | `root@<server-ip>`，部署目录 `/opt/echolint`（无 git，dist 直传） |
| 变更范围 | 前端 dist（入口 `index-3I36SBmY.js`，样式 `index-BMwCHW--.css`）；后端 jar / compose / nginx.conf 均未改动 |
| 回滚点 | dist 快照 `backups/frontend-dist-20261116-190241`；镜像 `echolint-frontend:rollback-20261116-190244` |
| 改动摘要 | 录音列表按容器宽度四级响应（收优先级 → 收指派 → 收时长/声道 → 换信息卡）；卡片补齐认领 / 重新处理 / 去复检入口与复筛中、复检人信息；详情抽屉新增删除（窄屏唯一可达路径）；修正方向 chip 样式与 `aria-label` 吞语义；`AppHeader` 补 `aria-expanded`/`aria-controls`；抽屉焦点迁移改到下一帧；AiChat 详情列数改按抽屉宽度而非表格宽度 |
| 验证 | 本地 213 tests / eslint / prettier / i18n / build 全绿；线上 `index-3I36SBmY.js` 200、`/recordings` 200、443 vhost 返回新构建；三容器 healthy，后端日志无 ERROR |
| 注意 | 后端与 postgres 随 compose 一并重启（依赖链），部署前会话不受影响（未改会话纪元）；卡片布局未经真实浏览器人工验收，仅代码与构建验证 |

### 2026-11-21 20:49 Jaeger 嵌入平台（B+A 完整版）上线

| 项 | 值 |
|---|---|
| 代码版本 | `main` @ `d1b1c41`（feat(web): embed Jaeger UI in platform with trace deep links；backend 767 / frontend 213 测试全绿后构建） |
| 部署时间 | 2026-11-21 20:43–20:52（Asia/Shanghai）；backend/frontend 镜像重建 + jaeger 新容器；**postgres 未重启**（compose 只重建有变更的服务） |
| 变更范围 | backend `app.jar`（OTel bridge、`PipelineTaskView.traceId`、`MenuKey.TRACING`）；frontend `dist` + `nginx.conf`（`/jaeger/` 同域反代 + `auth_request` 登录网关 + CSP 豁免）；`docker-compose.yml`（新增 jaeger 服务、backend 补 `OTEL_TRACING_ENDPOINT`/`OTEL_TRACING_SAMPLING_PROBABILITY`、`MaxMetaspaceSize` 128m→160m）；新增 `jaeger.yml` |
| 内存限额 | 四容器全 capped：postgres 448m / backend 512m / frontend 64m / **jaeger 256m（新增，OOM 自动重启即清，诊断工具定位）**；总 cap 1280m，宿主 2C/1.6G + 2G swap |
| 镜像来源 | jaeger 经 daocloud 拉取：`docker.m.daocloud.io/jaegertracing/jaeger:2.23.0`（Docker Hub 在服务器不可达） |
| 回滚点 | `backups/deploy-jaeger-20261121-204322/`（旧 jar / dist / nginx.conf / compose 快照）+ 镜像 `echolint-backend:rollback-20261121-204322`、`echolint-frontend:rollback-20261121-204322`；回滚需同时移除 compose 中 jaeger 服务 |
| 验证 | 匿名 `/jaeger/` 401（网关生效）；管理员登录 200 后点开「链路追踪」菜单，`/tracing` iframe 内 Jaeger 搜索界面水合正常（真实浏览器）；Flyway V8 `pipeline_tasks.traceparent` 落列；OTLP 端到端（探测请求 span 入库，services 含 `echolint`）；frontend 容器内可达 `jaeger:16686`、运行中配置含 auth_request；四容器 healthy，stats：backend 326Mi/512m、jaeger 39Mi/256m、JVM 零 export 失败/OOM |
| 注意 | ① 服务器 `.env` 的 `APP_ADMIN_PASSWORD` 原为首次引导的随机串，与数据库实际口令（后经 UI 修改）不一致——已按管理员确认对齐并补验：`admin/admin12345` 登录 200、登录态 `/jaeger/`→200、`/jaeger/api/v3/*`→200（网关正路径全通）；② backend JVM 其余参数不动（-Xmx256m/SerialGC 系小内存既有调优）；③ jaeger UI 公网入口 = 平台域名 `/jaeger/`，SSH 隧道 16686 降级为备用直访 |

### 2026-11-22 18:06 UI 密度优化（去背景板 + 表头对比度 + 边距收紧）上线

| 项 | 值 |
|---|---|
| 代码版本 | `main` @ `6f2f578`（2ac1bea feat(web): drop shell content board and tighten page margins；6f2f578 fix(web): boost table header contrast and clip flush tables to panel radius；frontend 213 tests 全绿） |
| 部署时间 | 2026-11-22 18:02–18:06（Asia/Shanghai）；纯前端 dist 直传 + 重建 frontend 镜像 |
| 变更范围 | 仅前端 `dist`（入口 `index-Blw6r_rl.js`，样式 `index-01K5XPwK.css`）；后端 jar / compose / nginx.conf 均未改动 |
| 回滚点 | dist 快照 `backups/frontend-dist-20261122-180245` + 镜像 `echolint-frontend:rollback-20261122-180245`；服务器 `frontend/dist.old` 就地保留 |
| 改动摘要 | ① 移除 shell-content 独立「背景板」（边框/圆角/渐变底/外边距），页面直铺浅灰蓝画布；② 内容页边距 20/22/34 → 14/16/24px（窄屏 12/14/24 → 10/12/20）；③ 数据大屏页边距 clamp 收一档（1920 宽上下 26→14、左右 34→18）；④ el-table 表头改白底 + 深墨列名（`var(--surface)` / `var(--ink-800)`），对齐 panel 标题观感；⑤ `.panel:has(> .el-table)` 统一 `overflow: hidden`，贴边表格方角不再压掉面板圆角 |
| 验证 | 四容器 up/healthy（postgres 未重启，仅 backend 随依赖链重启约 30s）；host nginx 443 → 200；线上 CSS 实测含 `padding:14px 16px 24px`、`.panel:has(>.el-table){overflow:hidden}`、`--el-table-header-bg-color: var(--surface)` / `--el-table-header-text-color: var(--ink-800)`，Screen 分包含 `clamp(8px,.9vw,14px) clamp(10px,1.1vw,18px)`；本地 `npm test` 213 全绿 |
| 注意 | 本机 clash TUN 全局截流会让公网 curl 出现 TLS 000（exit 35）假象——部署后验证一律 SSH 进服务器内部 curl 为准；`frontend/dist/` 在 `.gitignore` 中，仓库不含构建产物，构建发生在本地与服务器镜像内两处、内容一致 |

### 2026-11-22 20:39 宽屏去空白边带（.page 撤宽度上限）上线

| 项 | 值 |
|---|---|
| 代码版本 | `main` @ `6ce8094`（fix(web): let page content fill wide screens without side bands） |
| 部署时间 | 2026-11-22 20:39–20:41（Asia/Shanghai）；纯前端 dist 直传 + 重建 frontend 镜像 |
| 变更范围 | 仅前端 `dist`（入口 `index-fwtVEsCR.js`，样式 `index-8hKxUMfH.css`）；后端 jar / compose / nginx.conf 均未改动 |
| 回滚点 | dist 快照 `backups/frontend-dist-20261122-203908` + 镜像 `echolint-frontend:rollback-20261122-203908`；服务器 `frontend/dist.old` 就地保留 |
| 改动摘要 | 移除 `.page` 的 `max-width:1560px` + `margin:0 auto`；宽屏（>1560px）下内容铺满画布，两侧仅剩 shell-content 的 16px 页边距（与窄屏一致），消除大屏两侧大片空白边带 |
| 验证 | 本地 compose 2560px 宽视口实测：`.page` computed max-width `none` / margin `0`，页面宽 2292 = 内容区 2324 − 2×16，两侧间距各 16px；服务器内部 `curl --resolve ravooo.cn:443:127.0.0.1 https://ravooo.cn/` → 200，线上 CSS `index-8hKxUMfH.css` 的 `.page` 规则仅剩入场动画、`max-width:1560px` 零匹配；backend / postgres 本次均未重启（backend up 3h、postgres up 6d） |
| 注意 | frontend 容器在服务器 compose 中未定义 healthcheck（`State.Health: null`），`docker compose ps` 永远不显示 `(healthy)`——验收以容器 Up + 静态资源 200 为准，勿等 healthy 标记 |

### 2026-11-26 15:27 语料弹窗误触提交 + 任务队列孤儿任务修复上线

| 项 | 值 |
|---|---|
| 代码版本 | `main` @ `fe284c2` + 当时**未提交工作区变更**（前端 Corpus/Dictionary/Tasks，后端录音删除级联清理任务）；该批次随后入库为 `8e810ab`（后端级联）/ `306ac43` + `387baa0`（前端），另有审查后加固 `8397f48`（删除行锁防孤儿任务）与 `7acea21`（错误文案抽 utils + 单测）**未随本次部署上线** |
| 部署时间 | 2026-11-26 15:27–15:30（Asia/Shanghai）；backend/frontend 镜像重建并重启 backend（约 14s 启动），postgres/jaeger 未重启 |
| 变更范围 | backend `app.jar`（`RecordingService.delete` 级联删除 `pipeline_tasks`，新增 `PipelineTaskService.deleteForRecording` + repository 派生删除）；frontend `dist`（入口 `index-DH_5m0h-.js`，样式 `index-8hKxUMfH.css`）；compose / nginx.conf 未改动 |
| 改动摘要 | ① 语料新增弹窗中「违规样本/合规样本」「违规类型」原生按钮补 `type="button"` + `el-form @submit.prevent`，修复点击选项触发原生表单提交、整页刷新导致弹窗消失；敏感词库严重级别 chips 同类修复；② 任务队列重试 404 保留后端 message（如「录音不存在: 1017」），不再误报「后端未提供接口/请确认后端版本」；③ 删除录音时一并删除其任务，杜绝指向已删录音的孤儿任务 |
| 数据清理 | 生产库存在 9 条历史孤儿任务（指向已删除录音 1010–1018，含截图中的 task 20 / recording 1017）；清理前整表快照 `backups/deploy-taskfix-20261126-152734/orphan-tasks-all.csv`，`DELETE 9` 后剩余 10 条（均指向现存录音） |
| 回滚点 | `backups/deploy-taskfix-20261126-152734/`（旧 `app.jar`、`frontend-dist`、`docker-compose.yml`、孤儿任务 CSV）+ 镜像 `echolint-backend:rollback-20261126-152734`、`echolint-frontend:rollback-20261126-152734`；服务器 `backend/app.jar.old`、`frontend/dist.old` 就地保留 |
| 验证 | 本地：backend 全量 `mvn test` 通过（含新增 `deleteForRecording` / 删除级联断言）、frontend 213 tests / prettier / eslint（仅 2 条既有 warning）/ build 全绿；线上：backend healthy restarts=0、frontend Up，公网 `/` 200 + 入口 `index-DH_5m0h-.js` 200，Corpus/Dictionary/Tasks 分块均 200 且 Tasks 分块含 `action404` 分支；管理员登录 200、`/api/tasks` 200；`POST /api/tasks/20/retry` 返回 `404 {"message":"录音不存在: 1017"}`（新文案链路生效），清理后该任务已不存在 |
| 注意 | backend 重启使部署前所有会话失效，用户需重新登录；frontend 容器仍无 healthcheck，验收以容器 Up + 静态资源 200 为准；孤儿任务清理为一次性数据订正，代码修复保证此后删除录音不再产生同类残留 |
