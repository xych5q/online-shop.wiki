# 配送域设计 · Shipment 聚合与接口字段清单（迭代 4 · L4-1）

> 第 1 组 · 林初俊　|　迭代 4 · 挑战需求 C　|　2026-12-13
> 依据：工作手册 L4-1~L4-3；Wiki **SRS v1.8（2026-12-08）** FR-L1~L6 与 §7 DDD 约定；Wiki **状态机 v4（2026-12-12）**；Wiki **接口设计 v4（2026-12-12）**；陈星宇 C4-2 DDD 骨架（`e4f40dc`）。
> 状态：**设计草案 v2（2026-12-13，按 Wiki 正文核实）**——发货事件链、确认收货条件已定；剩余待确认项见第七节，Wiki 行号证据见第九节。
> 维护：林初俊（L4-1）；王振涛 W4-5 统稿时引用本页；代码落地后把“待确认”改为“已实现”。

---

## 一、范围与边界

本轮配送域负责：

- `Shipment` 聚合：发货、运单号（可改一次）、物流四态单向推进、轨迹保留
- 物流查询：买家在订单详情查、商家在后台订单详情查
- 卖家后台：发货、修改运单号、更新物流状态
- 确认收货入口与王振涛 `confirmReceipt()` 对齐，**不另造订单状态**

不做：真实快递接口对接（本期 `ManualTrackingAdapter`）、前端页面、订单状态机本体。

---

## 二、领域模型

### 2.1 `Shipment` 聚合根（`domain/aggregate/Shipment.java`）

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | Long | 聚合标识 |
| `orderId` | Long | 关联订单，**唯一**（一单一发货） |
| `carrier` | `Carrier` | 顺丰 / 中通 / 圆通 |
| `trackingNo` | `TrackingNo` | 运单号值对象 |
| `trackingNoModified` | boolean | 是否已修改过（只能改一次） |
| `status` | `ShipmentStatus` | 已揽收 / 运输中 / 派送中 / 已签收 |
| `createdAt` / `updatedAt` | LocalDateTime | 时间 |
| `traces` | List\<ShipmentTrace\> | 轨迹，随状态变更追加 |
| `events` | List\<DomainEvent\> | 聚合内待发布事件，`pullEvents()` 取出 |

**业务方法（无 setter，非法流转抛 `DomainException`）：**

```java
static Shipment create(Long orderId, Carrier carrier, TrackingNo trackingNo, String operator)
void modifyTrackingNo(TrackingNo newNo)          // 已改过 → 抛异常
void advanceTo(ShipmentStatus target, String operator)  // 只能前进一步，否则抛异常
List<DomainEvent> pullEvents()
```

- 创建时初始状态 = `PICKED`（已揽收），并写第一条轨迹；
- `advanceTo` 内部用 `ShipmentStatus.canAdvanceTo(target)` 校验，禁止跳级/回退；
- 每次状态变更追加一条 `ShipmentTrace`，并产生 `ShipmentStatusChangedEvent`；
- 运单号修改不改变物流状态，只更新 `trackingNo` 与 `trackingNoModified`。

### 2.2 轨迹与事件

```java
record ShipmentTrace(ShipmentStatus status, String label, LocalDateTime changedAt, String operator)
record ShipmentStatusChangedEvent(Long shipmentId, Long orderId,
                                  ShipmentStatus from, ShipmentStatus to,
                                  String operator, LocalDateTime occurredAt)
```

- 轨迹持久化，签收后仍可查（FR-L5）；
- 事件与状态变更**同一聚合内产生**，应用服务保存后 `pullEvents()` 取出，交给独立事务的处理器（不依赖 Spring Event）。

### 2.3 仓储接口（`domain/repository/ShipmentRepository.java`）

```java
public interface ShipmentRepository extends DomainRepository<Shipment, Long> {
    Optional<Shipment> findByOrderId(Long orderId);
}
```

- 接口在 domain、实现在 infrastructure，返回聚合不返回 PO（C4-2 约定）；
- 一单一发货：`order_id` 建唯一索引。

---

## 三、应用服务与事务

`application/ShipmentService`（实现类按手册放 `service/ShipmentService`）：

| 方法 | 事务 | 说明 |
|---|---|---|
| `ship(sellerToken, orderId, carrier, trackingNo)` | **订单域独立事务 + 配送独立事务** | 订单域执行 A3 转 SHIPPING 并发事件；配送域消费事件后创建 Shipment（见下方发货链路） |
| `modifyTrackingNo(sellerToken, orderId, newNo)` | 只改 Shipment | 已改过 → 400「运单号只能修改一次」 |
| `advanceStatus(sellerToken, orderId, target)` | 只改 Shipment | 非下一状态 → 400「物流状态只能单向推进一级」 |
| `queryForSeller(sellerToken, orderId)` | 只读 | 返回 `ShipmentView`；未发货返回待发货视图 |
| `queryForBuyer(buyerToken, orderId)` | 只读 | 校验订单归属；未发货返回待发货视图 |
| `confirmReceipt(buyerToken, orderId)` | **归订单域** | 仅 `SHIPPING` 可调用；不要求物流已签收；本域不造状态 |

**A3 正式契约（王振涛 2026-12-13 确认）**

- Order 聚合：`ship(Carrier carrier, TrackingNo trackingNo)`；
- 应用服务：`OrderService.ship(token, orderId, carrier, trackingNo)`；
- 端点：`POST /api/seller/orders/{id}/ship`，请求体 `{ "carrier": "SF", "trackingNo": "SF1234567890" }`；
- `advance` 不再推进到 `SHIPPING`，只做 `PAID → CONFIRMED → PREPARED`；A3 走专用 ship 端点；
- 事件：`OrderShippedEvent`，字段 `orderId / carrier / trackingNo`；在 `ship()` 写状态与 P2 审计的同一处加入聚合事件缓冲，应用服务**事务提交后 pull**；
- SRS v1.8 §7 事件清单暂无 `OrderShippedEvent`，王振涛已登记为 C4-1 开放项，不单方面改 SRS；
- 配送域消费事件，在**独立事务**创建 `Shipment`（初始 `PICKED`）；订单事务内不改 Shipment。

**发货链路（SRS §7 事务边界）**

1. 卖家调用 ship 端点 → `OrderService.ship` → Order 聚合 `ship()`：`PREPARED → SHIPPING`，写审计、加入 `OrderShippedEvent`；
2. 事务提交后 pull 事件；
3. 配送域消费事件，独立事务创建 Shipment；
4. 创建失败要重试/补偿，不能出现「订单已发货、物流没有记录」。

**端点归属待确认**：`POST /api/seller/orders/{id}/ship` 的业务方法与事件归王振涛 W4-4；Controller 映射放我的 `SellerController` 还是他的 `SellerOrderController`，需要一句话确认，避免重复映射。

**确认收货（状态机 v4 §2.4，2026-12-13 核实）**

- `confirmReceipt()` **仅 `SHIPPING` 可调用**，操作者为下单客户；
- **不要求物流状态为「已签收」**；物流 `DELIVERED` 只用于展示，不会自动完成订单；
- 实现归王振涛 W4-4；候选路径 `POST /api/orders/{id}/confirm-receipt`，接口设计 v4 注明「路径待 J4-1 / L4-2 确认」，前端不要写死。

**事件处理**：保存 Shipment 后，`ShipmentEventDispatcher` 以 `REQUIRES_NEW` 独立事务处理 `ShipmentStatusChangedEvent`（本期写审计日志/日志输出，后续可接通知）。处理器失败不回滚物流状态，记录补偿。

---

## 四、持久化设计（待陈星宇确认归属）

| 表 | 字段 |
|---|---|
| `shipment` | id, order_id(unique), carrier, tracking_no, tracking_no_modified, status, created_at, updated_at |
| `shipment_trace` | id, shipment_id, status, operator, changed_at, index(shipment_id) |

- PO 放 `infrastructure/persistence`，仓储实现放 `infrastructure/repository`，聚合 ↔ PO 双向映射；
- 新建表由 `ddl-auto=update` 自动创建，不写迁移脚本；
- 是否允许我在 `infrastructure/` 新增文件，需要陈星宇确认（C4-2 约定写的是“各域负责人在 infrastructure 实现”）。

---

## 五、HTTP 接口（L4-1 / L4-2 / L4-3）

### 5.1 卖家端（`SellerController` 追加）

| # | 方法与路径 | 入参 | 规则 |
|---|---|---|---|
| 1 | `POST /api/seller/orders/{orderId}/ship` | `{carrier:"SF", trackingNo:"..."}` | 订单须为「备货完成」；成功后订单转「开始发货」并创建 Shipment |
| 2 | `PUT /api/seller/orders/{orderId}/shipment/tracking-no` | `{trackingNo:"..."}` | 运单号只能改一次 |
| 3 | `POST /api/seller/orders/{orderId}/shipment/status` | `{status:"IN_TRANSIT"}` | 只能推进到下一状态，跳级/回退 400 |
| 4 | `GET /api/seller/orders/{orderId}/shipment` | — | 商家查物流；未发货返回待发货视图 |

### 5.2 买家端（`ShipmentController`）

| # | 方法与路径 | 规则 |
|---|---|---|
| 5 | `GET /api/orders/{orderId}/shipment` | 买家查自己的订单；未发货返回待发货视图；已签收保留轨迹 |
| 6 | `POST /api/orders/{orderId}/confirm-receipt` | **归王振涛 W4-4**；仅 `SHIPPING` 可调用，操作者为下单客户；不要求物流已签收；路径待 J4-1/L4-2 确认 |

> 注意：第 6 条是接口设计 v4 的**候选路径**，备注「待 J4-1 / L4-2 确认」，前端不要写死；实现和状态判定归王振涛 W4-4。

### 5.3 统一返回

```json
{
  "ok": true,
  "shipment": {
    "shipped": true,
    "orderId": 12,
    "orderNo": "ORD202612130001",
    "carrier": "SF",
    "carrierLabel": "顺丰",
    "trackingNo": "SF1234567890",
    "status": "IN_TRANSIT",
    "statusLabel": "运输中",
    "canModifyTrackingNo": true,
    "nextStatus": "OUT_FOR_DELIVERY",
    "nextStatusLabel": "派送中",
    "createdAt": "2026-12-13T10:00:00",
    "updatedAt": "2026-12-13T12:00:00",
    "traces": [
      { "status": "PICKED", "statusLabel": "已揽收", "changedAt": "2026-12-13T10:00:00", "operator": "admin" },
      { "status": "IN_TRANSIT", "statusLabel": "运输中", "changedAt": "2026-12-13T12:00:00", "operator": "admin" }
    ]
  }
}
```

未发货：

```json
{
  "ok": true,
  "shipment": {
    "shipped": false,
    "orderId": 12,
    "status": "PENDING_SHIPMENT",
    "statusLabel": "待发货",
    "traces": []
  }
}
```

---

## 六、给嵇宇锋 J4-4 的字段清单

| 位置 | 字段 | 取值 |
|---|---|---|
| 发货弹窗 | 快递公司 | `SF` 顺丰 / `ZTO` 中通 / `YTO` 圆通（固定三家） |
| 发货弹窗 | 运单号 | 文本，必填 |
| 物流卡片 | `carrierLabel` / `trackingNo` | 顺丰 · SF123... |
| 物流卡片 | `status` / `statusLabel` | `PICKED` 已揽收 / `IN_TRANSIT` 运输中 / `OUT_FOR_DELIVERY` 派送中 / `DELIVERED` 已签收 |
| 物流卡片 | `canModifyTrackingNo` | true 时显示「修改运单号」入口（只能改一次） |
| 物流卡片 | `nextStatus` / `nextStatusLabel` | 非空时显示「更新到下一状态」按钮；空表示已签收 |
| 时间线 | `traces[]` | 按时间正序显示，签收后保留 |
| 未发货 | `shipped=false` / “待发货” | 不显示轨迹，不显示物流按钮 |
| 订单页 | 发货按钮 | 订单状态为「备货完成」时显示 |
| 订单页 | 确认收货按钮 | 开始发货后可显示（FR-D15，以王振涛状态机 v4 为准） |

---

## 七、待确认/阻塞项（已核实版）

**已核实、不再讨论：**

- **A3 发货契约已定**：`Order.ship(carrier, trackingNo)` + `OrderService.ship(...)` + `POST /api/seller/orders/{id}/ship` + `OrderShippedEvent(orderId/carrier/trackingNo)`，提交后 pull、配送独立事务（王振涛 2026-12-13）；
- 发货事务：订单 A3 转 `SHIPPING` 并发事件，配送**独立事务**创建 Shipment（SRS §7 第 385 行）；
- 确认收货：**仅 `SHIPPING` 可调用**，不要求物流已签收（状态机 v4 第 107 行）；
- 订单状态英文值：状态机 v4 注明是**实现建议值**，待陈星宇 C4-1 收编，前端不要写死；
- 会员门槛：SRS 未定量，沿用 C4-2 默认 5000/1000，调整时只改 `MemberLevel` 一处并告知陈星宇。

**仍需确认：**

| # | 问题 | 找谁 | 我的建议 |
|---|---|---|---|
| 1 | `Shipment` 的 PO / 仓储实现由我在 `infrastructure` 新增，包路径怎么定？ | 陈星宇 C4-2 | 按 C4-2 注释“各域负责人在 infrastructure 实现”，确认 `infrastructure/persistence` + `infrastructure/repository` |
| 2 | Order 9 个新字段没有运费/折扣金额 | 陈星宇 C4-2（王振涛建议） | 补 `shippingFee`、`discountAmount` 两个 nullable 字段，并同步 `totalAmount = 商品金额 + 运费 − 折扣`；L4-4 读这两个字段展示 |
| 3 | `BirthdayBenefit` 到底建不建？SRS FR-X4 写了它，但 §7 值对象清单没有 | 陈星宇 + 组长 | 要么补一个值对象，要么明确生日折扣写在 `OrderPricingService` 内、不单独建值对象 |
| 4 | `POST /api/seller/orders/{id}/ship` 的 Controller 映射放哪？ | 王振涛 + 组长 | 业务方法与事件归 W4-4；映射建议放我的 `SellerController`，避免和他 `SellerOrderController` 重复 |
| 5 | C4-2 的 `e4f40dc` 仍未合 develop、也没有开放 PR | 陈星宇 | 请他尽快开 PR/合入；合入前我只能做设计与测试草案，不能按手册边界写代码 |

---

## 八、下一步

1. 把第七节 5 个待确认项发群：@陈星宇（C4-2 PR、PO 归属、运费字段、BirthdayBenefit）、@王振涛（ship 端点映射、事件类包路径）；
2. C4-2 合并进 develop 后，按此建 `Shipment` 聚合、仓储接口、PO 与接口；
3. 先写 `Shipment` 聚合单测（四态单向、运单号改一次、轨迹追加、非法流转抛异常），再接事件消费者与 Controller。

---

## 九、Wiki 依据（2026-12-13 按正文核实）

| 文件 | 行号 | 用途 |
|---|---|---|
| [[需求规格说明书]]（v1.8，2026-12-08） | 179~184 | FR-L1~L6 配送需求 |
| 同上 | 205~209 | FR-X1~X5 个性化需求 |
| 同上 | 208 | FR-X4 提到 `BirthdayBenefit` 值对象 |
| 同上 | 382 | §7 值对象清单（**没有** BirthdayBenefit，与 FR-X4 不一致） |
| 同上 | 385 | 事务边界：发货后通知配送走事件 + 独立事务 |
| [[状态机v4（迭代4）]] | 85 / 107 | R1 确认收货转移；守卫：仅 SHIPPING、操作者为下单客户 |
| [[接口设计v4（迭代4）]] | 18 / 72~81 / 165 | confirm-receipt 候选路径；仅 SHIPPING；配送端点待 L4-2/L4-3 交付 |
| [[业务流程图v4（迭代4）]] | 头部说明 | **只覆盖支付与售后流程，没有配送流程图**，不能作为配送依据 |
