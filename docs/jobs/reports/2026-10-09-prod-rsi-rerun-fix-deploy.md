# 2026-10-09 Prod RSI 重跑修复部署

时间：2026-10-09 06:39 UTC 完成容器切换，随后完成健康验证。

范围：本机 `fleur-prod` Compose 栈，部署每日 Furnace `replace-cascade` 修复和 BaoStock 请求超时默认值；未启动资产物化或重跑历史失败任务。

## 部署内容

- Git 基线：`cecda70b702451834993d1d1cb6753cb7568b895`，包含工作区未提交修改。
- 生产镜像与工作区的 `pipeline/uv.lock`、root 和 scheduler `pyproject.toml` SHA-256 一致。
- 对比全部 scheduler Python 源文件，仅 `defs/config/models.py` 和 `defs/daily/source_to_marts.py` 不同；本次将这两个文件复制到修复镜像。
- 新镜像验证：六个 Furnace 指标的非 dry-run daily plan 均为 `replace-cascade`，调度 cron 为 `45 18 * * *`（Asia/Shanghai），BaoStock 请求超时默认值为 60 秒。

## 构建与切换

标准 Compose 构建期间，Rust/Debian 基础镜像下载缓慢。nginx/Racingline 构建已经完成；停止尚未完成的构建后，以已部署 Dagster 镜像为基础构建 Python 修复镜像，复用原依赖和 Furnace binary。

保留原镜像：

```bash
docker image tag sha256:fb6cca3578f89e26a588f8cfa5dd94bfe85d8ba328970adb74c3fc8ddef26744 fleur/dagster:before-rsi-20261009
```

本次临时 Dockerfile 内容：

```dockerfile
FROM fleur/dagster:before-rsi-20261009
WORKDIR /app/pipeline
COPY pipeline/scheduler/src/scheduler/defs/config/models.py ./scheduler/src/scheduler/defs/config/models.py
COPY pipeline/scheduler/src/scheduler/defs/daily/source_to_marts.py ./scheduler/src/scheduler/defs/daily/source_to_marts.py
RUN uv run python -m compileall -q scheduler/src/scheduler
```

在仓库根目录执行：

```bash
docker build -f /tmp/fleur-prod-rsi-20261009.Dockerfile -t fleur/dagster:local .
docker compose --env-file .env -f deploy/docker-compose.yml run --rm --no-deps -T dagster-webserver uv run dg check defs --target-path scheduler
docker compose --env-file .env -f deploy/docker-compose.yml up -d --no-build --wait --wait-timeout 180
```

切换前通过生产 Dagster instance 确认 STARTING、STARTED、CANCELING、QUEUED 状态的任务总数为 0。

## 验证结果

| 项目 | 结果 |
|---|---|
| Dagster webserver / daemon 镜像 | `sha256:34882a380f48ebae9195dcdbb3c909eee9517b8fdb94888f50173086bac709e0` |
| nginx/Racingline 镜像 | `sha256:070e4164ec2c5d80dd3c4ef24a2d6cd165da646a65104b8107e881835afd5e50` |
| 新镜像 `dg check defs` | YAML 和 definitions 全部通过 |
| 生产容器中的两个修改文件 | SHA-256 与工作区一致 |
| Dagster daemon | `uv run dagster-daemon liveness-check` 返回 `Daemon live` |
| Dagster GraphQL workspace | `scheduler.definitions` 为 `LOADED`，类型为 `RepositoryLocation` |
| `http://127.0.0.1:35080/` | HTTP 200 |
| `http://127.0.0.1:35080/rearview/health` | HTTP 200 |
| `http://127.0.0.1:35080/dagster/` | HTTP 200 |
| db-migrate / rearview-catalog-sync / rustfs-init | 均退出 0 |
| Compose 常驻服务 | 全部 running，配置了 healthcheck 的服务全部 healthy |

旧 child run 的 `append-latest` 配置不会随部署变更。恢复操作见 [Furnace 写入模式](../../architecture/furnace.md#daily-重跑与写入模式)。

仅回退本次 Dagster 修复时，可将 `fleur/dagster:before-rsi-20261009` 重新标记为 `fleur/dagster:local`，在无活动任务时重建 webserver 和 daemon，并重新检查健康状态。该镜像保留了部署前的写入行为。
