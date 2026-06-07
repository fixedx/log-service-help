---
title: "统一日志服务 · AI 接入指南"
layout: default
---

# AI 接入指南 — 把日志写入本日志系统

> 本文档面向 **AI / 编码助手**。如果你正在为某个项目编写代码、需要把该项目的日志接入统一日志系统,请按本文操作。
> 底层是 [OpenObserve](https://github.com/openobserve/openobserve),通过 HTTP 接收日志,任何语言只要能发 HTTP 请求即可接入。
>
> ⚠️ **这是一个多系统、多应用共用的统一日志平台。** 所有团队/系统/应用的日志都汇聚在这里看。
> 因此**每条日志都必须带应用身份标识**(见 §2),否则日志混在一起无法区分、无法过滤。这是接入的**硬性要求**。

---

## 0. 给 AI 的快速决策规则(先读这段)

1. **必须带身份字段**:每条日志都要包含 `system`、`service`、`env` 三个标识字段(外加 `level`、`message`)。这是多应用平台的硬性约定,见 §2。
2. **stream 按应用划分,命名 `{system}_{service}`**:如 `mall_order_api`。**只能用小写字母、数字、下划线**(连字符会被系统自动转成下划线,别依赖)。见 §2.2。
3. **优先用 HTTP `_json` 端点**(见 §4.1):一次 POST 一个 JSON 数组,最简单通用,适合 99% 场景。
4. **不要每条日志发一次请求**——应用侧**攒批**(如 100 条或每 5 秒)再发,见 §6。
5. **时间交给系统**:不传 `_timestamp` 则按接收时间自动生成(微秒)。需要自定义见 §3。
6. 接入后**自检**:用 §7 的查询 API 确认日志真进去了,再告诉用户"已接入"。

---

## 1. 连接信息

| 项 | 值 |
|----|-----|
| Base URL | `https://log.qihangco.com`(统一日志平台地址,HTTPS) |
| 认证方式 | HTTP Basic Auth |
| 账号 / 密码 | 见部署目录下的 `.env`(默认 `root@example.com` / `Complexpass#123`) |
| Organization | `default`(URL 路径第一段;本平台统一用 `default`) |

> **认证**:每个请求带 `Authorization: Basic base64(email:password)`。curl 用 `-u email:password`。

---

## 2. ⭐ 多系统多应用:身份标识规范(核心,必读)

平台用**两层机制**区分来自不同系统/应用的日志,**两层都要遵守**:

- **第一层 Stream(物理表)**:按应用拆表,决定日志存在哪。
- **第二层 身份字段(逻辑过滤)**:每条日志带标识,决定能按什么维度筛。

### 2.1 身份字段(每条日志必带)

```json
{
  "system":  "mall",          // 【必填】业务系统/域:mall / crm / infra ...
  "service": "order-api",     // 【必填】应用/服务名(最关键的标识)
  "env":     "production",    // 【必填】环境:production / staging / dev
  "host":    "node-3",        // 【强烈建议】实例/主机/容器/pod 名
  "version": "1.4.2",         // 【可选】应用版本,排查发版问题用

  "level":   "error",         // 【必填】debug/info/warn/error/fatal
  "message": "db timeout",    // 【必填】人类可读正文
  "trace_id":"abc123",        // 【可选】跨服务链路关联,有就带
  "order_id":"A1001"          // ...其余业务字段自由添加
}
```

有了这些字段,在 UI / SQL 里就能任意组合过滤,例如:
`WHERE system='mall' AND service='order-api' AND env='production' AND level='error'`

### 2.2 Stream 命名规范(按应用划分)

**规则**:`{system}_{service}`,例如 `mall_order_api`、`crm_lead_service`、`infra_gateway`。

| 约束 | 说明 |
|------|------|
| 字符集 | **仅小写字母、数字、下划线 `[a-z0-9_]`** |
| 连字符 | **禁用**。系统会把 `-` 自动转成 `_`(`mall-order-api` → 实际存成 `mall_order_api`),且 SQL 查询表名带连字符会直接报错 |
| 前缀 | 用 `system` 作前缀,这样 UI 里同系统的 stream 会排在一起,一眼归组 |
| 自动创建 | stream 首次写入自动创建,无需预建 |

> 注意:stream 名用下划线版的 service(如 `order_api`),但**日志里的 `service` 字段保留真实名**(如 `order-api`)。stream 名只是存储分区,字段才是查询用的真实标识。

### 2.3 怎么"在一个地方看所有应用"

- **看单个应用**:在 UI 选对应 stream(如 `mall_order_api`),或 `SELECT * FROM mall_order_api WHERE ...`。
- **跨应用统一视图**:用 **Dashboard** 把多个 stream 的图表放一个面板;或建告警时跨 stream 配置。
- **按系统聚合**:stream 名带 `system_` 前缀,UI 列表里同系统自然成组。

> SQL 查询是**单 stream(表)** 维度的(表名 = stream 名),跨应用对比靠 Dashboard 聚合,不是一条 SQL JOIN 多表。

---

## 3. 关键概念补充

- **`_timestamp`**:每条日志的时间字段,**单位微秒(microseconds since epoch)**。不传则系统自动按接收时刻填充。查询时间范围也用微秒。
- **schema-on-write**:发什么字段就建什么列,新增字段无需迁移。但请保持字段名稳定(别一会儿 `userId` 一会儿 `user_id`)。

---

## 4. 摄入端点(三选一)

所有端点都是 `POST`,`Content-Type: application/json`,带 Basic Auth。

### 4.1 `_json` —— 推荐,默认用这个

```
POST /api/{org}/{stream}/_json
```
请求体是 **JSON 数组**,每个对象一条日志(**记得带身份字段**):

```bash
curl -u root@example.com:Complexpass#123 \
  -H "Content-Type: application/json" \
  -d '[
        {"system":"mall","service":"order-api","env":"production","host":"node-3","level":"info","message":"order created","order_id":"A1001"},
        {"system":"mall","service":"order-api","env":"production","host":"node-3","level":"error","message":"db timeout","err":"deadline exceeded"}
      ]' \
  https://log.qihangco.com/api/default/mall_order_api/_json
```
成功返回:`{"code":200,"status":[{"name":"mall_order_api","successful":2,"failed":0}]}`

### 4.2 `_multi` —— NDJSON(每行一条,适合流式/逐行)

```
POST /api/{org}/{stream}/_multi
```
请求体是换行分隔的 JSON(每行一个对象,无数组括号):

```bash
printf '{"system":"mall","service":"order-api","env":"production","level":"warn","message":"l1"}\n{"system":"mall","service":"order-api","env":"production","level":"error","message":"l2"}\n' | \
curl -u root@example.com:Complexpass#123 -H "Content-Type: application/json" --data-binary @- \
  https://log.qihangco.com/api/default/mall_order_api/_multi
```

### 4.3 `_bulk` —— Elasticsearch 兼容(已有 ES 客户端时无缝迁移)

```
POST /api/{org}/_bulk
```
stream 名在 action 行的 `_index` 里指定:

```bash
printf '{"index":{"_index":"mall_order_api"}}\n{"system":"mall","service":"order-api","env":"production","level":"info","message":"hello"}\n' | \
curl -u root@example.com:Complexpass#123 -H "Content-Type: application/json" --data-binary @- \
  https://log.qihangco.com/api/default/_bulk
```

> **如何选**:新接入 → `_json`;有逐行日志流 → `_multi`;原本就在用 Elasticsearch SDK → `_bulk`。

### 4.4 OpenTelemetry(OTLP)

项目已用 OTel SDK/Collector 时,可走 OTLP 把 logs/metrics/traces 发过来:
- HTTP:`POST https://log.qihangco.com/api/{org}/v1/logs`
- gRPC:`log.qihangco.com:5081`(若网关未暴露 5081,优先用上面的 HTTP 端点)
认证同样 Basic Auth(在 exporter headers 配 `Authorization`)。把 `system`/`service`/`env` 作为 resource attributes 带上。

---

## 5. 字段速查

| 字段 | 类型 | 必填 | 说明 |
|------|------|:---:|------|
| `system` | string | ✅ | 业务系统/域 |
| `service` | string | ✅ | 应用/服务名 |
| `env` | string | ✅ | production/staging/dev |
| `level` | string | ✅ | debug/info/warn/error/fatal |
| `message` | string | ✅ | 日志正文 |
| `host` | string | 建议 | 实例/主机/pod |
| `version` | string | ⬜ | 应用版本 |
| `_timestamp` | int | ⬜ | 微秒时间戳,省略自动生成 |
| `trace_id` | string | ⬜ | 链路关联 |
| 业务字段 | any | ⬜ | `status_code`/`duration_ms`/`user_id` 等,结构化放成独立字段 |

约定:可检索信息放独立字段(如 `status_code: 500`),别全塞进 `message`。

---

## 6. 批量与刷盘(性能与可靠性)

- **攒批发送**:应用内缓冲,达到 N 条(如 100)或间隔 T 秒(如 5s)发一次 `_json`,避免一条一请求。
- **失败重试**:网络/5xx 带退避重试;缓冲设上限,满了丢最旧的防 OOM。
- **服务端刷盘**:收到后约每 ~10 秒从内存刷盘。刚写完立即强杀容器可能丢最后几秒;`docker compose stop` 优雅关闭会刷盘。
- 日志是观测用途,**不是事务存储**,别用它做强一致数据落地。

---

## 7. 自检 / 查询(接入后必做)

```
POST /api/{org}/_search?type=logs
```
**时间范围单位是微秒**,表名 = stream 名:

```bash
NOW_US=$(($(date +%s) * 1000000)); START_US=$((NOW_US - 3600 * 1000000))
curl -s -u root@example.com:Complexpass#123 -H "Content-Type: application/json" \
  -d "{\"query\":{\"sql\":\"SELECT * FROM mall_order_api WHERE level='error' ORDER BY _timestamp DESC\",\"start_time\":$START_US,\"end_time\":$NOW_US,\"size\":20}}" \
  https://log.qihangco.com/api/default/_search?type=logs
```
- `sql`:标准 SQL,可用 `WHERE`、`match_all('keyword')`(全文检索)、`GROUP BY` 等。
- 返回 `hits` 即命中日志,`total` 是命中数。
- 列出所有 stream:`GET /api/default/streams?type=logs`

---

## 8. 各语言最小示例(均含身份字段)

### Python
```python
import requests, time
LOG_BASE = "https://log.qihangco.com/api/default"
AUTH = ("root@example.com", "Complexpass#123")
IDENTITY = {"system": "mall", "service": "order-api", "env": "production", "host": "node-3"}

def log(stream, level, message, **fields):
    rec = {**IDENTITY, "level": level, "message": message,
           "_timestamp": int(time.time() * 1_000_000), **fields}
    requests.post(f"{LOG_BASE}/{stream}/_json", auth=AUTH, json=[rec], timeout=5)

log("mall_order_api", "error", "db timeout", order_id="A1001")
```

### Node.js (fetch)
```js
const IDENTITY = { system: "mall", service: "order-api", env: "production", host: "node-3" };
const AUTH = "Basic " + Buffer.from("root@example.com:Complexpass#123").toString("base64");

async function log(stream, level, message, fields = {}) {
  await fetch(`https://log.qihangco.com/api/default/${stream}/_json`, {
    method: "POST",
    headers: { "Content-Type": "application/json", Authorization: AUTH },
    body: JSON.stringify([{ ...IDENTITY, level, message, ...fields }]),
  });
}
log("mall_order_api", "error", "db timeout", { order_id: "A1001" });
```

### Go
```go
body := bytes.NewBufferString(`[{"system":"mall","service":"order-api","env":"production","host":"node-3","level":"error","message":"db timeout","order_id":"A1001"}]`)
req, _ := http.NewRequest("POST", "https://log.qihangco.com/api/default/mall_order_api/_json", body)
req.SetBasicAuth("root@example.com", "Complexpass#123")
req.Header.Set("Content-Type", "application/json")
http.DefaultClient.Do(req)
```

---

## 9. 常见错误与排查

| 现象 | 原因 | 处理 |
|------|------|------|
| `invalid time range` | 查询时间给 0 或单位错(秒/毫秒) | 用**微秒**且 > 0 |
| `Search stream not found: X` | stream 没数据或名字拼错 | 先写入一条;核对 stream 名(下划线版) |
| SQL `ParserError ... found: -` | SQL 表名带了连字符 | stream/表名只能用下划线 |
| 两个应用日志串到一起 | 写到了同名 stream,或连字符被转成下划线撞名 | 用 `{system}_{service}` 唯一命名 |
| 401 认证失败 | 账号密码/Basic 头错 | 核对 `.env`,`-u email:password` |
| 写了查不到 | 时间窗太窄或未过刷盘周期 | 放宽时间范围;等几秒重查 |

---

## 10. 一句话总结(给 AI)

> 多应用统一平台:每条日志**必带** `system`/`service`/`env`/`level`/`message`,按应用写入 stream `{system}_{service}`(只用小写+下划线),走 `POST /api/default/{stream}/_json` + Basic Auth,攒批发送,接入后用 `_search` 自检。
