# Loon 修改记录

记录对手机 Loon 配置、插件及脚本的每一次检查结论与实际变更。

## 2026-12-25

- **MCP 接入（已生效）**
  - 在全局配置 [mcp_config.json](file:///C:/Users/zc/.gemini/config/mcp_config.json) 新增 `loon-ios`（`http://192.168.100.102:9270/mcp`，Bearer 鉴权）。
  - 验证通过，服务端 `loon v1.0.1`，缓存 130 个工具 schema。
- **网络检查与日志排查（仅只读，未修改手机配置）**
  - 活跃配置：`2026_0523.lcf`（`tun_only` / `rule`）。
  - 定位 `[Remote Script]` L147–L153 共 7 条错误订阅导致日志持续刷屏（`mxbc.js`、`teaMilk.js`、`aliyun_web.js`、`wechat_pay_coupon.js`、`tuhu.js`、`dlm.js`、`🐻 NobyDa签到脚本`），以及 `[RuleV2]` 域名规则读取失败（`step1RuleSearch` 1,429 次 + `step2RuleSearch` 383 次）。
  - **状态**：未自动删除手机端上述 7 条 `[Remote Script]`（当前 Loon MCP 接口不支持直接删除/编辑 `[Remote Script]` 条目），需在手机 Loon 内手动删除，或另行生成新 `.lcf` 文件导入。
  - **其他待处理项**：`skip-proxy` 中 `e.crashlynatics.com` 拼写错误；节点 `substore_HK_Vision2`、`USv1`、`us` 测速超时；台湾/日本/韩国及「游戏手动」策略组为空；未配置 DoH/DoQ 加密 DNS。
- **京东插件停用与抓包开启（已生效）**
  - 已停用 `L156` `https://kelee.one/Tool/Loon/Lpx/JD_remove_ads.lpx`（`applied: true`，`fileRevision: 7DECF382-95A9-4EBD-8EF3-4E311D5D5739`）。
  - 已停用 `L157` `http://script.hub/.../JD.plugin?...`（`applied: true`，`fileRevision: C432BDF3-7FD8-4169-883B-C2574775267F`）。
  - 保留 `L164` `JD_Price.lpx`（比价插件，未改动）。
  - 已开启抓包：`captureId = 508`（`startTime = 1798182545666`）。
  - 尝试开启「请求记录留存」时 Loon 返回 `request_settings_save_failed`（未生效，不影响当前 `captureId = 508` 抓包）。
- **京东抓包分析与自研插件上线实测（已生效）**
  - 停止抓包 `captureId = 508`（共采集 **689** 条请求）。
  - 识别出：
    - `storage.360buyimg.com/xview/`：10 条弹窗 / 领券浮层 JSON（含 `590×940` 全屏活动弹窗 `id: 510`）。
    - `img1.360buyimg.com/da/`：2 条推广广告素材图。
    - 高频埋点与上报域名：`mars.jd.com`（202）、`perf.m.jd.com`（29）、`h5speed.m.jd.com`（14）、`uranus.jd.com`（10）、`anti-sdk-report.m.jd.com`（6）、`cactus.jd.com`（5）、`mllog.jd.com`（4）、`ex.m.jd.com`（3）、`policy.jd.com`（3）、`cltm.jd.com`（2）、`dsap.jd.com`（2）、`*.jddebug.com`（3）。
    - 刻意放行：`api.m.jd.com`（核心业务）、`waapdg.jd.com`（风控）、`sdkfp.jd.com`、`device-security-url.jd.com`、`aks.jdpay.com`（支付）、`m.360buyimg.com`（商品图）、`*.300hu.com`（商品视频）；`dns.jd.com` 已由现有「HTTPDNS拦截器」拦截，不重复添加。
  - 新增插件 [jd-remove-ads-lite.lpx](file:///d:/Antigravit/loon/plugins/jd-remove-ads-lite.lpx)，通过本地 `validate_lpx.py` 与手机端 `loon_plugin_validate` 双重校验（`valid: true`）。
  - 已通过 `loon_plugin_add_temporary`（`tag = 京东去广告精简版`）加载至手机当前 VPN 会话用于实测。
- **京东开屏广告补强（v2，已生效）**
  - 回查会话 `508` 发现 2 条 `1125×2436` 全屏开屏图：`m.360buyimg.com/mobilecms/s1125x2436_jfs/`（`id: 440`、`id: 813`）。
  - 更新 [jd-remove-ads-lite.lpx](file:///d:/Antigravit/loon/plugins/jd-remove-ads-lite.lpx)：
    - 新增开屏/启动配置拦截：`api.m.jd.com/client.action` 的 `functionId=(start|home_launchConfig|queryMaterialAdverts)` → `reject-200`。
    - 新增 `1125×2436` 开屏图拦截：`m.360buyimg.com/mobilecms/s1125x2436_jfs/` → `reject-img`。
    - `[Mitm]` 扩展为 `api.m.jd.com, m.360buyimg.com, storage.360buyimg.com, img1.360buyimg.com`。
  - 双重校验通过并已热替换临时插件（`tag = 京东去广告精简版`）。
  - 已开启新抓包会话 `captureId = 509`，用于验证拦截命中并捕捉可能漏出的开屏缓存/新接口。
- **京东开屏实测验证通过（会话 `509`，共 713 条请求）**
  - 已停止抓包 `captureId = 509`。
  - 用户反馈连续两次打开京东均**无开屏广告**。
  - 抓包实测命中数据：
    - `m.360buyimg.com/mobilecms/s1125x2436_jfs/`：3 次全屏开屏图全部被 `reject-img` 拦截（`id: 1329, 1879, 2027`）。
    - `storage.360buyimg.com/xview/`：1 次弹窗 JSON 被 `reject-dict` 拦截（`id: 1452`）。
    - 埋点与上报域名（`mars.jd.com`、`perf.m.jd.com`、`h5speed.m.jd.com`、`uranus.jd.com` 等 11 个域名）在 DNS 层全部拦截，抓包内出现次数从上一轮合计 280+ 次降至 **0** 次。
    - `dns.jd.com`：18 次继续由「HTTPDNS拦截器」拦截。
  - **注意**：当前为临时插件（`expires: vpn_stop`），重开 VPN 后会失效，待持久化导入。
- **推送到 GitHub（进行中 → 已创建仓库）**
  - 创建公开仓库：`https://github.com/zhangc1011/loon`。
  - 在 [jd-remove-ads-lite.lpx](file:///d:/Antigravit/loon/plugins/jd-remove-ads-lite.lpx) 补充 `#!homepage = https://github.com/zhangc1011/loon`。
  - 插件订阅地址：`https://raw.githubusercontent.com/zhangc1011/loon/main/plugins/jd-remove-ads-lite.lpx`。
