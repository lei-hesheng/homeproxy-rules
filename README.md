# HomeProxy Rules（sing-box 高速二进制规则集）

专为 **ImmortalWrt / OpenWrt (HomeProxy / sing-box)** 打造的自动化分流与去广告规则仓库。每日通过 GitHub Actions 从**一手权威上游**直接抓取最新规则，经父子域名剪枝、IP-CIDR 折叠合并与白名单防误杀处理后，编译为 **`sing-box` 原生 `.srs` 二进制规则集**，配合 CDN 实现路由器毫秒级加载与无人值守热更新。

---

## 核心特性

- **纯原生 `.srs` 二进制**：仅保留 `sing-box` 原生 `.srs` 规则集，内存占用低、路由匹配极快。
- **一手直采上游**：直接对接 `v2fly/domain-list-community`、`MetaCubeX/meta-rules-dat`、`AWAvenue`、`AdGuard`、`anti-AD`、`AdRules`、`Loyalsoldier`，无中间二次转手冗余。
- **智能去重与剪枝**：自动剥离冗余子域名（父域已存在时自动剪除子域）并折叠合并重叠 IPv4/IPv6 CIDR。
- **核心域名防误杀保护**：内置 `PROTECTED_CORE` 保护列表与最小规则数阈值校验（低于 30,000 条自动中止发布），防止上游异常导致断网。
- **自动更新与 CDN 刷新**：每日定时编译推送后自动触发 jsDelivr 缓存刷新，确保路由器拉取最新规则。

---

## 规则集清单（`srs/` & Release `mrs-latest`）

路由器可直接订阅 **GitHub Release (`mrs-latest`)**（无 CDN 缓存延迟）或 jsDelivr CDN 地址：

- **GitHub Release（推荐，实时更新）**：`https://github.com/lei-hesheng/homeproxy-rules/releases/download/mrs-latest/<文件名>`
- **jsDelivr CDN**：`https://testingcf.jsdelivr.net/gh/lei-hesheng/homeproxy-rules@main/srs/<文件名>`

| 规则文件 | 用途说明 | 融合上游来源 |
| :--- | :--- | :--- |
| `ads-block.srs` | 浏览器与手机 App 去广告（含 HTTPDNS 拦截） | `秋风 AWAvenue-Ads-Rule` + `AdGuardSDNSFilter` + `anti-AD` + `AdRules (dns.txt)` + `HaGeZi Multi Pro` + `Loyalsoldier reject-list` + `rules/adblock_extra.txt` |
| `ai-services.srs` | 境外 AI 服务专线分流（建议固定高纯净家宽节点） | `v2fly/domain-list-community`（`category-ai-!cn` / `openai` / `anthropic` / `google-gemini` / `xai` / `perplexity` / `cursor` / `huggingface`）+ `rules/ai.txt` |
| `global-proxy.srs` | 境外常用平台、流媒体与开发服务（含 Telegram IP-CIDR） | `v2fly/domain-list-community`（`google` / `youtube` / `github` / `telegram` / `netflix` / `disney` / `primevideo` / `hbo` / `spotify` / `tiktok` / `twitter` / `meta` / `discord` / `reddit` / `wikimedia` / `twitch` / `notion` / `figma` / `steam` / `paypal` / `pixiv` / `line` / `bahamut`）+ `MetaCubeX` Telegram CIDR + `rules/proxy_extra.txt` |
| `china-direct.srs` | 国内加速 CDN、国内主流应用与苹果/微软直连 | `v2fly/domain-list-community`（`apple` / `icloud` / `google-cn` / `bilibili` / `netease` / `tencent` / `alibaba` / `bytedance`）+ `rules/direct_extra.txt` |
| `china-domains.srs` | 中国大陆域名总库 | `MetaCubeX/meta-rules-dat`（`sing` 分支） |
| `china-ip.srs` | 中国大陆 IPv4/IPv6 地址库 | `MetaCubeX/meta-rules-dat`（`sing` 分支） |
| `global-domains.srs` | 境外非大陆域名兜底总库 | `MetaCubeX/meta-rules-dat`（`sing` 分支） |

---

## 目录结构

```text
homeproxy-rules/
├── .github/workflows/
│   └── update-rules.yml   # GitHub Actions 自动抓取、去重、编译与发布工作流
├── rules/                 # 本地补充规则源文件（支持 # 注释，推送即触发重编）
│   ├── adblock_extra.txt  # 补充广告与 HTTPDNS 拦截域名
│   ├── ai.txt             # 补充 AI 工具与模型平台域名
│   ├── direct_extra.txt   # 补充国内加速 CDN 与直连域名
│   └── proxy_extra.txt    # 补充境外常用服务域名
├── srs/                   # 编译产物目录（7 个 sing-box .srs 二进制规则集）
├── LICENSE                # GNU General Public License v3.0 开源协议
└── README.md              # 仓库说明文档
```

---

## 维护与更新机制

1. **自动定时更新**：每日 **01:00（北京时间 / 17:00 UTC）** 自动执行构建任务。
2. **自定义规则维护**：编辑 `rules/*.txt`（每行填写一个域名，支持 `#` 开头注释），推送到 `main` 分支后会自动触发重编并同步刷新 CDN。
3. **分流建议（ImmortalWrt 25.12 / `sing-box 1.12+` 官方规范）**：
   - `ads-block.srs` 建议同时配置在 **DNS 拦截（`action: reject`）** 与 **流量路由拒绝（`action: reject`）** 中（`sing-box 1.12+` 不再使用旧版 `block-out`）；
   - `ai-services.srs` 建议路由至低风险、不跳 IP 的美国纯净住宅/家宽节点；
   - 国内直连规则（`china-direct.srs`、`china-domains.srs`、`china-ip.srs`）优先使用新版 `type: https`（如阿里 `223.5.5.5`）解析以保证 CDN 调度精度；
   - HomeProxy 若需代理全部端口，UCI `homeproxy.config.routing_port` 应保持未设置/留空，勿填 `all`（避免 `fw4` 生成无效 `elements = { all }`）。

---

## 致谢（上游开源项目）

本项目规则集离不开以下优秀开源项目及社区维护者的长期贡献，在此一并致谢：

- [SagerNet/sing-box](https://github.com/SagerNet/sing-box) — 提供高性能 `.srs` 二进制规则集编译工具链
- [v2fly/domain-list-community](https://github.com/v2fly/domain-list-community) — 提供权威的一手域名分类规则源
- [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat) — 提供 `sing` 格式 GeoIP / Geosite 规则集及 Telegram CIDR
- [TG-Twilight/AWAvenue-Ads-Rule](https://github.com/TG-Twilight/AWAvenue-Ads-Rule) — 秋风去广告规则
- [AdguardTeam/AdGuardSDNSFilter](https://github.com/AdguardTeam/AdGuardSDNSFilter) — AdGuard DNS 广告过滤规则
- [privacy-protection-tools/anti-AD](https://github.com/privacy-protection-tools/anti-AD) — anti-AD 中文区去广告规则
- [Cats-Team/AdRules](https://github.com/Cats-Team/AdRules) — AdRules (`dns.txt`) 去广告规则集
- [hagezi/dns-blocklists](https://github.com/hagezi/dns-blocklists) — HaGeZi Multi Pro 综合广告与追踪过滤规则
- [Loyalsoldier/v2ray-rules-dat](https://github.com/Loyalsoldier/v2ray-rules-dat) — `reject-list` 等基础规则数据

---

## 免责声明与法律风险提示

- 本项目仅作为 **网络分流规则自动化整理与 `.srs` 二进制编译的技术示例**，仓库内不包含、亦不提供任何代理节点、服务器或网络接入服务。
- **地域限制声明**：本项目及所生成的规则集 **禁止在中国大陆地区分享、传播或使用**。
- 使用者须严格遵守所在国家及地区的全部法律法规，**严禁将本项目用于任何违法违规用途**。
- 因违反上述限制或使用、修改、分享、传播本项目规则集所产生的一切直接或间接法律风险、行政处罚及全部后果，**均由使用者本人自行承担**，项目作者及上游规则维护者概不承担任何责任。

---

## 开源协议（License）

本项目遵循 **[GNU General Public License v3.0 (GPL-3.0)](./LICENSE)** 开源协议发布：
- 您可以自由使用、复制、修改和再分发本仓库中的自动化脚本与规则配置；
- 任何基于本项目的修改或衍生作品，须同样以 **GPL-3.0** 协议开源并完整保留原始版权、修改记录及协议声明；
- 本仓库全部构建脚本、规则清单及后续提交的修改内容均公开于本仓库 `main` 分支，完整遵循 GPL-3.0 源码公开义务；
- 上游第三方规则源的版权及许可协议仍归各自原项目与维护者所有。

