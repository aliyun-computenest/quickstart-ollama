# Ollama Community Edition on Compute Nest

## Overview

[Ollama](https://github.com/ollama/ollama) is a popular open-source runtime for running large language models on your own server. One command pulls and runs open models such as Llama, Qwen and DeepSeek, and it exposes an OpenAI-compatible REST API. This solution deploys Ollama on your own Alibaba Cloud ECS instance. The image ships with two models pre-loaded — `qwen3:4b` and `qwen2.5:0.5b` — so inference works as soon as the deployment finishes, with no model download to wait for.

**Ollama is an API service; it has no web UI of its own.** The official documentation offers exactly three ways in: the CLI, the REST API, and the official SDKs. Chat front ends such as Open WebUI are listed under "Community Integrations → Chat Interfaces" in the official README, meaning you have to add them yourself.

So that the deployment shows results immediately, this service runs [Open WebUI](https://github.com/open-webui/open-webui) next to Ollama in one Docker Compose file on the same ECS instance: Open WebUI listens on 8080 and is already pointed at the Ollama inside the instance. Open it straight from the Compute Nest console with **Secure Proxy** — no public IP, no SSH, nothing else to install.

| Item | Detail |
| --- | --- |
| Service ID | `service-d17ca04457b7496cb0bf` |
| Topology | Single ECS instance + Docker Compose, two containers: `ollama` (port 11434, model weights under `/opt/ollama/data`) and `open-webui` (port 8080, data under `/opt/ollama/webui`, `OLLAMA_BASE_URL` pointing at Ollama in the same Compose network) |
| Application ports | 8080 (Open WebUI chat interface), 11434 (native REST API under `/api/*`, OpenAI-compatible endpoint under `/v1`) |
| Access | In a browser: **Secure Proxy** on the `ollama_8080_url` row of the **Use now** card. From code: private-network access inside the same VPC at `http://<private-IP>:11434` |
| Pre-loaded models | qwen3:4b, qwen2.5:0.5b |
| Measured deployment time | about 3.5 minutes (from creation until the status shows "Deployed") |

## Billing

Ollama Community Edition itself is free. You pay for the cloud resources:

- The vCPU and memory specification you select (the default 4 vCPU / 16 GiB already runs the pre-loaded `qwen3:4b`; pick 8 vCPU / 16 GiB or larger to run bigger models)
- The system disk category and size
- With pay-as-you-go billing, costs stop as soon as you delete the instance

The Cloud Campus student voucher only covers pay-as-you-go instance types on its own list, and the default 4 vCPU/16 GiB (`ecs.u1-c1m4.xlarge`) is on that list; the list changes over time, so confirm the deduction on the buy page.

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

### 1. Open the creation page

Go to the [Ollama service instance creation page](https://computenest.console.aliyun.com/service/instance/create/cn-hangzhou?type=user&ServiceId=service-d17ca04457b7496cb0bf).

![Create instance](images/create-instance.png)

### 2. Configure the deployment parameters

| Parameter | Description | Recommendation |
| --- | --- | --- |
| Service instance name | Identifies this deployment in the console | Keep the default or set your own |
| Region and zone | Where the ECS instance lives | Pick a region close to your users that has stock |
| Billing method | Pay-as-you-go or subscription | Use pay-as-you-go for testing |
| Instance type | ECS specification | Five general-computing types are offered (**default 4 vCPU/16 GiB**, `ecs.u1-c1m4.xlarge`, plus a 4 vCPU/8 GiB AMD type and three u1 types at 8 vCPU/16 GiB, 8 vCPU/32 GiB and 16 vCPU/64 GiB); the default was measured running both pre-loaded models, with `qwen3:4b` at about 7 tokens/s and `qwen2.5:0.5b` at about 39 tokens/s. The 4 vCPU/8 GiB AMD type (`ecs.u2a-c1m2.xlarge`) is faster at about 16-17 tokens/s for `qwen3:4b` but is not on the student voucher list. The larger types are mainly for bigger models and are not necessarily faster |
| Instance password | ECS logon password | Use a strong password that satisfies the on-page rules |
| VPC | Create a new VPC or reuse an existing one | Creating one is fine for a first deployment |

There are no extra mandatory business parameters — the models are baked into the image, so nothing has to be downloaded after deployment.

Once the price estimate appears, click **Next: Confirm Order**, review the resources and cost, accept the terms of service and create the instance.

### 3. Wait for the deployment to finish

Open the service instance details page and wait for the status to become **Deployed**. Measured time from creation to completion is about 3.5 minutes, including the first start and health check of the Open WebUI container.

### 4. Confirm the service is up

On the service instance details page, find `ollama_8080_url` (Open WebUI) and `ollama_11434_url` (the API address, `http://<private-IP>:11434`) in the **Use now** card. `BuiltInModels` lists the two pre-loaded models.

To start chatting straight away: click **Secure Proxy** on the `ollama_8080_url` row, confirm the dialog, and Open WebUI opens in a new window.

- The first visit shows the "Create an admin account" form. Submit it once and **that first account becomes the admin**; anyone who registers afterwards has to be approved by the admin under Admin Panel → Users.
- Pick a model in the selector at the bottom right and ask. `qwen2.5:0.5b` answers within about a second and is the quickest way to prove the path works; `qwen3:4b` reasons first — on the default 4 vCPU/16 GiB a two-sentence question took about 1.5-2.5 minutes end to end depending on how much the model reasons, with the model loading in about 13 seconds.
- Through the secure proxy the answer is **not streamed** — it arrives in blocks once generation finishes, and the proxy closes a request after about **5 minutes**. A two-sentence `qwen3:4b` answer on the default 4 vCPU/16 GiB finishes inside 2.5 minutes, so the limit is rarely hit; answers beyond roughly 2,000 tokens do reach it, so call 11434 directly for very long answers or streaming output.
- For longer answers or real streaming, call port 11434 from inside the same VPC instead (see step 5).
- Open WebUI keeps accounts, chat history and knowledge-base indexes under `/opt/ollama/webui` in the instance (mounted at `/app/backend/data` in the container).

![Instance outputs](images/instance-outputs.png)

![Open WebUI chat](images/app.png)

Run a self-check from **any ECS instance in the same VPC** (replace `<private-IP>` with the address from `ollama_11434_url`):

```bash
curl http://<private-IP>:11434/api/version   # {"version":"x.y.z"} means the service is healthy
curl http://<private-IP>:11434/api/tags      # returns the pre-loaded model list
```

**Important: `Ollama is running` is not a failed deployment.** Opening the 11434 address in a browser shows only that line, because it is Ollama's fixed response for the root path `/` — the service is up. For a graphical chat open the **8080** row (Open WebUI) instead; programmatic calls are covered in step 5.

### 5. Call the inference API

#### Option 1: application side — OpenAI-compatible calls inside the VPC (recommended)

```bash
pip install openai
```

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://<private-IP>:11434/v1",
    api_key="ollama",  # the OpenAI client requires this field; the Ollama server ignores it
)

completion = client.chat.completions.create(
    model="qwen3:4b",
    messages=[{"role": "user", "content": "Introduce yourself in one sentence"}],
)
print(completion.choices[0].message.content)
```

The equivalent curl calls, if you would rather not install an SDK:

```bash
# OpenAI-compatible endpoint
curl http://<private-IP>:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"qwen3:4b","messages":[{"role":"user","content":"Introduce yourself in one sentence"}],"stream":false}'

# Native Ollama endpoint
curl http://<private-IP>:11434/api/generate -d '{
  "model": "qwen3:4b",
  "prompt": "Introduce yourself in one sentence",
  "stream": false
}'
```

> Latency note: the first call has to load the model into memory (`qwen3:4b` about 13 s), and `qwen3:4b` writes its reasoning before it answers. Measured on the default 4 vCPU/16 GiB at about 7 tokens/s, a two-sentence question takes 1.5-2.5 minutes end to end and a 600-token answer about 88 s. On memory: `qwen3:4b` holds about 3.2 GB resident and `qwen2.5:0.5b` about 0.5 GB, the `ollama` container about 4.2 GB and `open-webui` about 1.1 GB, so with both models loaded the 16 GiB box sits at roughly 5.0 GB used out of 15.1 GB — enough headroom for larger models, which are better served by 8 vCPU/16 GiB or above. If you only want to confirm the path works, use `qwen2.5:0.5b` (about 39 tokens/s on the default type) or `curl http://<private-IP>:11434/api/version`.
>
> To switch reasoning off, note that `think: false` in Ollama 0.40 does not stop qwen3 from reasoning — it only moves the reasoning text into the `content` field (the `/no_think` prompt has no effect either). Skipping reasoning entirely means choosing a model without the thinking capability.

Prerequisite: the caller must be in the same VPC as the Ollama instance (or have connectivity to it) and port 11434 must be allowed in the security group. Ollama binds `127.0.0.1:11434` by default; this service sets `OLLAMA_HOST=0.0.0.0` in the container and publishes the port on the host as `0.0.0.0:11434`, so VPC clients can reach it directly.

#### Option 2: operations side — the official CLI inside the instance

Connect to the ECS instance through **session management** (no public IP or key required) or SSH, then run:

```bash
docker exec -it ollama ollama run qwen3:4b     # interactive chat
docker exec ollama ollama list                 # list models, cross-check against BuiltInModels
docker exec ollama ollama ps                   # show models currently loaded in memory
docker exec ollama ollama stop qwen3:4b        # unload a model

cd /opt/ollama && docker compose ps                     # status of both containers
cd /opt/ollama && docker compose restart open-webui     # restart the chat interface
```

This matches the official Docker documentation, which starts the container with `docker run -d -v ollama:/root/.ollama -p 11434:11434 --name ollama ollama/ollama` and then uses `docker exec -it ollama ollama run llama3.2`.

#### About the Compute Nest secure proxy

The **Secure Proxy** button opens a one-off browser session. It is the right way to reach Open WebUI on 8080 — the SPA, its `/_app/immutable/*` assets, sign-up, sign-in and chat requests all work through it — but **it is not an API entry point**: a curl request to the proxied URL without the session cookie returns `401`, so external scripts, SDKs and third-party frameworks cannot call Ollama through it. It also buffers responses (a streamed answer arrives only when generation ends) and closes a request after about 5 minutes. Call port 11434 inside the VPC from code.

If you genuinely need access from outside the network, follow the official Ollama guidance and add your own proxy or tunnel, and put authentication in that layer:

```bash
ngrok http 11434 --host-header="localhost:11434"
cloudflared tunnel --url http://localhost:11434 --http-host-header="localhost:11434"
```

Or an Nginx reverse proxy with `proxy_pass http://localhost:11434;` plus `proxy_set_header Host localhost:11434;`.

### 6. Pulling new models requires outbound internet access

The pre-loaded `qwen3:4b` and `qwen2.5:0.5b` need no internet access. Any other model has to be downloaded by `ollama pull`, which requires outbound internet connectivity, while this service gives the ECS instance no public IP by default (template sets `InternetMaxBandwidthOut: 0`). So attach an EIP to the instance first, or configure an outbound proxy as described in the official FAQ:

> "Ollama pulls models from the Internet and may require a proxy server to access the models. Use `HTTPS_PROXY` to redirect outbound requests through the proxy."

The same FAQ explicitly says to set `HTTPS_PROXY` only and to **avoid setting `HTTP_PROXY`** (model pulls use HTTPS only, and `HTTP_PROXY` can interrupt client connections to the server). The proxy has to reach the Ollama **server process**: the official Docker guidance injects it when the container starts (`-e HTTPS_PROXY=https://proxy.example.com`), so setting the variable only on the `docker exec` command line has no effect. Since this service creates the container from the template, the simpler route is to attach an EIP to the ECS instance and then run `docker exec ollama ollama pull <model>`.

## Data and security

- **The Ollama server has no authentication at all.** The official docs state: "The local API at `http://localhost:11434` does not require authentication." There is no token or API-key switch in the official configuration either. In our test, requesting `/api/tags` on the instance with `Authorization: Bearer garbage` still returned `200`.
- **The default shape of this service is an internal-only endpoint, which is a deliberate platform convention rather than a misconfiguration.** For services without authentication, Compute Nest allocates no public IP and keeps port 11434 reachable only inside the VPC.
- **Tighten the source range before you attach an EIP.** The ROS template opens both 11434 and 8080 to `0.0.0.0/0` (reachable only inside the VPC while the instance has no public IP). If you give the instance a public IP without narrowing those rules, 11434 exposes inference and model-management endpoints to the whole internet — not just `/api/generate`, `/api/chat` and `/v1/*`, but also write and resource-hungry endpoints such as `/api/pull` (download models) and `/api/delete` (delete models) — and on 8080 **whoever registers first becomes the Open WebUI admin**, so losing the race means losing control. **Recommendation: when you attach an EIP, simultaneously restrict the security group source to your own egress IP range, and front Ollama with a reverse proxy that enforces API keys.**
- **A lost admin password means resetting the data.** Accounts, chat history and knowledge-base indexes live under `/opt/ollama/webui` (mounted at `/app/backend/data`). To get back to the "Create an admin account" form, delete only `webui.db`, `webui.db-shm` and `webui.db-wal` and then run `cd /opt/ollama && docker compose restart open-webui`; you lose all accounts and history. **Do not `rm -rf /opt/ollama/webui`**: that directory also holds the embedding-model cache baked into the image (`cache/embedding/models`), and because the instance has no outbound internet access Open WebUI then fails to start — it cannot re-download `all-MiniLM-L6-v2` — leaving you to redeploy the instance or temporarily attach an EIP.
- Model files and conversation data stay on your own instance. Back up anything you want to keep before deleting the instance; deleting the service instance also deletes the Open WebUI accounts and history.
- If a browser application must call this service directly, cross-origin access is controlled by `OLLAMA_ORIGINS` (the official default allows origins from `127.0.0.1` and `0.0.0.0`). Assess the risk before widening it.

## Releasing resources

When you no longer need the deployment, delete the service instance from its details page. Afterwards, confirm that:

1. the service instance is gone;
2. the ROS stack status is `DELETE_COMPLETE`;
3. no ECS, VPC, vSwitch or security group is left behind;
4. no pay-as-you-go charges for these resources appear in your bill.

Deleting the service instance also deletes the ECS instance and its local data, so export any files or configuration you need beforehand.

## Official links

- [Ollama repository](https://github.com/ollama/ollama)
- [Ollama CLI documentation](https://github.com/ollama/ollama/blob/main/docs/cli.mdx)
- [Ollama Docker documentation](https://github.com/ollama/ollama/blob/main/docs/docker.mdx)
- [Ollama FAQ (remote access, proxies, cross-origin)](https://github.com/ollama/ollama/blob/main/docs/faq.mdx)
- [Ollama authentication](https://github.com/ollama/ollama/blob/main/docs/api/authentication.mdx)
- [Ollama OpenAI compatibility](https://github.com/ollama/ollama/blob/main/docs/api/openai-compatibility.mdx)
- [Open WebUI repository](https://github.com/open-webui/open-webui)
- [Open WebUI documentation](https://docs.openwebui.com/)
- [Alibaba Cloud Compute Nest documentation](https://help.aliyun.com/zh/compute-nest/)
