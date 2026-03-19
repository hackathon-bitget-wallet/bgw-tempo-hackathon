# 产品方向 v2 — 卖执行能力，不卖数据

> 2026-03-16 更新，基于 Devin review 后的方向调整

## 核心转变

**v1（已废弃）**：把 BGW 数据查询包装成付费 API → ❌ 链上数据免费，没人买
**v2（当前）**：把 BGW 的交易执行能力包装成付费服务 → ✅ 执行省钱省时间，有真实价值

## 付费逻辑

**Agent 为什么愿意付钱？因为 BGW 执行服务帮它省钱/省时间/降风险：**

| 服务 | 定价 | 付费理由 |
|------|------|---------|
| Swap 聚合执行 | $0.01-0.05/次 | 多市场最优路由，比自己找便宜 |
| 跨链 Gasless 桥接 | $0.05-0.10/次 | 零 gas 一步跨链，不用每条链备 gas |
| 限价单监控+执行 | $0.01/日 | 盯盘+到价自动 swap |
| 安全扫描+风险评分 | $0.01/次 | 蜜罐/权限/黑名单综合判断 |
| 交易信号（K线+量+鲸鱼） | $0.02/次 | 打包分析，不是裸数据 |

## 免费层（引流）

- 查币价 → 免费
- 查 token info → 免费
- 查支持的链/Token 列表 → 免费

## Demo 场景（v2）

### Demo 1: MPP Charge — 付费执行 Swap
Agent 想把 BNB 链上的 USDT 换成 USDC。
1. Agent 调免费端点查价格（验证免费层）
2. Agent 调 MPP charge 端点执行 swap → 付 $0.03
3. BGW 聚合多市场报价 → 选最优 → gasless 执行
4. Dashboard 显示交易记录

### Demo 2: MPP Session — 限价单监控服务
Agent 开 session，连续监控价格并在条件满足时执行。
1. Agent 开 MPP session（存 $1）
2. 每分钟查一次价格（$0.005/次，从免费层查）
3. 达到目标价 → 自动触发 swap 执行（$0.03/次）
4. 10 轮监控，展示 session 按量计费
5. Dashboard 实时更新 session 消费

### Demo 3: Cross-chain Gasless 桥接
保持不变 — 这本身就是有价值的付费服务。

### Demo 4: BGW 作为 MPP Server 被调用
其他 Agent 付费使用我们的 swap 执行服务。
- 展示收入面板
- 展示双向经济：既花钱也赚钱

## MPP 端点重设计

### 免费端点（不需要 MPP）
| Method | Path | 用途 |
|--------|------|------|
| GET | /api/free/token-price | 查价格 |
| GET | /api/free/token-info | 查 token 信息 |
| GET | /api/free/token-list | 支持的 token 列表 |

### 付费端点（需要 MPP 402）
| Method | Path | MPP 模式 | 定价 | 用途 |
|--------|------|---------|------|------|
| POST | /api/paid/swap | charge | $0.03 | 聚合 swap 执行（报价+确认+签名+提交） |
| POST | /api/paid/bridge | charge | $0.08 | 跨链 gasless 桥接 |
| POST | /api/paid/limit-order | session | $0.01/检查 | 限价单监控 + 到价执行 |
| GET | /api/paid/security-scan | charge | $0.01 | 安全审计 + 风险评分 |
| GET | /api/paid/trade-signal | charge | $0.02 | K线+交易量+鲸鱼打包分析 |

## 叙事

> "BGW 让 Agent 成为链上交易者。MPP 让这个交易能力可以被购买。Tempo 是结算层。"
> 
> 不是卖数据，是卖执行。Agent 付 $0.03 就能完成一笔最优路由的 gasless swap，不需要 API Key，不需要注册，不需要每条链备 gas。
