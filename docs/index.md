# Ollama社区版快速部署

## 概述

[Ollama](https://github.com/ollama/ollama) 是广受欢迎的开源大模型本地运行框架，一条命令即可在自有服务器上运行 Llama、Qwen、DeepSeek 等开源模型，并提供与 OpenAI 兼容的 REST API。本方案将 Ollama 部署在你自己的阿里云 ECS 中，镜像内预置 `qwen3:4b` 与 `qwen2.5:0.5b` 两个模型，部署完成即可直接推理，无需等待模型下载。

| 项目 | 说明 |
| --- | --- |
| 服务 ID | `service-d17ca04457b7496cb0bf` |
| 部署形态 | 单台 ECS + Docker |
| 访问方式 | 计算巢安全代理（内网直达，不暴露公网端口） |
| 应用端口 | 11434（REST API） |
| 预置模型 | qwen3:4b、qwen2.5:0.5b |
| 实测部署耗时 | 约 5 分钟 |

## 计费说明

Ollama社区版本身免费，费用主要涉及：

- 所选 vCPU 与内存规格（推荐 8 核 32G 起，运行 4B 级模型更从容）
- 系统盘类型及容量
- 按量付费测试完成后，删除实例即停止计费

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
| 实例类型 | ECS 规格 | 提供 3 种通用算力型 u1 规格（8核16G / 8核32G / 16核64G） |
| 实例密码 | ECS 登录密码 | 使用符合页面规则的强密码 |
| 专有网络 | 新建或复用 VPC | 首次部署可选择新建 |

本服务无额外业务必填参数，模型已预置在镜像中，部署后无需下载。

填写完成并看到询价结果后，点击"下一步：确认订单"，核对资源和费用，勾选服务协议并创建实例。

### 3. 等待部署完成

进入服务实例详情页，等待状态变为"已部署"。实测从创建到部署完成约 5 分钟。

### 4. 开始使用

Ollama 为纯 API 服务，无图形界面。部署完成后，在服务实例详情页的 **立即使用** 卡片中查看 `ollama_11434_url`，点击地址右侧的 **安全代理访问** 打开访问地址，即可调用推理接口：

![实例输出](images/instance-outputs.png)

```bash
# 查看预置模型
curl <访问地址>/api/tags

# 对话推理（非流式）
curl <访问地址>/api/generate -d '{
  "model": "qwen3:4b",
  "prompt": "用一句话介绍你自己",
  "stream": false
}'
```

卡片中的 `BuiltInModels` 列出了镜像预置的两个模型，SSH 登录实例后可用 `docker exec ollama ollama list` 确认。需要更多模型时执行 `ollama pull <模型名>` 添加（大模型下载需要实例可访问公网，可为 ECS 绑定 EIP 后操作）。

## 数据与安全

- 实例通过计算巢安全代理访问，服务无鉴权，代理链路是唯一访问入口，不暴露公网端口。
- 模型文件与对话数据均存储在你自己的实例本地；删除实例前请备份需要保留的内容。
- 如需对外提供 API 服务，建议自行增加鉴权（如反向代理 + API Key）。

## 资源释放

不再使用时，在计算巢服务实例详情页执行"删除"。删除完成后建议继续确认：

1. 服务实例已不存在；
2. ROS 资源栈状态为 `DELETE_COMPLETE`；
3. ECS、VPC、交换机和安全组均无残留；
4. 账单中不再产生相关按量资源费用。

删除服务实例会同时删除 ECS 及其本地数据，请提前导出或备份重要文件和配置。

## 官方链接

- [Ollama 官方仓库](https://github.com/ollama/ollama)
- [Ollama 官方文档](https://github.com/ollama/ollama/tree/main/docs)
- [阿里云计算巢文档](https://help.aliyun.com/zh/compute-nest/)
