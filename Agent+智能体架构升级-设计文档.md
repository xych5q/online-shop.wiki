# Agent+ 智能体架构升级 · 设计文档（已定稿口径）

- 文档版本：v1.2（2026-12-23 更新：全部待定口径拍板为本组已定口径）
- 编制日期：2026-12-17
- 适用：第1组 在线购物系统 · 挑战需求 Agent+（本学期最后一次架构升级）
- 平台实测信息（2026-12-23 向课程助教取得）：平台地址与访问口令不在 Wiki 公开页留存，向组长或助教询问；口令三天后失效，地址变化以助教实时返回为准

## 0. 文档说明

### 0.1 口径来源与优先级

正文定稿口径来自老师课程 wiki 三份文档：

1. 《Agent+ 智能体架构升级需求》（主文档）
2. 《接入协议》（ACP 兼容版，接口契约）
3. 《Agent+ 需求与协议 · 补充澄清》（增量定稿，**优先级最高**，与前两份冲突时以它为准）

三份文档共同构成完整口径。凡补充澄清标注「原来 → 现在」的，一律取「现在」。

此外参考了课程答疑汇总（其他组提问，2026-12-17 桌面 TXT），仅用于两处：一是「已列 = 验收必需、未列 = 团队自定」的判据，二是补充课程文档未写细的执行细节与团队自定项的建议默认值。凡与补充澄清冲突的旧答复一律不采纳。

课程未规定、由团队自定的口径，本组已全部拍板并写入正文与附录 B（2026-12-23 确定），统一归为「本组已定口径」，验收以课程已列口径为准，本组口径不增减验收点。

### 0.2 口径分级（全文标注）

- 定稿：课程文档明确写入、验收必需，必须实现。
- 本组已定：课程未规定或未标必填，由本组拍板写入口径（集中列在附录 B），不构成课程验收点，但全组按此统一实现。

课程文档之外已无待定口径。

判据（答疑明确）：协议与补充澄清已列的 = 验收必需；示例里出现但未标必填、或补充澄清第 11 条点名的，= 团队自定，本组已全部拍板见附录 B。不要把示例或建议当必验规则。

---

## 1. 升级目标与总体架构

### 1.1 目标

把商城从「只给人用的网站」升级为「人和 AI 智能体都能用的商城」：顾客在平台集中购物智能体里用自然语言描述需求，平台智能体调用我们商城的接口完成查商品、加购、下单；订单落在我们商城，支付与物流仍在我们的 Web 商城完成。

平台智能体由课程提供，我们无需开发。我们只负责把商城接口按协议开放出去，并做一个自己的商家智能体做深度答疑。

### 1.2 架构

```
顾客（自然语言对话）
   ↓
集中购物智能体（平台提供，统一入口，我们无需开发）
   ├─ 调「商品 feed 接口」查商品
   ├─ 调「购物车 Cart 接口」逛 / 加购
   ├─ 调「结算接口」下单
   └─ 调「商家智能体」深度答疑
   ↓
我们的商城（原有 Web 版照常运行，增量加接口，不改写）
```

原有 Web 商城功能照常运行，本次只在原有系统上增量加接口，不要求重构。

### 1.3 四阶段验收路线（由易到难，分阶段独立验收计分）

| 阶段 | 交付内容 | 达成能力 | 难度 |
|---|---|---|---|
| 阶段 1 · 商品可发现 | `GET /api/agent/feed` + `/.well-known/acp.json` | 智能体能「看见」商品 | ★ |
| 阶段 2 · 购物车 | `/carts` 4 个端点 | 智能体能「加购」、估算价格 | ★★ |
| 阶段 3 · 结算下单 | `/checkout_sessions` 5 个端点 | 智能体能「下单」，闭环打通 | ★★★ |
| 阶段 4 · 商家智能体 | `/api/agent/chat` + 国产大模型 | 智能体能「答疑」，深度咨询 | ★★★★ |

阶段 1–3 构成「接入闭环」（只有接口、不碰大模型）；阶段 4 是「智能体能力」进阶（接大模型）。完成前一阶段才能进入下一阶段，四阶段分别验收计分。

验收逻辑是一条「看见 → 加购 → 下单 → 答疑」的渐进链。

---

## 2. 通用约定（横切所有接口）

以下对四个接口全部生效。

| 项 | 要求 |
|---|---|
| Base URL | 我们自定，登记到平台「商家注册表」 |
| 鉴权 | 所有接口请求头 `Authorization` 携带 Bearer token；key 由我们生成并登记；**四个接口共用一把 key**（chat 可共用也可单独，不强制）；key 无格式硬性要求、不强制轮换 |
| 幂等 | 所有 POST 必带 `Idempotency-Key`（UUID v4，≤255 字符）；重复请求返回缓存响应 + 响应头 `Idempotent-Replayed: true`；缓存至少保留至对应 session 终态；作用域为**商户级**（同一 key 跨接口互不干扰）。本组已定：只缓存 2xx 响应，4xx/5xx 不缓存可重试；同键不同请求体返回 `409`（`request_not_idempotent`）不执行；同一会话**换 key** 重复 complete 返回 `409 ORDER_ALREADY_EXISTS` 并带原订单，不得生成第二单；异键并发 complete 以数据库唯一约束保证只生成一笔订单 |
| 版本 | 请求头 `API-Version: 2026-11-19`；缺失或不匹配返回 `400` + `INVALID_PARAMS`（param 填 `$.headers.API-Version`） |
| 参数校验 | 本组已定：缺必填、类型错误、枚举非法、分页参数非法等一律返回 `400 + INVALID_PARAMS`，`param` 指向具体字段（如 `$.page`） |
| 金额 | 一律整数「分」（1 元 = 100 分，如 89 元 = `8900`），禁止浮点 |
| 货币 | ISO 4217，课程用 `CNY` |
| 时间 | ISO 8601 UTC |
| 错误对象 | `{ "type": "...", "code": "...", "message": "...", "param": "..." }`，不得返回笼统「失败」 |
| 真实性 | feed 的价格、库存、描述必须真实，不得虚假（虚假信息会被平台识别，影响可发现性与成交） |
| 网络 | 接口必须公网可达（平台服务器能访问到），HTTPS 建议、自签证书可接受 |

---

## 3. 阶段 1 · 商品可发现

### 3.1 发现文档（阶段 1 必做验收项）

```
GET /.well-known/acp.json
```

```jsonc
{
  "name": "第1组·商城",
  "protocol": { "name": "acp", "supported_versions": ["2026-11-19"] },
  "transports": ["rest"],
  "capabilities": {
    "services": ["product_feed", "carts", "checkout"]
  },
  "endpoints": {
    "product_feed": "https://<我们的域名>/api/agent/feed",
    "carts": "https://<我们的域名>/carts",
    "checkout_sessions": "https://<我们的域名>/checkout_sessions"
  }
}
```

平台据此了解我们的能力与入口。端点路径可自定义，在发现文档 `endpoints` 里写实际路径即可，平台按登记地址调用。

### 3.2 商品 feed 接口

```
GET /api/agent/feed?page=1&size=50
```

- 请求头：`Authorization` 携带 Bearer token
- 查询参数：`page`（默认 1）、`size`（默认 50，上限 100）
- 响应：

```jsonc
{
  "page": 1,
  "size": 50,
  "total": 120,
  "products": [
    {
      "id": "P-1002",                 // 必填，全局唯一，结算时用它引用
      "sku": "SKU-CUP-500",           // 可选
      "name": "不锈钢保温杯 500ml",     // 必填
      "price": 8900,                  // 售价，单位「分」，必填
      "stock": 120,                   // 当前库存 ≥0，必填
      "category": "水具",
      "description": "316不锈钢，保温12小时",
      "images": ["https://..."],
      "attributes": { "颜色": ["黑","白"], "容量": "500ml" },
      "created_at": "2026-11-19T10:00:00Z",
      "updated_at": "2026-11-19T10:00:00Z"
    }
  ]
}
```

要点：

- `description` + `attributes` 是「商品能否被自然语言检索命中」的关键，越完整、越结构化越容易被智能体发现；信息残缺的商品会被「看不见」。
- `images` 必须是顾客浏览器可直接访问的公网 `https://` 地址，不能是 `localhost` / 内网地址，否则对话中图片显示不出来。
- **SKU 粒度**：颜色、尺寸、规格等变体必须拆成独立 `id`（如 `P-1001-BK` 黑色、`P-1001-WH` 白色），否则下单时无法指定规格。不要把会改变商品实质的变体塞进 `attributes`。这是本阶段最常见的坑。
- `id` 无格式硬性要求（纯数字、字符串均可），只要全局唯一、结算时可引用；`sku` 可选。
- feed **只支持 `page`/`size` 分页，不做关键词搜索/过滤**，平台拉全量自行检索。
- 售罄商品（`stock=0`）二选一：留在 feed 真实标 `stock=0`，或只返回 `stock>0`。库存不得虚报。本组已定：只返回在售且 `stock>0` 的商品，下架与售罄商品不出现在 feed 中（平台推荐了却下不了单的商品不该被看见），库存字段仍如实填写。
- 本组已定：分页参数 `page`、`size` 非整数或 `page<1`、`size<1`、`size>100` 返回 `400 + INVALID_PARAMS`；`page` 超出末页返回空数组 `products: []`，`total` 仍返回总数。
- 本组已定：`category`、`description`、`images`、`attributes` 必须填写（越完整越容易被智能体检索命中）；`created_at`、`updated_at` 取商品创建/更新时间，无数据时用创建时间兜底。`attributes` 无属性时返回 `{}`，不得为 null。

---

## 4. 阶段 2 · 购物车

### 4.1 Cart 接口

```
POST /carts                     创建购物车
GET  /carts/{id}                检索购物车
PUT  /carts/{id}                更新（全量替换 line_items）
POST /carts/{id}/cancel         取消购物车
```

Cart 是「结算前的购物篮」：逛、加购、估算价格、跨会话持久，**不触发支付、不扣库存、无状态机**，价格是估算值。

创建请求：

```jsonc
{ "line_items": [ { "id": "P-1002", "quantity": 1 } ],
  "buyer": { "id": "...", "name": "...", "email": "...", "phone": "..." } }
```

创建响应（201）：

```jsonc
{
  "id": "cart_abc123",
  "line_items": [
    { "id": "li_1", "item": { "id": "P-1002", "name": "不锈钢保温杯 500ml", "unit_amount": 8900 },
      "quantity": 1, "totals": [ { "type": "subtotal", "amount": 8900 } ] }
  ],
  "buyer": { "email": "buyer@example.com" },
  "currency": "CNY",
  "totals": [ { "type": "subtotal", "amount": 8900 }, { "type": "total", "amount": 8900 } ],
  "continue_url": "https://<我们的域名>/cart/cart_abc123",
  "expires_at": "2026-12-10T12:00:00Z"
}
```

- `PUT /carts/{id}` 是**全量替换**（agent 发完整的期望 `line_items`）。
- `POST /carts/{id}/cancel` 返回取消前的最终状态；之后访问该 id 返回 404。
- `expires_at` 可选，建议设为创建后 24 小时，过期访问返回 `404 CART_NOT_FOUND`；不强制实现过期机制。本组已定：实现 24 小时过期，过期访问返回 `404 CART_NOT_FOUND`；更新购物车不续期。
- `buyer` 统一为 `{id, name, email, phone}` 四字段（均可选），见 5.1。
- 本组已定：Cart 的校验在创建/更新时一次性完成——任一 `line_item` 的商品不存在、已下架、库存为 0 或 `quantity` 超过当前库存，整次创建/更新返回 `400 + INVALID_PARAMS`（`param` 指向 `$.line_items[i]`），原购物车内容保持不变，不做部分成功；`quantity` 必须为正整数。
- 本组已定：`PUT /carts/{id}` 允许空 `line_items`（清空购物车）；更新为全量替换，不存在增量增删。
- 本组已定：`continue_url` 必须返回，指向 Web 端该购物车页面（演示环境可为前端购物车页 + cart id 参数），点击后由 Web 端继续操作；不要求页面能直接支付。
- 本组已定：`line_items[].item` 返回时至少带 `id`、`name`、`unit_amount`；`totals` 至少含 `subtotal` 与 `total`，课程场景无税费运费，二者相等。

### 4.2 Cart 与 Checkout 的区别

| | Cart（购物篮）| Checkout Session（结算）|
|---|---|---|
| 用途 | 结算前逛、加购、估算 | 结算定稿、下单 |
| 价格 | **估算**（可省略税等）| **权威** |
| 支付/状态机 | 无 | 有 |
| 扣库存 | 不扣 | `complete` 时校验并扣减 |

购物车可源自我们已有的 Web 购物车：人在 Web 端建好的购物车，agent 通过 `GET /carts/{id}` 接手（混合流程）。但混合流程是**架构能力说明，非独立验收项**，阶段 3 全链路验收时可用它演示，不单独计分。

---

## 5. 阶段 3 · 结算下单（核心）

### 5.1 结算会话接口

```
POST /checkout_sessions                    创建结算会话
POST /checkout_sessions/{id}               更新（改数量/增删商品）
GET  /checkout_sessions/{id}               检索权威状态
POST /checkout_sessions/{id}/complete      完成下单（生成订单、校验并扣库存）
POST /checkout_sessions/{id}/cancel        取消
```

创建请求：

```jsonc
{ "buyer": { "id": "buyer-01", "name": "顾客" },
  "line_items": [ { "id": "P-1002", "quantity": 1 } ],
  "currency": "CNY" }
```

创建响应（201）：

```jsonc
{
  "id": "cs_20261119_0001",
  "status": "in_progress",
  "currency": "CNY",
  "line_items": [
    { "id": "P-1002", "name": "不锈钢保温杯 500ml", "quantity": 1,
      "unit_price": 8900, "line_total": 8900 }
  ],
  "totals": [ { "label": "subtotal", "amount": 8900 } ],
  "messages": [],
  "links": [
    { "rel": "self", "href": "https://<我们的域名>/checkout_sessions/cs_20261119_0001" },
    { "rel": "complete", "href": "https://<我们的域名>/checkout_sessions/cs_20261119_0001/complete" }
  ]
}
```

每次响应必须返回**权威状态**（`line_items`、`totals`、`messages`、`links`），让智能体无需猜测即可推进流程。

complete 请求：

```jsonc
{ "buyer": { "id": "buyer-01", "name": "顾客", "phone": "138..." },
  "shipping_address": { "recipient": "张三", "phone": "138...", "address": "浙江省杭州市..." } }
```

complete 响应（200，生成订单落商城数据库）：

```jsonc
{
  "id": "cs_20261119_0001",
  "status": "completed",
  "line_items": [ { "id": "P-1002", "name": "不锈钢保温杯 500ml", "quantity": 1, "unit_price": 8900, "line_total": 8900 } ],
  "totals": [ { "label": "subtotal", "amount": 8900 } ],
  "order": {
    "id": "ORD-2026-001",
    "checkout_session_id": "cs_20261119_0001",
    "permalink_url": "https://<我们的域名>/orders/ORD-2026-001"
  }
}
```

cancel 响应：200 已取消；不可取消（已 completed / canceled）返回 `405 SESSION_NOT_CANCELABLE`。

### 5.2 买家身份与手机号建号

- `buyer` 是平台集中智能体传入的「顾客标识」，**不是商城注册账号**；鉴权靠 `Authorization` Bearer token，与 `buyer` 无关。
- Cart 与 Checkout 的 `buyer` 统一为同一结构，四字段均可选：

```jsonc
"buyer": { "id": "...", "name": "...", "email": "...", "phone": "138..." }
```

- **身份锚 = 手机号**（挑战 C 注册字段已有「电话」）。`id`/`name`/`email` 只作平台侧追溯/关联，不进入商城账号体系、不作为登录名；商城唯一依赖的身份锚是 `phone`。商城与平台之间只靠「Bearer token 鉴权 + buyer.phone 身份对应」，不要求统一登录（SSO），也不从平台拉资料。
- 手机号隐形注册流程：
  1. 平台智能体下单前，在对话中询问顾客「手机号 + 收货地址」；
  2. `buyer.phone` 传手机号，complete 请求用 `shipping_address` 传地址；
  3. complete 时判断：手机号**已注册** → 订单归属该账号；**未注册** → 自动创建账号（用户名 = 手机号，随机初始密码），订单归属新账号。
- **硬约束**：订单必须归属一个注册账号（挑战 C「下单前必须注册登录」在智能体链路同样成立，只是注册由「对话 + 自动建号」完成）。因此 **complete 时 `buyer.phone` 实际必填**；缺失返回 `400 + INVALID_PARAMS`（param 填 `$.buyer.phone`）。
- **Web 端配套改造（定稿，属 Web 需求、非 ACP 接口）**：新增「手机号 + 验证码」登录方式，原「用户名 + 密码」保留。手机号未注册的顾客首次登录时自动建号，首次登录可引导设置/重置密码。
- 本组已定（账号归属规则）：`phone` 字段加唯一约束，一个手机号只对应一个账号；历史脏数据中同号多账号按**最早注册**的账号归属；自动建号时用户名已存在则**加后缀**避开冲突（如 `13800000000_1`），电话照存真实手机号，用户名撞手机号不算同一人。
- 本组已定（验证码）：演示环境不接短信网关，验证码由服务端生成后显示在服务端控制台或页面提示区（仅演示用），有效期 5 分钟、一次有效；校验仍走真实生成与比对逻辑。

### 5.3 收货地址

- complete 请求新增**可选**字段 `shipping_address`：

```jsonc
"shipping_address": { "recipient": "张三", "phone": "138...", "address": "浙江省杭州市..." }
```

- 平台智能体在对话中采集地址后直接传给商城，顾客无需跳回 Web 补填。
- 若 complete 未收到 `shipping_address`，订单仍可生成（初始状态「待支付」），但**发货前必须有有效收货地址，否则禁止发货**。补地址走 Web 商城已有的地址管理能力，无需新增 ACP 端点。
- 本组已定：带了 `shipping_address` 时，该地址只作为**本笔订单的发货地址**记录在订单上，不写入顾客地址簿、不设为默认地址；未带地址的订单买家登录 Web 后可在订单或地址管理中任意补填，**发货前任何状态都可改**，发货后锁定。
- 本组已定（锁价）：创建结算会话时按当时商品价锁定 `unit_price` 写入会话的 `line_items`，`complete` 按锁定价生成订单；锁价后商品调价不要求买家重新确认，也不改已有会话价格。
- 售后：智能体订单的售后走 Web 商城已有售后流程，无需新增协议端点。

### 5.4 订单状态机对接

- complete 成功后，**checkout session 状态 = `completed`，订单业务状态 =「待支付」**。两层状态机分层、互不混淆：
  - 接口层（checkout session）：`in_progress → completed / canceled`
  - 业务层（订单）：走挑战 C 的 **7 状态机**：`客户下单 → 待支付 → 已支付 → 商家确认 → 备货完成 → 开始发货 → 交易完成`
- 订单生成后的支付、确认、备货、发货、完成，全走 Web 商城挑战 C 已有流转；**待支付 24 小时超时未付自动取消并回补库存**（挑战 C 规则沿用）。
- 智能体订单与 Web 订单走同一套 7 状态机，订单带 `checkout_session_id` 可溯源。
- 本组已定：数据库与后台页面**不在订单表另加「来源」字段**，来源以 `checkout_session_id` 是否为空天然区分（为空即 Web 订单）；管理页可按该字段筛选展示智能体订单。

### 5.5 库存口径（易错点）

- 库存只有 `product.stock` 一个字段，采用**直扣（direct）**。
- 创建/更新购物车、结算会话都**不碰库存**；`complete` 成功那一刻**直接扣减 `product.stock`**，明确**不使用 `reserved_stock` 预占**。
- 取消或 24 小时超时才回补 `product.stock`。发货只是订单状态流转，**发货阶段不涉及库存扣减**。
- `complete` 返回 `STOCK_NOT_ENOUGH` 后，session **保持 `in_progress`、可复用**（买家可改数量重试）。
- 多商品部分缺货时**整体失败**（不生成订单、不部分扣减），返回 `STOCK_NOT_ENOUGH` 并指出缺货商品。
- 注意：我们挑战 C 原方案是「下单冻结可售库存、发货才扣实物库存」——那是预占模型，**不满足本要求**，必须改成 complete 时直扣单一 `product.stock`。

### 5.6 幂等与定制商品

- 幂等：同一 `Idempotency-Key` 重复 complete 必须返回缓存响应（头 `Idempotent-Replayed: true`），不得重复生成订单；`ORDER_ALREADY_EXISTS`（409）返回**原订单对象**（结构同 5.1 complete 响应），响应头带 `Idempotent-Replayed: true`。session `completed` 是终态，不能再生成第二笔订单。
- 定制商品：ACP 的 `line_items` 只支持 `{id, quantity}`，智能体**无法下单**定制商品。定制商品**照常进 feed**，在 `description`/`attributes` 标注「需回 Web 端下单」，智能体推荐时引导顾客回 Web 定制。
- 收藏：ACP 交易协议不含收藏/愿望单概念，收藏是 Web 端用户功能，照常保留，智能体购物链路不经过它。

---

## 6. 阶段 4 · 商家智能体

### 6.1 接口

```
POST /api/agent/chat
```

请求头：`Authorization` 携带 Bearer token

```jsonc
{
  "session_id": "s-123",
  "question": "这个杯子能刻字吗？",
  "context": { "product_id": "P-1002", "history": [ { "role": "user", "content": "..." } ] }
}
```

```jsonc
{ "answer": "可以，免费刻8字以内，加3天工期", "products": ["P-1002"] }
```

- 回答 feed 覆盖不到的深度问题（定制、售后、规格细节）；超时建议 ≤ 10 秒。
- `products` 可选，语义 = 回答涉及的商品。本组已定：`context` 与 `products` 均非必填，缺省时不报错；`session_id`、`question` 必填，缺省返回 `400 + INVALID_PARAMS`。
- 本组已定：`products` 无关联商品时返回空数组 `[]`，不省略字段；`session_id` 与 `context.history` 由请求随带，服务端**不持久化历史、不强制按 session_id 恢复上下文**（无状态实现，多轮对话由平台把历史放进 `context.history` 传入）。
- 内部实现自由（LLM + RAG / 检索 / 规则均可），但见下条硬要求。

### 6.2 模型硬要求

- **必须实际接入国产大模型**（课程特别推荐 DeepSeek），**纯规则/检索实现不能通过阶段 4 验收**；可在模型基础上叠加 RAG / 检索增强，但模型是必选。
- 大模型 API key 由我们自己申请，课程不统一提供。本组已定接入智谱 GLM-4.7-Flash（永久免费层，新用户另送 2000 万 tokens，需实名），因 DeepSeek 官方托管 API 当前已无免费额度；智谱为国产大模型，满足课程硬要求。
- 评测：N = **3 类**（定制、售后、规格细节），判定 = 「能正确回答」。「正确」意味着不能编造与商品实际不符的规格或承诺；资料里没写的，明确说明无法确认是稳妥做法（话术不强制）。
- 商家智能体**不直接面向顾客下单**——顾客统一在平台智能体中购物，下单由平台智能体调结算接口完成；商家智能体只是被平台智能体转接来答疑的。
- 本组已定（模型与降级）：首选智谱 GLM-4.7-Flash（base_url 为 `https://open.bigmodel.cn/api/paas/v4`，OpenAI 兼容接口；模型名与 key 由商家智能体负责人保管，key 不写进代码库）；单次调用超时 ≤10 秒，超时或服务不可用时返回「暂时无法回答，请稍后重试」的明确提示，**不用规则模板拼答案冒充模型回答**；降级回答不能作为阶段 4 验收证据；话术不强制。

---

## 7. 错误对象与错误码表

统一错误对象：`{ "type": "...", "code": "...", "message": "...", "param": "..." }`

```jsonc
{ "type": "invalid_request", "code": "STOCK_NOT_ENOUGH",
  "message": "商品 P-1002 库存不足", "param": "$.line_items[0].quantity" }
```

| HTTP | type | code | 含义 |
|---|---|---|---|
| 401 | invalid_request | UNAUTHORIZED | 鉴权失败 |
| 400 | invalid_request | INVALID_PARAMS | 参数非法（含 API-Version 缺失/不匹配、buyer.phone 缺失）|
| 404 | invalid_request | PRODUCT_NOT_FOUND | 商品不存在 |
| 409 | invalid_request | STOCK_NOT_ENOUGH | 库存不足 |
| 404 | invalid_request | SESSION_NOT_FOUND | 结算会话不存在 |
| 404 | invalid_request | CART_NOT_FOUND | 购物车不存在/已过期/已取消 |
| 405 | invalid_request | SESSION_NOT_CANCELABLE | 结算会话不可取消（已 completed / canceled）|
| 409 | request_not_idempotent | ORDER_ALREADY_EXISTS | 幂等冲突（返回原订单）|
| 500 | processing_error | INTERNAL_ERROR | 服务器内部错误 |

---

## 8. 平台接入与验收

### 8.1 商家注册表

在平台「商家接入」页面填写：

```jsonc
{
  "group": "group-1",
  "name": "第1组·商城",
  "api_key": "我们生成的key",
  "feed_url": "https://<我们的域名>/api/agent/feed",
  "cart_url": "https://<我们的域名>/carts",
  "checkout_url": "https://<我们的域名>/checkout_sessions",
  "agent_url": "https://<我们的域名>/api/agent/chat",
  "capabilities": ["商品咨询", "定制", "售后"]
}
```

- 接入页地址与口令：平台地址会不定期变化，向课程助教询问「平台智能体的最新网址」和「访问口令」。2026-12-23 已向助教取得，按要求不在此页公开留存（口令三天后失效，地址变化以助教实时返回为准）；在助教平台登录 `/login.html` 后点「商家接入」页登记。
- 提交前先点「**测试连接**」自测：平台从服务器侧模拟智能体调用，验证已登记接口是否可被平台访问。**测试连接只验证可达性与响应格式，不创建真实订单、不扣库存**。全部通过后再「提交接入」。
- 平台实际表单口径（2026-12-23 实测，与课程文档有差异，以更严者准备）：`group`、`name`、`feed_url`、`cart_url`、`checkout_url`、`api_key` 六项标为必填，`agent_url` 和 `capabilities` 选填；点「测试连接」前至少填 `feed_url`、`checkout_url`、`api_key`。补充澄清允许未完成阶段地址留空，但平台表单把 cart/checkout 都标必填，所以实际接入时一次性把四阶段接口都备齐最稳。平台表单把 `agent_url` 标为「可选加分项」，但课程文档明确阶段 4 是必做验收项，不能因此跳过国产大模型。

### 8.4 平台实测与其他组接入现状（2026-12-23）

- 平台已接入并在线可查的商城：教师示例商城（7 款商品）、第14组在线购物系统（9 款商品）、单品小铺（iPhone 18 pro）。另有小组3·商城、小组11·OxStore、逐风骑行·第10组三家当前连不上或暂无商品——公网可达是真实门槛，隧道断了就掉线。
- 其他组做法参考：教师示例商城把「不锈钢保温杯 500ml」拆成黑色、白色两个独立商品；第14组把颜色、容量、规格拆成独立 SKU 变体并各自定价（如双层玻璃泡茶杯透明 350ml 79 元、500ml 89 元），库存真实的标出「仅剩 1 件」。这与课程「变体拆独立 id、信息真实」完全一致。
- 深度咨询实测：平台智能体接到「陶瓷马克杯能刻字吗、售后怎么弄」，先查 feed 描述答出「免费刻 8 字以内、加 3 天工期」，再转接商家智能体问售后；商家智能体没给出售后条款，平台如实说明不能凭空回答。印证「不能编造与商品实际不符的规格或承诺」是判定标准。

### 8.2 验收标准

在原有五方面（需求 / 代码 / 构建 / 部署 / 运行）基础上，新增「智能体能力」维度，按阶段验收：

| 阶段 | 验收点 | 要求 |
|---|---|---|
| 阶段 1 | 发现文档 | `/.well-known/acp.json` 存在且内容正确 |
| 阶段 1 | feed 接口 | 字段符合协议、信息真实、支持分页、鉴权正确 |
| 阶段 2 | Cart 接口 | 创建/检索/更新/取消正常，估算价格合理 |
| 阶段 3 | 结算接口 | 幂等、错误码规范、库存直扣校验正确 |
| 阶段 3 | 完整链路 | 智能体「查商品 → 加购 → 下单 → 生成订单」全流程可跑通 |
| 阶段 4 | 商家智能体 | 实际接入国产大模型，能正确回答 3 类深度咨询 |

### 8.3 技术约束汇总

1. 商家智能体大模型必须国产，课程特别推荐 DeepSeek；本组已定接入智谱 GLM-4.7-Flash（永久免费层，满足国产大模型硬要求）
2. 接口协议 ACP 兼容
3. 金额单位「分」；变体拆独立 SKU
4. 原有 Web 商城照常运行，增量加接口，不重构
5. 接口需公网可达（平台服务器能访问到）

---

## 附录 A · 我们组落地映射（本组分析，非课程口径）

| 已有基础（挑战 A–C） | 本轮要改/加 |
|---|---|
| 商品、两级类别、库存 | feed 暴露商品；库存改直扣（原冻结/发货扣不满足）|
| Web 购物车 | 映射为 Cart（创建/检索/更新/取消）|
| 订单 7 状态机 | 与 checkout session 两层对接；complete 后进「待支付」|
| 支付、物流、售后 | Web 照常；complete 后买家回 Web 支付/看物流；售后走已有流程 |
| 会员/个性化定价 | Web 照常，智能体链路不经过 |
| DDD 分层（domain/application/infrastructure）| 增量加 agent 接口层，沿用分层 |
| 登录（用户名+密码）| **新增手机号+验证码登录**；complete 自动建号 |
| 无 | **新增公网部署**（cloudflared 隧道等）|
| 无 | **新增商家智能体 + 国产大模型 key** |

## 附录 B · 本组已定口径清单（课程未规定，本组拍板）

课程明确「未列 = 团队自定」，以下 18 条由本组拍板，2026-12-23 起统一按此实现（正文对应章节已同步）。这些口径不构成课程验收点，只用于全组实现一致。

| 编号 | 口径 | 本组已定值 |
|---|---|---|
| T1 | 发现文档枚举 | `protocol.name = acp`，`supported_versions = ["2026-11-19"]`，`transports = ["rest"]`，`capabilities.services = ["product_feed", "carts", "checkout"]`；**不声明 chat 地址**（发现文档只声明接入闭环三接口，chat 走 `agent_url` 登记） |
| T2 | Cart 加购异常 | 任一 `line_item` 商品不存在/下架/零库存/超库存，整次创建或更新返回 `400 + INVALID_PARAMS` 且原购物车不变；不做部分成功 |
| T3 | feed 分页异常 | 非整数、`page<1`、`size<1`、`size>100` 返回 `400 + INVALID_PARAMS`；超末页返回空 `products: []`，`total` 照常 |
| T4 | `attributes` 空对象与变体展示 | `attributes` 无属性时返回 `{}` 不为 null；变体拆成独立商品后 Web 端同款多条按相同 `name` 前缀并列展示，各自独立库存与价格 |
| T5 | 幂等边界 | 只缓存 2xx；4xx/5xx 不缓存可重试；同键不同请求体返 `409`；同一会话换 key 重复 complete 返 `409 ORDER_ALREADY_EXISTS` 带原订单；异键并发 complete 以唯一约束保证只出一单 |
| T6 | `continue_url` | 必须返回，指向 Web 端该购物车页面并可继续操作；点击后仅做 Web 端展示与后续操作入口，不要求该页直接支付 |
| T7 | feed 字段必填性 | `category`、`description`、`images`、`attributes` 必须填写；`created_at`/`updated_at` 取创建/更新时间，无则用创建时间兜底 |
| T8 | Cart 有效期与更新 | 有效期 24 小时，过期访问返 `404 CART_NOT_FOUND`；更新不续期；`PUT` 允许空 `line_items` 清空 |
| T9 | 下单后改地址 | 发货前任何状态都可在 Web 端改地址（订单或地址管理），发货后锁定；只保证发货前有有效地址 |
| T10 | 锁价时点 | 创建结算会话时按当时商品价锁定 `unit_price` 写入会话；complete 按锁定价生成订单；锁价后调价不要求买家重新确认 |
| T11 | `shipping_address` 去向 | 只作为本笔订单发货地址记录在订单上，不写入地址簿、不设为默认 |
| T12 | 账号归属规则 | 电话字段唯一；历史同号多账号按最早注册归属；自动建号用户名被占用时加后缀（如 `13800000000_1`），电话存真实手机号 |
| T13 | 订单来源字段 | 数据库与后台不另加来源字段，`checkout_session_id` 是否为空区分来源；管理页可按它筛选 |
| T14 | 大模型超时降级 | 单次调用超时 ≤10 秒，超时/不可用返回「暂时无法回答，请稍后重试」明确提示；**不用规则模板拼答案冒充模型回答**；降级回答不作阶段 4 验收证据 |
| T15 | chat 字段必填性 | `session_id`、`question` 必填，缺返 `400 INVALID_PARAMS`；`context`/`products` 可选；`products` 无关联返回 `[]` 不省略 |
| T16 | chat 会话状态 | 服务端无状态、不持久化历史；多轮由平台把历史放进 `context.history` 传入 |
| T17 | 验证码实现 | 演示环境不接短信网关，验证码显示在服务端控制台或页面提示区（仅演示），有效期 5 分钟、一次有效；校验走真实生成与比对逻辑 |
| T18 | Wiki 页面结构 | Agent+ 是一个需求，在同一个「第N次成果验收」页分四阶段记录，不分建四个页面 |
