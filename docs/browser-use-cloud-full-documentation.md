# Browser Use Cloud 完整文档（整理版）

> 本文基于 Browser Use 官方 Cloud 文档整理，覆盖 v3 SDK、会话/流式消息、工作空间、代理与隐身浏览、配置集成、Webhooks、MCP、以及 v2 兼容能力。
>
> 适用对象：希望将 Browser Use Cloud 接入 Python / TypeScript 应用的开发者与自动化工程师。

---

## 目录

1. [快速开始](#快速开始)
2. [核心概念（v3）](#核心概念v3)
3. [结构化输出](#结构化输出)
4. [会话复用与后续任务](#会话复用与后续任务)
5. [流式消息与手动轮询](#流式消息与手动轮询)
6. [Workspaces 与文件](#workspaces-与文件)
7. [Human in the Loop（人在回路）](#human-in-the-loop人在回路)
8. [浏览器能力：Stealth / Proxy / Live / Recording](#浏览器能力stealth--proxy--live--recording)
9. [Playwright / Puppeteer / Selenium 集成](#playwright--puppeteer--selenium-集成)
10. [Profiles、Cookie 同步与 2FA](#profilescookie-同步与-2fa)
11. [MCP Server](#mcp-server)
12. [Webhooks](#webhooks)
13. [n8n 集成](#n8n-集成)
14. [Chat UI（Next.js）实现要点](#chat-uinextjs实现要点)
15. [FAQ](#faq)
16. [API Reference（v3）](#api-referencev3)
17. [Legacy v2（兼容能力）](#legacy-v2兼容能力)
18. [OpenClaw 集成](#openclaw-集成)
19. [常用链接](#常用链接)

---

## 快速开始

### 1）安装 SDK

```bash
# Python
pip install browser-use-sdk
```

```bash
# TypeScript
npm install browser-use-sdk
```

### 2）配置 API Key

1. 在控制台生成 Key：<https://cloud.browser-use.com/settings?tab=api-keys&new=1>
2. 配置环境变量：

```bash
export BROWSER_USE_API_KEY=your_key
```

### 3）第一个任务

#### Python

```python
import asyncio
from browser_use_sdk.v3 import AsyncBrowserUse

async def main():
    client = AsyncBrowserUse()
    result = await client.run("List the top 20 posts on Hacker News today with their points")
    print(result.output)

asyncio.run(main())
```

#### TypeScript

```typescript
import { BrowserUse } from "browser-use-sdk/v3";

const client = new BrowserUse();
const result = await client.run("List the top 20 posts on Hacker News today with their points");
console.log(result.output);
```

> `client.run()` 本质上是对 API v3 的封装：创建会话 + 轮询（默认每 2 秒）直到任务结束（最长 4 小时）。

---

## 核心概念（v3）

- **SDK 是 API v3 的薄封装**：核心能力与 API 一致。
- `run()` 返回的是 **Session 对象**（任务执行后的最终会话状态）。
- 重点读取字段：`result.output`（代理最终回答）。
- `run()` 接收 Create Session 端点的大部分参数（如 `session_id`、`workspace_id`、`output_schema`、代理配置等）。

### `curl` 直接调用（v3）

```bash
curl -X POST https://api.browser-use.com/api/v3/sessions \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"task": "List the top 20 posts on Hacker News today with their points"}'
```

---

## 结构化输出

支持用 **Pydantic（Python）** 或 **Zod（TS）** 定义输出结构，SDK 会自动校验并转换 `result.output`。

### Python（Pydantic）

```python
from browser_use_sdk.v3 import AsyncBrowserUse
from pydantic import BaseModel

class Post(BaseModel):
    name: str
    points: int
    comments: int

class HNPosts(BaseModel):
    posts: list[Post]

client = AsyncBrowserUse()
result = await client.run(
    "List the top 20 posts on Hacker News today with their points",
    output_schema=HNPosts,
)
for post in result.output.posts:
    print(f"{post.name} ({post.points} pts, {post.comments} comments)")
```

### TypeScript（Zod）

```typescript
import { BrowserUse } from "browser-use-sdk/v3";
import { z } from "zod";

const Post = z.object({
  name: z.string(),
  points: z.number(),
  comments: z.number(),
});

const HNPosts = z.object({
  posts: z.array(Post),
});

const client = new BrowserUse();
const result = await client.run(
  "List the top 20 posts on Hacker News today with their points",
  { schema: HNPosts },
);

for (const post of result.output.posts) {
  console.log(`${post.name} (${post.points} pts, ${post.comments} comments)`);
}
```

---

## 会话复用与后续任务

当 `run()` 传入 `session_id`，会复用同一个浏览器会话状态（页面、Cookie、标签页），但每次任务仍是一个新的 Agent 执行实例。

### Python

```python
from browser_use_sdk.v3 import AsyncBrowserUse

client = AsyncBrowserUse()
session = await client.sessions.create()

result1 = await client.run(
    "Go to amazon.com, search for laptops, and open the first result",
    session_id=session.id,
)
result2 = await client.run(
    "Extract the customer reviews",
    session_id=session.id,
)

await client.sessions.stop(session.id)
```

### TypeScript

```typescript
import { BrowserUse } from "browser-use-sdk/v3";

const client = new BrowserUse();
const session = await client.sessions.create();

const result1 = await client.run(
  "Go to amazon.com, search for laptops, and open the first result",
  { sessionId: session.id },
);
const result2 = await client.run("Extract the customer reviews", {
  sessionId: session.id,
});

await client.sessions.stop(session.id);
```

---

## 流式消息与手动轮询

### 流式模式（推荐）

`run()` 可直接作为异步迭代器消费，实时获取 reasoning、工具调用、浏览器动作、结果摘要等消息。

#### Python

```python
from browser_use_sdk.v3 import AsyncBrowserUse

client = AsyncBrowserUse()
run = client.run("Find the top story on Hacker News")

async for msg in run:
    print(f"[{msg.role}] {msg.summary}")

print(run.result.output)
```

#### TypeScript

```typescript
import { BrowserUse } from "browser-use-sdk/v3";

const client = new BrowserUse();
const run = client.run("Find the top story on Hacker News");

for await (const msg of run) {
  console.log(`[${msg.role}] ${msg.summary}`);
}

console.log(run.result.output);
```

### 手动轮询（需要自定义策略时）

适用于你要控制轮询间隔、分页游标、消息过滤。

---

## Workspaces 与文件

Workspace 提供持久文件存储，典型模式：

1. 你上传文件 -> Agent 读取
2. Agent 生成文件 -> 你下载

### 上传文件（Python）

```python
from browser_use_sdk.v3 import AsyncBrowserUse

client = AsyncBrowserUse()
workspace = await client.workspaces.create(name="my-workspace")
await client.workspaces.upload(workspace.id, "people.csv")

result = await client.run(
    "Read people.csv and tell me who works at Google",
    workspace_id=workspace.id,
)
print(result.output)
```

### 下载文件（TypeScript）

```typescript
import { BrowserUse } from "browser-use-sdk/v3";

const client = new BrowserUse();
const workspace = await client.workspaces.create({ name: "my-workspace" });

await client.run("Go to Hacker News and save the top 3 posts as posts.json", {
  workspaceId: workspace.id,
});

await client.workspaces.download(workspace.id, "posts.json", { to: "./posts.json" });
const paths = await client.workspaces.downloadAll(workspace.id, { to: "./output" });
console.log(paths);
```

> 删除 Workspace 会永久删除其中所有文件，不可恢复。

---

## Human in the Loop（人在回路）

典型流程：

1. 创建会话
2. Agent 先执行一段
3. 人工在 `live_url` 中接管关键步骤（如支付/2FA）
4. 再发后续任务让 Agent 继续

### Python 示例

```python
from browser_use_sdk.v3 import AsyncBrowserUse

client = AsyncBrowserUse()
session = await client.sessions.create()
print(f"Live view: {session.live_url}")

await client.run(
    "Go to amazon.com and search for noise cancelling headphones",
    session_id=session.id,
)

input("Press Enter after you've selected a product in the live view...")

result = await client.run(
    "Get the details of the selected product — name, price, and rating",
    session_id=session.id,
)
print(result.output)

await client.sessions.stop(session.id)
```

---

## 浏览器能力：Stealth / Proxy / Live / Recording

### Stealth（默认开启）

- 抗指纹（Canvas/WebGL/fonts/navigator 等）
- 自动处理广告与 Cookie Banner
- 支持 Cloudflare / PerimeterX 等常见反爬场景

### Proxy

- 默认：US 住宅代理
- 指定国家：`proxy_country_code` / `proxyCountryCode`
- 关闭代理：传 `None`（Python）或 `null`（TS）

#### Python 示例

```python
result = await client.run(
    "Get the price of iPhone 16 on amazon.de",
    proxy_country_code="de",
)
```

### Live Preview

会话创建后立即返回 `liveUrl`，可直接嵌入 iframe：

```html
<iframe
  src="{live_url}"
  width="1280"
  height="720"
  allow="autoplay"
  style="border: none; border-radius: 8px;"
></iframe>
```

可选参数：

- `theme=light|dark`
- `ui=false`（隐藏浏览器 chrome）

### Recording

- 在 `run()` 或创建会话时启用录制
- 完成后调用 `wait_for_recording / waitForRecording`
- 返回预签名 MP4 URL（**1 小时过期**）

---

## Playwright / Puppeteer / Selenium 集成

两种方式：

1. **WebSocket URL（无需 SDK）**
2. **SDK 创建 Browser，再取 `cdp_url` 连接**

### Playwright（TS）

```typescript
import { chromium } from "playwright";

const WSS_URL = "wss://connect.browser-use.com?apiKey=YOUR_API_KEY&proxyCountryCode=us";
const browser = await chromium.connectOverCDP(WSS_URL);
const page = browser.contexts()[0].pages()[0];
await page.goto("https://example.com");
console.log(await page.title());
await browser.close();
```

### Puppeteer（TS）

```typescript
import puppeteer from "puppeteer-core";

const WSS_URL = "wss://connect.browser-use.com?apiKey=YOUR_API_KEY&proxyCountryCode=us";
const browser = await puppeteer.connect({ browserWSEndpoint: WSS_URL });
const [page] = await browser.pages();
await page.goto("https://example.com");
console.log(await page.title());
await browser.close();
```

### Selenium（Python）

```python
from selenium import webdriver
from selenium.webdriver.chrome.options import Options
from browser_use_sdk.v3 import AsyncBrowserUse

client = AsyncBrowserUse()
browser = await client.browsers.create()

options = Options()
options.debugger_address = browser.cdp_url.replace("ws://", "").replace("/devtools/browser/", "")
driver = webdriver.Chrome(options=options)
driver.get("https://example.com")
print(driver.title)
driver.quit()

await client.browsers.stop(browser.id)
```

> 使用 CDP 方式时，WebSocket 断开后会话通常自动停止；但建议仍显式 stop，避免额外计费。

---

## Profiles、Cookie 同步与 2FA

### Profiles（持久 Cookie / localStorage）

- 为每个最终用户创建一个 profile（推荐）
- 用 `profile_id` 创建 session
- **务必 `sessions.stop()`**，会话正常结束才会保存状态

### 同步本地与云端 Cookie

```bash
export BROWSER_USE_API_KEY=your_key && curl -fsSL https://browser-use.com/profile.sh | sh
```

同步后获得 `profile_id`，后续会话直接复用。

### 2FA 四种方案

1. **Profiles（最低复杂度）**：首次人工登录并保存
2. **Human in the loop**：在 live view 手动输入验证码
3. **Agent Mail**：邮箱验证码自动读取（默认启用）
4. **TOTP Secret**：在提示中提供 TOTP secret，由 agent 生成动态码

---

## MCP Server

MCP 地址：

```text
https://api.browser-use.com/v3/mcp
```

### Cursor 配置（`.cursor/mcp.json`）

```json
{
  "mcpServers": {
    "browser-use": {
      "url": "https://api.browser-use.com/v3/mcp",
      "headers": {
        "x-browser-use-api-key": "YOUR_API_KEY"
      }
    }
  }
}
```

### 可用 MCP 工具

- `run_session`
- `get_session`
- `send_task`
- `stop_session`
- `get_session_messages`
- `list_sessions`
- `list_browser_profiles`

---

## Webhooks

在控制台配置：<https://cloud.browser-use.com/settings?tab=webhooks>

### 事件

- `agent.task.status_update`
- `test`

### 鉴权头

- `X-Browser-Use-Signature`
- `X-Browser-Use-Timestamp`

签名规则：对 `{timestamp}.{sorted_json_body}` 做 HMAC-SHA256。

### Python 校验示例

```python
import hashlib
import hmac
import json
import time

def verify_webhook(body: bytes, signature: str, timestamp: str, secret: str) -> bool:
    try:
        ts = int(timestamp)
    except (ValueError, TypeError):
        return False
    if abs(time.time() - ts) > 300:
        return False
    payload = json.loads(body)
    message = f"{timestamp}.{json.dumps(payload, separators=(',', ':'), sort_keys=True)}"
    expected = hmac.new(secret.encode(), message.encode(), hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, signature)
```

---

## n8n 集成

核心是标准 HTTP 节点调用，无需专用 node：

1. Header Auth：`Authorization: Bearer YOUR_API_KEY`
2. `POST /api/v3/sessions` 发起任务
3. `GET /api/v3/sessions/{id}` 轮询直到终态（`idle|stopped|error|timed_out`）
4. 读取 `output`

也可用 Webhook 事件驱动替代轮询。

---

## Chat UI（Next.js）实现要点

官方示例仓库：<https://github.com/browser-use/chat-ui-example>

关键实践：

- API key 仅放在服务端（不要 `NEXT_PUBLIC_`）
- `sessions.create({ keepAlive: true, enableRecording: true })`
- 使用 `for await` 消费 `client.run()` 流式消息
- 任务结束后 `waitForRecording()` 拉取 MP4 URL
- `sessions.stop(id, { strategy: "task" })` 只停当前任务，保留会话

---

## FAQ

### 推荐模型

- **bu-max**：复杂、多步骤任务优先
- **bu-mini**：简单任务，低成本高速

### 被网站拦截怎么办

Stealth + 代理默认已开启，仍失败时：

1. 使用 profile（携带真实登录状态）
2. 切换代理国家
3. 联系 Cloud Dashboard 支持并附页面链接

### 429 限流

SDK 会自动指数退避重试；持续触发需联系支持扩容并发。

### v2 还是 v3

默认推荐 **v3**。只有明确需要“更接近开源原生体验”的简单浏览自动化时再考虑 v2。

---

## API Reference（v3）

- Base URL：`https://api.browser-use.com/api/v3`
- 鉴权头：`Authorization: Bearer bu_xxx`
- 环境变量：`BROWSER_USE_API_KEY`

### 快速示例

```bash
# Create session
curl -X POST https://api.browser-use.com/api/v3/sessions \
  -H "Authorization: Bearer bu_your_key_here" \
  -H "Content-Type: application/json" \
  -d '{"task": "Find the top 3 trending repos on GitHub today"}'

# Get session
curl https://api.browser-use.com/api/v3/sessions/SESSION_ID \
  -H "Authorization: Bearer bu_your_key_here"
```

---

## Legacy v2（兼容能力）

v2 仍可用，主要用于简单浏览器自动化或历史项目兼容。

### 亮点

- 可选多模型（如 `browser-use-2.0`、`o3`、`claude-sonnet-*` 等）
- 支持上传输入文件（10MB）与下载任务输出文件
- 支持流式 step 输出
- 支持 skills（创建、执行、refine、marketplace）

> 新项目优先 v3；v2 仅在特定成本/兼容诉求下使用。

---

## OpenClaw 集成

两种模式：

1. **Cloud Browser via CDP**：OpenClaw 内置 browser tool 连接 Browser Use `cdpUrl`
2. **Browser Use CLI skill**：通过 skills.sh / ClawHub 安装技能

核心配置点：

- 在 `openclaw.json` 中添加 `browser-use` profile
- `cdpUrl` 使用 `wss://connect.browser-use.com?apiKey=...&proxyCountryCode=...`

---

## 安全实践建议

1. API Key 仅放服务端，不要暴露给前端。
2. 涉及登录场景时，始终限制 `allowed_domains`。
3. 优先使用 profile / secrets / 1Password 集成，避免在 prompt 明文密码。
4. 录制 URL 有时效，下载后存入自有存储。
5. 会话完成后及时 `sessions.stop()`，避免状态不落盘与额外计费。

---

## 常用链接

- Cloud Quickstart：<https://docs.browser-use.com/cloud/quickstart>
- Agent v3 Quickstart：<https://docs.browser-use.com/cloud/agent/quickstart>
- API Reference：<https://docs.browser-use.com/cloud/api-reference>
- MCP Guide：<https://docs.browser-use.com/cloud/guides/mcp-server>
- Webhooks：<https://docs.browser-use.com/cloud/guides/webhooks>
- FAQ：<https://docs.browser-use.com/cloud/faq>
- Chat UI Tutorial：<https://docs.browser-use.com/cloud/tutorials/chat-ui>
- 官方 llms.txt：<https://docs.browser-use.com/cloud/llms.txt>

---

## 附：Vibecoders Prompt 入口

- Prompt 页面：<https://docs.browser-use.com/cloud/vibecoding>
- 机器可读上下文：<https://docs.browser-use.com/cloud/llms.txt>

