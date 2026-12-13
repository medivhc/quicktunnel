# quicktunnel 总体设计（W-01）

> 状态：W-01 设计评审稿 · 2026-12-13
> 对应 issue：<https://github.com/medivhc/quicktunnel/issues/1>
> 输入：`README.md`、`docs/coordinator/00-overview.md`、`AGENTS.md`
> 范围：总体架构、模块划分与 Go 接口草案、传输/多路复用/路由/证书路径裁决、
> SQLite 存储 schema、测试策略与三平台 CI 矩阵；复核总览 D1–D3。
>
> **本工作项只产出设计，不写实现代码。** 本文作为 W-02 骨架与 W-10～W-15 的接口依据；
> 实现若偏离本文，必须在同一个 PR 内说明理由并更新本文。

---

## 0. 结论摘要

1. **单二进制、两个角色。** `quicktunnel server` 跑在公网 VPS，`quicktunnel client`
   跑在 nexus 节点/内网设备；同一份源码、同一套 wire 协议，`CGO_ENABLED=0` 可交叉编译。
2. **公网入口 = VPS 上的 TLS 终止 + Host 路由。** 用户访问
   `https://<slug>.<base_domain>`，服务端按 SNI 选证书、按 `Host` 找隧道，再把 HTTP
   请求转发给客户端背后的本地服务。MVP 不做 TLS 透传，服务端可见明文（见 §3.6）。
3. **传输层 QUIC 优先（D1）。** 客户端到服务端用一条 QUIC 连接承载控制流和所有数据流，
   ALPN `quicktunnel/1`，UDP/443；每个公网请求一条 QUIC 双向流，天然多路复用、无 TCP
   队头阻塞、支持连接迁移。HTTP/2 双向流作为 UDP 被封时的备传输，接口预留，W-10 落地。
4. **多路复用不引入 yamux/smux。** 直接使用 QUIC 原生 stream；数据流内部用
   `HEAD/DATA/END/RESET` 帧承载 HTTP 语义和 trailer，32 KiB DATA 分片，显式半关闭。
5. **路由以数据库归属为准，客户端不能抢域名。** 管理端创建 `client + slug + hostname`
   绑定；客户端 Hello 只声明 slug，服务端校验归属后下发 hostname。未知 Host 一律 404，
   不做“先到先得”的动态子域。
6. **证书走 certwarden（D2）。** quicktunnel 服务端作为 certwarden 的一个 agent，
   拉取 wildcard/自定义域名 bundle，校验、解密、原子安装、热切换；不持有 CA 账号密钥。
   certwarden 不可用时继续用磁盘上的最后一份有效证书；本地 ACME 仅作显式应急开关。
7. **认证用不透明 bearer token。** `qtc_` + 32B 随机数，数据库只存 SHA-256 和前缀；
   支持多 token、轮换、吊销、按 client 踢会话；不引入 JWT 库。
8. **SQLite 只存元数据。** `modernc.org/sqlite`（纯 Go）+ WAL + 单写者；路由表和会话表
   在内存，请求热路径不查库；用量事件异步批量落盘，队列满可丢并计数。
9. **发现接口先定，静态配置先上。** `Discovery` 接口隔离 nexus 服务发现；MVP 用
   `static` 适配器，W-12 再接 `nexus` 适配器，不允许未经授权自动发布。
10. **D1/D2 通过（附条件）；D3 总览缺失，本文建议新增：单 VPS、单进程、SQLite
    单写者、客户端仅出站、不做多节点/多地域 HA。** 需协调者确认（§2、§11）。
11. **三平台同级：** Linux/amd64 做完整单测+竞态+集成+e2e；Windows/amd64 做
    build/vet/test + 本机回环冒烟；Android/arm64 做 `GOOS=android` 交叉编译 +
    Termux/linux-arm64 冒烟。CI 矩阵见 §9。
12. **MVP 边界：** HTTP/HTTPS 反代（含 SSE、WebSocket over HTTP/1.1、gRPC trailer
    能力预留）；不做任意 TCP/UDP 转发、P2P、公网 HTTP/3、多租户计费、Web 控制台、
    WAF/DDoS 清洗、自动升级。

---

## 1. 目标、非目标与边界

### 1.1 目标

- **一键公网 HTTPS：** 内网/nexus 节点上的 HTTP 服务，配置一个 slug 后即可通过
  `https://<slug>.<base_domain>` 访问，证书自动签发/续期/热加载。
- **多隧道、多客户端：** 一个客户端可同时发布多个本地服务；一个服务端可承载多个
  客户端；每个隧道有独立的 token 归属、限流、开关和审计。
- **弱网/移动友好：** QUIC 多路复用、连接迁移、快速重连；断网恢复后自动重新注册，
  在途请求明确失败而不是挂死。
- **可运维：** 单二进制、systemd/Windows 服务/Termux 可跑；结构化日志、Prometheus
  指标、`doctor` 自检、SQLite 备份/恢复。
- **可审计：** 谁在何时创建/轮换/吊销 token、启停隧道、下载证书、踢会话，都有记录。
- **三平台交付：** Linux、Windows、Android/Termux 使用同一套客户端逻辑，无 cgo。

### 1.2 非目标（MVP）

- **不做任意 TCP/UDP 转发**（SSH、RDP、游戏联机等）。MVP 只代理 HTTP/HTTPS 语义；
  原始 TCP 需要额外的 `CONNECT` 目标模型和端口分配，放到 V2。
- **不做 P2P/WebRTC 直连。** 产品定位是 VPS 中继；P2P 作为未来优化，不进入协议。
- **不做公网 HTTP/3。** 公网用户走 TCP/TLS（HTTP/1.1 + HTTP/2）；QUIC 只用于
  客户端↔服务端控制面。公网 HTTP/3 需要 HTTP/3 服务器栈，MVP 不引入。
- **不做 TLS 透传/零信任中继。** 服务端终止公网 TLS，能看到 HTTP 明文；需要端到端
  保密的业务应在应用层自己做（例如 gopaste 的 E2E），或等 V2 的 SNI 透传模式。
- **不做多租户计费、配额账单、Web 管理后台。** 管理面是 CLI + 本机 admin API。
- **不做多节点/多地域/HA。** 单 VPS 是 MVP 可接受的 SPOF；靠备份、systemd 重启、
  快速重连恢复，不做 Raft/多活。
- **不做 WAF、DDoS 清洗、Bot 管理。** 只有基础限流、体积上限、并发上限；大流量
  攻击交给上游 VPS/云厂商。
- **不做客户端自动升级。** 先手动/包管理器升级，客户端上报版本。
- **不代理非 HTTP 协议的健康检查/原始帧。** 本地 origin 必须是 HTTP(S)。

### 1.3 角色与信任边界

```text
公网用户 / 浏览器 / curl
        │  HTTPS（TCP/TLS，HTTP/1.1 或 h2）
        ▼
┌──────────────────────────────────────────────┐
│ quicktunnel server（公网 VPS）               │
│  :443/tcp  TLS 终止 + Host 路由 + 反代       │
│  :443/udp  QUIC 控制面/数据面                │
│  :80/tcp   跳转 HTTPS（可选 ACME HTTP-01）   │
│  admin     Unix socket / loopback，CLI 专用  │
│  SQLite    元数据、token 哈希、审计、用量    │
│  证书源    certwarden agent / files / dev    │
└───────────────┬──────────────────────────────┘
                │  QUIC（TLS 1.3，ALPN quicktunnel/1）
                │  控制流 + 每请求一条双向流
                ▼
┌──────────────────────────────────────────────┐
│ quicktunnel client（nexus 节点/NAT 后）      │
│  只出站；按 slug→origin 映射转发             │
│  ├─ http://127.0.0.1:7420  nexus-ui          │
│  ├─ http://127.0.0.1:8080  agent-runtime     │
│  └─ unix:///run/foo.sock   ...               │
└───────────────┬──────────────────────────────┘
                │  本机 HTTP / Unix socket
                ▼
        本地服务（origin）
```

**信任假设：**

- 服务端是受信中继；客户端通过 token 证明“我是这个 tunnel 的owner”。
- 客户端是受信执行者：它决定本地 origin，服务端**不**下发任意转发目标。
- 公网用户不可信：所有输入都要限长、限速、规范化；不能借 Host/路径访问未授权隧道。
- certwarden 是受信证书分发源；TLS 仍要正常校验，不允许“生产环境关校验”。
- nexus 覆盖网络提供路由，但不替代 TLS/token；不能假设 nexus 内网就安全。

### 1.4 威胁模型

| 威胁 | 影响 | MVP 缓解 |
| --- | --- | --- |
| token 泄露 | 他人冒用隧道 | token 只存哈希；TLS 传输；可轮换/吊销/踢会话；Hello 限速；日志不落 token |
| 子域抢占 | 攻击者抢到别人的 slug | 隧道由管理端预先创建并绑定 client；客户端不能动态申请；未知 Host 404 |
| Host/SNI 混淆、域前置 | 错误路由、证书与 Host 不一致 | Host 必须匹配已注册 hostname；SNI 与 Host 不一致返回 421；禁止 IP/非法字符 |
| 请求走私 | 绕过 origin 鉴权 | 不做原始字节代理；用 Go HTTP 解析后重建请求；剥离 hop-by-hop；限制 header/body |
| 开放代理/SSRF | 借客户端访问内网 | 客户端只连配置里的 origin；服务端不传 target；origin 可配 allowlist；默认只允许 loopback/私网 |
| 证书私钥泄露 | 中间人 | 私钥只落 0600 文件、不进 DB/日志；certwarden sealed box；原子安装；最小权限 |
| 重放 | 重复请求/重复注册 | QUIC TLS 防重放；0-RTT 关闭；token 无状态但绑定 client；控制消息带 session ID |
| 慢速攻击/资源耗尽 | 服务不可用 | header/body/并发/空闲超时；每隧道/每会话流上限；每 IP Hello 限速 |
| 恶意客户端打内网 | 横向移动 | 客户端 origin 由本地配置决定；可选 origin allowlist；不以 root 运行 |
| 服务端被攻破 | 全量泄露 | 不在本文防御范围；最小权限、只读文件系统、密钥分离、审计 |
| nexus 网络被攻破 | 链路信任失效 | 仍校验 TLS + token；可选证书 pin；不把 `.internal` 当授权 |

### 1.5 术语

| 术语 | 含义 |
| --- | --- |
| tunnel | 一条“公网 hostname → 某个 client 的本地 origin”的绑定 |
| client | 持有 token、维持 QUIC 连接、转发请求的进程 |
| session | 一次客户端到服务端的 QUIC 连接实例（重连后是新 session） |
| control stream | 每条连接上的第一条双向流，承载 Hello/心跳/GoAway |
| data stream | 每个公网请求一条双向流，承载 HEAD/DATA/END/RESET 帧 |
| origin | 客户端背后的本地 HTTP 服务 |
| CertSource | 证书来源抽象（certwarden/files/selfsigned/acme） |
| base_domain | 隧道 hostname 的公共后缀，例如 `t.example.com` |
| slug | 隧道在 base_domain 下的单标签，例如 `nexus-ui` |

---

## 2. 总览决策复核（D1–D3）

### 2.1 复核结论

| 编号 | 总览决策 | 复核结论 | 设计落点 |
| --- | --- | --- | --- |
| **D1** | 传输层 QUIC 优先（弱网/移动友好） | **通过，附三条条件** | QUIC 为主传输（§5.1–5.2）；HTTP/2 双向流作为 UDP 被封时的备传输（§5.9）；0-RTT 关闭；不允许静默降级到明文。 |
| **D2** | 与 certwarden 集成证书 | **通过，附边界** | quicktunnel 只做 certwarden **agent**，不持有 CA 账号密钥、不自己签发（§5.8）；`CertSource` 抽象保证 certwarden 未就绪时可用 files/selfsigned 开发；certwarden 不可用时继续用缓存证书；本地 ACME 仅显式应急。 |
| **D3** | 总览未列出 | **缺失，建议新增，需协调者确认** | 建议 D3：**MVP 单 VPS、单进程、SQLite 单写者；客户端仅出站；不做多节点/多地域/HA。** 理由：产品是“公网入口即服务”，单入口是天然 SPOF；先保证协议/证书/转发正确，HA 是 V2。 |

**结论：** D1、D2 可以继续，但必须按上表的条件落地；D3 在总览里没有，本文按建议承接。
W-02 前需要协调者确认 D3 文案，或明确改写总览。

### 2.2 本文新增裁决

| 编号 | 裁决 | 说明 |
| --- | --- | --- |
| D4 | 传输实现用 **quic-go**，版本在 W-02 锁定；`transport.Session/Stream` 接口隔离，便于替换/测试 | quic-go 是 Go 生态最成熟的 QUIC 实现；版本升级只影响 `internal/transport/quic`。 |
| D5 | 公网入口 **HTTP/1.1 + HTTP/2**；WebSocket 走 HTTP/1.1；SSE 直接流式；gRPC trailer 以能力位预留 | 避免引入 HTTP/3 服务器；覆盖 nexus 服务的主要协议。 |
| D6 | 数据流使用 **HEAD/DATA/END/RESET 帧**，DATA 32 KiB；控制流使用 4B 长度前缀 JSON | 显式 trailer、错误、半关闭；不依赖 QUIC FIN 推断语义。 |
| D7 | 认证用 **不透明 bearer token**，DB 只存 SHA-256+前缀；支持多 token/轮换/吊销 | 不需要 JWT 的跨服务验签；减少依赖和密钥管理面。 |
| D8 | 存储用 **modernc.org/sqlite + WAL + 单写者**；路由/会话在内存；用量异步落盘 | 纯 Go、免 cgo；热路径不查库；analytics 可丢，审计不丢。 |
| D9 | 证书安装 **先 staging、fsync、rename，再 atomic.Pointer 热切换**；旧证书保留到新证书验证通过 | 续期不中断；失败可回退；GetCertificate 无锁。 |
| D10 | nexus 发现通过 **Discovery 接口**；MVP 静态配置，W-12 接 nexus 适配器 | 不把 nexus CLI/状态文件格式耦合进核心。 |
| D11 | 配置用 **JSON + 严格解码 + `*_FILE`/环境变量**；不引入 YAML/ORM/Web 框架 | 依赖最小化；运维密钥不落配置文件。 |

---

## 3. 架构与数据流

### 3.1 部署拓扑

```text
DNS:
  t.example.com        A/AAAA → VPS
  *.t.example.com      A/AAAA → VPS
  ingress.t.example.com（控制面，天然被 *.t.example.com 覆盖）

VPS:
  :443/tcp  ── TLS 终止（certwarden wildcard）── HTTP server ── router ── session
  :443/udp  ── QUIC listener（同一张证书，ALPN quicktunnel/1）── control/data
  :80/tcp   ── 301 → https（可选 ACME HTTP-01）
  :9109/tcp ── /metrics（默认 loopback）
  admin.sock ── CLI（0600）

节点:
  quicktunnel client ── 出站 QUIC/UDP 443 ── VPS
      └─ 本地 origin（HTTP/Unix socket）
```

### 3.2 进程内模块

```text
cmd/quicktunnel
  ├─ server
  │   ├─ config
  │   ├─ store (SQLite)
  │   ├─ certs (CertSource: certwarden/files)
  │   ├─ ingress (public TLS + HTTP server)
  │   ├─ router (Host → tunnel)
  │   ├─ session (session manager + registry)
  │   ├─ transport/quic, transport/h2
  │   ├─ proxy (public HTTP ↔ tunnel stream)
  │   ├─ admin (Unix socket CLI API)
  │   └─ observe (slog/metrics)
  └─ client
      ├─ config
      ├─ transport/quic, transport/h2
      ├─ control (Hello/heartbeat/reconnect)
      ├─ forward (tunnel stream → local origin)
      ├─ discovery (static/nexus)
      └─ observe
```

### 3.3 公网请求数据流

1. 用户解析 `nexus-ui.t.example.com` 到 VPS，TCP 443 完成 TLS；`GetCertificate`
   根据 SNI 返回 wildcard 证书。
2. Go `http.Server` 解析请求；ingress 校验 Host/SNI 一致性、header 大小、方法/协议。
3. router 把 Host 规范化（小写、去端口、去尾点），在内存路由表里找 tunnel。
4. 未找到 → 404；tunnel 被禁用 → 404；tunnel 在线但 session 不在 → 502 +
   `Retry-After: 5`。
5. 找到 route 后，session manager 选择该 tunnel 当前 session；获取每隧道并发槽。
6. 在 session 上 `OpenStream`，发送 `HEAD`（方法、scheme、Host、path、header、
   remote addr、request id），随后按 32 KiB 发送 `DATA`，最后 `END`。
7. client 收到 HEAD 后，用配置里的 origin 重建 `http.Request`（剥离 hop-by-hop、
   写入 X-Forwarded-*），向本地 origin 发起请求。
8. origin 响应：client 发送响应 `HEAD`、`DATA`、`END`（可带 trailer）；服务端边读边
   写回公网连接，SSE/流式响应使用 `Flush`。
9. 任一端取消/超时 → 发送 `RESET` 并关闭 stream；服务端映射为 499/502/504。
10. 请求结束：异步写 usage event；session 保持；心跳继续。

### 3.4 控制面生命周期

```text
client                                   server
  │── QUIC/TLS handshake (ALPN qt/1) ──────→│
  │── control stream: Hello ───────────────→│  认证 token，校验 slug 归属
  │←─ HelloAck（hostname/limits/heartbeat）─│  注册 session，绑定 host
  │── Ping ────────────────────────────────→│
  │←─ Pong ─────────────────────────────────│
  │── data streams... ─────────────────────→│
  │←─ GoAway（服务端优雅退出）──────────────│
  │── Close / 连接断开 ────────────────────→│  解绑 session；在途流失败
  │── 指数退避重连 ─────────────────────────→│  新 session 重新 Hello
```

**状态机：** `new → authenticated → active → draining → closed`。
同一 tunnel 出现新 session 时，新 session 胜出，旧 session 被关闭（last-writer-wins），
避免同一个 host 同时挂两条连接导致请求乱序。

### 3.5 证书数据流

```text
certwarden server（受信）
   │  agent API（TLS + token + PoP）
   ▼
quicktunnel server
   ├─ 启动：加载磁盘缓存证书 → 立即可用
   ├─ 每 6h（带 jitter）：list → bundle（If-None-Match）
   ├─ 校验 digest/链/SAN/私钥匹配/有效期
   ├─ X25519 sealed box 解密私钥
   ├─ staging 写盘 → fsync → rename
   ├─ tls.X509KeyPair → atomic.Pointer[certSnapshot] 热切换
   └─ report 安装结果；<21d 时 renew-request（24h 限一次）
```

### 3.6 公网 TLS 与隧道 TLS 的边界（重要）

MVP 有**三层独立的 TLS/加密**，不要混淆：

1. **公网 TLS：** 用户 ↔ VPS，由 quicktunnel 服务端终止；证书来自 certwarden。
2. **隧道 TLS：** client ↔ server，QUIC 自带 TLS 1.3；保护控制面和转发数据。
3. **origin TLS：** client ↔ 本地 origin；如果 origin 是 HTTPS，客户端正常校验。

**因此 MVP 服务端能看到 HTTP 明文。** 这是“反代型隧道”的固有属性，不是实现漏洞。
需要端到端保密的场景：应用层自己做 E2E（如 gopaste），或 V2 增加 SNI/TLS 透传模式
（服务端只按 SNI 转发 TCP，不终止 TLS）。后者会改变路由、证书和 HTTP 语义，必须单独立项。

---

## 4. 模块划分与 Go 接口草案

### 4.1 目录布局

```text
quicktunnel/
  cmd/quicktunnel/          # 单入口：server | client | admin | doctor | version
  internal/
    config/                 # JSON 严格加载、环境变量/*_FILE、校验、默认值
    wire/                   # 控制消息、数据帧、错误码、版本协商
    transport/              # Session/Stream/Dialer/Listener 接口
      quic/                 # quic-go 实现（W-10）
      h2/                   # HTTP/2 双向流备传输（W-10，可后置）
      mem/                  # 测试用内存实现（W-02）
    tunnel/                 # tunnel 模型、registry、session manager
    router/                 # Host 规范化、路由表、保留名
    proxy/                  # 公网 HTTP ↔ stream 转发、header 处理、WebSocket
    certs/                  # CertSource、certwarden agent、files、selfsigned
    store/                  # SQLite：schema/migrations、client/token/tunnel/usage/audit
    auth/                   # token 生成/哈希/校验、限流
    discovery/              # Discovery 接口 + static/nexus 适配器
    admin/                  # Unix socket/loopback admin API + CLI 命令
    observe/                # slog、metrics、request id、脱敏
    platform/               # 数据目录、服务安装、Windows/Android 差异
  pkg/client/               # 稳定对外 Go API（供其他项目嵌入客户端）
  docs/                     # DESIGN.md、PLATFORMS.md（W-02+）、benchmarks.md（W-15）
  test/e2e/                 # 二进制级 e2e
  .github/workflows/ci.yml
```

**依赖规则：**

- `wire`、`config`、`router`、`auth`、`platform` 只依赖 stdlib。
- `quic-go` 只允许出现在 `internal/transport/quic`、`cmd/quicktunnel`；其他包通过接口。
- `modernc.org/sqlite` 只允许出现在 `internal/store`、`cmd/quicktunnel`、`internal/admin`。
- `golang.org/x/crypto/nacl/box` 只允许出现在 `internal/certs`（certwarden bundle 解密）。
- `pkg/client` 不拉 SQLite/certwarden 依赖图，方便嵌入。

### 4.2 wire：控制消息与数据帧

```go
package wire

const (
	ALPN    = "quicktunnel/1"
	Version = 1

	MaxControlFrame = 64 << 10 // 控制帧 64 KiB
	MaxHeadFrame    = 64 << 10 // HEAD/END JSON 64 KiB
	MaxDataFrame    = 32 << 10 // DATA 32 KiB
)

type MsgType uint8

const (
	MsgHello MsgType = 1 + iota
	MsgHelloAck
	MsgPing
	MsgPong
	MsgGoAway
	MsgError
)

type Envelope struct {
	Type MsgType         `json:"type"`
	ID   uint64          `json:"id,omitempty"`
	Body json.RawMessage `json:"body,omitempty"`
}

type Hello struct {
	Version      int             `json:"version"`
	ClientID     string          `json:"client_id"` // 仅用于日志/错误提示，认证以 token 为准
	Token        string          `json:"token"`
	AgentVersion string          `json:"agent_version"`
	Transport    string          `json:"transport"` // quic|h2
	Tunnels      []TunnelRequest `json:"tunnels"`
	Capabilities []string        `json:"capabilities,omitempty"` // trailers, websocket
}

type TunnelRequest struct {
	Slug  string `json:"slug"`
	Proto string `json:"proto"` // http|https（指公网入口协议，MVP 两者都走 HTTPS）
}

type HelloAck struct {
	SessionID string        `json:"session_id"`
	ServerTime time.Time    `json:"server_time"`
	HeartbeatMS int64       `json:"heartbeat_ms"`
	Tunnels   []TunnelGrant `json:"tunnels"`
	Limits    Limits        `json:"limits"`
}

type TunnelGrant struct {
	Slug     string `json:"slug"`
	Hostname string `json:"hostname"`
	Enabled  bool   `json:"enabled"`
	Reason   string `json:"reason,omitempty"`
}

type Limits struct {
	MaxStreamsPerSession int   `json:"max_streams_per_session"`
	MaxStreamsPerTunnel  int   `json:"max_streams_per_tunnel"`
	MaxRequestBody       int64 `json:"max_request_body"`
	IdleTimeoutMS        int64 `json:"idle_timeout_ms"`
}

type GoAway struct {
	DeadlineMS int64  `json:"deadline_ms"`
	Reason     string `json:"reason"`
}

type Error struct {
	Code         ErrorCode `json:"code"`
	Message      string    `json:"message"`
	RetryAfterMS int64     `json:"retry_after_ms,omitempty"`
}

func ReadEnvelope(r io.Reader, max int) (Envelope, error)
func WriteEnvelope(w io.Writer, e Envelope) error
```

数据流帧（两个方向同构）：

```go
type FrameType uint8

const (
	FrameHead  FrameType = 1 // JSON RequestHead / ResponseHead
	FrameData  FrameType = 2 // 原始字节
	FrameEnd   FrameType = 3 // 可选 JSON trailers
	FrameReset FrameType = 4 // JSON Error
)

type Frame struct {
	Type FrameType
	Data []byte
}

func ReadFrame(r io.Reader, max int) (Frame, error)
func WriteFrame(w io.Writer, f Frame) error
```

线格式：`[type:1][len:4 BE][payload:len]`。DATA 每片 ≤32 KiB；HEAD/END/RESET
≤64 KiB。END 之后发送方 `CloseWrite`；接收方看到 FIN 但没收到 END 视为截断，回
`RESET`。WebSocket 模式例外：响应 101 之后双方切换为原始字节流，不再套帧（§5.5）。

### 4.3 transport：传输抽象

```go
package transport

type Dialer interface {
	Dial(ctx context.Context, addr string, tlsConf *tls.Config) (Session, error)
}

type Listener interface {
	Addr() net.Addr
	Accept(ctx context.Context) (Session, error)
	Close() error
}

type Session interface {
	OpenStream(ctx context.Context) (Stream, error)
	AcceptStream(ctx context.Context) (Stream, error)
	CloseWithError(code uint64, reason string) error
	LocalAddr() net.Addr
	RemoteAddr() net.Addr
	Stats() SessionStats
}

type Stream interface {
	io.Reader
	io.Writer
	CloseWrite() error
	Close() error
	SetReadDeadline(time.Time) error
	SetWriteDeadline(time.Time) error
	ID() uint64
}

type SessionStats struct {
	Transport   string
	RTT         time.Duration
	StreamsOpen int
	BytesIn     int64
	BytesOut    int64
}
```

`transport/mem` 提供确定性内存实现，W-02 的骨架和单测不依赖真实 UDP。

### 4.4 tunnel：注册表与会话

```go
package tunnel

type Registry interface {
	// Apply 校验 client 对 slug 的归属，返回 hostname/启用状态。
	Apply(ctx context.Context, clientID string, reqs []wire.TunnelRequest) ([]wire.TunnelGrant, error)
	Bind(b Binding) error
	Unbind(sessionID string)
	Lookup(host string) (Route, bool)
	List() []Status
}

type Binding struct {
	SessionID string
	ClientID  string
	Transport string
	Tunnels   []string // tunnel IDs
}

type Route struct {
	TunnelID  string
	ClientID  string
	Host      string
	SessionID string
}

type Status struct {
	TunnelID  string
	Host      string
	ClientID  string
	SessionID string
	Connected bool
	Streams   int
	LastSeen  time.Time
}

type Manager interface {
	Add(b Binding, sess transport.Session) error
	Remove(sessionID, reason string)
	Pick(tunnelID string) (transport.Session, bool)
	Kick(clientID, reason string) int
	Snapshot() []SessionInfo
}
```

### 4.5 router / proxy

```go
package router

var ErrBadHost = errors.New("bad host")

// NormalizeHost 小写、去端口、去尾点；拒绝 IP、空白、斜杠、@、非 ASCII。
func NormalizeHost(raw string) (string, error)

type Router interface {
	Lookup(host string) (tunnel.Route, bool)
	Reload(entries []tunnel.Entry) error
}

// 保留名：ingress、admin、www、api、mail、_acme-challenge 等，配置可扩展。
func IsReserved(label string, reserved map[string]struct{}) bool
func ValidSlug(label string) bool
```

```go
package proxy

type Forwarder interface {
	// Forward 在 session 上开一条流，把 req 转发给客户端；
	// 返回响应头，body 由调用方流式读取。
	Forward(ctx context.Context, sess transport.Session, req *RequestHead) (*ResponseHead, io.ReadCloser, error)
}

type RequestHead struct {
	Version    int         `json:"version"`
	RequestID  string      `json:"request_id"`
	Method     string      `json:"method"`
	Scheme     string      `json:"scheme"`
	Host       string      `json:"host"`
	Path       string      `json:"path"` // 含 query，使用 EscapedPath
	Header     http.Header `json:"header"`
	RemoteAddr string      `json:"remote_addr"`
	StartedAt  time.Time   `json:"started_at"`
	Trailers   bool        `json:"trailers,omitempty"`
}

type ResponseHead struct {
	Status int         `json:"status"`
	Header http.Header `json:"header"`
	Error  string      `json:"error,omitempty"`
}
```

### 4.6 certs：证书源

```go
package certs

type Source interface {
	Name() string
	GetCertificate(hello *tls.ClientHelloInfo) (*tls.Certificate, error)
	Watch(ctx context.Context) <-chan Event
	Status() []Status
}

type Event struct {
	Names       []string
	Fingerprint string
	NotAfter    time.Time
	Err         error
}

type Status struct {
	Primary     string
	Names       []string
	Source      string
	Fingerprint string
	NotAfter    time.Time
	LastError   string
}
```

实现：`certs/certwarden`（主）、`certs/files`（运维手动放置）、`certs/selfsigned`
（仅测试/开发）、`certs/acme`（显式应急，默认编译进来但关闭）。选择逻辑和失败策略见 §5.8。

### 4.7 store：持久化

```go
package store

type Store interface {
	Migrate(ctx context.Context) error

	CreateClient(ctx context.Context, c Client, plainToken string) (Client, error)
	ClientByTokenHash(ctx context.Context, hash [32]byte) (Client, error)
	RotateToken(ctx context.Context, clientID, plainToken string, notAfter time.Time) (Token, error)
	RevokeToken(ctx context.Context, tokenID string) error

	UpsertTunnel(ctx context.Context, t Tunnel) error
	TunnelByHost(ctx context.Context, host string) (Tunnel, error)
	ListTunnels(ctx context.Context, clientID string) ([]Tunnel, error)

	RecordSession(ctx context.Context, s Session) error
	CloseSession(ctx context.Context, id, reason string) error
	EnqueueUsage(ctx context.Context, e UsageEvent) bool
	Audit(ctx context.Context, a Audit) error

	Prune(ctx context.Context, before time.Time) (int64, error)
	Backup(ctx context.Context, dst string) error
	Close() error
}
```

### 4.8 discovery

```go
package discovery

type Service struct {
	Name      string
	Slug      string
	Origin    string
	Proto     string
	HealthURL string
	Labels    map[string]string
}

type Discovery interface {
	Discover(ctx context.Context) ([]Service, error)
}
```

`static` 适配器直接读客户端配置；`nexus` 适配器在 W-12 实现，优先调用 `nexus` CLI 的
机器可读输出或读取其公开状态，不直接解析私有数据库。发现结果必须经过本地
allowlist/保留名校验，冲突时 fail closed。

### 4.9 config / CLI

```go
package config

type Server struct {
	DataDir     string
	PublicAddr  string
	PublicUDP   string
	HTTPAddr    string
	AdminAddr   string
	BaseDomain  string
	ControlHost string
	TLS         TLS
	Certwarden  Certwarden
	Limits      Limits
	QUIC        QUIC
	Fallback    Fallback
	Log         Log
	Metrics     Metrics
}

func LoadServer(path string) (Server, error)
func (s Server) Validate() error
```

CLI（面向机器优先，`--json` 输出 NDJSON）：

```text
quicktunnel server --config /etc/quicktunnel/server.json
quicktunnel client --config /etc/quicktunnel/client.json
quicktunnel admin client create --name nexus-1
quicktunnel admin client rotate --client cli_... --grace 24h
quicktunnel admin client revoke --client cli_...
quicktunnel admin tunnel create --client cli_... --slug nexus-ui
quicktunnel admin tunnel disable --slug nexus-ui
quicktunnel admin session kick --client cli_...
quicktunnel admin status --json
quicktunnel doctor --config ... [--json]
quicktunnel version
```

`admin` 通过 Unix socket（Linux/macOS）或 loopback TCP + 文件 token（Windows）调用
服务端；不直接改 SQLite，避免“CLI 改了但内存路由没变”。socket 权限 0600，所属组
`quicktunnel-admin`。

---

## 5. 关键协议与算法裁决

### 5.1 传输选型

| 方案 | 结论 | 理由 |
| --- | --- | --- |
| **QUIC（quic-go）** | **主传输** | D1；TLS 1.3 内建；每请求一条 stream，无 TCP 队头阻塞；连接迁移适合移动/弱网；UDP/443 与 HTTP/3 生态一致 |
| HTTP/2 双向流（TCP/TLS） | **备传输** | 企业/酒店/部分移动网络封 UDP；复用 443/TCP；每请求一条 h2 stream；仍受 TCP 队头阻塞 |
| WebSocket + yamux/smux | 不采用 | 额外依赖；多一层多路复用；HOL 与 h2 类似；与 QUIC 能力重叠 |
| 原始 TCP 隧道 | V2 | 需要目标端口模型、CONNECT 语义、端口分配；MVP 只做 HTTP |
| P2P/WebRTC | 不做 | 产品是中继；P2P 的 NAT 穿透/信令是另一个系统 |
| 多路径 QUIC | 不做 | 复杂度高；MVP 单路径 + 迁移足够 |

**裁决：** 客户端默认先 QUIC；连续 3 次传输层失败（超时/握手失败/UDP 不可达）后，
在 10 分钟粘滞窗口内改用 h2；窗口结束再探 QUIC。证书错误、token 错误、协议版本
错误**不触发**降级，直接报错。任何情况下不允许回退到明文 HTTP。

### 5.2 QUIC 参数（W-02 锁版本后以实际 API 为准）

```text
ALPN:                     quicktunnel/1
TLS:                      1.3 only
0-RTT:                    关闭（控制消息不可重放）
MaxIdleTimeout:           60s
KeepAlivePeriod:          20s
MaxIncomingStreams:       256
MaxIncomingUniStreams:    0（不使用单向流）
InitialStreamReceiveWindow:    256 KiB
MaxStreamReceiveWindow:        8 MiB
InitialConnectionReceiveWindow: 1 MiB
MaxConnectionReceiveWindow:     32 MiB
Datagrams:                不使用
```

说明：流上限在应用层再按 tunnel 限一次；QUIC 窗口只是传输层背压。移动端切换网络时
依赖 quic-go 的连接迁移；服务端不绑定客户端 IP。

### 5.3 控制协议

控制流是客户端在连接建立后打开的**第一条双向流**；双方先发 magic/version，再发
长度前缀 JSON。示例：

```json
{"type":1,"id":1,"body":{"version":1,"client_id":"cli_01j...","token":"qtc_...",
 "agent_version":"0.1.0","transport":"quic",
 "tunnels":[{"slug":"nexus-ui","proto":"http"}],
 "capabilities":["trailers"]}}
```

```json
{"type":2,"id":1,"body":{"session_id":"ses_01j...",
 "server_time":"2026-12-13T02:30:00Z","heartbeat_ms":20000,
 "tunnels":[{"slug":"nexus-ui","hostname":"nexus-ui.t.example.com","enabled":true}],
 "limits":{"max_streams_per_session":256,"max_streams_per_tunnel":128,
 "max_request_body":67108864,"idle_timeout_ms":90000}}}
```

规则：

- `version` 不匹配 → `Error{code:"unsupported_version"}` 并关闭；客户端提示升级。
- token 校验失败 → `Error{code:"unauthenticated"}`；不泄露“token 是否存在”。
- `TunnelGrant.enabled=false` 时客户端不提供服务，记录 reason；其他隧道继续。
- 心跳：客户端每 `heartbeat_ms` 发 `Ping`，服务端回 `Pong`；连续 3 次未回或
  QUIC idle 超时 → 关闭并重连。服务端也可主动 `Ping` 探测。
- `GoAway`：服务端优雅退出/迁移时发送，带 deadline；客户端停止开新流，等在途流
  完成或超时后重连到新实例（MVP 单实例，主要用于重启）。
- 控制流上的未知消息 → `Error{code:"bad_message"}`；忽略未知可选字段，保证前向兼容。

### 5.4 数据流帧与 HTTP 语义

一次请求的完整序列：

```text
client (server side)                         client (client side)
  │── FrameHead(RequestHead JSON) ──────────→│
  │── FrameData(body chunk 1) ──────────────→│
  │── FrameData(...) ───────────────────────→│
  │── FrameEnd({"trailers":{...}}) ─────────→│
  │                                            │ 重建请求 → origin
  │←─ FrameHead(ResponseHead JSON) ───────────│
  │←─ FrameData(body chunk 1) ────────────────│
  │←─ FrameData(...) ─────────────────────────│
  │←─ FrameEnd({"trailers":{...}}) ───────────│
```

- **HEAD 必发且只发一次**；重复 HEAD → `RESET{code:"protocol_error"}`。
- **DATA 顺序严格**；超过 `MaxDataFrame` 拒绝；接收方按流式写，不整包缓冲。
- **END 可带 trailer**；gRPC 的 `grpc-status`/`grpc-message` 通过 trailer 透传
  （能力位 `trailers`，W-10 实现）。
- **RESET** 携带 `Error`，用于取消/超时/内部错误；对端停止读写并释放 origin 连接。
- **半关闭：** END 后 `CloseWrite`；如果 origin 还需要请求体（例如上传中客户端断开），
  服务端发 RESET，避免 origin 挂住。
- **背压：** 任一端写阻塞时，QUIC 流窗口自然回压；不得无界缓冲。服务端读公网 body
  和写 tunnel 在同一个 copy 循环里，保证最多一个 32 KiB 缓冲。
- **请求取消：** 公网连接断开 → 服务端 `r.Context().Done()` → RESET → 客户端取消
  origin 请求（`http.NewRequestWithContext`）。

### 5.5 公网 HTTP 语义

| 项 | 裁决 |
| --- | --- |
| 协议 | HTTP/1.1 + HTTP/2（TLS ALPN 自动协商）；HTTP/1.0 拒绝（426/400） |
| 方法 | 透传 GET/HEAD/POST/PUT/PATCH/DELETE/OPTIONS；`CONNECT` 不支持（501） |
| Host | 必填；小写、去端口、去尾点；必须命中已注册 host；与 SNI 不一致 → 421 |
| 路径 | 使用 `EscapedPath()+?query` 原样转发；不 clean、不拼接；拒绝绝对 URI |
| Header | 剥离 hop-by-hop：`Connection`、`Proxy-Connection`、`Keep-Alive`、`TE`、`Trailer`、`Transfer-Encoding`、`Upgrade`（WebSocket 除外）、`Proxy-Authenticate`、`Proxy-Authorization` |
| X-Forwarded-* | 边缘默认**重写**：`X-Forwarded-For: <client ip>`、`X-Forwarded-Proto: https`、`X-Forwarded-Host: <原 Host>`、`X-Real-IP`；不信任入站 XFF。若未来接可信 LB，用 `trusted_proxies` 追加 |
| Host 重写 | 默认保留原 Host（`preserve_host=true`），让 origin 生成正确绝对 URL；可配改为 origin host |
| 请求体 | 流式；默认上限 64 MiB/请求（每隧道可配）；超限 413 |
| 响应体 | 流式；不设总大小上限，但受空闲超时约束 |
| 压缩 | 不自动解压/压缩；透传 `Content-Encoding`；客户端 `DisableCompression=true` 避免二次压缩 |
| SSE | `Content-Type: text/event-stream` 时每块 `Flush`；空闲超时独立（默认 15 分钟，可配） |
| WebSocket | 仅 HTTP/1.1：`Upgrade: websocket` → 服务端 hijack，tunnel 流进入原始字节模式；HTTP/2 WebSocket（RFC 8441）V2 |
| gRPC | 依赖 h2 + trailer；能力位 `trailers`；W-10 决定是否在 MVP 打开 |
| 重试 | 不自动重试非幂等请求；GET/HEAD 在“未收到任何响应字节且流被重置”时可重试一次（新 session） |
| 错误页 | 纯文本/JSON，不含隧道列表、内部 IP、版本细节；`Server: quicktunnel` 可配关闭 |

**请求走私防护：** 不转发原始字节；Go `net/http` 解析后重建请求；拒绝同时带
`Content-Length` 和 `Transfer-Encoding` 的请求（Go 已处理）；限制 header 32 KiB；
拒绝 `\r\n` 注入；不信任 `X-Forwarded-Host` 做路由。

### 5.6 路由算法

```text
normalize(raw):
  h = lowercase(trimSuffix(raw, "."))
  if hasPort(h): h = splitHostPort(h).host
  if h == "" or len(h) > 253: reject
  if containsAny(h, "/\\@ \t\r\n"): reject
  if isIP(h): reject                    # 公网入口只接受域名
  if nonASCII(h): reject                # 使用 punycode，避免 homograph
  return h

route(req):
  host = normalize(req.Host)
  if sni != "" and normalize(sni) != host: return 421
  r, ok = memoryRoutes[host]
  if !ok: return 404
  if !r.Enabled: return 404
  sess, ok = manager.Pick(r.TunnelID)
  if !ok: return 502 + Retry-After
  return proxy(r, sess)
```

- 路由表在启动时从 SQLite 加载；admin 变更通过内存 `Reload` 原子替换，不查库。
- `slug` 规则：`^[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?$`，1–63 字符；不允许 `--` 连续
  （避免 punycode 混淆）；保留名 `ingress/admin/www/api/mail/_acme-challenge` 等。
- hostname 唯一约束在 SQLite；同一 client 的 slug 可重建但 hostname 不变。
- 自定义域名（CNAME 到 base_domain）是 V2；MVP 只支持 `<slug>.<base_domain>`。

### 5.7 认证与令牌

**生成：**

```go
func NewToken() (plain string, hash [32]byte, prefix string, err error) {
	var b [32]byte
	if _, err = rand.Read(b[:]); err != nil { return }
	plain = "qtc_" + strings.ToLower(base32.StdEncoding.WithPadding(base32.NoPadding).EncodeToString(b[:]))
	hash = sha256.Sum256([]byte(plain))
	prefix = plain[:12]
	return
}
```

**存储：** `client_tokens.token_hash` 唯一索引；只存 32B 哈希和前缀，不存明文。
**校验：** 计算 SHA-256 → 按哈希查 client → 校验 status/token 有效期 → 常数时间比较
（`subtle.ConstantTimeCompare`）→ 更新 `last_used_at`（异步，不阻塞 Hello）。
**轮换：** 一个 client 可同时有 2 个 active token（旧 token 设 `not_after` 宽限期）；
`admin client rotate` 创建新 token 并返回一次明文（只显示一次）。
**吊销：** `revoked_at` 立即生效；admin 可 `session kick` 关闭该 client 现有连接。
**限流：** 每 IP 10 次 Hello/分钟、每 token 60 次/分钟；失败计数按 IP+token 前缀，
避免暴力枚举。
**日志：** 永不记录 token 明文/哈希；只记录 `token_prefix` 和 client_id。

### 5.8 证书生命周期（D2）

**分工：** ACME 账号、订单、DNS-01/HTTP-01 挑战、续期调度全部在 certwarden 侧完成；
quicktunnel 只做“拉取 + 校验 + 安装 + 上报”，不实现 ACME 协议栈。

**身份与 enroll：**

- 服务端首次启动生成 Ed25519 签名密钥 + X25519 加密密钥，存
  `data_dir/certwarden-agent.json`（0600）。
- 运维在 certwarden 管理端创建 agent，拿到一次性 enroll token，放
  `/etc/quicktunnel/enroll.token`（0600）或 `QUICKTUNNEL_CW_ENROLL_TOKEN_FILE`。
- `POST /v1/agent/enroll` → 保存 refresh token + agent_id；之后用 refresh/access +
  PoP 调 `/v1/agent/*`。具体协议以 certwarden `docs/DESIGN.md` §6 为准，quicktunnel
  不复制其密码学实现。

**拉取与校验：**

```text
list = GET /v1/agent/certificates?domain=<base_domain>
for cert in list where covers(managed_names):
    bundle = GET /v1/agent/certificates/{id}/bundle (If-None-Match: etag)
    if 304: continue
    verify:
      1. digest_sha256 重算匹配
      2. x509.ParseCertificates；SAN 覆盖所有 managed names
      3. leaf.Verify 到系统根/配置根
      4. 私钥与 leaf 公钥匹配
      5. NotBefore <= now+5m，NotAfter > now
      6. X25519 sealed box 解密（失败视为损坏/非本 agent）
    install:
      staging/<fingerprint>/{fullchain.pem,privkey.pem}，fsync
      rename 到 certs/<fingerprint>/，目录 0700、文件 0600
      tls.X509KeyPair → 构建新 snapshot → atomic.Pointer.Store
    report: POST /v1/agent/reports
```

**选择：**

```go
func (s *certStore) GetCertificate(hello *tls.ClientHelloInfo) (*tls.Certificate, error) {
	name := normalizeSNI(hello.ServerName)
	if c := s.snapshot.exact[name]; c != nil { return c, nil }
	if c := s.snapshot.wildcard[matchWildcard(name)]; c != nil { return c, nil }
	return s.snapshot.defaultCert, nil // 无匹配时给默认证书，HTTP 层再 404
}
```

**续期与失败：**

- certwarden 负责实际续期；quicktunnel 在 `NotAfter-now < 21d` 时调用
  `renew-request`（每证书 24h 一次），并上报安装状态。
- certwarden 不可达：指数退避重试；继续用磁盘最后一份有效证书；`readyz` 标记
  degraded；指标 `cert_expiry_seconds` 告警（14d/7d）。
- 证书过期且无缓存：受影响的 host TLS 握手失败；服务端进程/其他 host 不受影响；
  日志和 doctor 明确报错。
- **不删除旧版本**直到新版本 `X509KeyPair` 成功且私钥匹配；失败自动回退。
- 本地 ACME（lego）只作为显式 `tls.source=acme` 的应急模式，默认关闭；需要 80/443
  挑战和 DNS API，不在正常路径。

### 5.9 重连与故障切换

```text
attempt = 0
for {
    err = dialQUIC()
    if err == nil { attempt = 0; serve(); continue }
    if isTransportError(err) {
        attempt++
        if attempt >= 3 { tryH2For(10m) }
        sleep(min(30s, 1s * 2^attempt) * jitter(0.8..1.2))
    } else {
        sleep(5s) // 证书/token/版本错误，快速重试但记录
    }
}
```

- 连接稳定 60s 后重置 attempt。
- QUIC 迁移：客户端 IP 变化由 quic-go 处理；如果迁移失败，走重连。
- 服务端重启：客户端按退避重连；hostname 由 DB 保持，不需要重新申请。
- 在途请求：session 关闭时立即 RESET/502，不无限等待；幂等 GET 可由公网客户端重试。
- 优雅退出：`GoAway(deadline=30s)` → 停止新流 → 等在途流 → 关闭 QUIC；
  systemd `TimeoutStopSec=45`。

### 5.10 限流、背压与超时

| 项 | 默认 | 说明 |
| --- | --- | --- |
| 公网 TLS 握手 | 10s | `ReadHeaderTimeout` 之外单独控制 |
| 请求 header | 10s / 32 KiB | 防慢速 header |
| 请求体 | 64 MiB/请求 | 每隧道可配；流式计数，超限 413 |
| 响应 header（origin） | 30s | 超时 504 |
| 流空闲 | 90s | 无 DATA 即取消；SSE 可配更长 |
| 总请求时长 | 10m | 0=不限；流式场景靠空闲超时 |
| 每 session 流 | 256 | 超限 503 |
| 每 tunnel 流 | 128 | 超限 503 + Retry-After |
| 每 client session | 1（MVP） | 新连接替换旧连接 |
| Hello | 10/min/IP，60/min/token | 失败也计数 |
| 公网请求 | 1000/s/tunnel（可配） | 令牌桶；超限 429 |
| 控制帧 | 64 KiB | 超限断连 |
| DATA 帧 | 32 KiB | 超限 RESET |
| 心跳 | 20s | 3 次丢失断连 |
| 重连 | 1s–30s | 指数退避 + ±20% jitter |

**背压原则：** 所有 copy 循环使用固定大小缓冲（32 KiB）；写阻塞时停止读，依赖
QUIC/HTTP 流控；不允许“先读完整 body 再转发”；不允许无界 goroutine/queue。

### 5.11 错误模型

```go
type ErrorCode string

const (
	CodeBadRequest      ErrorCode = "bad_request"
	CodeUnauthenticated ErrorCode = "unauthenticated"
	CodeForbidden       ErrorCode = "forbidden"
	CodeNotFound        ErrorCode = "not_found"
	CodeConflict        ErrorCode = "conflict"
	CodeRateLimited     ErrorCode = "rate_limited"
	CodeUnavailable     ErrorCode = "unavailable"
	CodeTimeout         ErrorCode = "timeout"
	CodeTooLarge        ErrorCode = "too_large"
	CodeProtocol        ErrorCode = "protocol_error"
	CodeUnsupported     ErrorCode = "unsupported_version"
	CodeInternal        ErrorCode = "internal"
)
```

| 场景 | 公网 HTTP | 控制面/流 |
| --- | --- | --- |
| 未知 Host / 禁用隧道 | 404 | — |
| 隧道离线 | 502 + `Retry-After: 5` | — |
| origin 拒绝连接 | 502 | `RESET{code:"unavailable"}` |
| origin 响应头超时 | 504 | `RESET{code:"timeout"}` |
| 请求体超限 | 413 | `RESET{code:"too_large"}` |
| 并发流超限 | 503 | `RESET{code:"rate_limited"}` |
| 客户端取消 | 499（日志）/连接关闭 | `RESET{code:"canceled"}` |
| 帧/JSON 非法 | 502 | `RESET{code:"protocol_error"}`，严重时断连 |
| token 失败 | — | `Error{code:"unauthenticated"}` + 关闭 |
| 版本不支持 | — | `Error{code:"unsupported_version"}` + 关闭 |

内部错误用 `fmt.Errorf("...: %w", err)`；对外只暴露 code + 简短 message，不返回
origin 内部地址、证书路径、SQL 错误。

---

## 6. 存储设计

### 6.1 SQLite 选择与 pragma

- 驱动：`modernc.org/sqlite`（纯 Go，`CGO_ENABLED=0` 可交叉编译）。
- DSN 示例：

```text
file:/var/lib/quicktunnel/quicktunnel.db?_pragma=journal_mode(WAL)&_pragma=busy_timeout(5000)&_pragma=foreign_keys(1)&_pragma=synchronous(NORMAL)
```

- 单写者：`db.SetMaxOpenConns(1)`；所有写走一个 `Writer` goroutine/队列；读走内存
  缓存或同一连接。避免 `SQLITE_BUSY` 和锁竞争。
- `synchronous=NORMAL` + WAL：崩溃最多丢最近一个事务；审计/管理操作可单独
  `synchronous=FULL`（或事务后 `PRAGMA wal_checkpoint`）。
- 不在 SQLite 存请求体、响应体、证书私钥、token 明文。

### 6.2 Schema（`0001_init.sql`）

```sql
CREATE TABLE schema_migrations (
  version    INTEGER PRIMARY KEY,
  applied_at TEXT NOT NULL
);

CREATE TABLE clients (
  id           TEXT PRIMARY KEY,
  name         TEXT NOT NULL UNIQUE,
  status       TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active','revoked')),
  version      TEXT NOT NULL DEFAULT '',
  created_at   TEXT NOT NULL,
  last_seen_at TEXT,
  metadata_json TEXT NOT NULL DEFAULT '{}'
);

CREATE TABLE client_tokens (
  id          TEXT PRIMARY KEY,
  client_id   TEXT NOT NULL REFERENCES clients(id) ON DELETE CASCADE,
  token_hash  BLOB NOT NULL UNIQUE,
  token_prefix TEXT NOT NULL,
  label       TEXT NOT NULL DEFAULT '',
  created_at  TEXT NOT NULL,
  not_after   TEXT,
  last_used_at TEXT,
  revoked_at  TEXT
);
CREATE INDEX idx_client_tokens_client ON client_tokens(client_id);

CREATE TABLE domains (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  fqdn        TEXT NOT NULL UNIQUE,
  kind        TEXT NOT NULL CHECK (kind IN ('base','wildcard','custom')),
  cert_source TEXT NOT NULL DEFAULT 'certwarden',
  created_at  TEXT NOT NULL
);

CREATE TABLE tunnels (
  id              TEXT PRIMARY KEY,
  client_id       TEXT NOT NULL REFERENCES clients(id) ON DELETE RESTRICT,
  slug            TEXT NOT NULL,
  hostname        TEXT NOT NULL UNIQUE,
  proto           TEXT NOT NULL DEFAULT 'http' CHECK (proto IN ('http','https')),
  local_target    TEXT NOT NULL DEFAULT '',   -- 仅展示/审计；实际 target 在客户端配置
  enabled         INTEGER NOT NULL DEFAULT 1 CHECK (enabled IN (0,1)),
  preserve_host   INTEGER NOT NULL DEFAULT 1 CHECK (preserve_host IN (0,1)),
  max_body_bytes  INTEGER NOT NULL DEFAULT 67108864,
  created_at      TEXT NOT NULL,
  updated_at      TEXT NOT NULL,
  last_seen_at    TEXT,
  metadata_json   TEXT NOT NULL DEFAULT '{}',
  UNIQUE (client_id, slug)
);
CREATE INDEX idx_tunnels_client ON tunnels(client_id);
CREATE INDEX idx_tunnels_enabled ON tunnels(enabled);

CREATE TABLE certificates (
  fingerprint_sha256 TEXT PRIMARY KEY,
  primary_domain     TEXT NOT NULL,
  names_json         TEXT NOT NULL,
  source             TEXT NOT NULL,
  not_before         TEXT NOT NULL,
  not_after          TEXT NOT NULL,
  bundle_etag        TEXT NOT NULL DEFAULT '',
  installed_at       TEXT NOT NULL,
  last_report_at     TEXT,
  reload_status      TEXT NOT NULL DEFAULT '',
  reload_error       TEXT NOT NULL DEFAULT ''
);
CREATE INDEX idx_certificates_not_after ON certificates(not_after);

CREATE TABLE sessions (
  id           TEXT PRIMARY KEY,
  client_id    TEXT NOT NULL REFERENCES clients(id) ON DELETE CASCADE,
  transport    TEXT NOT NULL CHECK (transport IN ('quic','h2')),
  remote_addr  TEXT NOT NULL,
  started_at   TEXT NOT NULL,
  ended_at     TEXT,
  close_reason TEXT NOT NULL DEFAULT '',
  bytes_in     INTEGER NOT NULL DEFAULT 0,
  bytes_out    INTEGER NOT NULL DEFAULT 0
);
CREATE INDEX idx_sessions_client ON sessions(client_id, started_at);

CREATE TABLE usage_events (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  ts          TEXT NOT NULL,
  tunnel_id   TEXT NOT NULL,
  session_id  TEXT NOT NULL DEFAULT '',
  status      INTEGER NOT NULL,
  bytes_in    INTEGER NOT NULL DEFAULT 0,
  bytes_out   INTEGER NOT NULL DEFAULT 0,
  duration_ms INTEGER NOT NULL DEFAULT 0,
  remote_ip   TEXT NOT NULL DEFAULT '',
  request_id  TEXT NOT NULL DEFAULT ''
);
CREATE INDEX idx_usage_ts ON usage_events(ts);
CREATE INDEX idx_usage_tunnel_ts ON usage_events(tunnel_id, ts);

CREATE TABLE audit_log (
  id          INTEGER PRIMARY KEY AUTOINCREMENT,
  ts          TEXT NOT NULL,
  actor       TEXT NOT NULL,
  action      TEXT NOT NULL,
  target      TEXT NOT NULL DEFAULT '',
  detail_json TEXT NOT NULL DEFAULT '{}'
);
CREATE INDEX idx_audit_ts ON audit_log(ts);

CREATE TABLE settings (
  key        TEXT PRIMARY KEY,
  value      TEXT NOT NULL,
  updated_at TEXT NOT NULL
);
```

时间统一存 UTC RFC3339Nano 文本；ID 用 `cli_/tun_/ses_/tok_` + base32(16B)，由
`crypto/rand` 生成。`hostname` 唯一约束是子域抢占的最后防线。

### 6.3 迁移

- 迁移文件 `internal/store/migrations/000N_*.sql` 嵌入二进制（`embed.FS`）。
- 启动时在事务中按 `version` 顺序应用；只做前向迁移，不做 down。
- 迁移前自动 `VACUUM INTO` 备份（保留最近 7 份）；失败拒绝启动并提示恢复。
- 单写者 + `PRAGMA foreign_keys=ON`；迁移期间不接流量（先迁移后监听）。

### 6.4 热路径与写队列

- **路由/会话/证书** 全在内存；公网请求不查 SQLite。
- **sessions**：连接建立/关闭各写一次（低频，同步可接受）。
- **usage_events**：异步队列（容量 4096），每 1s 或 100 条批量事务写入；队列满
  丢弃并 `usage_dropped_total++`（analytics 可丢，不影响转发）。
- **audit_log**：管理操作同步写；失败则操作失败（审计优先）。
- **token last_used_at**：异步合并写，最多每分钟一次/client。

### 6.5 保留、备份、恢复

| 数据 | 保留 | 清理 |
| --- | --- | --- |
| usage_events | 30d | 每日 04:00 分批 DELETE（1000/批）+ WAL checkpoint |
| sessions | 30d | 同上 |
| audit_log | 180d | 同上 |
| certificates | 只保留当前 + 上一版本 | 启动/安装后清理旧 fingerprint 目录 |
| 备份 | 7 份日备 | `VACUUM INTO` + certs tar；异地 restic/rclone |

恢复流程：停服务 → 替换 DB + `certs/` + `certwarden-agent.json` → 启动迁移/校验 →
`doctor` 通过 → 恢复流量。备份包不含 token 明文（DB 只有哈希），但含证书私钥，
必须加密存储（age/restic）。

### 6.6 文件布局

```text
/var/lib/quicktunnel/
  quicktunnel.db
  quicktunnel.db-wal
  quicktunnel.db-shm
  certs/<fingerprint>/fullchain.pem
  certs/<fingerprint>/privkey.pem      # 0600
  certwarden-agent.json                # 0600，refresh token/密钥
  state/
/etc/quicktunnel/
  server.json
  client.json
  client.token                         # 0600
  enroll.token                         # 0600
  tls/                                 # 仅 dev/files 模式
```

---

## 7. 安全设计

### 7.1 运行与权限

- 服务端专用账户 `quicktunnel`；systemd：

```ini
[Service]
User=quicktunnel
Group=quicktunnel
AmbientCapabilities=CAP_NET_BIND_SERVICE
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true
ReadWritePaths=/var/lib/quicktunnel /run/quicktunnel
Restart=on-failure
TimeoutStopSec=45
```

- 客户端以普通用户运行；若 origin 是 root 服务，客户端仍不应 root，使用本地端口/
  Unix socket 权限隔离。
- 数据目录 0700；DB 0600；token/证书私钥 0600；admin socket 0600。
- Windows：服务账户最小权限；防火墙只放行出站 UDP/TCP 443；token ACL 限制。
- Android/Termux：前台服务/`termux-wake-lock`；不保证后台常驻，文档写清限制。

### 7.2 密钥与凭据

- 所有密钥/凭据只通过 `*_FILE` 或环境变量注入；配置文件不含明文。
- token 明文只在创建/轮换时显示一次；日志、错误、审计都不记录。
- certwarden refresh token/私钥文件 0600；bundle 解密在内存；不写明文私钥日志。
- 证书私钥落盘是 TLS 运行所需；目录 0700；备份加密。
- 生产禁止 `InsecureSkipVerify`；自签名仅 dev，启动打 warning。

### 7.3 边界防护清单

- 未知 Host/禁用隧道：404，不回显内部信息。
- Host/SNI 不一致：421；Host 含端口/大写/尾点先规范化再比较。
- 请求 header 32 KiB、body 64 MiB、并发/速率上限。
- 不接受 `CONNECT`、绝对 URI、`Upgrade` 到非 WebSocket。
- origin 连接只由客户端配置决定；可选 `allowed_origins` 白名单（默认
  `127.0.0.1`/`::1`/Unix socket/私网，拒绝公网目标以防被当跳板）。
- 管理面只监听 Unix socket/loopback；不随公网 listener 暴露。
- 证书/Token 文件权限检查失败拒绝启动（`doctor` 同样检查）。
- CI secret scan（gitleaks 可选）+ 日志关键字扫描（`token`/`BEGIN PRIVATE KEY`）。

---

## 8. 可观测性与运维

### 8.1 日志

`slog` JSON，字段固定：

```text
ts, level, component, request_id, client, session, tunnel, host, method, path,
status, bytes_in, bytes_out, duration_ms, remote_ip, transport, error_code
```

- 默认不记录 query（可能含 token）；需要时 `redact_query=true` 只保留 key。
- 不记录 Authorization/Cookie/Set-Cookie/token/私钥。
- 每条公网请求一条 access log；控制面连接/断开/重连各一条。

### 8.2 指标

```text
quicktunnel_build_info{version,go}
quicktunnel_sessions_active{transport}
quicktunnel_streams_active{tunnel}
quicktunnel_requests_total{tunnel,status}
quicktunnel_request_duration_seconds{tunnel,status}   # histogram
quicktunnel_bytes_total{direction,tunnel}
quicktunnel_quic_handshake_errors_total{reason}
quicktunnel_client_reconnects_total{client}
quicktunnel_cert_expiry_seconds{host}
quicktunnel_cert_reload_total{result}
quicktunnel_usage_dropped_total
quicktunnel_db_busy_total
```

`/metrics` 默认 `127.0.0.1:9109`；需要远端抓取时显式改 bind + 防火墙。

### 8.3 健康与自检

- `/healthz`：进程存活（admin/loopback）。
- `/readyz`：DB 可写、证书至少一份有效、listener 已起；不泄露细节。
- `quicktunnel doctor`：
  1. 配置解析/权限/目录；
  2. DNS：base_domain、control_host、wildcard 解析；
  3. TCP 443 / UDP 443 可达性（客户端）；
  4. TLS 证书链、SAN、到期天数（服务端）；
  5. token 校验（只发 Hello，不建数据流）；
  6. certwarden 可达性/agent 状态；
  7. SQLite `PRAGMA integrity_check`；
  8. 时钟偏差（NTP 建议 <30s）。

### 8.4 容量假设（MVP）

- 2 vCPU / 4 GiB / 40 GiB 盘可承载 ~500 并发流、~1000 小请求/s（待 W-15 基线修正）。
- 内存 ≈ 每 session 1–2 MiB + 每流 64 KiB 缓冲；流上限是主要约束。
- SQLite 只写元数据；用量 30d 约数十 MB～数百 MB，按实际请求量估算。
- 证书轮换/备份是磁盘 I/O 峰值来源；避开流量高峰。

---

## 9. 测试策略与 CI 矩阵

### 9.1 测试层次

| 层级 | 内容 | 工具/方法 |
| --- | --- | --- |
| 单元 | `wire` 帧编解码/长度边界/非法类型；Host 规范化（端口/尾点/大写/IP/IDN）；slug/保留名；token 生成/哈希/轮换；router；header 清洗；错误映射；退避/jitter | `go test`、表驱动、`t.TempDir`、fake clock/rand、fuzz |
| 存储 | 空库迁移、约束（hostname 唯一、FK）、token 吊销、usage 批量/丢弃、保留清理、`VACUUM INTO`、并发读写 | `modernc` 临时 DB；`-race` |
| 传输 | QUIC loopback 握手、流开/关、半关闭、RESET、流控、空闲超时、连接迁移（模拟）、h2 备传输 | 自签名证书 + `127.0.0.1:0`；`transport/mem` |
| 代理集成 | GET/POST/大 body/streaming/SSE/WebSocket(h1)/trailer/取消/慢客户端/并发 100 流/413/502/504 | `httptest` origin + 进程内 server/client |
| e2e | 真二进制：server+client+origin；curl 经公网端口；TLS 校验；未知 Host 404；杀客户端→502→重连恢复；token 吊销；服务端重启；证书热切换 | `test/e2e` + `go build` 临时目录 + `curl --resolve/--cacert` |
| 混沌 | UDP 被封→h2 回退；丢包/延迟（Linux `tc netem`）；网络切换；半开连接；磁盘满/DB 只读 | 手动/nightly；CI 跳过需特权的用例 |
| 安全 | Host 注入、绝对 URI、CL+TE、路径穿越、超长 header、token 重放、吊销后旧 token、子域抢占、XFF 伪造、origin 越界、日志扫描 | 单元 + e2e + `gitleaks`/`govulncheck` |
| 性能 | 单流吞吐、100/1000 并发小请求 p50/p95/p99、内存/session、握手/重连开销 | `go test -bench`、`hey`/`ghz`；W-15 记录 `docs/benchmarks.md` |

### 9.2 确定性要求

- 时间通过 `Clock` 接口注入；测试不 sleep 等真实退避，用 fake clock/timer。
- 随机 token/ID 通过 `Rand` 接口；测试用固定 seed 或断言格式而非具体值。
- 网络测试只绑 `127.0.0.1:0`；不依赖公网（e2e 真实 VPS 除外）。
- 文件测试用 `t.TempDir()`；不写用户主目录。
- QUIC 测试允许少量超时抖动；用 `Eventually` 轮询状态，不用固定 sleep。

### 9.3 三平台 CI 矩阵

| Job | Runner | 内容 | 说明 |
| --- | --- | --- | --- |
| `linux` | ubuntu-latest | `go build ./...`、`go vet ./...`、`go test -race -count=1 ./...`、`go test -tags=e2e ./test/e2e/...`、gofmt 检查 | 完整单测+竞态+集成+e2e；缓存 Go module |
| `windows` | windows-latest | `CGO_ENABLED=0`；`go build ./...`、`go vet ./...`、`go test -count=1 ./...`；`quicktunnel doctor` 回环冒烟 | 不跑 race（避免 cgo 工具链）；验证路径/服务/Unix socket fallback |
| `android` | ubuntu-latest | `GOOS=android GOARCH=arm64 CGO_ENABLED=0 go build ./cmd/quicktunnel`；`GOOS=linux GOARCH=arm64 go build`；可选 qemu/Termux 冒烟 | 交叉编译必须过；Android 运行冒烟放 W-14 |
| `cross`（可选） | ubuntu-latest | `darwin/arm64`、`linux/arm64` 构建 | 发布矩阵用，不阻塞 MVP |

**硬性门：** 三平台 build/vet 必须过；Linux test/race 必须过；e2e 在 PR 上跑
（可用短超时），nightly 跑混沌/性能。

### 9.4 CI workflow 草案（W-02 落地）

```yaml
name: ci
on: [push, pull_request]
permissions:
  contents: read
jobs:
  linux:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with: { go-version-file: go.mod, cache: true }
      - run: test -z "$(gofmt -l .)"
      - run: go build ./...
      - run: go vet ./...
      - run: go test -race -count=1 ./...
      - run: go test -tags=e2e -count=1 ./test/e2e/...
  windows:
    runs-on: windows-latest
    env: { CGO_ENABLED: "0" }
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with: { go-version-file: go.mod, cache: true }
      - run: go build ./...
      - run: go vet ./...
      - run: go test -count=1 ./...
  android:
    runs-on: ubuntu-latest
    env: { CGO_ENABLED: "0" }
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with: { go-version-file: go.mod, cache: true }
      - run: GOOS=android GOARCH=arm64 go build ./cmd/quicktunnel
      - run: GOOS=linux GOARCH=arm64 go build ./cmd/quicktunnel
      - run: GOOS=windows GOARCH=amd64 go build ./cmd/quicktunnel
```

### 9.5 W-01 验收清单

- [x] 覆盖 issue #1 的全部交付项：模块划分、Go 接口草案、关键算法/协议裁决、
      SQLite schema、测试策略、三平台 CI 矩阵、D1–D3 复核。
- [x] 明确 MVP 非目标与安全边界（尤其“服务端可见明文”）。
- [x] 协议有完整生命周期：握手、心跳、请求/响应、取消、错误、重连、优雅退出。
- [x] 证书路径可落地：certwarden agent、bundle 校验/解密、原子热切换、失败回退。
- [x] 存储 schema 可执行：约束、索引、迁移、保留、备份/恢复。
- [x] 测试可执行：单元/集成/e2e/混沌/安全/性能 + CI 矩阵。
- [x] 本文不含实现代码；W-02 可按 §4/§6/§9 直接搭骨架。

### 9.6 W-15 性能基线（先定指标，后填数）

| 指标 | 目标（初稿） | 方法 |
| --- | --- | --- |
| 单流大文件吞吐 | ≥ 80% 直连带宽（同 VPS 回环/近端） | `curl`/`iperf` 对照 |
| 100 并发小请求 p95 额外延迟 | ≤ 30 ms（同区域） | `hey` 直连 vs 隧道 |
| 1000 并发流建立 | 无错误，内存 ≤ 2 GiB | 压测 + `pprof` |
| 重连恢复 | ≤ 15 s（指数退避上限内） | 杀客户端/网络切换 |
| 证书热切换 | 0 失败请求（在途连接不中断） | 轮换演练 |
| 24h 稳定性 | 无 goroutine/内存泄漏 | `pprof`/metrics 对比 |

数字在真实 VPS + 域名后由 W-15 修正并写入 `docs/benchmarks.md`；本文只锁定方法和门槛。

---

## 10. 工作包拆分与骨架指引

| 工作包 | 内容 | 依赖 | 对应本文 |
| --- | --- | --- | --- |
| **W-02** | 骨架：Go module、`cmd`、config、SQLite migrations、transport/wire 接口、files 证书源、health、CI | W-01 | §4、§6、§9 |
| W-10 | 隧道协议：wire 帧、QUIC transport、Hello/心跳、数据流、h2 备传输、重连 | W-02 | §4.2–4.3、§5 |
| W-11 | 服务端：公网 TLS ingress、router、proxy、certwarden agent、admin CLI/API | W-02/W-10 | §3、§5.5–5.8、§7 |
| W-12 | 客户端：config、本地 origin 转发、static/nexus discovery、重连 | W-10 | §4.8、§5.9 |
| W-13 | 访问控制：token 生命周期、轮换/吊销、限流、配额、审计 | W-11 | §5.7、§6、§7 |
| W-14 | Windows/Android：服务/前台、路径、UDP、Termux 冒烟 | W-12 | §9.3、§7.1 |
| W-15 | e2e + 吞吐基线：真实 VPS/域名/certwarden、`benchmarks.md` | W-10…W-14 | §9.1、§9.6 |

**W-02 骨架完成定义（建议）：**

1. `go mod init github.com/medivhc/quicktunnel`，Go 1.23+，`CGO_ENABLED=0`。
2. `cmd/quicktunnel` 子命令可运行：`server`/`client` 加载配置并起 health；`doctor`/
   `version` 可用。
3. `internal/wire` 类型 + 帧编解码 + 单测；`internal/transport` 接口 + `mem` 实现。
4. `internal/store` 迁移 + `clients/tunnels/tokens` CRUD + 单测。
5. `internal/certs/files` 读 PEM + `GetCertificate` + 单测；certwarden 只留接口/空实现。
6. `internal/router` Host 规范化 + 内存表 + 单测。
7. `.github/workflows/ci.yml` 三平台矩阵；`docs/PLATFORMS.md` 初稿。
8. `go build ./... && go vet ./... && go test ./...` 全绿；分支推送。

---

## 11. 风险与开放问题

### 11.1 风险

| 风险 | 影响 | 缓解 |
| --- | --- | --- |
| UDP/443 被企业/移动网络封锁 | QUIC 连不上 | h2 备传输 + 10m 粘滞；`doctor` 检测；文档告知 |
| quic-go API/行为随版本变化 | 升级成本 | W-02 锁版本；接口隔离；升级只改 `transport/quic` |
| certwarden W-12/W-13 未就绪 | 证书路径阻塞 | `CertSource` 抽象；files/selfsigned 开发；W-15 前完成联调 |
| base domain 无 DNS API，wildcard 签发受限 | 无法自动续期 wildcard | 用手动 DNS/委托 acme-dns；或退化为 per-host HTTP-01（需 80 端口） |
| 服务端可见明文 | 隐私/合规顾虑 | 明确写进文档；应用层 E2E；V2 TLS 透传 |
| WebSocket over h2 不支持 | 部分客户端失败 | 文档限制；浏览器 WS 通常走 h1；V2 RFC 8441 |
| Android 后台限制 | 客户端掉线 | 前台服务/wake lock；断线重连；不承诺永久常驻 |
| SQLite 单写者成为瓶颈 | 高流量下用量写入延迟 | 热路径不查库；异步批量；队列满可丢；必要时用量转 NDJSON 文件 |
| 单 VPS SPOF | 全站不可用 | D3 接受；systemd 重启；备份/恢复；V2 多入口 |
| 滥用/攻击 | 资源耗尽/声誉 | 限流、体积/并发上限、token 吊销、上游清洗；MVP 不承诺抗 DDoS |
| 时钟偏差 | 证书/token 校验失败 | NTP/chrony 要求；±120s 容差；doctor 检查 |
| IPv6/双栈差异 | 部分用户不可达 | 监听双栈；DNS AAAA 测试；W-15 覆盖 |

### 11.2 开放问题（W-02 前需确认）

1. **D3 是否按本文建议定稿？**（单 VPS/单进程/SQLite/无 HA）
2. **base_domain 与 DNS 提供商？** wildcard 是否可用？certwarden 是否已有该域名 grant？
3. **自定义域名（CNAME）是否进 MVP？** 本文按 V2 处理。
4. **是否需要原始 TCP 转发（SSH/RDP）？** 若需要，协议要加 target/port，W-10 范围变化。
5. **certwarden agent 的 enroll/grant 由谁创建？** quicktunnel 是否复用现有 agent 还是专用 agent？
6. **nexus 服务发现的机器接口是什么？** `nexus` CLI JSON、状态文件还是 HTTP API？
7. **“服务端可见明文”是否可接受？** 若不可接受，TLS 透传要提前到 W-10。
8. **公网 HTTP/3 是否必须？** 本文按不做处理。
9. **Android 交付形态：** Termux 脚本、APK、还是仅交叉编译产物？
10. **是否需要每隧道源 IP allowlist/基础认证？** 本文只留扩展点。

---

## 附录 A：配置示例

### A.1 服务端 `server.json`

```json
{
  "role": "server",
  "data_dir": "/var/lib/quicktunnel",
  "public_addr": ":443",
  "public_udp": ":443",
  "http_addr": ":80",
  "admin_addr": "unix:///run/quicktunnel/admin.sock",
  "base_domain": "t.example.com",
  "control_host": "ingress.t.example.com",
  "tls": {
    "source": "certwarden",
    "cert_dir": "/var/lib/quicktunnel/certs",
    "min_version": "1.3"
  },
  "certwarden": {
    "url": "https://warden.certwarden.nexus:8443",
    "agent_name": "quicktunnel-vps-1",
    "enroll_token_file": "/etc/quicktunnel/enroll.token",
    "state_file": "/var/lib/quicktunnel/certwarden-agent.json",
    "manage_domains": ["t.example.com", "*.t.example.com"],
    "refresh_interval": "6h",
    "renew_before": "504h"
  },
  "limits": {
    "max_sessions": 1024,
    "max_streams_per_session": 256,
    "max_streams_per_tunnel": 128,
    "max_request_body": 67108864,
    "idle_timeout": "90s",
    "response_header_timeout": "30s"
  },
  "quic": { "max_idle_timeout": "60s", "keepalive": "20s" },
  "fallback": { "enabled": true, "transport": "h2", "sticky": "10m" },
  "log": { "level": "info", "format": "json" },
  "metrics": { "listen": "127.0.0.1:9109" }
}
```

### A.2 客户端 `client.json`

```json
{
  "role": "client",
  "server": {
    "url": "https://ingress.t.example.com:443",
    "quic": true,
    "fallback": "h2",
    "token_file": "/etc/quicktunnel/client.token",
    "server_name": "ingress.t.example.com"
  },
  "tunnels": [
    {
      "slug": "nexus-ui",
      "origin": "http://127.0.0.1:7420",
      "preserve_host": true
    },
    {
      "slug": "agent-runtime",
      "origin": "http://127.0.0.1:8080",
      "preserve_host": true,
      "max_body_bytes": 16777216
    }
  ],
  "discovery": { "mode": "static" },
  "reconnect": { "min": "1s", "max": "30s", "jitter": 0.2 },
  "log": { "level": "info", "format": "json" }
}
```

说明：`origin` 只允许 loopback/私网/Unix socket（默认策略）；要访问其他地址需显式
`allowed_origins`。token 不进配置文件。

---

## 附录 B：协议消息示例

### B.1 请求 HEAD

```json
{
  "version": 1,
  "request_id": "req_01j...",
  "method": "GET",
  "scheme": "https",
  "host": "nexus-ui.t.example.com",
  "path": "/api/status?full=1",
  "header": {
    "Accept": ["application/json"],
    "User-Agent": ["curl/8.5.0"]
  },
  "remote_addr": "203.0.113.7:51234",
  "started_at": "2026-12-13T02:30:00Z"
}
```

### B.2 响应 HEAD

```json
{
  "status": 200,
  "header": {
    "Content-Type": ["application/json"],
    "Cache-Control": ["no-store"]
  }
}
```

### B.3 END + trailer

```json
{"trailers":{"grpc-status":["0"],"grpc-message":[""]}}
```

### B.4 错误

```json
{"type":6,"id":2,"body":{"code":"unavailable","message":"tunnel offline","retry_after_ms":5000}}
```

---

## 附录 C：与 frp/cloudflared 的对照

| 维度 | quicktunnel | frp | cloudflared |
| --- | --- | --- | --- |
| 定位 | 自托管公网 HTTPS 入口 | 自托管通用内网穿透 | Cloudflare 托管隧道 |
| 客户端→服务端传输 | QUIC 主 + h2 备 | TCP + yamux（常见） | QUIC（自有协议） |
| 公网 TLS | 服务端终止，certwarden 证书 | 手工/插件证书 | Cloudflare 边缘证书 |
| 路由 | Host/SNI → 预绑定隧道 | 端口/子域/自定义 | 主机名/路径 |
| 协议范围 | HTTP(S)（MVP） | TCP/UDP/HTTP 等 | HTTP/TCP/SSH 等 |
| 多租户/计费 | 不做 | 不做 | 有 |
| HA | 不做（单 VPS） | 可多节点 | 全球边缘 |
| 本设计取舍 | 用 QUIC 原生流 + 证书自动化，换取简单和移动友好 | 通用但配置重 | 强但依赖 SaaS |

---

## 附录 D：参考资料

- `docs/coordinator/00-overview.md`（阶段/D1-D2）
- certwarden 仓库的 `docs/DESIGN.md`（agent API、bundle、PoP、证书仓库）
- RFC 9114（HTTP/3）、RFC 9113（HTTP/2）、RFC 9000（QUIC）
- quic-go 文档：<https://quic-go.net/docs/>
- frp：<https://github.com/fatedier/frp>
- cloudflared：<https://github.com/cloudflare/cloudflared>
