# 本地开发环境（805889095-eng/hindsight fork）

本文件记录本机以源码方式跑起 Hindsight 的配置，避免下次重装踩同样的坑。

## 环境事实

- 本机路径：`/home/xc/hindsight`（分支 `dev`）
- Python：`.venv` 里是 **3.11.15**（项目 `.python-version` 要求 3.11，不要用系统 3.14）
- 依赖安装：`uv sync --directory hindsight-api/`
- 运行：`.venv/bin/hindsight-api`（先 `set -a; source .env; set +a`）
- 端口：**8090**（避开本机 Docker 生产容器的 8888）
- 数据库：pg0-embedded 自建实例 `~/.pg0/instances/hindsight/data`，独立于生产库

## 三个必须注意的坑

### 1. `uv` 会被 Hermes 运行时环境变量劫持

Hermes 的 shell 里预设了：

```
UV_PYTHON=/home/xc/.hermes/tools/python-3.14.9-.../bin/python3
UV_SYSTEM_PYTHON=1
UV_PROJECT_ENVIRONMENT=/home/xc/.hermes/tools/python-3.14.9-...
```

直接 `uv sync` 会把项目的 245 个依赖（含 torch 695MB）灌进 Hermes 自己的 python 环境，
既不建项目 `.venv`，也会污染 Hermes 依赖。**每次 uv 操作前必须：**

```bash
unset UV_PYTHON UV_SYSTEM_PYTHON UV_PROJECT_ENVIRONMENT
```

### 2. 直连 GitHub / PyPI 极慢，必须挂代理

实测同一时刻：直连 `codeload.github.com` 127 KB/s，走 `http://192.168.5.2:7894` 13.4 MB/s（差 100 倍）。
`uv sync` 不挂代理时 torch 单个包要下十几分钟。

```bash
export HTTPS_PROXY=http://192.168.5.2:7894 HTTP_PROXY=$HTTPS_PROXY
git config http.proxy http://192.168.5.2:7894   # 仅本仓库
```

### 3. 清理 uv 进程别用 `pgrep -f "uv sync"`

该模式会匹配到执行这条命令的 shell 自身，导致 `kill` 把自己的命令打断（命令返回 SIGTERM）。
用精确进程名：`pgrep -x uv`。

## 起停

```bash
# 起
cd /home/xc/hindsight && set -a && source .env && set +a && .venv/bin/hindsight-api &

# 健康检查
curl -s http://127.0.0.1:8090/health

# 停（精确匹配本项目 venv）
pgrep -f "^/home/xc/hindsight/.venv/bin/python.*hindsight-api" | xargs -r kill
```

## 分支约定

- `main`：上游镜像，保持干净，用 GitHub 页面的 **Sync fork** 跟版
- `dev`：所有本地改动都提交到这里，升级时 `git checkout main && git pull && git checkout dev && git merge main`

## 验证过的 API 最小回路

```bash
# 写入
curl -X POST http://127.0.0.1:8090/v1/default/banks/<bank>/memories \
  -H 'Content-Type: application/json' \
  -d '{"items":[{"content":"要记住的内容"}]}'

# 检索
curl -X POST http://127.0.0.1:8090/v1/default/banks/<bank>/memories/recall \
  -H 'Content-Type: application/json' \
  -d '{"query":"问题"}'
```

注意：retain 的 body 必须是 `{"items":[{...}]}`，不是单个对象；`rerank` 字段要传对象而非布尔值。
