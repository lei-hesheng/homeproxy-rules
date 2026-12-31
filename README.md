# Router Rules（HomeProxy / sing-box 二进制规则集）

本项目通过 GitHub Actions 每日自动抓取开源上游规则，融合去重并编译为 **`sing-box` 原生高速 `.srs` 二进制规则集**，供路由器 HomeProxy 远程订阅热更新使用。

## 自动更新时间表
- **每日 01:00（北京时间 / 17:00 UTC）**：自动拉取上游最新规则 → 父子域名融合剪枝去重 → `sing-box rule-set compile` 编译 `.srs` → 推送至 `main` 并刷新 jsDelivr CDN 缓存。

## 生成的 `.srs` 规则集（`srs/`）
| 文件 | 用途 | 融合上游来源 |
| :--- | :--- | :--- |
| `srs/adblock.srs` | 浏览器与手机 App 去广告 | `秋风 AWAvenue-Ads-Rule` + `AdGuardSDNSFilter` + `anti-AD` + `AdRules` + `Loyalsoldier reject-list` + `rules/adblock_extra.txt` |
| `srs/ai.srs` | AI 服务专线分流 | `v2fly/domain-list-community`（category-ai-!cn / OpenAI / Anthropic / Gemini / xAI / Perplexity / Cursor / HuggingFace）+ `rules/ai.txt` |
| `srs/proxy_extra.srs` | 境外常用平台与流媒体 | `v2fly/domain-list-community`（Google / YouTube / GitHub / Telegram / 流媒体 / Meta 等）+ `MetaCubeX` Telegram CIDR + `rules/proxy_extra.txt` |
| `srs/direct_extra.srs` | 国内加速 CDN 与苹果/微软直连 | `v2fly/domain-list-community`（Apple / iCloud / GoogleCN / 哔哩哔哩 / 网易 / 腾讯 / 阿里 / 字节）+ `rules/direct_extra.txt` |
| `srs/geosite-cn.srs` / `srs/geoip-cn.srs` / `srs/geosite-geolocation-!cn.srs` | 大陆域名、IP 与境外域名库 | `MetaCubeX/meta-rules-dat`（`sing` 分支） |

## 目录说明
- `srs/`：编译后的 7 个核心 `.srs` 二进制规则集（路由器直接引用 `https://testingcf.jsdelivr.net/gh/lei-hesheng/router-rules@main/srs/<文件名>`）
- `rules/`：对应的 4 个可人工维护补充域名源文件（`ai.txt`、`proxy_extra.txt`、`direct_extra.txt`、`adblock_extra.txt`，支持 `#` 注释，推送即触发重编）
