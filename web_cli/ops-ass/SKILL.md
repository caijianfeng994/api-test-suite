---
name: ops-ass
description: Use when Web UI automation needs 三方订单管理、通用三方（电商 Tab 用 Redis 同步；非电商 Tab 用三方数据管理上传）、第三方订单激活、抖店、京东、拼多多、快手、天猫、小红书、有赞、微店、视频号小店订单数据准备，或需要用户注册、schoolYear 更新、历史大会员补发、AB实验写组、用户服务期指定、研究员身份分配、合格订单创建、订单发货、课程商品创建、商品类目查询，或特殊场景 Redis 造数（活动天数/打卡进度/已打卡/activityEnd/限购缓存等：先搜代码定位 key 再改测试 Redis；埋点验收前拨活动态）；造数工具不可用时改走 shadow-path 后台取数。
---

# Web UI 测试前置造数与运营数据助手

当测试用例涉及 `三方订单管理 / 通用三方`、第三方订单激活、订单绑定、订单查询或平台订单数据时，必须先按本 Skill 造数，再执行 Web UI 自动化。

**造数分流（强制，先判定再动手）**：

| 用例落点 | 造数方式 | 禁止 |
| --- | --- | --- |
| 电商平台 Tab（天猫、京东、抖店、拼多多、快手、小红书、有赞、微店、视频号小店） | 线上 Redis token → 测试 Redis → 线上父订单 → `thirdparty_order.py` | 不要用三方数据管理 Excel 冒充电商订单 |
| **非电商平台 Tab**（渠道订单、通用三方双 Tab 中的非电商） | **仅**在测试环境 `三方订单管理 / 三方数据管理` **上传文件** | **禁止** Archery Redis、`thirdparty_order.py`、线上电商父订单同步 |

当 Web UI 自动化前置条件需要通用运营造数（例如注册用户、更新年级、写实验组、指定服务期、研究员身份、创建合格订单、创建课程商品、查询商品类目）时，也使用本 Skill。本 Skill 已接入 `api/ops-assistant` 的业务能力，优先读取当前目录下已复制的 `reference/` 文档和 `scripts/` 脚本。

**REQUIRED SUB-SKILL:** Use `playwright-cli` 打开后台、Archery（仅电商）和测试页面。  
**REQUIRED SUB-SKILL:** Use `shadow-path` 解析菜单路径：
- 电商查询页：`三方订单管理 / 通用三方 / /onion-backstage/revenue/channelManager/commonOrder`
- 非电商造数页：`三方订单管理 / 三方数据管理 / /onion-backstage/revenue/channelManager/outerDataManager`

## 总流程

1. 先识别测试目标所需的前置数据类型：三方订单（**电商还是非电商**）、用户资料、身份/实验、服务期/订单、课程商品或商品类目。
2. 如果是**电商**三方订单：按「平台配置」找线上 Redis key 和订单同步函数。
3. 如果是**非电商**三方订单：跳过「平台配置 / 同步平台 token / 同步订单到测试环境」，直接执行「非电商平台：三方数据管理上传造数」。
4. 如果后续接口需要 `userId` 而用户只给了手机号或用户名：先按「解析 userId」调用 `userUtil.py`，再继续造数。
5. 如果是通用运营造数场景，按「通用运营造数路由」读取对应 `reference/` 文档，并优先使用 `scripts/` 下已有脚本。
6. 如果需要**特殊场景数据**（接口造不出或要拨到某业务态）：读取 `reference/redis-special-scenario.md`——**先搜代码把涉及相关的 redis 搜出来，再修改 redis 补充特殊场景的数据**；禁止未搜代码猜 key / 猜 db。
7. **造数仍不可用 → Shadow 取数（强制）**：`userUtil` / 脚本 / 接口 / Redis 均无法产出或验收所需夹具时，**REQUIRED SUB-SKILL:** Use `shadow-path`。按菜单打开 Shadow / onion-backstage 查询用户、订单、退款、发货、服务期、商品、洋葱币等；页面不够则用 Shadow 登录态抓后台接口。禁止因「造数工具没有能力」直接跳过断言。
8. 执行造数/取数后必须记录关键产物。电商：`platform`、`orderId`、`ycSkuId`。非电商：`channel`、上传任务 ID、支付订单号、Excel 文件名。通用运营：`userId`（经 `userUtil` 解析）。Redis 特殊场景：物理 key、改前/改后 value、TTL、验收接口字段。Shadow 取数：菜单路径、查询关键字、截图或接口响应摘要。
9. 在测试环境对应 Tab / 业务 API / Shadow 页验证前置数据可用。
10. 数据准备成功后，再执行具体 Web UI 自动化测试。

## 订单固定夹具（强制）

后续只要任务涉及**创建订单**或**需要发货的订单**，无论从合格订单、三方电商同步还是非电商 Excel 导入进入，都必须使用以下夹具：

```text
comboGoodId / ycSkuId = "58932622-05ef-4f51-997c-75a86e95b5df"
amount = 598
```

- 不得继续使用旧默认组合商品 ID，也不得临时挑选其他组合商品。
- 创建合格订单时，金额由该组合商品的有效售价决定；不要向订单接口擅自增加契约中不存在的金额字段。创建后必须校验实付/订单金额为 `598`。
- 电商同步时，将该 ID 作为 `thirdparty_order.py` 的 `ycSkuId`。
- 非电商导入时，Excel 的组合商品 ID 使用该 ID，金额填写 `598`。
- 需要发货时，创建订单后继续读取 `reference/order-fulfillment.md`，完成“查询真实出库单 → 回填仓库订单信息 → 调用发货回调”。

## 解析 userId（强制）

造数脚本和 H5 `getAppToken` 需要 `userId` 时，必须使用当前目录 `userUtil.py`，禁止在已有手机号/用户名时向用户追问。

| 入参 | 方法 | 何时用 |
| --- | --- | --- |
| 手机号，只查 | `phoneUserInfo(phone)` → `userId` | 已有账号、兑换、绑定手机 |
| 用户名，只查 | `nameUserInfo(name)` → `userId` | 已有用户名账号 |
| 手机号，查不到则建 | `userCheckPhone(phone)` | 允许新建测试手机号 |
| 用户名，查不到则建 | `userCheckName(name)` | 允许新建测试用户名 |
| 随机用户名 | `redmName()` / `redmNameCeShi()` 再 `creatUserName` | 批量新号 |

```python
from pathlib import Path
import importlib.util

module_path = Path(".claude/skills/api-test-suite/web_cli/ops-ass/userUtil.py").resolve()
spec = importlib.util.spec_from_file_location("userUtil", module_path)
user_util = importlib.util.module_from_spec(spec)
assert spec and spec.loader
spec.loader.exec_module(user_util)
```

接口走测试环境 usercore（`userUtil.py` 内网地址）。解析失败则停止对应造数步骤，不要编造 `userId`。

## 通用运营造数接入

本节复用 `api/ops-assistant` 的业务能力，但路径统一指向 `web_cli/ops-ass` 当前目录，避免 Web UI 自动化流程跨目录查找资料。

### 执行原则

1. 先识别任务类型，再只读取一个最相关的参考文档。
2. 已有 helper script 的任务优先使用脚本直接执行。
3. 用户明确只要命令、`curl`、JSON payload 时，只返回文本，不直接执行。
4. 必要输入已经齐全时，默认直接执行，不做二次确认。
5. 请求体字段名必须保持与接口约定一致，不擅自改名。
6. 执行失败时，明确说明失败步骤、关键错误和可复用的重试命令。
8. 缺少 `userId` 但已有手机号或用户名时，先调用 `userUtil.py`，解析成功即视为输入齐全，不要二次确认。

### 通用运营造数路由

| 任务类型 | 触发关键词 | 必读参考文档 | 优先脚本 |
| --- | --- | --- | --- |
| 解析 userId | 手机号查用户、用户名查用户、`userId` | `userUtil.py` | `phoneUserInfo`、`nameUserInfo`、`userCheckPhone`、`userCheckName` |
| 账户与资料 | 用户注册、批量注册、学生账号、`schoolYear`、年级 | `reference/account-and-profile.md` | `scripts/batch-register-users.sh`、`scripts/update-user-school-year.sh` |
| 身份与实验 | 历史大会员、bigvip、AB 实验、`abCode`、研究员、高级研究员、首席研究员 | `reference/identity-and-experiment.md` | `scripts/add-history-bigvip.sh`、`scripts/write-user-abgroup.sh`、`scripts/assign-researcher-identity.sh` |
| 服务期与订单 | 用户服务期、业务方、服务团队、合格订单、组合商品、商品分组、二级类目、三级类目 | `reference/allocation-and-orders.md` | `scripts/assign-user-service-period.sh`、`scripts/create-qualified-order.sh` |
| 订单发货 | 发货、出库、出库单号、仓库回调、物流、快递、`outorder/callback` | `reference/order-fulfillment.md` | 暂无固定脚本时按参考文档组装并调用接口 |
| 课程商品 | 创建课程商品、课程类组合商品、商品上架、商品审核 | `reference/course-product.md`、`reference/course-product-api.md` | 暂无固定脚本时按参考文档直接调用接口 |
| 商品类目 | 商品类目、`skuGoodKind`、`skuGoodKind/list` | `reference/sku-good-kind.md` | `scripts/list-sku-good-kind.sh` |
| 特殊场景 Redis | 改 Redis、打卡天数、`activityDay`、已打卡、`activityEnd`、活动进度、限购缓存、地址写限流、`操作太频繁`、`shadow/limit/cache`、清限流缓存、特殊业务态补数；**埋点验收前造活动态** | `reference/redis-special-scenario.md`（拨态速查、地址写限流清缓存）；埋点联动见 `../reference/ets-tracking-verify.md` | 搜代码定位后用 `redisUtil.py` / redis-py（`protocol=2`）写测试库；地址限流优先 `DELETE /go-revenue/shadow/limit/cache` |

### 快速判断

- 用户给了手机号或用户名但没有 `userId`，先走 `userUtil` 解析，再进入对应造数。
- 用户只给了 `userId`（或已解析出的 `userId`）和 `schoolYear`，直接走“更新年级”。
- 用户只给了 `userId` 和 `teamId` 或业务方，直接走“指定服务期”。
- 用户给了 `userId` 和 `identity`，直接走“研究员身份分配”。
- 用户给了 `comboGoodId`、`groupList`、`goodKindIdLevel2List`、`goodKindIdLevel3List` 之一，直接走“创建合格订单”。
- 用户要求发货、出库或物流回调，先用固定组合商品和金额创建订单，再走“订单发货”。
- 用户描述的是课程商品属性、金额、SKU、上架、审核，直接走“课程商品”。
- 用户描述 `skuGoodKind` 或商品类目列表，直接走“商品类目”，并确保 `limit` 必传。
- 用户要「第 N 天打卡 / 已打卡 / 活动结束 / 活动进度 / 改某用户 Redis 业务态」等特殊场景：走「特殊场景 Redis」，先搜代码再改库，不要先扫默认 db=0。
- 地址创建或更新返回「操作太频繁啦，请明天再操作，如有疑问可联系客服」：走「特殊场景 Redis」里的地址写限流清缓存。先 `DELETE /go-revenue/shadow/limit/cache`（Header `uid`），确认该用户物理 key 已消失，再用同一用户重放。清不掉再换计数为空的新用户。
- 用户要「埋点 / ETS / 飞书埋点表验收」且依赖活动日或已打卡态：先 Redis 拨态并 API 验收，再读 `web_cli/reference/ets-tracking-verify.md` 做字段级 ETS 验收。
- 造数脚本/接口/Redis 搞不定（缺能力、环境失败、只能读不能写）：走 `shadow-path` 后台取数兜底，不要停在「无法造数」。

### 输出要求

- 默认回报关键入参、解析结果、核心接口结果。
- 对于带默认值的任务，要说明哪些值是默认补齐的。
- 对于多步任务，要说明每一步的关键产物，例如 `familyId`、组合商品 id、普通商品 id、审核单 id。
- 所有产物必须写入后续 Web UI 自动化可消费的测试数据记录中。

## 平台配置

下表**仅适用于电商平台**。非电商平台不在此表，不要为非电商去查 Redis key 或调用同步函数。

| 平台 | 线上 Redis key | 订单同步函数 | 额外参数 |
| --- | --- | --- | --- |
| 天猫 | `tmall_shop_session` | `tmall_order(orderId, ycSkuId)` | 无 |
| 京东 | `growth-order-thirdparty:jd-token` | `jd_order(orderId, ycSkuId)` | 无 |
| 快手 | `growth-order-thirdparty:ks:token` | `ks_order(orderId, ycSkuId, authorName)` | `authorName` 可使用任意测试达人名 |
| 拼多多 | `growth-order-thirdparty:pdd:token:554520209` | `pdd_order(orderId, subOrderId, ycSkuId, accountName)` | 需要同时获取 `subOrderId`、`accountName` |
| 抖店 | `growth-order-thirdparty-tiktok-token:144247392` | `doudian_order(orderId, ycSkuId)` | 无 |
| 小红书 | `growth-order-thirdparty:xhs-token:637391e2f3e1aa0001e67954` | `xhs_order(orderId, ycSkuId, authorName)` | `authorName` 可使用任意测试达人名 |
| 有赞 | `growth-order-thirdparty:youzan-token:152300632` | 暂无封装函数 | 只同步 token；订单同步前先补充脚本 |
| 微店 | `growth-order-thirdParty:weiDian:token:1836207821` | `weidian_order(orderId, ycSkuId)` | 无 |
| 微信视频号小店 | `growth-order-thirdparty-video-token{WECHAT_SHIPINHAO_SHOP_ID}` | `shiPinHao_order(orderId, ycSkuId)`（`shopId` 或环境变量 `WECHAT_SHIPINHAO_SHOP_ID`） | token 线上 1 天刷新一次，执行前必须重新同步；勿把微信 AppID 写入仓库 |

固定测试商品组合 ID 与金额：

```text
ycSkuId = "58932622-05ef-4f51-997c-75a86e95b5df"
amount = 598
```

## 同步平台 token

本节**仅电商平台**使用。非电商平台跳过本节。

1. 用 `playwright-cli` 打开线上 Archery：`https://archery-prod.yc345.tv/login/`。账号：jianfeng  密码:Yangcong345
2. 使用已有登录态或用户授权的账号登录；不要在 Skill、终端输出或报告中明文写入密码。
3. 进入 `SQL查询 / 在线查询`。
4. 选择实例 `[Redis] growth-order-thirdparty`，数据库选择 `0`。
5. 执行 Redis 字符串查询：`get <线上 Redis key>`。
6. 从页面结果中提取 token value。
7. 调用 `.claude/skills/api-test-suite/web_cli/ops-ass/redisUtil.py` 写入测试环境 Redis：

```python
from pathlib import Path
import importlib.util

module_path = Path(".claude/skills/api-test-suite/web_cli/ops-ass/redisUtil.py").resolve()
spec = importlib.util.spec_from_file_location("redisUtil", module_path)
module = importlib.util.module_from_spec(spec)
assert spec and spec.loader
spec.loader.exec_module(module)

redis_client = module.redisUtil(host="10.8.8.117", db=11)
redis_client.setKey("<线上 Redis key>", "<线上 token value>")
assert redis_client.getKey("<线上 Redis key>") == "<线上 token value>"
```

测试环境 Redis 信息：

```text
name: growth-order-thirdparty
host: 10.8.8.117:6379
db: 11
```

## 同步订单到测试环境

本节**仅电商平台**使用。非电商平台跳过本节，改走「非电商平台：三方数据管理上传造数」。

1. 用 `playwright-cli` 登录线上 Shadow：`https://shadow.yangcong345.com/onion-backstage/revenue/channelManager/commonOrder`。
2. 必须先使用 `shadow-path` 确认菜单路径为 `三方订单管理 / 通用三方 / /onion-backstage/revenue/channelManager/commonOrder`。
3. 在通用三方列表中按平台筛选，选择可用于测试的父订单。
4. 获取父订单 ID。拼多多还需要获取 `subOrderId` 与 `accountName`；快手、小红书需要准备 `authorName`。
5. 调用 `.claude/skills/api-test-suite/web_cli/ops-ass/thirdparty_order.py` 中对应函数同步到测试环境。

示例：

```python
from pathlib import Path
import importlib.util

module_path = Path(".claude/skills/api-test-suite/web_cli/ops-ass/thirdparty_order.py").resolve()
spec = importlib.util.spec_from_file_location("thirdparty_order", module_path)
module = importlib.util.module_from_spec(spec)
assert spec and spec.loader
spec.loader.exec_module(module)

yc_sku_id = "58932622-05ef-4f51-997c-75a86e95b5df"
result = module.jd_order(orderId="<线上父订单ID>", ycSkuId=yc_sku_id)
print(result)
```

## 非电商平台：三方数据管理上传造数

适用于：通用三方「非电商平台」Tab、双 Tab 隔离、渠道字段、运营上传商品名称、退款状态、物流单号、created_at 与导出等用例。

### 入口

| 项 | 值 |
| --- | --- |
| 一级 / 二级 | `渠道投放` / `三方订单管理` |
| 造数页 | `三方数据管理` |
| 路径 | `/onion-backstage/revenue/channelManager/outerDataManager` |
| 测试环境 URL | `https://shadow-test.yangcong345.com/onion-backstage/revenue/channelManager/outerDataManager` |
| 校验页 | `通用三方` → Tab「非电商平台」 |
| 校验路径 | `/onion-backstage/revenue/channelManager/commonOrder` |

### 步骤

1. 用 `playwright-cli` + Shadow storage state 打开测试环境三方数据管理页（不要打开线上电商列表去捞父订单）。
2. 用 `snapshot` 确认面包屑为「三方数据管理」，页面有上传入口。
3. 点击上传 / 导入。平台选择 **「非电商平台的三方订单」**（或页面等价文案）。必须出现**渠道**下拉且为必选；渠道只选已生效渠道（如测试常用：小宝爸爸、万物心选等，以当下拉为准）。
4. 如无现成合法文件：在弹窗下载「非电商三方订单导入模板.xlsx」。模板必须含 Sheet「支付成功订单表」；退款场景再填「退款订单表」。按用例填写订单号、渠道、运营上传商品名称、组合商品 ID、金额、物流单号等；订单号使用本次唯一前缀，避免撞历史数据。
5. 上传 `.xlsx`（单文件，且不超过页面限制）。提交后记录任务 ID / 文件名。
6. 在上传任务列表等到结果为**成功**（不要在「处理中」时去通用三方断言）。失败则下载校验结果，按报错改文件后重传，不得改走电商同步。
7. 打开通用三方页，**显式点击「非电商平台」Tab**（页面默认是「电商平台」，不得沿用默认 Tab）。用支付订单号或商品名称查询刚导入的数据。
8. 造数通过标准：非电商 Tab 能查到目标订单；电商 Tab 用同一条件**查不到**该订单。

### 禁止

- 禁止为非电商去 Archery 查 `growth-order-thirdparty:*` token。
- 禁止调用 `jd_order` / `tmall_order` / `doudian_order` 等电商同步函数。
- 禁止用电商 Tab 列表里的天猫/京东订单充当非电商夹具。
- 禁止未选渠道、未等上传成功就开始跑通用三方非电商用例。

固定组合商品 ID 与金额（Excel 必须填写）：

```text
ycSkuId = "58932622-05ef-4f51-997c-75a86e95b5df"
amount = 598
```

## 执行 Web UI 自动化前的检查

**电商平台**开始前必须确认：

- 已根据平台同步 token 到测试环境 Redis `db=11`。
- 已调用订单同步脚本，接口返回成功。
- 已记录本次测试使用的 `platform`、`orderId`、固定 `ycSkuId`、金额 `598` 和额外参数。
- 测试页电商 Tab 能查询到同步后的订单。

**非电商平台**开始前必须确认：

- 已在 `outerDataManager` 上传成功，任务状态不是处理中/失败。
- 已记录 `channel`、上传任务 ID、支付订单号、Excel 文件名、固定 `ycSkuId` 和金额 `598`。
- 已在通用三方「非电商平台」Tab 查到该订单。

如果使用了通用运营造数，已记录对应关键产物，例如 `userId`、`familyId`、组合商品 id、普通商品 id、审核单 id。

如果使用了特殊场景 Redis 造数，已按 `reference/redis-special-scenario.md` 完成：代码检索证据、正确 `addr/db/keyPrefix`、改前/改后值，且业务 API 验收通过。

如果造数工具不可用而改走 Shadow 取数，已按 `shadow-path`「造数不可用时的取数兜底」完成：菜单路径、查询关键字、截图或接口摘要已落盘，报告中标注数据来源。

如果需求涉及发货，还必须记录 `orderCode`、仓库 `orderid`、实际 SKU、SN（平板必填）、快递公司和快递单号，并确认发货回调成功。

以上检查通过后，才能继续执行 Web UI 自动化用例。若任一步失败，先修复造数问题，不要直接运行 UI 用例。

