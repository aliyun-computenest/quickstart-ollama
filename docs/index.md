# Ollama社区版快速部署

## 概述

[Ollama](https://github.com/ollama/ollama) 是广受欢迎的开源大模型本地运行框架，一条命令即可在自有服务器上运行 Llama、Qwen、DeepSeek 等开源模型，并提供与 OpenAI 兼容的 REST API。本方案将 Ollama 部署在你自己的阿里云 ECS 中，镜像内预置 `qwen3:4b` 与 `qwen2.5:0.5b` 两个模型，部署完成即可直接推理，无需等待模型下载。

**Ollama 本体是 API 服务，不提供 Web 界面。** 官方文档给出的使用入口只有三类：命令行（CLI）、REST API 和官方 SDK；聊天界面（如 Open WebUI）在官方 README 中归类于「Community Integrations → Chat Interfaces」，需要集成方自行叠加部署。

为了让部署完成后能立刻看到效果，本服务把 [Open WebUI](https://github.com/open-webui/open-webui) 与 Ollama 一起用 Docker Compose 起在同一台 ECS 上：Open WebUI 监听 8080 并已指向实例内的 Ollama，你可以在计算巢控制台直接点 **安全代理访问** 打开它对话，无需公网 IP、无需 SSH、无需再装任何组件。

| 项目 | 说明 |
| --- | --- |
| 服务 ID | `service-d17ca04457b7496cb0bf` |
| 部署形态 | 单台 ECS + Docker Compose，两个容器：`ollama`（`11434` 端口映射、模型权重在 `/opt/ollama/data`）与 `open-webui`（`8080` 端口映射、数据在 `/opt/ollama/webui`，`OLLAMA_BASE_URL` 已指向容器内的 Ollama） |
| 应用端口 | 8080（Open WebUI 对话界面）、11434（原生 REST API `/api/*`，OpenAI 兼容端点 `/v1`） |
| 访问方式 | 浏览器体验：实例详情页 **立即使用** 卡片中 `ollama_8080_url` 一行的 **安全代理访问**；程序调用：同 VPC 内私网直连 `http://<私网IP>:11434` |
| 预置模型 | qwen3:4b、qwen2.5:0.5b |
| 实测部署耗时 | 约 3 分 30 秒（从创建实例到状态变为"已部署"） |

## 计费说明

Ollama社区版本身免费，费用主要涉及：

- 所选 vCPU 与内存规格（默认 4核16G 已够跑通预置的 `qwen3:4b`；要跑更大的模型建议 8核16G 起）
- 系统盘类型及容量
- 按量付费测试完成后，删除实例即停止计费

云工开物学生代金券只能抵扣专区名单内的按量机型，本服务默认的 4核16G（`ecs.u1-c1m4.xlarge`）在名单内；名单会动态调整，是否抵扣以下单页实际展示为准。

## RAM账号所需权限

部署 Ollama社区版，需要对部分阿里云资源进行访问和创建操作。因此您的账号需要包含如下资源的权限。
  **说明**：当您的账号是RAM账号时，才需要添加此权限。

| 权限策略名称 | 备注 |
| --- | --- |
| AliyunECSFullAccess | 管理云服务器服务（ECS）的权限 |
| AliyunVPCFullAccess | 管理专有网络（VPC）的权限 |
| AliyunROSFullAccess | 管理资源编排服务（ROS）的权限 |
| AliyunComputeNestUserFullAccess | 管理计算巢服务（ComputeNest）的用户侧权限 |

## 部署步骤

### 1. 打开创建页面

访问 [Ollama服务实例创建页](https://computenest.console.aliyun.com/service/instance/create/cn-hangzhou?type=user&ServiceId=service-d17ca04457b7496cb0bf)。

![创建服务实例](images/create-instance.png)

### 2. 配置部署参数

| 参数 | 说明 | 建议 |
| --- | --- | --- |
| 服务实例名称 | 控制台中用于识别本次部署 | 保持默认或自定义 |
| 地域、可用区 | ECS 所在位置 | 选择接近使用者且有库存的地域和可用区 |
| 付费类型 | 按量付费或包年包月 | 测试使用按量付费 |
| 实例类型 | ECS 规格 | 提供 5 种通用算力型规格（**默认 4核16G** 的 `ecs.u1-c1m4.xlarge`，另有 4核8G AMD 与 8核16G / 8核32G / 16核64G 三种 u1 规格）；默认 4核16G 实测跑通预置两个模型，`qwen3:4b` 约 7 tokens/秒、`qwen2.5:0.5b` 约 39 tokens/秒；4核8G AMD（`ecs.u2a-c1m2.xlarge`）更快，`qwen3:4b` 约 16~17 tokens/秒，但不在学生代金券按量抵扣名单内；更大规格主要用于跑更大的模型，响应速度不一定更快 |
| 实例密码 | ECS 登录密码 | 使用符合页面规则的强密码 |
| 专有网络 | 新建或复用 VPC | 首次部署可选择新建 |

本服务无额外业务必填参数，模型已预置在镜像中，部署后无需下载。

填写完成并看到询价结果后，点击"下一步：确认订单"，核对资源和费用，勾选服务协议并创建实例。

### 3. 等待部署完成

进入服务实例详情页，等待状态变为"已部署"。实测从创建到部署完成约 3 分 30 秒（其中包含 Open WebUI 容器首次启动与健康检查等待）。

### 4. 确认服务已就绪并打开 Open WebUI

在服务实例详情页的 **立即使用** 卡片中查看 `ollama_8080_url`（Open WebUI 对话界面）与 `ollama_11434_url`（API 地址，形如 `http://<私网IP>:11434`）；`BuiltInModels` 列出镜像预置的两个模型。

想直接聊天：点击 `ollama_8080_url` 一行的 **安全代理访问** → 在弹窗中确认 → 新窗口打开 Open WebUI。

- 首次进入是「创建管理员账号」页面，填写用户名、全名、密码并提交。**第一个注册的账号自动成为管理员**，之后的注册者需要管理员在「管理员面板 → 用户」里批准才能登录。
- 登录后在右下角模型选择器里选模型提问：`qwen2.5:0.5b` 约 1 秒内出答案，适合先验证链路；`qwen3:4b` 会先思考再作答，默认 4核16G 实测一次两句话的问答端到端约 1.5~2.5 分钟（取决于模型思考输出的多少），模型首次加载约 13 秒。
- 经安全代理访问时回答**不会逐字流式显示**，要等模型生成完毕才一次性呈现；安全代理单次请求约 **5 分钟**后断开。默认 4核16G 跑 `qwen3:4b` 一次两句话的问答在 2.5 分钟内完成，碰不到这个上限；回答写到约 2000 token 以上才会撞上，需要长回答或流式输出时，请在同 VPC 内直接调用 11434（见第 5 节）。
- Open WebUI 的账号、会话历史、知识库索引等数据存放在实例的 `/opt/ollama/webui`（容器内 `/app/backend/data`）。

![实例输出](images/instance-outputs.png)

![Open WebUI 对话](images/app.png)

在 **同一 VPC 内的任意 ECS** 上执行自查命令（把 `<私网IP>` 换成 `ollama_11434_url` 里的地址）：

```bash
curl http://<私网IP>:11434/api/version   # 返回 {"version":"x.y.z"} 即服务正常
curl http://<私网IP>:11434/api/tags      # 返回预置模型列表
```

**特别说明：`Ollama is running` 不是部署失败。** 如果你在浏览器里打开的是 11434 地址，只会看到这一行文本——那是 Ollama 原生服务对根路径 `/` 的固定应答，说明服务已正常启动。要图形化对话请打开 **8080** 一行（Open WebUI）；程序化调用见下面第 5 节。

### 5. 调用推理接口

#### 方式一：业务侧 —— 同 VPC 内用 OpenAI 兼容 API 调用（推荐）

```bash
pip install openai
```

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://<私网IP>:11434/v1",
    api_key="ollama",  # OpenAI 客户端要求填写该字段，Ollama 服务端会忽略它
)

completion = client.chat.completions.create(
    model="qwen3:4b",
    messages=[{"role": "user", "content": "用一句话介绍你自己"}],
)
print(completion.choices[0].message.content)
```

不想装 SDK 时，等价的 curl 写法：

```bash
# OpenAI 兼容端点
curl http://<私网IP>:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"qwen3:4b","messages":[{"role":"user","content":"用一句话介绍你自己"}],"stream":false}'

# Ollama 原生端点
curl http://<私网IP>:11434/api/generate -d '{
  "model": "qwen3:4b",
  "prompt": "用一句话介绍你自己",
  "stream": false
}'
```

> 耗时提示：首次调用要把模型加载进内存（`qwen3:4b` 约 13 秒）；`qwen3:4b` 默认还会先生成思考内容。实测默认 4核16G 约 7 tokens/秒，一次两句话的问答端到端约 1.5~2.5 分钟，600 token 的回答约 88 秒。内存方面，`qwen3:4b` 常驻约 3.2GB、`qwen2.5:0.5b` 约 0.5GB，`ollama` 容器约 4.2GB、`open-webui` 约 1.1GB，两个模型同时在内存时整机已用约 5.0GB / 15.1GB，还有余量加载更大的模型；要跑更大的模型建议选 8核16G 及以上。只想确认链路是否打通时，用 `qwen2.5:0.5b`（默认 4核16G 约 39 tokens/秒，答案不到 1 秒）或 `curl http://<私网IP>:11434/api/version` 更合适。
>
> 如果要关掉思考，请注意：Ollama 0.40 的 `think: false` 并不会让 qwen3 停止推理，只是把推理文本改放到 `content` 字段里返回（`/no_think` 提示词同样无效）；要真正跳过思考只能换用不带思考能力的模型。

调用前提：客户端与 Ollama 实例在同一 VPC（或网络已打通）且安全组放行 11434。Ollama 官方默认只绑定 `127.0.0.1:11434`，本服务已在容器内设置 `OLLAMA_HOST=0.0.0.0` 并把端口发布到宿主机的 `0.0.0.0:11434`，因此 VPC 内可直接访问。

#### 方式二：运维侧 —— 登录实例使用官方命令行

通过 ECS **会话管理**（无需公网 IP）或 SSH 登录实例后执行：

```bash
docker exec -it ollama ollama run qwen3:4b     # 交互式对话
docker exec ollama ollama list                 # 查看已有模型，可与 BuiltInModels 核对
docker exec ollama ollama ps                   # 查看当前已加载进内存的模型
docker exec ollama ollama stop qwen3:4b        # 释放指定模型

cd /opt/ollama && docker compose ps            # 查看两个容器状态
cd /opt/ollama && docker compose restart open-webui   # 重启对话界面
```

这组用法与官方 Docker 文档给出的方式（`docker run -d -v ollama:/root/.ollama -p 11434:11434 --name ollama ollama/ollama` 之后 `docker exec -it ollama ollama run llama3.2`）完全一致。

#### 关于计算巢"安全代理访问"

**安全代理访问** 是浏览器里的一次性会话入口，适合打开 8080 的 Open WebUI 直接聊天（实测 SPA 首页、`/_app/immutable/*` 静态资源、注册登录、对话请求都能正常走通），**但不能作为 API 调用入口**：它依赖浏览器会话，实测去掉会话 Cookie 后用 curl 直连代理地址会返回 `401`，因此外部脚本、SDK、第三方框架都无法通过它调用 Ollama；它还会缓冲响应（流式回答要等生成完才一次性到达），并在单次请求约 5 分钟后强制断开。程序化调用请走同 VPC 内的 11434。

如果确实需要跨网络访问，请按 Ollama 官方方案自行加一层代理或隧道，并在这一层自己加上鉴权：

```bash
ngrok http 11434 --host-header="localhost:11434"
cloudflared tunnel --url http://localhost:11434 --http-host-header="localhost:11434"
```

或 Nginx 反向代理：`proxy_pass http://localhost:11434;` 并配合 `proxy_set_header Host localhost:11434;`。

### 6. 拉取新模型需要公网出方向

已预置的 `qwen3:4b`、`qwen2.5:0.5b` 无需联网即可推理。要增加其他模型时，`ollama pull` 需要实例能主动访问公网下载模型文件，而本服务默认不给 ECS 分配公网 IP（模板 `InternetMaxBandwidthOut: 0`），因此需先为实例绑定 EIP，或按官方 FAQ 配置出网代理：

> "Ollama pulls models from the Internet and may require a proxy server to access the models. Use `HTTPS_PROXY` to redirect outbound requests through the proxy."

官方同时明确提示只设置 `HTTPS_PROXY`、**不要设置 `HTTP_PROXY`**（模型拉取只走 HTTPS，设置 `HTTP_PROXY` 可能中断客户端连接）。注意代理要作用于 Ollama **服务端进程**：官方 Docker 章节的做法就是在启动容器时注入 `-e HTTPS_PROXY=https://proxy.example.com`，只给 `docker exec` 出来的命令行进程设环境变量并不会生效。本服务的容器由模板创建，所以更省事的做法是给 ECS 绑定 EIP 后直接执行 `docker exec ollama ollama pull <模型名>`。

## 数据与安全

- **Ollama 服务端没有鉴权机制。** 官方文档原文："The local API at `http://localhost:11434` does not require authentication."；官方配置项里也不存在 token / API Key 一类开关。实测在实例上带 `Authorization: Bearer garbage` 请求 `/api/tags` 依然返回 `200`。
- **本服务的默认形态是内网服务，这是平台的安全规约而非配置遗漏。** 计算巢对无鉴权服务采用"不分配公网 IP、走内网"的策略，11434 仅在 VPC 内可达，不暴露公网端口。
- **绑 EIP 前请先收紧访问来源。** 模板安全组对 11434 和 8080 都按 `0.0.0.0/0` 放行（实例默认无公网 IP，因此只在 VPC 内可达）。一旦给实例绑定公网 IP 而来源不收紧，11434 就等于对全网开放推理与模型管理接口——除 `/api/generate`、`/api/chat`、`/v1/*` 外，还包括 `/api/pull`（拉取模型）、`/api/delete`（删除模型）等写操作和高消耗接口，任何能访问到该端口的人都能调用并耗尽你的算力与费用；8080 上的 Open WebUI **第一个注册的账号会成为管理员**，公网暴露期间被他人抢先注册即失去控制权。**建议：绑 EIP 的同时把安全组来源改为客户端自身的出口 IP 段，并在 11434 前面加一层带 API Key 的反向代理。**
- **管理员密码只能靠重置数据找回。** 账号、会话历史、知识库索引存放在实例的 `/opt/ollama/webui`（容器内 `/app/backend/data`）。忘记管理员密码时，删除其中的 `webui.db`、`webui.db-shm`、`webui.db-wal` 三个文件后重启容器（`cd /opt/ollama && docker compose restart open-webui`）即可回到「创建管理员账号」页面，代价是丢失全部账号与历史。**不要直接 `rm -rf /opt/ollama/webui`**：该目录还包含镜像预置的 HuggingFace embedding 缓存（`cache/embedding/models`），本服务默认无公网出方向，删掉后 Open WebUI 会因无法重新下载 `all-MiniLM-L6-v2` 而启动失败，只能重新部署实例或临时绑定 EIP 补下载。
- 模型文件与对话数据均存储在你自己的实例本地；删除实例前请备份需要保留的内容。
- 若要让网页应用直连本服务，浏览器的跨域来源由 `OLLAMA_ORIGINS` 控制（官方默认允许来自 `127.0.0.1` 与 `0.0.0.0` 的来源），放开前请自行评估风险。

## 资源释放

不再使用时，在计算巢服务实例详情页执行"删除"。删除完成后建议继续确认：

1. 服务实例已不存在；
2. ROS 资源栈状态为 `DELETE_COMPLETE`；
3. ECS、VPC、交换机和安全组均无残留；
4. 账单中不再产生相关按量资源费用。

删除服务实例会同时删除 ECS 及其本地数据，请提前导出或备份重要文件和配置。

## 官方链接

- [Ollama 官方仓库](https://github.com/ollama/ollama)
- [Ollama CLI 文档](https://github.com/ollama/ollama/blob/main/docs/cli.mdx)
- [Ollama Docker 文档](https://github.com/ollama/ollama/blob/main/docs/docker.mdx)
- [Ollama FAQ（远程访问、代理、跨域）](https://github.com/ollama/ollama/blob/main/docs/faq.mdx)
- [Ollama 认证说明](https://github.com/ollama/ollama/blob/main/docs/api/authentication.mdx)
- [Ollama OpenAI 兼容接口](https://github.com/ollama/ollama/blob/main/docs/api/openai-compatibility.mdx)
- [Open WebUI 官方仓库](https://github.com/open-webui/open-webui)
- [Open WebUI 官方文档](https://docs.openwebui.com/)
- [阿里云计算巢文档](https://help.aliyun.com/zh/compute-nest/)
