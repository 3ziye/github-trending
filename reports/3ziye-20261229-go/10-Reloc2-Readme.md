# Reloc (SSL By Pass)

基于 **CVE-2026-114015 畸形叶证书绕过** 与 **Apple 网络定位（`/clls/wloc`）响应改写** 的独立 Go 代理工具，纯标准库实现，无第三方依赖。

- **HTTP CONNECT 代理**（默认 `0.0.0.0:8463`）：仅对 5 个 Apple 定位域名执行 MITM，其余流量直接隧道透传；
- **Web 选点页与设置 API**（默认 `0.0.0.0:8464`）：地图选点、地点搜索、精度与随机扰动、查询与清除；
- **零客户端证书**：iPhone 无需安装 CA 描述文件，无需代理工具开启 MITM；
- **多端兼容**：支持 Wi‑Fi 手动代理、Surge / Loon / Egern / Stash / Shadowrocket / Quantumult X 分流（含 Tailscale），以及 Linux 透明模式。

> [!WARNING]
> 仅限用于你拥有或获明确授权的设备与网络。使用前请先确认下方「适用范围」。

## 适用范围

| 系统版本 | 可用性 |
| --- | --- |
| 未修复 CVE-2026-114015 的 iOS / iPadOS（如 iOS 26.x、27.0–27.3 及更早） | ✅ 已实测 |
| 已修复版本：iOS / iPadOS **27.3.1**、**18.7.13**、**17.7.12** 及之后（含对应 macOS） | ❌ 不可用（TLS 握手会被拒绝） |
| 未修复 CVE 的 macOS（本机实测验证） | ✅ 已实测 |

- 仅修改 **Wi‑Fi / 基站网络定位**（`gs-loc` 返回值），**不是 GPS 硬件定位**；室外 GPS 信号强时仍会回到真实位置。
- 该工具利用系统证书解析漏洞进行 MITM，不是“破解证书固定”；已修复系统无法通过配置绕过。
- 仅拦截下列 5 个域名，且仅改写 `/clls/wloc` 的 HTTP `200` 响应，其余路径原样透传：

```text
gs-loc.apple.com
gs-loc-cn.apple.com
gsp-ssl.ls.apple.com
bluedot.is.autonavi.com
bluedot.is.autonavi.com.gds.alibabadns.com
```

## 快速开始

需要 **Go 1.22+**。

```sh
go build -o reloc-revived .
go test ./...
./reloc-revived
```

如部署在常在线的 Linux VPS / NAS / 树莓派 / 软路由上，可直接交叉编译：

```sh
GOOS=linux GOARCH=amd64 go build -o reloc-revived-linux-amd64 .
GOOS=linux GOARCH=arm64 go build -o reloc-revived-linux-arm64 .
```

默认监听：

- `0.0.0.0:8463`：代理端口（透明模式下为 TLS 监听端口）
- `0.0.0.0:8464`：选点页与设置 API 端口

## 使用方式

### 方式一：iPhone Wi‑Fi 手动代理

1. 确保 iPhone 与运行 `reloc-revived` 的设备处于同一 Wi‑Fi（关闭 VPN / iCloud 专用代理）。
2. **设置 → Wi‑Fi → (i) → 配置代理 → 手动**：
   - 服务器：运行设备的局域网 IP（见启动日志）
   - 端口：`8463`
   - 认证：关闭
3. Safari 打开 `http://<局域网 IP>:8464/`（或 `http://reloc.setup/`，**必须用 http**）。
4. 选点、按需设置精度（米）与扰动半径（米，`0` 为关闭），点击 **「储存到设备」**。
5. **刷新定位**：关闭「定位服务」→ 开启飞行模式（确认 **Wi‑Fi 与蓝牙均关闭**）→ 等约 10 秒 → 关闭飞行模式 → 等待代理恢复 → 重新开启「定位服务」。
6. 用完后把「配置代理」改回关闭；点击 **「清除 / 恢复真实定位」** 可立即恢复原样透传。

### 方式二：代理软件分流 + Tailscale（推荐，支持蜂窝网络）

服务端 `reloc-revived` 只是标准 HTTP CONNECT 代理。通过代理软件内置的 Tailscale 能力，iPhone 可在 Wi‑Fi 和蜂窝网络下无缝访问 Mac / VPS / 软路由上的 `reloc-revived`。

#### Surge 配置步骤

1. **启动服务**：在 Mac / 服务器上运行 `./reloc-revived`（监听 `0.0.0.0:8463` 与 `0.0.0.0:8464`）。
2. **（仅跨网络 / 蜂窝网络）开启服务端入站**
   - 若服务端直接运行**官方 Tailscale**，天然支持入站，跳过此步；
   - 若服务端使用 **Surge Mac 内置 Tailscale**，在对应 `[Tailscale ...]` 段添加 `allow-peer-access = true`，并在 `[Rule]` 顶部添加 `IP-CIDR,<Tailscale IP>/32,DIRECT,no-resolve`。
3. **在 iPhone `[Proxy]` 添加上游策略**
   - 同一局域网直连（实际使用时将 `0.0.0.0` 替换为可访问的局域网 IP）：
     ```ini
     RELOC-Revived = http, 0.0.0.0, 8463
     ```
   - Tailscale 跨网络访问（Wi‑Fi / 蜂窝通用）：
     ```ini
     RELOC-Revived = http, <Tailscale IP>, 8463, underlying-proxy=Tailscale
     ```
4. **添加分流规则**（二选一）
   - 安装并启用 [`surge/reloc-revived.sgmodule`](surge/reloc-revived.sgmodule)；
   - 或在 iPhone `[Rule]` 顶部手动添加 5 条 `DOMAIN` 规则，策略指向 `RELOC-Revived`。
5. **清理冲突配置**：停用旧的同类定位模块，确保 `[MITM] hostname` 不包含上述 5 个域名，并将 iPhone Wi‑Fi 手动代理改回 **关闭**。
6. **选点与验证**：Safari 打开 `http://0.0.0.0:8464/`（替换为实际 IP；Tailscale 方案用 `http://<Tailscale IP>:8464/`）保存坐标并刷新定位。在 `reloc-revived.log` 中看到 `使用畸形证书 MITM` 与 `RELOC 已改写` 即为生效。

详细 Tailscale 参数、排查命令与安全说明见 [`surge/README.md`](surge/README.md)。

#### 其他 iOS 代理软件兼容性

只要客户端满足 **① 内置 Tailscale** 且 **② 支持将 HTTP 代理经 Tailscale 发出**，即可直接复用同一个服务端（服务端无需任何改动）。

| 客户端 | 内置 Tailscale（出站） | 链式代理参数 | 服务端入站开关（仅作被访问端时） | 能否复刻 |
| --- | --- | --- | --- | --- |
| **Surge** | ✅ 原生 `tailscale` 策略 | `underlying-proxy` | `allow-peer-access = true` | ✅ |
| **Loon** | ✅ 3.5.4+ 原生 `tailscale` 节点 | `[Proxy Chain]`（`入口, 出口`） | `allow-inbound=true` | ✅ |
| **Egern** | ✅ 1.30.0+ / 2.22.0+ 原生 Tailscale | `prev_hop` | 支持入站（默认关） | ✅ |
| **Stash** | ✅ 3.4.1+ 原生 `type: tailscale` | `dialer-proxy` | `accept-inbound: true` | ✅ |
| **Shadowrocket** | ✅ 2.2.91+ / 2.2.92+ 内置 Tailscale | 「代理通过」/ `chain` | 未见明确入站开关（建议仅作手机端） | ✅（仅作发起端） |
| **Quantumult X** | ✅ 1.10.0 (978)+ TestFlight 内置 Tailscale | 规则加 `via-interface=%TUN%` | —（仅作发起端） | ✅（1.10.0+ TF，见 [#1](https://github.com/Reukix/Reloc2/issues/1)） |

> [!TIP]
> **关于入站**：流量方向固定为 `iPhone（出站） → 服务端（入站）`。**iPhone 端永远不需要开启入站**；只有运行 `reloc-revived` 的那一端才需要入站（建议直接使用官方 Tailscale，或按上表开启对应开关）。

其他客户端核心写法示例：

- **Loon**：
  ```ini
  [Proxy]
  Tailscale = tailscale, hostname=loon-ios
  RELOC-HTTP = http, <Tailscale IP>, 8463

  [Proxy Chain]
  RELOC-Revived = Tailscale, RELOC-HTTP
  ```
- **Egern**：
  ```yaml
  proxies:
    - name: RELOC-Revived
      type: http
      server: <Tailscale IP>
      port: 8463
      prev_hop: "Tailscale"
  ```
- **Stash**：定义 `type: tailscale` 节点后，在 HTTP 代理节点上配置 `dialer-proxy: <Tailscale 节点名>`。
- **Shadowrocket**：在设置中启用内置 Tailscale，添加指向 `<Tailscale IP>:8463` 的 HTTP 节点，并在「代理通过」中选择 Tailscale。
- **Quantumult X**：需 **1.10.0 (978)+ TestFlight**，在 **设置 → 其他设置 → VPN → Tailscale** 中开启并用 Auth Key 注册加入 tailnet（支持官方与自托管控制服务器）；在 `[server_local]` 添加指向 `<Tailscale IP>:8463` 的 HTTP 节点（如命名为 `RELOC-Revived`）。**关键**：QX 内置 Tailscale 挂在 TUN 的 IP 层，而上游代理出站连接默认绕过 TUN，因此需在 `[filter_local]` 分流规则末尾加上 `via-interface=%TUN%` 强制送回 TUN 以进入 Tailscale 隧道（参考 [#1](https://github.com/Reukix/Reloc2