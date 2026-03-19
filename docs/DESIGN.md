# MPP Cross-chain Agent Payment Network — Demo 技术设计文档

> 本文档面向 AI Agent 生产指导，包含完整的项目结构、模块规格、API 契约、数据模型和实现顺序。

---

## 1. 项目概述

### 1.1 产品定义

构建一个 **MPP-Powered Cross-chain Agent Payment Network**：

- **MPP Client**：AI Agent 使用 MPP 协议（charge/session）自动付费获取外部服务
- **MPP Server**：将 BGW 的市场数据/安全审计 API 封装为 MPP 付费端点，其他 Agent 付费调用
- **跨链引擎**：通过 BGW Skill 从 BNB/Base 等链 Gasless 桥接资产到 Tempo
- **Guard Rails**：应用层授权管理（限额/白名单/过期/maxDeposit）
- **Web Dashboard**：人类监管控制台，可视化 MPP 交易流、预算、收入、审批

### 1.2 技术栈

| 层 | 技术选型 | 理由 |
|----|---------|------|
| MPP Server | Hono + mppx/hono + Bun | 轻量、类型安全、mppx 官方支持 |
| MPP Client | mppx/client + viem | 官方 SDK，polyfill fetch |
| Agent 逻辑 | TypeScript (Bun) | 与 mppx 生态统一，无需 Python |
| BGW API 调用 | fetch + BGW REST API | BGW API 是 REST，直接 HTTP 调用 |
| Dashboard 前端 | React + Vite + TailwindCSS | 快速开发，美观 |
| 前后端通信 | REST + WebSocket（可选 SSE） | Dashboard 实时更新 |
| 数据存储 | 内存 + JSON 文件 | Demo 够用 |

### 1.3 Monorepo 项目结构

```
mpp-agent-demo/
├── package.json                # workspace 根
├── .env                        # 环境变量（私钥、API Key 等）
├── .env.example                # 环境变量示例
├── packages/
│   ├── server/                 # MPP Server + Dashboard API + WebSocket
│   │   ├── package.json
│   │   ├── src/
│   │   │   ├── index.ts        # 入口：Hono app 启动
│   │   │   ├── mpp.ts          # mppx Server 实例配置
│   │   │   ├── routes/
│   │   │   │   ├── bgw-market.ts    # BGW 市场数据 MPP 付费端点
│   │   │   │   ├── bgw-security.ts  # BGW 安全审计 MPP 付费端点
│   │   │   │   ├── bgw-session.ts   # BGW Session 按量计费端点
│   │   │   │   └── dashboard.ts     # Dashboard REST API
│   │   │   ├── ws.ts           # WebSocket 推送
│   │   │   └── store.ts        # 内存数据存储
│   │   └── tsconfig.json
│   │
│   ├── agent/                  # AI Agent 核心逻辑
│   │   ├── package.json
│   │   ├── src/
│   │   │   ├── index.ts        # Agent 入口
│   │   │   ├── mpp-client.ts   # mppx Client 初始化
│   │   │   ├── guard-rails.ts  # Guard Rails 引擎
│   │   │   ├── bgw-api.ts      # BGW API 封装
│   │   │   ├── scenarios/
│   │   │   │   ├── charge-demo.ts    # Demo 1：MPP Charge 付费
│   │   │   │   ├── session-demo.ts   # Demo 2：MPP Session 连续调用
│   │   │   │   ├── cross-chain.ts    # Demo 3：跨链充值 Tempo
│   │   │   │   └── server-demo.ts    # Demo 4：BGW 作为 MPP Server
│   │   │   └── types.ts        # 共享类型定义
│   │   └── tsconfig.json
│   │
│   └── dashboard/              # Web Dashboard 前端
│       ├── package.json
│       ├── index.html
│       ├── src/
│       │   ├── main.tsx
│       │   ├── App.tsx
│       │   ├── components/
│       │   │   ├── BudgetOverview.tsx
│       │   │   ├── GuardRails.tsx
│       │   │   ├── TransactionFeed.tsx
│       │   │   ├── ApprovalQueue.tsx
│       │   │   ├── ServerRevenue.tsx
│       │   │   ├── EmergencyControls.tsx
│       │   │   └── ChainBalances.tsx
│       │   ├── hooks/
│       │   │   ├── useWebSocket.ts
│       │   │   └── useDashboardData.ts
│       │   ├── api.ts
│       │   └── types.ts
│       ├── tailwind.config.ts
│       ├── vite.config.ts
│       └── tsconfig.json
│
├── scripts/
│   ├── setup.sh
│   └── demo.sh
└── README.md
```

---

## 2. 模块详细设计

### 2.1 MPP Server 模块 (`packages/server`)

#### 2.1.1 mppx 实例配置

```typescript
// packages/server/src/mpp.ts
import { Mppx, tempo } from 'mppx/hono'
import { privateKeyToAccount } from 'viem/accounts'

const feePayerAccount = process.env.FEE_PAYER_KEY
  ? privateKeyToAccount(process.env.FEE_PAYER_KEY as `0x${string}`)
  : undefined

export const mppx = Mppx.create({
  methods: [tempo({
    currency: '0x20c0000000000000000000000000000000000000', // pathUSD on Tempo
    recipient: process.env.AGENT_WALLET_ADDRESS!,
    feePayer: feePayerAccount,
  })],
})
```

#### 2.1.2 BGW 市场数据 MPP 端点

```typescript
// packages/server/src/routes/bgw-market.ts
import { Hono } from 'hono'
import { mppx } from '../mpp'
import { store } from '../store'

const bgwMarket = new Hono()

const BGW_BASE = 'https://bopenapi.bgwapi.io'
const headers = { 'x-api-key': process.env.BGW_API_KEY! }

bgwMarket.get('/api/bgw/token-price',
  mppx.charge({ amount: '0.005', description: 'BGW Token Price Query' }),
  async (c) => {
    const chain = c.req.query('chain') || 'eth'
    const contract = c.req.query('contract') || ''
    const res = await fetch(`${BGW_BASE}/token/price?chain=${chain}&contract=${contract}`, { headers })
    const data = await res.json()
    store.recordRevenue('/api/bgw/token-price', 0.005)
    store.broadcast({ type: 'revenue-update', endpoint: '/api/bgw/token-price' })
    return c.json(data)
  }
)

bgwMarket.get('/api/bgw/token-info',
  mppx.charge({ amount: '0.003', description: 'BGW Token Info Query' }),
  async (c) => {
    const chain = c.req.query('chain') || 'eth'
    const contract = c.req.query('contract') || ''
    const res = await fetch(`${BGW_BASE}/token/info?chain=${chain}&contract=${contract}`, { headers })
    const data = await res.json()
    store.recordRevenue('/api/bgw/token-info', 0.003)
    return c.json(data)
  }
)

export default bgwMarket
```

#### 2.1.3 BGW 安全审计 MPP 端点

```typescript
// packages/server/src/routes/bgw-security.ts
import { Hono } from 'hono'
import { mppx } from '../mpp'
import { store } from '../store'

const bgwSecurity = new Hono()

const BGW_BASE = 'https://bopenapi.bgwapi.io'
const headers = { 'x-api-key': process.env.BGW_API_KEY! }

bgwSecurity.get('/api/bgw/security',
  mppx.charge({ amount: '0.01', description: 'BGW Security Audit' }),
  async (c) => {
    const chain = c.req.query('chain') || 'eth'
    const contract = c.req.query('contract')!
    const res = await fetch(`${BGW_BASE}/security/audit?chain=${chain}&contract=${contract}`, { headers })
    const data = await res.json()
    store.recordRevenue('/api/bgw/security', 0.01)
    store.broadcast({ type: 'revenue-update', endpoint: '/api/bgw/security' })
    return c.json(data)
  }
)

export default bgwSecurity
```

#### 2.1.4 BGW Session 按量计费端点

```typescript
// packages/server/src/routes/bgw-session.ts
import { Hono } from 'hono'
import { mppx } from '../mpp'
import { store } from '../store'

const bgwSession = new Hono()

const BGW_BASE = 'https://bopenapi.bgwapi.io'
const headers = { 'x-api-key': process.env.BGW_API_KEY! }

bgwSession.get('/api/bgw/token-price-session',
  mppx.session({ amount: '0.005', unitType: 'query' }),
  async (c) => {
    const chain = c.req.query('chain') || 'eth'
    const contract = c.req.query('contract') || ''
    const res = await fetch(`${BGW_BASE}/token/price?chain=${chain}&contract=${contract}`, { headers })
    const data = await res.json()
    store.recordRevenue('/api/bgw/token-price-session', 0.005)
    store.broadcast({ type: 'session-update', endpoint: '/api/bgw/token-price-session' })
    return c.json(data)
  }
)

export default bgwSession
```

#### 2.1.5 Dashboard REST API

```typescript
// packages/server/src/routes/dashboard.ts
import { Hono } from 'hono'
import { store } from '../store'

const dashboard = new Hono()

dashboard.get('/api/dashboard/spending', (c) => {
  return c.json(store.getSpendingState())
})

dashboard.get('/api/dashboard/revenue', (c) => {
  return c.json(store.getRevenueState())
})

dashboard.get('/api/dashboard/guard-rails', (c) => {
  return c.json(store.getGuardRails())
})

dashboard.put('/api/dashboard/guard-rails', async (c) => {
  const config = await c.req.json()
  store.updateGuardRails(config)
  store.broadcast({ type: 'guard-rails-update', config })
  return c.json({ success: true, config: store.getGuardRails() })
})

dashboard.get('/api/dashboard/approvals', (c) => {
  return c.json(store.getPendingApprovals())
})

dashboard.post('/api/dashboard/approvals/:id/resolve', async (c) => {
  const id = c.req.param('id')
  const { action } = await c.req.json()
  const result = store.resolveApproval(id, action)
  store.broadcast({ type: 'approval-resolved', id, action })
  return c.json(result)
})

dashboard.post('/api/dashboard/emergency/freeze', (c) => {
  store.setFrozen(true)
  store.broadcast({ type: 'emergency', action: 'freeze' })
  return c.json({ success: true, frozen: true })
})

dashboard.post('/api/dashboard/emergency/unfreeze', (c) => {
  store.setFrozen(false)
  store.broadcast({ type: 'emergency', action: 'unfreeze' })
  return c.json({ success: true, frozen: false })
})

export default dashboard
```

#### 2.1.6 内存数据存储

```typescript
// packages/server/src/store.ts
import type { ServerWebSocket } from 'bun'

export interface GuardRailsConfig {
  dailyLimit: number
  perTxMax: number
  maxDeposit: number
  whitelistedServices: string[]
  expiresAt: number
  frozen: boolean
}

export interface Transaction {
  id: string
  type: 'mpp-charge' | 'mpp-session' | 'cross-chain' | 'approval-pending'
  service: string
  amount: number
  method: string
  status: 'success' | 'pending' | 'rejected'
  receiptId?: string
  voucherCount?: number
  txHash?: string
  timestamp: number
}

export interface RevenueEntry {
  endpoint: string
  calls: number
  revenue: number
}

interface PendingApproval {
  id: string
  service: string
  amount: number
  reason: string
  timestamp: number
  status: 'pending' | 'approved' | 'rejected'
}

class Store {
  private guardRails: GuardRailsConfig = {
    dailyLimit: 50,
    perTxMax: 20,
    maxDeposit: 5,
    whitelistedServices: [],
    expiresAt: Date.now() + 24 * 60 * 60 * 1000,
    frozen: false,
  }

  private transactions: Transaction[] = []
  private revenueMap: Map<string, RevenueEntry> = new Map()
  private approvals: PendingApproval[] = []
  private wsClients: Set<ServerWebSocket<unknown>> = new Set()

  getGuardRails(): GuardRailsConfig { return { ...this.guardRails } }
  updateGuardRails(partial: Partial<GuardRailsConfig>) {
    Object.assign(this.guardRails, partial)
  }
  setFrozen(frozen: boolean) { this.guardRails.frozen = frozen }
  isFrozen(): boolean { return this.guardRails.frozen }

  getSpendingState() {
    const dailySpent = this.transactions
      .filter(t => t.status === 'success' && t.timestamp > Date.now() - 24 * 60 * 60 * 1000)
      .reduce((sum, t) => sum + t.amount, 0)

    return {
      dailyLimit: this.guardRails.dailyLimit,
      dailySpent: Math.round(dailySpent * 100) / 100,
      remaining: Math.round((this.guardRails.dailyLimit - dailySpent) * 100) / 100,
      transactions: this.transactions.slice(-50),
      frozen: this.guardRails.frozen,
    }
  }

  addTransaction(tx: Omit<Transaction, 'id' | 'timestamp'>) {
    const transaction: Transaction = {
      ...tx,
      id: crypto.randomUUID(),
      timestamp: Date.now(),
    }
    this.transactions.push(transaction)
    this.broadcast({ type: 'new-transaction', transaction })
    return transaction
  }

  recordRevenue(endpoint: string, amount: number) {
    const existing = this.revenueMap.get(endpoint)
    if (existing) {
      existing.calls++
      existing.revenue = Math.round((existing.revenue + amount) * 1000) / 1000
    } else {
      this.revenueMap.set(endpoint, { endpoint, calls: 1, revenue: amount })
    }
  }

  getRevenueState() {
    const endpoints = Array.from(this.revenueMap.values())
    return {
      totalRevenue: Math.round(endpoints.reduce((s, e) => s + e.revenue, 0) * 1000) / 1000,
      totalCalls: endpoints.reduce((s, e) => s + e.calls, 0),
      endpoints,
    }
  }

  addApproval(service: string, amount: number, reason: string): PendingApproval {
    const approval: PendingApproval = {
      id: crypto.randomUUID(), service, amount, reason,
      timestamp: Date.now(), status: 'pending',
    }
    this.approvals.push(approval)
    this.broadcast({ type: 'new-approval', approval })
    return approval
  }

  getPendingApprovals() {
    return this.approvals.filter(a => a.status === 'pending')
  }

  resolveApproval(id: string, action: 'approve' | 'reject') {
    const approval = this.approvals.find(a => a.id === id)
    if (!approval) return { success: false, error: 'Not found' }
    approval.status = action === 'approve' ? 'approved' : 'rejected'
    return { success: true, approval }
  }

  addWsClient(ws: ServerWebSocket<unknown>) { this.wsClients.add(ws) }
  removeWsClient(ws: ServerWebSocket<unknown>) { this.wsClients.delete(ws) }
  broadcast(data: unknown) {
    const msg = JSON.stringify(data)
    for (const ws of this.wsClients) {
      try { ws.send(msg) } catch { this.wsClients.delete(ws) }
    }
  }
}

export const store = new Store()
```

#### 2.1.7 Server 入口

```typescript
// packages/server/src/index.ts
import { Hono } from 'hono'
import { cors } from 'hono/cors'
import bgwMarket from './routes/bgw-market'
import bgwSecurity from './routes/bgw-security'
import bgwSession from './routes/bgw-session'
import dashboard from './routes/dashboard'
import { store } from './store'

const app = new Hono()

app.use('*', cors({ origin: '*' }))

app.route('/', bgwMarket)
app.route('/', bgwSecurity)
app.route('/', bgwSession)
app.route('/', dashboard)

app.get('/health', (c) => c.json({ status: 'ok', timestamp: Date.now() }))

const server = Bun.serve({
  port: Number(process.env.PORT || 3000),
  fetch: app.fetch,
  websocket: {
    open(ws) { store.addWsClient(ws) },
    close(ws) { store.removeWsClient(ws) },
    message(ws, msg) { /* 处理前端消息 */ },
  },
})

console.log(`MPP Agent Server running on http://localhost:${server.port}`)
```

---

### 2.2 Agent 模块 (`packages/agent`)

#### 2.2.1 MPP Client 初始化

```typescript
// packages/agent/src/mpp-client.ts
import { Mppx, tempo } from 'mppx/client'
import { privateKeyToAccount } from 'viem/accounts'

const account = privateKeyToAccount(process.env.AGENT_PRIVATE_KEY as `0x${string}`)

export const mppxClient = Mppx.create({
  methods: [tempo({
    account,
    maxDeposit: process.env.MPP_MAX_DEPOSIT || '5',
  })],
})

export const mppxManual = Mppx.create({
  polyfill: false,
  methods: [tempo({
    account,
    maxDeposit: process.env.MPP_MAX_DEPOSIT || '5',
  })],
})
```

#### 2.2.2 Guard Rails 引擎

```typescript
// packages/agent/src/guard-rails.ts

export interface GuardRailsConfig {
  dailyLimit: number
  perTxMax: number
  maxDeposit: number
  whitelistedServices: string[]
  expiresAt: number
  frozen: boolean
}

export interface SpendingRecord {
  amount: number
  service: string
  timestamp: number
}

export interface CheckResult {
  allowed: boolean
  reason?: string
  needsApproval?: boolean
}

export class GuardRailsEngine {
  private config: GuardRailsConfig
  private dailySpending: SpendingRecord[] = []

  constructor(config: GuardRailsConfig) {
    this.config = config
  }

  updateConfig(partial: Partial<GuardRailsConfig>) {
    Object.assign(this.config, partial)
  }

  check(amount: number, serviceUrl: string): CheckResult {
    if (this.config.frozen) {
      return { allowed: false, reason: 'Wallet is frozen' }
    }
    if (Date.now() > this.config.expiresAt) {
      return { allowed: false, reason: 'Authorization expired' }
    }
    if (this.config.whitelistedServices.length > 0) {
      const domain = new URL(serviceUrl).hostname
      if (!this.config.whitelistedServices.includes(domain)) {
        return { allowed: false, reason: `Service ${domain} not whitelisted` }
      }
    }
    if (amount > this.config.perTxMax) {
      return {
        allowed: false,
        needsApproval: true,
        reason: `Amount $${amount} exceeds per-tx max $${this.config.perTxMax}`,
      }
    }
    const todaySpent = this.getTodaySpent()
    if (todaySpent + amount > this.config.dailyLimit) {
      return {
        allowed: false,
        needsApproval: true,
        reason: `Would exceed daily limit: $${todaySpent} + $${amount} > $${this.config.dailyLimit}`,
      }
    }
    return { allowed: true }
  }

  recordSpending(amount: number, service: string) {
    this.dailySpending.push({ amount, service, timestamp: Date.now() })
  }

  getTodaySpent(): number {
    const dayStart = Date.now() - 24 * 60 * 60 * 1000
    return this.dailySpending
      .filter(r => r.timestamp > dayStart)
      .reduce((sum, r) => sum + r.amount, 0)
  }

  getConfig(): GuardRailsConfig { return { ...this.config } }
}
```

#### 2.2.3 BGW API 封装

```typescript
// packages/agent/src/bgw-api.ts

const BGW_BASE = 'https://bopenapi.bgwapi.io'
const headers = () => ({ 'x-api-key': process.env.BGW_API_KEY || 'demo-key' })

export interface OrderQuoteParams {
  fromChain: string; fromContract: string
  toChain: string; toContract: string
  amount: string; fromAddress: string; toAddress: string
}

export async function orderQuote(params: OrderQuoteParams) {
  const res = await fetch(`${BGW_BASE}/swap/order-quote`, {
    method: 'POST',
    headers: { ...headers(), 'Content-Type': 'application/json' },
    body: JSON.stringify({
      fromChain: params.fromChain,
      fromTokenAddress: params.fromContract,
      toChain: params.toChain,
      toTokenAddress: params.toContract,
      amount: params.amount,
      fromAddress: params.fromAddress,
      toAddress: params.toAddress,
    }),
  })
  return res.json()
}

export async function orderCreate(params: OrderQuoteParams & {
  market: string; slippage: number; feature?: string
}) {
  const res = await fetch(`${BGW_BASE}/swap/order-create`, {
    method: 'POST',
    headers: { ...headers(), 'Content-Type': 'application/json' },
    body: JSON.stringify({
      fromChain: params.fromChain,
      fromTokenAddress: params.fromContract,
      toChain: params.toChain,
      toTokenAddress: params.toContract,
      amount: params.amount,
      fromAddress: params.fromAddress,
      toAddress: params.toAddress,
      market: params.market,
      slippage: params.slippage,
      feature: params.feature || 'no_gas',
    }),
  })
  return res.json()
}

export async function orderSubmit(orderId: string, signedTxs: string) {
  const res = await fetch(`${BGW_BASE}/swap/order-submit`, {
    method: 'POST',
    headers: { ...headers(), 'Content-Type': 'application/json' },
    body: JSON.stringify({ orderId, signedTxs }),
  })
  return res.json()
}

export async function orderStatus(orderId: string) {
  const res = await fetch(`${BGW_BASE}/swap/order-status?orderId=${orderId}`, {
    headers: headers(),
  })
  return res.json()
}

export async function tokenPrice(chain: string, contract: string = '') {
  const res = await fetch(`${BGW_BASE}/token/price?chain=${chain}&contract=${contract}`, {
    headers: headers(),
  })
  return res.json()
}

export async function securityAudit(chain: string, contract: string) {
  const res = await fetch(`${BGW_BASE}/security/audit?chain=${chain}&contract=${contract}`, {
    headers: headers(),
  })
  return res.json()
}
```

#### 2.2.4 Demo 场景脚本

```typescript
// packages/agent/src/scenarios/charge-demo.ts
import { mppxManual } from '../mpp-client'
import { GuardRailsEngine } from '../guard-rails'

const SERVER_BASE = process.env.SERVER_URL || 'http://localhost:3000'

export async function runChargeDemo(guardRails: GuardRailsEngine) {
  console.log('\n=== Demo 1: MPP Charge Payment ===\n')

  const check = guardRails.check(0.005, `${SERVER_BASE}/api/bgw/token-price`)
  if (!check.allowed) {
    console.log(`❌ Guard Rails blocked: ${check.reason}`)
    if (check.needsApproval) {
      console.log('📋 Sending to approval queue...')
      await fetch(`${SERVER_BASE}/api/dashboard/spending`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ type: 'approval-request', amount: 0.005, reason: check.reason }),
      })
    }
    return
  }

  console.log('✅ Guard Rails passed, making MPP charge payment...')
  const res = await mppxManual.fetch(`${SERVER_BASE}/api/bgw/token-price?chain=eth`)
  const data = await res.json()
  console.log('📊 Token price data:', JSON.stringify(data, null, 2))

  guardRails.recordSpending(0.005, `${SERVER_BASE}/api/bgw/token-price`)
  console.log(`💰 Spent: $0.005 | Today total: $${guardRails.getTodaySpent()}`)

  await fetch(`${SERVER_BASE}/api/dashboard/spending`, { method: 'GET' })
    .then(r => r.json())
    .then(state => console.log(`📈 Budget: $${state.dailySpent} / $${state.dailyLimit}`))
}
```

```typescript
// packages/agent/src/scenarios/session-demo.ts
import { mppxManual } from '../mpp-client'
import { GuardRailsEngine } from '../guard-rails'

const SERVER_BASE = process.env.SERVER_URL || 'http://localhost:3000'

export async function runSessionDemo(guardRails: GuardRailsEngine) {
  console.log('\n=== Demo 2: MPP Session (Pay-as-you-go) ===\n')

  const totalEstimate = 0.005 * 10
  const check = guardRails.check(totalEstimate, `${SERVER_BASE}/api/bgw/token-price-session`)
  if (!check.allowed) {
    console.log(`❌ Guard Rails blocked: ${check.reason}`)
    return
  }

  console.log('✅ Guard Rails passed, opening MPP session...')
  console.log(`  maxDeposit: $${guardRails.getConfig().maxDeposit}`)

  const chains = ['eth', 'sol', 'bnb', 'base', 'arb', 'polygon', 'eth', 'sol', 'bnb', 'base']

  for (let i = 0; i < chains.length; i++) {
    const start = performance.now()
    const res = await mppxManual.fetch(
      `${SERVER_BASE}/api/bgw/token-price-session?chain=${chains[i]}`
    )
    const elapsed = Math.round(performance.now() - start)
    const data = await res.json()
    console.log(`  [${i + 1}/10] chain=${chains[i]} | ${elapsed}ms | status=${res.status}`)
    guardRails.recordSpending(0.005, `${SERVER_BASE}/api/bgw/token-price-session`)
  }

  console.log(`\n💰 Session complete. Today total: $${guardRails.getTodaySpent()}`)
}
```

```typescript
// packages/agent/src/scenarios/cross-chain.ts
import * as bgw from '../bgw-api'
import { GuardRailsEngine } from '../guard-rails'

export async function runCrossChainDemo(guardRails: GuardRailsEngine) {
  console.log('\n=== Demo 3: Cross-chain Gasless Bridge ===\n')

  const amount = '10'
  const check = guardRails.check(10, 'https://bopenapi.bgwapi.io')
  if (!check.allowed) {
    console.log(`❌ Guard Rails blocked: ${check.reason}`)
    return
  }

  console.log('📊 Getting cross-chain quote: Base USDC → BNB USDT ...')
  const quote = await bgw.orderQuote({
    fromChain: 'base',
    fromContract: '0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913',
    toChain: 'bnb',
    toContract: '0x55d398326f99059fF775485246999027B3197955',
    amount,
    fromAddress: process.env.AGENT_WALLET_ADDRESS!,
    toAddress: process.env.AGENT_WALLET_ADDRESS!,
  })
  console.log('📋 Quote:', JSON.stringify(quote.markets?.[0], null, 2))

  console.log('🔄 Creating gasless cross-chain order...')
  console.log('✅ Cross-chain order would be created with feature: no_gas')
  console.log('   Agent does NOT need ETH or BNB for gas fees!')

  guardRails.recordSpending(10, 'https://bopenapi.bgwapi.io')
}
```

```typescript
// packages/agent/src/scenarios/server-demo.ts
const SERVER_BASE = process.env.SERVER_URL || 'http://localhost:3000'

export async function runServerDemo() {
  console.log('\n=== Demo 4: BGW as MPP Server (Earning Revenue) ===\n')
  console.log('🏪 BGW APIs are now MPP-enabled paid endpoints.')
  console.log('   External agents pay pathUSD to use our market data & security APIs.\n')

  console.log('Simulating external agent calls...')
  console.log('  npx mppx http://localhost:3000/api/bgw/token-price?chain=eth')
  console.log('  npx mppx http://localhost:3000/api/bgw/security?chain=eth&contract=0x...\n')

  const revenueRes = await fetch(`${SERVER_BASE}/api/dashboard/revenue`)
  const revenue = await revenueRes.json()
  console.log('💰 MPP Server Revenue:', JSON.stringify(revenue, null, 2))
}
```

#### 2.2.5 Agent 入口

```typescript
// packages/agent/src/index.ts
import { GuardRailsEngine } from './guard-rails'
import { runChargeDemo } from './scenarios/charge-demo'
import { runSessionDemo } from './scenarios/session-demo'
import { runCrossChainDemo } from './scenarios/cross-chain'
import { runServerDemo } from './scenarios/server-demo'

const guardRails = new GuardRailsEngine({
  dailyLimit: 50,
  perTxMax: 20,
  maxDeposit: 5,
  whitelistedServices: [],
  expiresAt: Date.now() + 24 * 60 * 60 * 1000,
  frozen: false,
})

async function main() {
  const scenario = process.argv[2] || 'all'
  switch (scenario) {
    case 'charge': await runChargeDemo(guardRails); break
    case 'session': await runSessionDemo(guardRails); break
    case 'cross-chain': await runCrossChainDemo(guardRails); break
    case 'server': await runServerDemo(); break
    case 'all':
      await runChargeDemo(guardRails)
      await runSessionDemo(guardRails)
      await runCrossChainDemo(guardRails)
      await runServerDemo()
      break
    default:
      console.log('Usage: bun run src/index.ts [charge|session|cross-chain|server|all]')
  }
}

main().catch(console.error)
```

---

### 2.3 Dashboard 前端 (`packages/dashboard`)

#### 2.3.1 API 客户端

```typescript
// packages/dashboard/src/api.ts
const BASE = import.meta.env.VITE_API_URL || 'http://localhost:3000'

export async function fetchSpending() {
  return fetch(`${BASE}/api/dashboard/spending`).then(r => r.json())
}
export async function fetchRevenue() {
  return fetch(`${BASE}/api/dashboard/revenue`).then(r => r.json())
}
export async function fetchGuardRails() {
  return fetch(`${BASE}/api/dashboard/guard-rails`).then(r => r.json())
}
export async function updateGuardRails(config: Record<string, unknown>) {
  return fetch(`${BASE}/api/dashboard/guard-rails`, {
    method: 'PUT',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(config),
  }).then(r => r.json())
}
export async function fetchApprovals() {
  return fetch(`${BASE}/api/dashboard/approvals`).then(r => r.json())
}
export async function resolveApproval(id: string, action: 'approve' | 'reject') {
  return fetch(`${BASE}/api/dashboard/approvals/${id}/resolve`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ action }),
  }).then(r => r.json())
}
export async function emergencyFreeze() {
  return fetch(`${BASE}/api/dashboard/emergency/freeze`, { method: 'POST' }).then(r => r.json())
}
export async function emergencyUnfreeze() {
  return fetch(`${BASE}/api/dashboard/emergency/unfreeze`, { method: 'POST' }).then(r => r.json())
}
```

#### 2.3.2 WebSocket Hook

```typescript
// packages/dashboard/src/hooks/useWebSocket.ts
import { useEffect, useRef, useState } from 'react'

export function useWebSocket(url: string) {
  const wsRef = useRef<WebSocket | null>(null)
  const [lastMessage, setLastMessage] = useState<unknown>(null)
  const [connected, setConnected] = useState(false)

  useEffect(() => {
    const ws = new WebSocket(url)
    wsRef.current = ws
    ws.onopen = () => setConnected(true)
    ws.onclose = () => {
      setConnected(false)
      setTimeout(() => { /* reconnect logic */ }, 3000)
    }
    ws.onmessage = (event) => {
      try { setLastMessage(JSON.parse(event.data)) } catch {}
    }
    return () => ws.close()
  }, [url])

  return { lastMessage, connected }
}
```

#### 2.3.3 核心组件规格

| 组件 | Props | 行为 |
|------|-------|------|
| BudgetOverview | spending: SpendingState | 进度条 + Session 状态 + 冻结标记 |
| ChainBalances | balances: ChainBalance[] | 每条链一行：图标 + 余额 + Token |
| GuardRails | config + onUpdate | 可编辑表单：各限额参数 |
| TransactionFeed | transactions: Transaction[] | 时间倒序，图标+类型+金额+时间 |
| ApprovalQueue | approvals + onResolve | pending 项带 Approve/Reject 按钮 |
| ServerRevenue | revenue: RevenueState | 总收入 + 每端点明细 |
| EmergencyControls | frozen + onFreeze/onUnfreeze | 红色Freeze / 绿色Unfreeze |

#### 2.3.4 App 布局

```typescript
// packages/dashboard/src/App.tsx
// 顶部：标题 + Emergency Controls
// 左列：BudgetOverview + ChainBalances + GuardRails
// 右列：TransactionFeed + ApprovalQueue
// 底部：ServerRevenue
```

---

## 3. 数据模型

### 3.1 共享类型

```typescript
// packages/agent/src/types.ts

export interface GuardRailsConfig {
  dailyLimit: number
  perTxMax: number
  maxDeposit: number
  whitelistedServices: string[]
  expiresAt: number
  frozen: boolean
}

export interface Transaction {
  id: string
  type: 'mpp-charge' | 'mpp-session' | 'cross-chain' | 'approval-pending'
  service: string
  amount: number
  method: string
  status: 'success' | 'pending' | 'rejected'
  receiptId?: string
  voucherCount?: number
  txHash?: string
  timestamp: number
}

export interface SpendingState {
  dailyLimit: number
  dailySpent: number
  remaining: number
  transactions: Transaction[]
  frozen: boolean
  session?: {
    status: 'open' | 'closed'
    deposited: number
    consumed: number
    remaining: number
  }
}

export interface RevenueState {
  totalRevenue: number
  totalCalls: number
  endpoints: Array<{ endpoint: string; calls: number; revenue: number }>
}

export interface PendingApproval {
  id: string
  service: string
  amount: number
  reason: string
  timestamp: number
  status: 'pending' | 'approved' | 'rejected'
}

export interface ChainBalance {
  chain: string
  amount: number
  token: string
}
```

---

## 4. 环境变量

```bash
# .env.example

AGENT_PRIVATE_KEY=0x...
AGENT_WALLET_ADDRESS=0x...
FEE_PAYER_KEY=0x...        # 可选：代付 Gas
PORT=3000
BGW_API_KEY=demo-key
MPP_MAX_DEPOSIT=5
SERVER_URL=http://localhost:3000
VITE_API_URL=http://localhost:3000
```

---

## 5. 实现顺序

### Phase 0：脚手架
- 初始化 monorepo（Bun workspace）
- 创建 .env + mppx 账户
- 搭建 Hono Server 骨架
- 搭建 mppx Server 实例
- 搭建 Store 数据层
- 搭建 Agent mppx Client
- 搭建 Guard Rails Engine
- 搭建 Dashboard Vite + React 骨架
- 端到端验证：Agent charge → Server 402 → 付费 → 200

### Phase 1：核心功能
- BGW token-price/security MPP charge 端点
- Dashboard REST API
- charge-demo 场景
- Dashboard 核心组件（BudgetOverview, GuardRails, TransactionFeed）

### Phase 2：高级功能
- Session 端点 + session-demo
- 跨链 demo
- Server revenue demo
- ServerRevenue/ApprovalQueue/ChainBalances 组件
- WebSocket 实时更新

### Phase 3：打磨
- EmergencyControls
- UI 动画、响应式
- 错误处理、loading 状态
- Demo 脚本 + 录屏

---

## 6. API 契约汇总

### MPP 付费端点

| Method | Path | MPP Intent | 单价 |
|--------|------|-----------|------|
| GET | /api/bgw/token-price | charge | $0.005 |
| GET | /api/bgw/token-info | charge | $0.003 |
| GET | /api/bgw/security | charge | $0.01 |
| GET | /api/bgw/token-price-session | session | $0.005/query |

### Dashboard API

| Method | Path | 用途 |
|--------|------|------|
| GET | /api/dashboard/spending | 支出状态 |
| GET | /api/dashboard/revenue | 收入状态 |
| GET/PUT | /api/dashboard/guard-rails | 配置管理 |
| GET | /api/dashboard/approvals | 待审批列表 |
| POST | /api/dashboard/approvals/:id/resolve | 审批操作 |
| POST | /api/dashboard/emergency/freeze | 冻结 |
| POST | /api/dashboard/emergency/unfreeze | 解冻 |

### WebSocket 事件

| 事件 | 触发时机 |
|------|---------|
| new-transaction | Agent 完成 MPP 支付 |
| revenue-update | 外部 Agent 调用 BGW MPP 服务 |
| guard-rails-update | Dashboard 更新配置 |
| new-approval | Agent 请求超限 |
| approval-resolved | 用户审批 |
| emergency | 冻结/解冻 |
| session-update | Session voucher 更新 |
