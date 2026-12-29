# 用 Docker Compose 运行 mcp-proxy

把现有文件放到 **`./config/mcp-servers.json`**，保留各服务 `env` 里的密钥即可。只需要支持 Linux 容器的 Docker 和 Compose，无需在宿主机安装 Node.js、uv 或 mcp-proxy。

## 首次启动

1. 在 `compose.yaml` 旁创建 `config` 目录，放入你的 JSON。停止原来占用 `18080` 的代理。
2. 如果客户端从局域网访问，取消 `compose.yaml` 中示例 `--allowed-host` 行的注释，换成客户端实际访问的地址，例如 `--allowed-host=192.168.1.20:18080`。使用多个 IP 或域名时每个地址写一行。本机访问可跳过这一步。
3. 在 `compose.yaml` 所在目录执行以下命令。

```sh
docker compose up -d
docker compose ps
docker compose logs --tail 50 mcp-proxy
```

首次运行 `npx` 或 `uvx` 可能需要联网下载依赖。打开 [服务状态](http://127.0.0.1:18080/status) 检查每个服务。以 JSON 中名为 `fetch` 的服务为例，客户端可使用以下地址。

| 传输方式 | 本机地址 |
| --- | --- |
| Streamable HTTP | `http://127.0.0.1:18080/servers/fetch/mcp` |
| SSE | `http://127.0.0.1:18080/servers/fetch/sse` |

### 访问安全

沿用原来的 `0.0.0.0:18080` 和 `--allow-origin=*`，默认没有入站认证。能访问代理的客户端可能借助你的密钥调用工具。请限制到可信网络，勿直接暴露到公网。

- 只在本机用时，将[端口映射](https://docs.docker.com/engine/network/port-publishing/)改为 `"127.0.0.1:18080:18080"`。
- 如需认证，在运行 Compose 的环境里设置 `MCP_PROXY_AUTH_TOKEN` 后执行 `docker compose up -d`，客户端及状态请求均需带 `Authorization: Bearer <令牌>`。详见 [mcp-proxy 访问控制说明](https://pypi.org/project/mcp-proxy/0.15.4/)。

## 改配置和密钥

直接编辑并保存 `config/mcp-servers.json`。运行中的容器每 3 秒检查一次文件内容。JSON 语法错误时继续使用原配置，语法正确的变更会触发整个容器重启，已有连接需要重连。语法检查无法判断命令或密钥是否有效，重启后请查看 `/status`。修改 `compose.yaml` 后执行 `docker compose up -d`。

如果需要对照格式，下面是一个不含密钥的示例。

```json
{
  "mcpServers": {
    "fetch": {
      "command": "uvx",
      "args": ["mcp-server-fetch"]
    },
    "files": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/data/files"]
    }
  }
}
```

- 使用 `files` 示例前先建好宿主机的 `data/files`。仅向文件服务开放需要的子目录。
- 命令在 Linux 容器内运行。将 `npx.cmd` 改成 `npx`，去掉 `cmd /c` 等外壳。自己的 Node 脚本可放到 `data/my-server/index.js`，用 `"command": "node", "args": ["/data/my-server/index.js"]` 启动。请准备好脚本依赖。
- 密钥优先放在对应服务的 `env` 对象中，避免写入可能出现在日志里的 `args`。同一容器内的服务都能读取配置，只运行可信程序。不要把配置、数据、日志或备份公开或提交到 Git。

## 宿主机目录和版本

四项都使用相对路径[绑定挂载](https://docs.docker.com/engine/storage/bind-mounts/)，没有 Docker 命名卷或匿名卷。容器根文件系统只读。

| 宿主机 | 容器 | 用途 |
| --- | --- | --- |
| `./config/` | `/config` | 只读配置，含 `mcp-servers.json` |
| `./data/` | `/data` | 主目录和工作目录，包含服务数据、脚本、npm 和 uv 缓存 |
| `./bin/` | `/opt/bin` | 实际运行的 `node`、`uv`、`uvx` 和版本清单 |
| `./tmp/` | `/tmp` | 临时文件 |

启动时会校验并同步镜像自带的二进制文件。请让 `bin` 所在文件系统允许执行程序，手工替换的版本会在下次启动时被还原。升级时修改 `image` 的版本标签，保留 `-debian-node` 后缀，再执行 `docker compose up -d`。

**在宿主机查看版本**　Windows PowerShell 用 `Get-Content .\bin\versions.txt`，Linux 或 macOS 用 `cat ./bin/versions.txt`。二进制是 Linux 版，架构和运行库兼容的 Linux 主机还可以直接执行 `./bin/node --version` 和 `./bin/uv --version`。

## 重启和迁移

Docker 的 [`unless-stopped` 策略](https://docs.docker.com/engine/containers/start-containers-automatically/)会在代理退出或 Docker 引擎重启后恢复服务。手动 `docker compose stop` 后需用 `docker compose up -d` 恢复。开机自启还需要宿主机自动启动 Docker。

迁移时执行 `docker compose down`，将整个目录连同隐藏文件安全地复制到新机器，按需更新 `--allowed-host` 和可选的入站令牌，再运行 `docker compose up -d`。跨 CPU 架构时 `bin` 会自动同步，含原生模块的项目依赖、虚拟环境及缓存可能需要在目标架构上重建。
