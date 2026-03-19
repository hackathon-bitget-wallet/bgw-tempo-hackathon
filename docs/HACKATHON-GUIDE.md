# MPP × BGW × Tempo — Hackathon 参赛搭建指南

> 快速搭建完整 demo 的一切信息。10 分钟本地跑通，20 分钟部署上线。

---

## 一句话

**BGW 让 AI Agent 成为链上交易者，MPP 让这个能力可以被购买，Tempo 是结算层。**

不卖数据，卖执行。Agent 付 $0.03 pathUSD 就能完成一笔最优路由的 gasless swap，无需 API Key，无需注册，无需每条链备 gas。

---

## 产品架构

```
┌─────────────┐    HTTP 402     ┌──────────────┐     REST API    ┌──────────┐
│  AI Agent   │ ──── MPP ────→  │  MPP Server  │ ──────────────→ │  BGW API │
│ (mppx/client)│   pathUSD      │ (mppx/hono)  │   BKHmacAuth   │ (主网)    │
└─────────────┘    on Tempo     └──────────────┘                 └──────────┘
      │                              │  ↕ WebSocket
      │                         ┌────┴──────┐
      │                         │ Dashboard │  ← 人类监管
      │                         └───────────┘
      │
      ↓ viem (RPC)
┌─────────────┐
│ 链上余额查询 │  ETH / BNB / Base / Tempo (真实 RPC)
└─────────────┘
```

## 核心卖点（评委关心的）

| 维度 | 实现 |
|------|------|
| **MPP 协议使用** | ✅ 真实 mppx SDK — 标准 HTTP 402 + challenge/credential |
| **Tempo 结算** | ✅ pathUSD 水龙头已领（100 万），钱包余额链上可查 |
| **商业模式** | 免费引流（查价格）→ 付费变现（swap/bridge/scan） |
| **双向经济** | Agent 既付费消费（swap），也收费服务（安全扫描） |
| **Guard Rails** | 日限额 / 单笔上限 / 白名单 / 冻结 / 人工审批 |
| **真实数据** | BGW 主网 API — 报价、审计、交易量全真实 |
| **可切换 Real Mode** | 充值后可执行真实链上 swap |

---

## 技术栈

| 模块 | 技术 | 说明 |
|------|------|------|
| Server | **Hono + mppx/hono + Bun** | 轻量框架 + MPP 官方 Hono middleware |
| Agent | **mppx/client + viem** | 自动处理 402 → 签名 → 重试 |
| Dashboard | **React + Vite + TailwindCSS** | 内嵌到 Server 静态托管 |
| 链上交互 | **viem + 公共 RPC** | 4 链余额查询（Tempo/ETH/BNB/Base） |
| BGW API | **BKHmacAuth 签名** | 无 API Key，SHA256 签名 |
| 部署 | **Railway** | 免费 $5 额度，Git push 自动部署 |

---

## 快速搭建（10 分钟）

### 前置条件
```bash
# Bun (package manager + runtime)
curl -fsSL https://bun.sh/install | bash

# Tempo CLI (可选，用于领水)
curl -fsSL https://tempo.xyz/install | bash
```

### Step 1: Clone & Install
```bash
git clone https://github.com/devin-yin-bot/mpp-agent-demo.git
cd mpp-agent-demo
BUN_CONFIG_REGISTRY=https://registry.npmjs.org/ bun install
```

### Step 2: 环境变量
```bash
# 最小配置（不设也能跑，有默认值）
export MPP_SECRET_KEY="随机32字节hex"        # mppx challenge 签名
export DEMO_WALLET="0x你的钱包地址"           # 展示余额用
export AGENT_PRIVATE_KEY="0x私钥"            # Real mode swap 签名用（可选）
```

### Step 3: 构建 Dashboard
```bash
cd packages/dashboard && bun run build && cd ../..
```

### Step 4: 启动 Server
```bash
bun run --filter=@mpp-demo/server dev
# → http://localhost:3001
```

### Step 5: 运行 Agent Demo（可选）
```bash
bun run --filter=@mpp-demo/agent start
```

---

## Tempo Testnet 水龙头

领取 100 万 pathUSD + AlphaUSD + BetaUSD + ThetaUSD：

```bash
curl -X POST https://docs.tempo.xyz/api/faucet \
  -H "Content-Type: application/json" \
  -d '{"address": "你的钱包地址"}'
```

- **Tempo Moderato Testnet**: Chain ID `42431`
- **RPC**: `https://rpc.moderato.tempo.xyz`
- **Explorer**: `https://explore.tempo.xyz`
- **pathUSD**: `0x20c0000000000000000000000000000000000000`

---

## API 端点清单

### 免费端点（引流）
| Method | Path | 用途 |
|--------|------|------|
| GET | `/api/free/token-price?chain=bnb` | 查价格 |
| GET | `/api/free/token-info?chain=eth&contract=0x...` | 查 token 详情 |
| GET | `/api/free/search?keyword=USDT` | 搜索 token |

### 付费端点（真正的 HTTP 402）
| Method | Path | 费用 | 用途 |
|--------|------|------|------|
| POST | `/api/paid/swap` | $0.03 | Swap 聚合（支持 simulate/real/execute 模式） |
| POST | `/api/paid/bridge` | $0.08 | 跨链 Gasless 桥接 |
| POST | `/api/paid/limit-order` | $0.01/check | 限价单监控 (session) |
| GET | `/api/paid/security-scan` | $0.01 | 合约安全审计 |
| GET | `/api/paid/trade-signal` | $0.02 | 交易信号分析 |

### 钱包 & Dashboard
| Method | Path | 用途 |
|--------|------|------|
| GET | `/api/wallet/portfolio` | 多链真实余额 |
| GET | `/api/wallet/info` | 钱包配置信息 |
| GET | `/api/dashboard/spending` | MPP 消费统计 |
| GET | `/api/dashboard/revenue` | 服务收入统计 |
| POST | `/api/demo/run` | 触发 Demo 场景 |

### 402 响应示例
```http
HTTP/1.1 402 Payment Required
WWW-Authenticate: Payment id="xjJoyekTybm...", realm="MPP Payment", method="tempo", intent="charge", request="eyJ..."

{
  "type": "https://paymentauth.org/problems/payment-required",
  "title": "Payment Required",
  "status": 402,
  "detail": "Payment is required.",
  "challengeId": "xjJoyekTybm82wxCvEHEI2Ip3DEG4DQPz8fztvYde5g"
}
```

---

## Swap 三种模式

```json
// POST /api/paid/swap
{
  "fromChain": "bnb",
  "fromSymbol": "USDT",
  "fromToken": "0x55d398326f99059fF775485246999027B3197955",
  "toSymbol": "USDC",
  "toToken": "0x8AC76a51cc950d9822D68b83fE1Ad97B32Cd580d",
  "amount": "10",
  "mode": "simulate"  // "simulate" | "real" | "execute"
}
```

| 模式 | 流程 | 需要 |
|------|------|------|
| **simulate** | quote only | 无需资金，标注 ⚠️ SIMULATED |
| **real** | quote → confirm → makeOrder | 钱包需有对应资产（≥$5），返回未签名交易 |
| **execute** | real + 签名 + 发送 | 需要 AGENT_PRIVATE_KEY 环境变量 |

---

## BGW API 签名方式

所有请求 POST，BKHmacAuth 签名（无需 API Key）：

```typescript
const sign = SHA256(method + path + body + timestamp)
headers = {
  'Content-Type': 'application/json',
  'brand': 'IOS',
  'clientversion': '9.36.0',
  'token': 'toc_agent',
  'X-SIGN': '0x' + sign,
  'X-TIMESTAMP': timestamp,
}
```

Base URL: `https://copenapi.bgwapi.io`

---

## mppx SDK 关键代码

### Server 端（Hono middleware）
```typescript
import { Mppx, tempo } from 'mppx/hono'

const mppx = Mppx.create({
  secretKey: process.env.MPP_SECRET_KEY,
  methods: [tempo({
    currency: '0x20c0000000000000000000000000000000000000', // pathUSD
    recipient: '0x你的收款地址',
  })],
})

app.post('/api/paid/swap',
  mppx.charge({ amount: '0.03' }),  // ← 自动 402
  async (c) => { /* 业务逻辑 */ }
)
```

### Agent 端（自动付款）
```typescript
import { privateKeyToAccount } from 'viem/accounts'
import { Mppx, tempo } from 'mppx/client'

const account = privateKeyToAccount('0x私钥')
const mppx = Mppx.create({
  methods: [tempo({ account })],
})

// 自动处理 402 → 签名 → 重试
const res = await mppx.fetch('https://server/api/paid/swap', {
  method: 'POST',
  body: JSON.stringify({ fromChain: 'bnb', amount: '10', ... })
})
```

---

## 部署到 Railway（20 分钟）

1. Push 到 GitHub
2. Railway 连接仓库
3. 设置：
   - **Start command**: `bun run --filter=@mpp-demo/server start`
   - **Watch paths**: `/packages/server/**`, `/packages/dashboard/**`
   - **环境变量**: `HOST=0.0.0.0`, `MPP_SECRET_KEY=xxx`
   - **不要**设 PORT（Railway 自动注入）
4. 域名自动分配: `xxx.up.railway.app`

**注意**: Dashboard 静态文件需要提前构建并提交到 repo（Railpack builder 不跑自定义 build）。

---

## 文件结构

```
mpp-agent-demo/
├── packages/
│   ├── server/              # MPP Server (Hono + mppx)
│   │   └── src/
│   │       ├── index.ts          # 入口 + 静态文件托管
│   │       ├── bgw-client.ts     # BGW API (BKHmacAuth)
│   │       ├── wallet.ts         # 4链余额查询 (viem + RPC)
│   │       ├── store.ts          # 内存数据 + WebSocket 广播
│   │       └── routes/
│   │           ├── free-api.ts       # 免费端点
│   │           ├── paid-api.ts       # 付费端点 (mppx middleware)
│   │           ├── wallet-api.ts     # 钱包 API
│   │           ├── demo-api.ts       # Demo 场景触发
│   │           └── dashboard.ts      # Dashboard 数据 API
│   ├── agent/               # MPP Agent (mppx/client)
│   │   └── src/
│   │       ├── index.ts          # Demo 场景 (swap/bridge/scan)
│   │       └── guard-rails.ts    # 授权管理引擎
│   └── dashboard/           # React Dashboard
│       └── src/
│           ├── App.tsx           # 主布局
│           └── components/
│               ├── DemoPanel.tsx      # 交互式 Demo (模式切换)
│               ├── WalletView.tsx     # 钱包余额全景
│               ├── BudgetOverview.tsx # 预算概览
│               ├── ServerRevenue.tsx  # 收入统计
│               ├── TransactionFeed.tsx # 交易流
│               ├── GuardRails.tsx     # Guard Rails 状态
│               ├── ApprovalQueue.tsx  # 审批队列
│               └── EmergencyControls.tsx # 紧急冻结
└── docs/
    ├── DESIGN.md             # 完整技术设计文档
    ├── PRODUCT-DIRECTION.md  # 产品方向 v2
    └── HACKATHON-GUIDE.md    # 本文件
```

---

## Demo 演示流程（建议 5 分钟）

### 1. 钱包全景（30s）
打开 Dashboard → 展示 Tempo testnet 钱包余额（400 万 USD stablecoins）

### 2. 免费 → 付费转化（1min）
- 调免费 API 查价格 → 成功
- 调付费 API → 收到 **真实 HTTP 402** + challenge
- 展示 402 响应格式（paymentauth.org 标准）

### 3. 交互式 Demo（2min）
- 点 Swap → 输入参数 → 看步骤动画
- 展示 Simulated vs Real 模式切换
- 切到 Real → 展示 BGW confirm + makeOrder 完整链路
- 安全扫描 → 展示风险评分卡片
- Trade Signal → 展示 Bullish/Bearish 信号

### 4. 监控面板（1min）
- 实时交易流
- 收入统计
- Guard Rails 配置
- 紧急冻结按钮

### 5. 叙事收尾（30s）
> "Agent 经济需要支付基础设施。MPP 是协议，Tempo 是结算，BGW 提供执行能力。我们证明了一个 Agent 可以在 10 行代码内成为链上交易者并按需付费。"

---

## 关键数字

| 指标 | 数值 |
|------|------|
| 代码量 | ~3,000 行 TypeScript |
| 包数 | 3 (server + agent + dashboard) |
| 真实 API 调用 | BGW 5 个端点 (quote/audit/txStats/search/price) |
| 链上集成 | 4 链 RPC (Tempo/ETH/BNB/Base) |
| MPP 端点 | 5 付费 + 3 免费 |
| Dashboard 组件 | 8 个 React 组件 |
| 部署平台 | Railway (免费 tier) |

---

## 常见问题

**Q: 为什么 Real mode swap 报 "Demo trading failed"?**
A: 钱包里没有对应链的资产。往 demo 钱包转入 ≥$5 的 token 即可。BGW gasless 最低门槛是 $5 USD。

**Q: MPP 支付是真实的吗?**
A: 402 challenge 是真实 mppx SDK 生成的。链上结算需要 Tempo testnet 上有 pathUSD（已领水 100 万）。

**Q: 需要 API Key 吗?**
A: BGW API 不需要。MPP 需要 `MPP_SECRET_KEY`（任意随机 hex，用于 HMAC 签名 challenge）。

**Q: Dashboard 打不开?**
A: 确保先 `cd packages/dashboard && bun run build`。Railway 上需要把 `dist/` 提交到 repo。

---

## 线上 Demo

- **Railway**: https://mpp-demoserver-production.up.railway.app
- **分支**: `feat/real-transactions`（最新完整版）
- **Repo**: `devin-yin-bot/mpp-agent-demo` (private)
