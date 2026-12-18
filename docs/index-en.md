# Ollama Community Edition on Compute Nest

## Overview

[Ollama](https://github.com/ollama/ollama) is a popular open-source runtime for running large language models on your own server. One command pulls and runs open models such as Llama, Qwen and DeepSeek, and it exposes an OpenAI-compatible REST API. This solution deploys Ollama on your own Alibaba Cloud ECS instance. The image ships with two models pre-loaded — `qwen3:4b` and `qwen2.5:0.5b` — so inference works as soon as the deployment finishes, with no model download to wait for.

| Item | Detail |
| --- | --- |
| Service ID | `service-d17ca04457b7496cb0bf` |
| Topology | Single ECS instance + Docker |
| Access | Compute Nest secure proxy (private network, no public port exposed) |
| Application port | 11434 (REST API) |
| Pre-loaded models | qwen3:4b, qwen2.5:0.5b |
| Measured deployment time | about 5 minutes |

## Billing

Ollama Community Edition itself is free. You pay for the cloud resources:

- The vCPU and memory specification you select (8 vCPU / 32 GiB or above is comfortable for 4B-class models)
- The system disk category and size
- With pay-as-you-go billing, costs stop as soon as you delete the instance

## Permissions required for the RAM user

Deploying Ollama Community Edition reads and creates Alibaba Cloud resources, so a RAM user needs the following policies.
  **Note**: this only applies when you deploy with a RAM user rather than an Alibaba Cloud account.

| Policy name | Description |
| --- | --- |
| AliyunECSFullAccess | Manage Elastic Compute Service (ECS) resources |
| AliyunVPCFullAccess | Manage Virtual Private Cloud (VPC) resources |
| AliyunROSFullAccess | Manage Resource Orchestration Service (ROS) resources |
| AliyunComputeNestUserFullAccess | Manage Compute Nest resources on the user side |

## Deployment

1. Click [Deployment Link](https://computenest.console.aliyun.com/service/instance/create/cn-hangzhou?type=user&ServiceId=service-d17ca04457b7496cb0bf) to enter the service instance deployment page, and fill in the parameters according to the interface prompts to complete the deployment.

   ![Create instance](images/create-instance.png)

2. Review the price and click **Next: Confirm Order**, then accept the terms of service and click **Create Now**.

3. Wait until the instance details page shows **Deployed**. Measured time from creation to completion is about 5 minutes.

4. Ollama has no graphical interface — it is an API service only. On the instance details page, find `ollama_11434_url` in the **立即使用 (Use now)** card and click **Secure Proxy** next to it to open the endpoint, then call the inference API:

   ![Instance outputs](images/instance-outputs.png)

```bash
# List the pre-loaded models
curl <endpoint>/api/tags

# Chat inference (non-streaming)
curl <endpoint>/api/generate -d '{
  "model": "qwen3:4b",
  "prompt": "Introduce yourself in one sentence",
  "stream": false
}'
```

The `BuiltInModels` entry in the same card lists the two models baked into the image; SSH into the instance and run `docker exec ollama ollama list` to confirm them. To add more models, run `ollama pull <model>` inside the instance — downloading large models requires public internet access, so attach an EIP to the ECS instance first.

## Data and security

- The instance is reached through the Compute Nest secure proxy. Ollama itself has no authentication, so the proxy link is the only entry point and no public port is exposed.
- Model files and conversation data stay on your own instance. Back up anything you want to keep before deleting the instance.
- If you want to serve the API to others, add your own authentication layer (for example a reverse proxy with API keys).

## Releasing resources

When you no longer need the deployment, delete the service instance from its details page. Afterwards, confirm that:

1. the service instance is gone;
2. the ROS stack status is `DELETE_COMPLETE`;
3. no ECS, VPC, vSwitch or security group is left behind;
4. no pay-as-you-go charges for these resources appear in your bill.

Deleting the service instance also deletes the ECS instance and its local data, so export any files or configuration you need beforehand.

## Official links

- [Ollama repository](https://github.com/ollama/ollama)
- [Ollama documentation](https://github.com/ollama/ollama/tree/main/docs)
- [Alibaba Cloud Compute Nest documentation](https://help.aliyun.com/zh/compute-nest/)
