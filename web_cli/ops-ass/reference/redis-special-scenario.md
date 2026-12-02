# 特殊场景 Redis 造数

需要特殊场景的数据，可以先搜代码把涉及相关的 redis 搜出来，再修改 redis 补充特殊场景的数据。

适用：活动天数/打卡进度、限购计数、地址写限流清缓存、实验缓存、黑名单、锁、会话态等——**仅靠注册/下单接口造不出来，或造出来后要「拨」到某一业务态**。

不适用：电商三方 token（仍走 SKILL 里 Archery → `redisUtil` db=11）；非电商 Excel 上传；可用公开 API 直接写的资料（年级、实验组等优先走现有脚本）。

## 流程（强制顺序）

```text
Task Progress:
- [ ] 1. 定服务仓与场景关键词
- [ ] 2. 搜代码：key 拼装、读写点、TTL、业务含义
- [ ] 3. 从 configs 解析测试 Redis：addr / db / keyPrefix
- [ ] 4. 连库确认真实 key（含 prefix 拼接方式）
- [ ] 5. SET/改关联 key，保留合理 TTL
- [ ] 6. 用业务 API（带用户 token）验收目标态
```

### 1. 定服务仓与关键词

从需求抽出服务名（如 `go-revenue`）与领域词（如 `yiyuan`、`checkin`、`paidTime`、`activityDay`）。

优先：CodeWiki / GitNexus → 本地 clone 的服务仓 → `configs/*.yaml`。

### 2. 搜代码（先搜再改）

在服务仓内检索：

| 搜什么 | 典型 pattern |
| --- | --- |
| key 常量/拼装 | `RedisKey`、`KeyPrefix`、`GetKey`、`fmt.Sprintf`、业务前缀字符串 |
| 读写 | `Set`/`Get`/`SetEX`/`Del`、wrapper 的 `SetKey` |
| 业务语义 | 用 key 算出的字段（如 `activityDay`、`expired`） |

必须搞清：

- **逻辑 key**（代码里的名字，如 `yiyuan_checkin:paid:{userId}`）
- **物理 key**（逻辑 key + `keyPrefix` 的真实写法）
- **value 格式**（纯字符串时间、JSON、`0/1` 等）与 **TTL**
- **关联 key**（如 `paid` + `progress` + `day:{uid}:{date}` 需一并改或清）

禁止凭记忆猜 key；db0 扫不到不等于没有，先查配置里的 `db`。

### 3. 解析测试 Redis 配置

读目标环境 yaml（测试常用 `configs/test.yaml`）：

```yaml
data:
  redis:
    go-revenue:          # 服务自己的 redis 段名
      addr: 10.8.8.117:6379
      db: 22             # 可能 >15，不要只扫 0–15
      keyPrefix: revenue # 拼到逻辑 key 前面
```

注意：

- `addr` / `db` / `keyPrefix` **以该服务 configs 为准**，不要默认用电商 token 的 `db=11`。
- `keyPrefix` 拼接方式以代码为准：有的是 `prefix + key`（无冒号），有的是 `prefix + ":" + key`。go-revenue 实测多为 **`revenue` + `yiyuan_checkin:...` → `revenueyiyuan_checkin:...`**。
- redis-py 连部分实例需 `protocol=2`（避免 RESP3 `HELLO` 失败）。

### 4. 连库确认

```python
import redis
r = redis.Redis(host="10.8.8.117", port=6379, db=<配置db>,
                decode_responses=True, protocol=2, socket_timeout=10)
# 先 GET 拼好的物理 key；再 SCAN *逻辑片段* / *userId*
```

可用 `.claude/skills/api-test-suite/web_cli/ops-ass/redisUtil.py`（构造时传入正确 `db`；需要 TTL 时用 `redis.Redis(...).set(k, v, ex=ttl)`）。

### 5. 修改补场景

1. 记下改前 value / TTL。
2. 按代码语义改 value（例：把「活动第 N 天」拨到目标日 = 把支付日拨到「今天 − (N−1)」上海日历日）。
3. 同步改关联 key；清掉会干扰的日维度 mark。
4. TTL：优先继承原 TTL；没有则按代码常量（如 7 天）。

只改测试环境、指定 `userId` 的 key；禁止 `FLUSHDB`、禁止大范围 `KEYS *` 删除。

### 6. 验收

用对应用户的 C 端 token（`tokenUtil.getAppToken(userId, env="test")`）打业务读接口，确认目标字段（如 `activityDay=2`），不要只看 Redis GET。

产物写入当次 `web-run-*/artifacts/`：改前/改后 key、value、TTL、验收响应摘要。

## 已验证样例：1 元体验课 3 天打卡（go-revenue）

| 项 | 值 |
| --- | --- |
| Redis | `10.8.8.117:6379`，**db=22**，`keyPrefix=revenue`（无冒号直拼） |
| paid | `revenueyiyuan_checkin:paid:{userId}` → `YYYY-MM-DD HH:MM:SS`（上海） |
| progress | `revenueyiyuan_checkin:progress:{userId}` → JSON `{"paidTime":"...","completed":[bool,bool,bool]}` |
| day mark | `revenueyiyuan_checkin:day:{userId}:{YYYY-MM-DD}`（干扰时可删） |
| 语义 | `activityDay = 今天日期 − paid 日期 + 1`（上海）；`todayIndex>3` → `activityEnd=true`、`activityDay=0` |
| 日状态 | `completed[i]==true` → 第 i+1 天 `status=completed`；否则按日历算 `ongoing`/`upcoming`/`expired` |
| 验收 | 优先 `https://api-test.yangcong345.com/go-revenue/activity/yiyuan/checkin?schoolYear=...`（`Authorization` + 可选 `uid`）；`7to12-test` 网关偶发 502 时换 api-test |

### 拨态速查（paid / progress.paidTime 同步改；TTL 继承或 7 天）

| 目标态 | paidTime（上海日历） | completed 示例 | 验收期望 |
| --- | --- | --- | --- |
| 第 1 天 | 今天 | `[false,false,false]` | `activityDay=1`，day1=`ongoing` |
| 第 2 天 | 昨天 | 按需 | `activityDay=2`，day1=`expired`（未完成时），day2=`ongoing` |
| 第 3 天 | 前天 | 按需 | `activityDay=3`，day3=`ongoing` |
| 第 4 天 / 结束 | 今天 − 3 天 | 可保留历史 completed | `activityEnd=true`，`activityDay=0` |
| 某天「已打卡」 | 保持当前活动日 | 对应下标改 `true`（day2 → `completed[1]=true`） | 该天 `status=completed` |

注意：

- **只改 Redis `completed` 只影响展示态**，不会发洋葱币、不会写 `yiyuan_checkin_day`。
- 当天也可写 day mark 键灭小手（progress 未完成时当 completed）；干扰验收时可删 day mark。
- 埋点验收需要固定活动日/已打卡角标时：先按上表造数并 API 验收，再触发埋点（见 `web_cli/reference/ets-tracking-verify.md`）。

## 已验证样例：地址写限流清缓存（go-revenue）

创建或更新收货地址返回 HTTP 409，且 `reason` / `message` 为「操作太频繁啦，请明天再操作，如有疑问可联系客服」时，这是该用户当日写次数已经达到 3 次。期望成功的用例不要把这次 409 记成通过。先清**该用户**的限流缓存，再用同一用户重放。

代码：`AllowAddressUpsert`（`internal/data/data_address_limit.go`）逻辑 key 为 `revenue-address-limit-{userId}`。读到的次数 `>= 3` 就拒绝；未达阈值则 `Incr`，过期时间是当地当天 23:59:59。`DeleteLogisticAddressLimitCache` 只 `Del` 这一条。

| 项 | 值 |
| --- | --- |
| 清缓存接口 | `DELETE /go-revenue/shadow/limit/cache` |
| 用户 | Header `uid`。不用 body，不用 query |
| 成功 | HTTP 200，`{"ok":true}` |
| Redis | 以该服务 configs 为准。测试环境实测 `10.8.8.117:6379`，**db=22**，`keyPrefix=revenue`（无冒号直拼），`protocol=2` |
| 逻辑 key | `revenue-address-limit-{userId}` |
| 物理 key | `revenuerevenue-address-limit-{userId}` |

步骤：

1. 先 `GET` 物理 key，记下改前 value。
2. 调 `DELETE /go-revenue/shadow/limit/cache`，Header `uid` 为该用户。
3. 再 `GET`，key 应不存在。
4. 用同一用户重放创建或更新。期望 HTTP 200，响应手机号与请求明文一致。

接口不可用时，只 `DEL` 这一条物理 key。禁止 `FLUSHDB`，禁止 `KEYS *`，禁止删其他用户的 key。

列表缓存是另一条 key：逻辑 `address-entity:all-address-v2-{userId}`，物理 `revenueaddress-entity:all-address-v2-{userId}`。清限流不要顺手删它。写接口自己会删列表缓存。

用例本身要断言第 4 次返回这句 409 时，断言完成前不要清。断言之后再清，后续写用例才能继续。

清缓存失败，或 `GET` 后 key 仍在：换一个该物理 key 不存在的新用户重放。当天计数已经是 3 的用户不要当成新用户。

## 禁止

- 未搜代码就改 Redis / 编造 key。
- 用错服务的 db（尤其默认 db=0 或电商 db=11）。
- 只改 paid 不改 progress（或反之）导致状态不一致。
- 改完不调业务 API 验收。
- 在 Skill、终端、报告中输出生产密码或无关用户全量 key 转储。
