# Router Rules (HomeProxy / sing-box .srs)

Auto-updated daily via GitHub Actions from upstream open-source rule repositories:
- **Upstream `.srs` (`sing-box`)**: `MetaCubeX/meta-rules-dat` (`sing` branch)
- **Upstream Rule Lists**: `blackmatrix7/ios_rule_script`, `Loyalsoldier/v2ray-rules-dat`, `1715173329/IPCIDR-CHINA`
- **Ad-Blocking (`srs/adblock.srs`)**: `privacy-protection-tools/anti-AD`, `Cats-Team/AdRules`, `Loyalsoldier/v2ray-rules-dat` (`reject-list.txt`)
- **Custom AI / Proxy / Direct Rules**: `rules/ai.txt`, `rules/proxy_extra.txt`, `rules/direct_extra.txt`

## Directory Structure
- `srs/` — Compiled binary `.srs` rule-sets for `sing-box` / HomeProxy (including `adblock.srs`)
- `lists/` — Plaintext reference lists (`china_list.txt`, `china_ip4.txt`, `china_ip6.txt`, `proxy_list.txt`, `direct_list.txt`)
- `rules/` — Editable source domain lists
