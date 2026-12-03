# 手机端懒人配置（Dedione 固定出口 · YaNet 对齐版）

一套自己维护的 Shadowrocket 懒人配置：**导入即用，节点靠订阅，规则靠远程，凭据不进仓库**，策略组结构全面对齐电脑端 [YaNet / Mihomo](https://github.com/dahaha-365/YaNet/tree/main/Mihomo) 与 `MyDedione`。

## 文件

| 文件 | 客户端 | 说明 |
|---|---|---|
| `clash/dedione.yaml` | Stash / Clash Mi / FlClash / Clash Meta | 手机专用 Clash/Mihomo/Stash 通用配置模板（脱敏占位版）：防 iOS 50MB OOM、禁 `smux`、禁 QUIC、补齐保活与 `sniffer`、保留 `dedione固定出口` |
| `shadowrocket/dedione.conf` | Shadowrocket | 完整配置，对齐 YaNet 分组与分流，优化 DNS / 规则顺序 / 测速容差与低内存 `DOMAIN-SET` |

### Clash / Stash / FlClash 手机端导入（`clash/dedione.yaml`）

raw URL：
```text
https://raw.githubusercontent.com/peanutgao/my-proxy-configs/main/mobile/clash/dedione.yaml
```

> 该文件为**公开脱敏模板**（不含真实凭据），下载/导入后需将以下两处占位值替换为私有资产中的真实值（或使用 `MyDedione` 本地 `scripts/build-unified.py` 自动生成成品 `.local/mobile-profile.yaml`）：
> 1. `proxy-providers.airport.url` → 机场订阅 URL（已同时预置 Mihomo `header` 与 Stash `headers` 合法 UA）
> 2. `proxies` 中 5 个 `dedione*` 节点的 `server` / `port` / `password` → 落地节点信息（默认 `198.51.100.1` 与全零 Base64 仅作可解析占位）

## 核心设计（与电脑端 YaNet / MyDedione 对齐）

1. **基础控制组**：新增 `手动选择` → 默认 `自动选择`（全量机场节点 `url-test`，`interval=900, tolerance=100`），替代原来 19 个组全绑首页单节点 `PROXY` 的脆弱做法；想统一切换常规外网出口只需改 `手动选择` 一处。
2. **固定出口 `Dedione` 组**：成员为 `Dedione出口, REJECT`（不含 `DIRECT` 防意外回退裸连），并开启 `close-if-proxy-chain-missing = true` 防中转缺失时直连被封 VPS IP 卡死。
3. **AI 与 Google 分流**：
   - `Claude`（`AI-Claude.list`）→ 默认 `Dedione` 固定出口
   - `ChatGPT`（`AI-GPT.list`）→ 默认 `日本节点`
   - `GoogleAI`（`AI-Google.list`，已全量同步 `clash/google-ai.list`）+ `谷歌服务` → 均默认 `日本节点`（出口一致防 Gemini 风控，同时避开机场“假美国”香港落地导致地区不支持）
   - `国外AI`（第三方 `global.list` + `meta.ai` / `meta.com`）→ 默认 `手动选择`
4. **全量 YaNet 应用组，0 孤儿组**：补齐 `App Store`（默认 `DIRECT` 防下载 403/EOF）、`广告过滤`（与 YaNet 同源 `217heidai/adblockfilters` 轻量 `DOMAIN-SET`，默认 `REJECT`）、`WhatsApp`、`Line`、`Prime Video`、`Hulu`、`Pixiv`、`港澳台媒体`（`ruleset.skk.moe`）、`巴哈姆特`、`哔哩哔哩东南亚`（`BiliBiliIntl`）、`日本网站`、`下载软件`、`国内网站` 等全部规则，所有 39 个组均有引用或绑定，无空转组。
5. **稳定性加固**：
   - **规则顺序**：`GEOIP,CN,国内网站` 放在最末尾 `FINAL,其他外网` 之前；前置 `Global_Domain.list` / `China_Domain.list` / `Apple_Domain.list` 使用原生 `DOMAIN-SET`，`WeChat` 换为 Shadowrocket 原生规则，所有中间 IP 规则均带 `no-resolve`，避免国外域名提前触发本地 DNS 解析与污染。
   - **DNS 清理**：移除错误的 `#proxy` 空格写法与海外明文 UDP DNS，代理域名由远端解析，直连与节点域名统一走国内加密 DoH（阿里/腾讯）+ IP 兜底，开启 `dns-direct-fallback-proxy = true`、关闭 `dns-direct-system`。
   - **防切线抖动**：全部 `url-test` 组统一 `interval=900, tolerance=100`，正则排除官网/到期/剩余流量提示节点以及 `Dedione出口`/`myvps` 落地节点。
   - **MITM 默认关闭**：私钥已脱敏至私有库，无证书时 `enable = false`；修正 `[URL Rewrite]` 的多余单引号。

## 私有资产（订阅 / 密钥）

含真实凭据的资产放在独立私有库 `peanutgao/mydedione-secrets` 的 `mobile/` 目录，**不进本公开库**：

| 文件 | 内容 | 用途 |
|---|---|---|
| `subscriptions.txt` | 机场订阅 URL（含 token） | 手机直接添加订阅 |
| `dedione-node.txt` | 落地节点的 URI（备注 `Dedione出口`） | 手机一键导入落地节点 |
| `mitm-credentials.txt` | 原配置的 `ca-p12`/`ca-passphrase` | 恢复完整 MITM（可选） |

取用方式（本机，需 `gh auth login`）：
```bash
gh api repos/peanutgao/mydedione-secrets/contents/mobile/subscriptions.txt --jq .content | base64 -d
# 同理取 dedione-node.txt / mitm-credentials.txt
```
> 这些文件含真实凭据，clone 后请 `chmod 600`，不要外传、不要贴到公开仓库。

## 使用方法

### 第一步：添加机场订阅（提供中转与常规节点）
从私有库 `subscriptions.txt` 取订阅 URL（见上），在 Shadowrocket：首页 → 节点 → 右上角 + → 订阅 → 逐条粘贴。
节点会自动按地区归入 `自动选择` 与 `香港节点`/`日本节点`/`美国节点` 等 `url-test` 组（自动过滤公告/剩余流量提示节点）。

### 第二步：导入落地节点（固定出口，一次性的）
从私有库 `dedione-node.txt` 取落地 URI，复制到 Shadowrocket：首页 → 节点 → 右上角 + → 从剪贴板导入。
确认备注为 `Dedione出口`（与配置里的 `Dedione` 组对应）。
然后对该节点：ⓘ 详情 → 「代理通过」→ 选择一个**长期稳定的机场单节点**（如专线香港/日本/新加坡节点，避免绑定高频自动切线的测速组导致链式连接重置）。
- 这一步是链式代理：流量先到机场，再到自建落地，绕过被封的裸 IP（无法写进公开配置文件，须 App 内设一次）

### 第三步：导入配置
配置 → 右上角 + → 从 URL 导入：
```
https://raw.githubusercontent.com/peanutgao/my-proxy-configs/main/mobile/shadowrocket/dedione.conf
```
导入后：
- 全局路由选「配置」（不是「代理」）
- 关闭「启用回退」（避免 `Claude` 等流量掉回普通节点）
- 设置 → 延迟测试方法建议选 `CONNECT`

### 第四步：MITM（如需解密，可选）
配置默认 `enable = false`。如需恢复 MITM：从私有库取 `mitm-credentials.txt`，将 `ca-passphrase` 和 `ca-p12` 粘回 `[MITM]` 段并将 `enable = true`（以及在系统「证书信任设置」中信任证书）。若不需要解密，保持关闭即可。

### 第五步：验证
1. 访问 `claude.ai`（`Claude` 组 → 默认 `Dedione`），确认出口 IP = 自建落地 IP。
2. 访问 `gemini.google.com`（`GoogleAI` + `谷歌服务` → 默认同走 `日本节点`）与 `chatgpt.com`（`ChatGPT` → 默认 `日本节点`），确认无地区报错、流式输出稳定。
3. 访问国内站点（微信/B 站/百度）确认直连秒开，访问 GitHub/YouTube 确认自动走 `手动选择 → 自动选择`。

## 维护方式

- **AI 规则更新**：直接改 `../rule-sets/shadowrocket/AI-{GPT,Google,Claude}.list`；手机端更新规则集自动生效
- **分组调整**：改 `shadowrocket/dedione.conf` 的 `[Proxy Group]` 与 `[Rule]` 段，保持与电脑端 YaNet / MyDedione 组名一致
- **改完推送**：`git push` 后手机端重新拉取配置即可
