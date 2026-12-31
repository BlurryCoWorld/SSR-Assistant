# SSR-Assistant — Shadowrocket 流畅防卡顿分流配置

> **当前版本：`v1.2.3` (2026-12-31)** ｜[版本记录 / Changelog](#五版本记录--changelog) ｜[GitHub Releases](https://github.com/BlurryCoWorld/SSR-Assistant/releases)

面向 iOS Shadowrocket（小火箭）的轻量、稳定、零误杀分流配置库：解决官方 `default.conf` 的网页卡顿、微信转圈、单节点死绑、AI 地区报错（送中）与局域网异常，同时严控规则体积以适配 iOS Network Extension 50 MB 内存限制。

---

## 一、一分钟上手（给朋友的通用版 `universal.conf`）

### 1. 复制远程配置链接
```text
https://cdn.jsdelivr.net/gh/BlurryCoWorld/SSR-Assistant@main/universal.conf
```
> *备用镜像*：若首次未开代理时运营商拦截了 `cdn.jsdelivr.net`，可先用 `https://fastly.jsdelivr.net/gh/BlurryCoWorld/SSR-Assistant@main/universal.conf` 完成首次下载（启用后配置内置 `update-url` 会自动切回可即时清缓存的 `cdn.jsdelivr.net`）。

### 2. 为什么比小火箭自带 `default.conf` 快得多、稳得多？
- **屏蔽代理侧 QUIC（`block-quic = all-proxy`）**：避免国内运营商限速/丢弃 UDP 443 导致 YouTube、Google 及海外网页首屏转圈卡死，同时不影响国内直连 QUIC。
- **关闭残缺 IPv6（`ipv6 = false`、`prefer-ipv6 = false`）**：根治运营商/路由器半残 IPv6 引发的 AAAA 查询超时与「微信转圈」。
- **精简 2 路国内 DNS 竞速**：阿里 DoH（`https://dns.alidns.com/dns-query`）+ `223.5.5.5` 轻量竞速（`system` 兜底），减少蜂窝唤醒功耗，并开启 `dns-direct-fallback-proxy`、`private-ip-answer`、`always-real-ip` 与 `tun-excluded-routes`，兼顾秒开与银行 App / Wi-Fi 认证页 / 局域网兼容。
- **省电全自动测速灾备**：不再死绑首页单个节点；主测速与 AI 组每 30 分钟（`1800s`）、5 大地区备用组每 60 分钟（`3600s`）自动在所有已导入机场的 IPv4 节点中择优切换（`tolerance=100ms` 减少无谓抖动重连，兼容任意机场的简繁中文、英文、缩写、国旗 emoji 与常见城市命名）。
- **AI & Google 防送中**：ChatGPT、Claude、Gemini、NotebookLM、Perplexity、Cursor、Grok、Copilot 及 Google 核心搜索自动走美/日/新干净池，严格避开香港/澳门/中国大陆/台湾节点；YouTube、Google Play 等大流量则自动分流回低延迟高速节点。
- **纯净零误杀**：不内置激进广告拦截、不开启 MITM 解密，不破坏银行、支付、Apple 证书校验或常规 App 正常功能。

### 3. iPhone 导入步骤
1. 打开 Shadowrocket → 底部切到 **「配置」**。
2. 点击右上角 **`+`** → 粘贴上方 `universal.conf` 链接 → 点击 **「下载」**。
3. 在「远程文件」中找到刚下载的 `universal.conf` → 点击它 → 选择 **「使用配置」**。
4. 点击该配置右侧的 **`ⓘ`** → 进入 **「规则集 URL」**，确认所有远程规则集均显示 **✅**（如首次拉取时尚未开代理导致个别 **❎**，先开启开关连接几秒，再回到配置点击 **「编译配置」** 即可全部变为 ✅）。

### 4. 必调 4 项 App 设置（决定是否真正生效）
1. **首页 → 全局路由**：务必选 **`配置`（Config）**（选「代理」会绕过所有分流与策略组）。
2. **设置 → 延迟测试方法**：改为 **`CONNECT`**（真实 HTTP 握手测速，比 TCP Ping 更准）。
3. **设置 → 按需连接 → 始终开启（Always On）**：建议打开，防止 iOS 后台回收内存导致断连。
4. **设置 → 自动更新 → 配置**：打开（建议 `1`～`7` 天），后续自动同步配置本体与远程规则集。
   - *WebRTC / 远程控制 / 音视频通话提示*：建议同时开启 **设置 → UDP → 启用转发 = 开**，并在常用节点详情页确认 **UDP 转发 = 开**，避免 WebRTC ICE / TURN 协商卡顿。

> **版本提醒**：如果你的机场节点使用了 **`AnyTLS`** 协议（常见于新款机场的美国/新加坡/日本线路），建议将 Shadowrocket 更新至 **`v2.2.81` 及以上**（支持 AnyTLS 且修复了旧版 AnyTLS 连接池与 gRPC 空闲挂起问题）。

---

## 二、版本对比（`universal.conf` vs `personal.conf`）

| 对比维度 | `universal.conf`（通用朋友分享版，推荐大多数人） | `personal.conf`（个人极简电信定制版） |
| --- | --- | --- |
| **订阅链接** | `https://cdn.jsdelivr.net/gh/BlurryCoWorld/SSR-Assistant@main/universal.conf` | `https://cdn.jsdelivr.net/gh/BlurryCoWorld/SSR-Assistant@main/personal.conf` |
| **适用人群** | **任意机场、任意运营商**（电信 / 联通 / 移动均可），拿来即用 | **中国电信**宽带/手机卡用户 + 极简低耗电偏好 + 可选 `GCP-TW` 自建节点 |
| **自动测速范围** | `♻️ 自动测速`：覆盖全部已导入机场的所有 IPv4 节点（保留移动/联通/电信，`timeout=2s`） | `♻️ 自动测速-低延迟`：精选 **18 个**高活性港/台/日/新电信/低延迟/Tomorin 线路（剔除死节点、高延迟日本 VLESS 与移动/CMI，`timeout=2s`）；手动 5 地区组保留全量活性非移动节点作备用 |
| **AI 策略池** | `🤖 AI 服务` → `🛡️ AI 自动择优`（美 / 日 / 新干净池，`timeout=3s`，完整覆盖 Gemini/NotebookLM/Antigravity/Firebase 与辅助域名） | `🤖 AI & Google` → 默认直锁纯 2 节点 **`⚡ GCP-TW-专享`**（`url-test, timeout=4s, tolerance=50ms`，零机场劫持风险，5GA 下自动在 `GCP-TW-Hy2` / `GCP-TW-Reality` 间择优）+ 备用 **`🛡️ AI-自动择优`**（5/5 稳定美国电信节点，未导入自建 `GCP-TW` 的用户请选 `universal.conf` 或在策略组切至 `🛡️ AI-自动择优`） |
| **大流量隔离 / 额度保护** | YouTube、OS 下载与 Photos 大流量走高速普通节点；iOS 控制/推送/Firebase/Google 辅助域名统一留在 AI 池防香港送中 | 同左 + 150 GiB GCP 额度保护盾：`googleusercontent.com` / `storage.googleapis.com` / `firebasestorage.googleapis.com` 分流至 5/5 稳定美国电信 **`🛡️ AI-自动择优`**（零 GCP 消耗 + 零香港送中 + 彻底剔除波动日本节点），仓库本身零密钥 |
| **测速与 DNS 功耗** | 主组 `1800s` / 地区组 `3600s`、`timeout=2s/3s`、`tolerance=100ms`、2 路阿里 DoH + UDP | 进一步降耗：活跃探测节点由 38 降至 **25 个**（`18 + 2 + 5`），5GA 零误超时 |
| **策略组数量** | **14 个**（极简清晰：总入口、自动测速、AI 2 组、5 地区、流媒体、Telegram、Apple、Microsoft、漏网之鱼） | **17 个**（额外包含 `⚡ GCP-TW-专享`、`📺 台湾流媒体`、`📺 BiliBili`；已移除易被 5GA 劫持的混合组） |
| **额外直连 / 隐私** | 通用局域网、OneDrive/P2P 直连，零广告拦截 | 同左，另加 `*.local` / `*.home.arpa` 系统解析，零敏感信息 |

---

## 三、更新配置与 jsDelivr 缓存即时刷新

本仓库通过 `cdn.jsdelivr.net` 分发配置，并在 `[General]` 中启用了对应的 `update-url`（`purge.jsdelivr.net` 可即时失效 `cdn.jsdelivr.net` 缓存；若首次无代理下载受阻，也可临时改用 `fastly.jsdelivr.net` 镜像）：

1. 直接在 GitHub 网页端或本地 `git push` 修改 `universal.conf` / `personal.conf`。
2. 因 jsDelivr CDN 有默认缓存，如需**立即生效**，推送后在浏览器点开对应的缓存刷新链接（返回 `{"status":"finished"}` 即已清缓存）：
   - 刷新通用版：`https://purge.jsdelivr.net/gh/BlurryCoWorld/SSR-Assistant@main/universal.conf`
   - 刷新个人版：`https://purge.jsdelivr.net/gh/BlurryCoWorld/SSR-Assistant@main/personal.conf`
3. 在 iPhone Shadowrocket「配置」页点击对应配置文件 → **「更新」**（或等待自动更新周期拉取）。

---

## 四、常见问题（FAQ）

### 1. 如何临时强制使用首页选中的单个节点？
Shadowrocket 首页勾选的节点只控制内置的 `PROXY` 策略，不影响策略组自动择优。如果某次想临时强制走首页高亮的某个特定节点，在首页下滑打开「策略组」，将 **`🔰 节点选择`**（或 **`🤖 AI 服务`** / **`🤖 AI & Google`**）切到 **`PROXY`** 即可；用完切回自动测速组恢复自动择优。

### 2. 切完配置后，Gemini / ChatGPT / NotebookLM 仍提示「当前地区不支持」怎么办？
如果此前曾经用香港节点打开过对应 App 或网页，本地可能缓存了受限地区标记：
1. 确认 Shadowrocket 已开启、全局路由为 **`配置`**，且 AI 策略组当前选中的是美/日/新节点。
2. **完全上滑杀掉** Gemini / ChatGPT / Google / 浏览器后台。
3. 浏览器中如仍报错，清理对应站点的 Cookie 与网站数据（或先开无痕标签页验证）后重新打开即可。

### 3. 家里有软路由 / 旁路由，怎么在回家时自动暂停小火箭、出门自动开启？
在 Shadowrocket 进入 **「设置 → 按需连接（On Demand）」**：
1. 打开 **「按需连接」** 和 **「始终开启」**。
2. 在 **「排除无线局域网 / SSID」** 中填入家中旁路由的 Wi-Fi 名称（例如 `<你的旁路由Wi-Fi名>`）。
3. 设置后连上家中 Wi-Fi 会自动暂停小火箭避免双重代理，切换到 4G/5G 或外部 Wi-Fi 时自动秒连。

---

## 五、版本记录 / Changelog

本项目采用语义化版本（Semantic Versioning，`vX.Y.Z`），每次迭代会同步更新两个 `.conf` 文件头部版本号、本节更新日志与 GitHub Releases 标签；Shadowrocket 订阅 `@main` 链接即可自动平滑更新，无需手动更换 URL。

### v1.2.3 (2026-12-31)
- **修复 WebRTC / STUN ICE 协商卡顿（双版本，零额外耗电）**：
  - 移除 `[General]` 中的 `stun-response-ip = 1.1.1.1` 与 `stun-response-ipv6 = ::1`（原配置会伪造 STUN 候选地址，拖慢 Antigravity 远程控制 `rt.turns.goog` 及各类 WebRTC 音视频/远程连接协商）。
  - 在 Layer 2 显式列出 `DOMAIN-SUFFIX,turns.goog` 至 AI 策略组以提升规则可读性，并在文档补充开启「UDP 转发」提示。

### v1.2.2 (2026-12-31)
- **彻底解决 5GA 蜂窝网络下机场 `日本 C13` 劫持 `GCP-TW` 导致 Gemini Notebook 失败**：
  - **纯 2 节点 `⚡ GCP-TW-专享` 默认锁定（`personal.conf`，17 组）**：实测 3/4 机场日本电信 AnyTLS 节点虽通过 `generate_204`（~99ms）却直接失败 `notebook.google.com`，并在 5GA 蜂窝网络下凭 IEPL 低 ping 劫持混合组。本次彻底删除混合组 `🚀 GCP-TW-自动择优`（小火箭更新后自动无缝切至新默认），将 `⚡ GCP-TW-专享` 升级为纯 2 节点 `url-test`（`interval=1800, timeout=4, tolerance=50`），在 5GA 下自动于 `GCP-TW-Hy2` 与 `GCP-TW-Reality` 之间无感择优，杜绝任何机场劫持；无自建 `GCP-TW` 的用户请使用 `universal.conf` 或在 `🤖 AI & Google` 中手动选择 `🛡️ AI-自动择优`。
  - **`🛡️ AI-自动择优` 净化为 5/5 稳定美国电信池（`personal.conf`）**：剔除高频失败的机场日本 AnyTLS，仅保留 5 个 100% 稳定通过 Google AI / Notebook 实测的美国电信节点（`timeout=4`），同时服务于 `googleusercontent` / `storage.googleapis` / `firebasestorage` 零 GCP 额度分流与备用回退。
  - **封堵剩余 12 个香港送中辅助域名（双版本）**：将 `recaptcha.net`、`google.dev`、`withgoogle.com`、`g.co`、`goo.gl`、`app-measurement.com`、`google-analytics.com`、`crashlytics.com`、`googleapis.cn`、`google.cn`、`g.cn`、`gstatic.cn` 统一收口至 AI 策略组（并移除旧重复 `googleapis.cn` 规则）；`universal.conf` 的 `🛡️ AI 自动择优` `timeout` 微调至 `3s` 以适配 5G 唤醒。
  - **功耗继续下降**：`personal.conf` 活跃探测总数由 38 节点降至 **25 节点**（`18 + 2 + 5`）。

### v1.2.1 (2026-12-30)
- **彻底修复 iOS Gemini App「无法连接到 Google Notebook」及 `GCP-TW` 未命中问题**：
  - **无视首页排序稳定命中 `GCP-TW`（`personal.conf`）**：将 `🚀 GCP-TW-自动兜底`（`fallback` 易因订阅顺序卡死在波动的机场日本节点）升级为 **`🚀 GCP-TW-自动择优`**（`url-test`, `interval=1800, timeout=2, tolerance=30`），并移除负向前瞻中冗余的台湾/TW 排除项（兼容 `🇹🇼 GCP-TW-Hy2` 前缀）：~30ms `GCP-TW` 稳定胜出 ~135–225ms 日/美机场节点，未导入 `GCP-TW` 时仍自动择优并跳过失效节点；另增默认休眠的 **`⚡ GCP-TW-专享`**（`fallback`，仅匹配 `GCP-TW`）供一键锁定。
  - **消除 iOS Gemini / Notebook 跨区送中污染（双版本）**：将 `play.googleapis.com`（iOS Clearcut/Phenotype 地区资格校验）、`android.googleapis.com`、`mtalk.google.com`、`fonts.googleapis.com`、`fonts.gstatic.com`、`update.googleapis.com`、`drive.usercontent.google.com`（NotebookLM Drive 来源）统一收口至 AI 策略组，并显式补充 `notebooklm-pa.googleapis.com`、`tailwind-pa.googleapis.com`、`geller-pa.googleapis.com`、`robinfrontend-pa.googleapis.com`、`clientservices.googleapis.com`。
  - **媒体与存储分流升级（`personal.conf`）**：将 `googleusercontent.com`、`storage.googleapis.com`、`firebasestorage.googleapis.com` 由 13 节点 `🇯🇵 日本节点` 切至干净 9 节点 **`🛡️ AI-自动择优`**，兼顾零 GCP 额度消耗、零香港送中并避开高延迟/失效日本节点；YouTube、OS 下载与 Photos 大流量继续隔离在普通高速池。
  - **移除冗余 3 条件 `AND` QUIC 规则（双版本）**：统一依托 `[General]` 原生 `block-quic = all-proxy`，规避非官方 3 条件逻辑规则在 Shadowrocket 中的潜在解析边界问题。

### v1.2.0 (2026-12-25)
- **自建 `GCP-TW` 优先级集成（`personal.conf`，仓库零密钥架构）**：
  - 新增 **`🚀 GCP-TW-自动兜底`**（`fallback` 类型，`interval=1800, timeout=2`，无 `tolerance`）作为 `🤖 AI & Google` 默认出口：严格按首页顺序优先走本地导入的 `GCP-TW-Hy2` → 故障切 `GCP-TW-Reality` → 自动兜底 9 个日/美电信节点（即使手机未导入自建节点也零报错无缝回退）。
  - 保留 **`🛡️ AI-自动择优`**（纯 9 个日/美电信节点 `url-test`，严格排除 `GCP-TW`）作为手动备用项，默认休眠零额外耗电。
- **150 GiB GCP 额度保护盾（与家中旁路由 100% 对齐）**：
  - `personal.conf` 将 `googleusercontent.com`、`storage.googleapis.com`、`firebasestorage.googleapis.com` 定向分流至现有 `🇯🇵 日本节点`（复用 60 分钟地区池，零新增策略组、零 GCP 流量消耗、零香港送中）；`storage.cloud.google.com` 分流至 `🔰 节点选择`。
  - 双版本均将 `fonts.googleapis.com`、`fonts.gstatic.com`、`update.googleapis.com`、`mtalk.google.com` 分流至低延迟 `🔰 节点选择`（既不消耗 GCP 额度，又彻底避免 5G 直连超时）。

### v1.1.2 (2026-12-25)
- **修复 Antigravity / Google 原生 App 冷启动慢**：
  - 移除 Layer 1 的 `mtalk.google.com` / `fonts.googleapis.com` / `fonts.gstatic.com` / `update.googleapis.com` 强制 `DIRECT` 陷阱（实测 `mtalk.google.com` 指向海外 Google IP，5G 直连易丢包超时），改为统一走代理通道。
  - 新增定向 Google/AI UDP 443 `REJECT-NO-DROP` 逻辑规则（`googleapis.com`、`google.com`、`gstatic.com`、`goog`），返回 ICMP 端口不可达使原生 Cronet / WebChannel App 毫秒级回退 TCP/HTTP2，同时完全不影响国内直连 QUIC。
  - 完整收口 Antigravity / Firebase / Cloud Run 域名（`DOMAIN-KEYWORD,antigravity`、`jetski-webchannel.googleapis.com`、`cloudcode-pa.googleapis.com`、`signaler-pa.clients6.google.com`、`storage.googleapis.com`、`firebasestorage.googleapis.com`、`googleusercontent.com`、`run.app`、`firebaseapp.com`、`firebaseio.com`、`web.app`）至统一 AI 策略组，消除跨区（HK/JP）分流重试；YouTube、Google Play、系统下载与 Photos 大流量继续隔离在普通高速通道。
- **净功耗进一步降低（比 `v1.1.1` 更省电）**：
  - 保持 `interval=1800s/3600s`、`tolerance=100ms` 与 2 路 DNS 不变，并将所有 `url-test` 的 `timeout` 从 `5s` 降至 `2s`，避免死节点拖慢冷启动并缩短电台唤醒时长。
  - `personal.conf` 合并移除冗余的 `🛡️ AI-纯机场兜底`（消除第二轮 12 节点冷启动测速爆发），并剔除已失效空壳节点（`台湾 低延迟优化`、`美国`、`美国东部`）与高延迟抖动日本 VLESS 节点：后台主测速 + AI 探测总数由 `22 + 12 + 12 = 46` 降至 **`18 + 9 = 27`**（再降 41%），同时消除 `mtalk` 直连超时重试耗电。

### v1.1.1 (2026-12-24)
- **修复远程一键更新即时生效**：将 `personal.conf` 与 `universal.conf` 的 `[General] update-url` 切换为 `https://cdn.jsdelivr.net/gh/BlurryCoWorld/SSR-Assistant@main/...`，确保触发 `purge.jsdelivr.net` 后缓存立刻失效，Shadowrocket 点击「更新」无需等待 Fastly 边缘过期即可秒拉最新版本；同时在文档中保留 `fastly.jsdelivr.net` 作为首次无代理下载备用镜像，上游 `Repcz/Tool` 规则集仍保持稳定的 `fastly.jsdelivr.net`。

### v1.1.0 (2026-12-24)
- **iOS 5G 续航与温控深度优化（双版本）**：主测速组与 AI 组 `url-test` 间隔由 `300s` 调整为 `1800s`（30 分钟），5 个地区备用组调整为 `3600s`（60 分钟），`tolerance` 由 `80ms` 提升至 `100ms` 以减少无谓切线重连。
- **个人版电信精选池瘦身（`personal.conf`）**：`♻️ 自动测速-低延迟` 聚焦港/台/日/新电信/低延迟/Tomorin 精品线路（61 → 22 节点，每小时测速握手量降低约 94%）；`🛡️ AI-自动择优` 与 `🛡️ AI-纯机场兜底` 聚焦日/美电信/低延迟精品线路（25 → 12 节点，支持可选 `GCP-TW` 自动优先）；5 个手动地区组仍保留完整非移动 IPv4 节点作为备用。
- **DNS 并发减负（双版本）**：`dns-server` 由 4 路并发精简为 2 路（`https://dns.alidns.com/dns-query, 223.5.5.5` + `system` 兜底），降低蜂窝网络高频 DNS 唤醒功耗。

### v1.0.0 (2026-12-24)
- **首个双版本正式发布**：上线 `universal.conf`（通用朋友分享版，14 个策略组，全运营商/多机场通用，美/日/新干净 AI 池，零广告拦截零误杀）与 `personal.conf`（个人极简电信定制版，17 个策略组，5 大核心高速区剔除移动/CMI 与冷门地区，美/日 + 可选 `GCP-TW` 防送中与大流量隔离）。
- **底层防卡顿核心**：统一关闭 IPv6、仅屏蔽代理侧 QUIC（`block-quic = all-proxy`）、腾讯/阿里 DoH + UDP 并发竞速、全量内联 IPv4 CIDR 带 `no-resolve`、搭配精简 `Repcz/Tool` jsDelivr 规则集（约 3.5 万条 / <1 MB）。
- **远程自动同步**：内置 `fastly.jsdelivr.net` `update-url` 并提供 `purge.jsdelivr.net` 即时清缓存方案。
