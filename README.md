# XiaoQi-sgmodule

小火箭（Shadowrocket）自用聚合去广告模块。

> 本仓库为个人自用，仅作模块托管，规则不定期更新。

## 模块版本

| 版本 | 适用场景 | 核心特点 |
|---|---|---|
| **`xiaoqi.sgmodule`（主订阅 · iOS 轻稳版）** | **iPhone 日常主力推荐** | 面向 iOS 50 MB `NEPacketTunnelProvider` 内存红线深度精简：保留全量 7,400+ 条 O(1) 域名广告拦截，将 `[MITM]` 收敛至 ~370 个主流高频 App 接口域（仅 12 个窄通配符，零图片/视频 CDN、零银行/支付/政务 MITM），实时正则压减约 70%，彻底避免高并发下 OOM 断流与假死 |
| **`xiaoqi-full.sgmodule`（全量归档版）** | iPad / macOS / 大内存设备 | 保留长尾 App 全量重写、本地 Mock 与脚本，同时同步包含微信 HTTPDNS 放行、分层 QUIC 防卡顿与高带宽 CDN 清理 |

## 模块作用

| 作用 | 覆盖范围 |
|---|---|
| **域名级广告/追踪拦截** | 全部 App 和网页：拦截广告联盟、数据埋点、追踪与 HTTPDNS 防绕过域名规则 7,400+ 条 |
| **主流 App 开屏与信息流去广告** | 微信、QQ/QQ空间、抖音/番茄/红果、小红书、B站、淘宝/闲鱼/菜鸟/高德、京东、拼多多、美团/点评、知乎、微博、百度网盘/地图、网易云/酷狗/酷我/喜马拉雅、快手、12306/滴滴、爱奇艺/芒果TV、YouTube/Reddit/Spotify/X 等主流日常应用 |
| **分层 QUIC 与通信直连保护** | 微信 HTTPDNS 与核心短长连、抖音主链路与视频流、苹果国区 iCloud/APNs、QQ空间访客、百度贴吧与通行证置于 QUIC 阻断之上优先直连；**严禁劫持 GitHub、jsDelivr、Akamai、Gmail/Dropbox/海外 Apple 等海外域名直连**，海外访问与下载完全交由主配置代理分流 |
| **原生净化与零银行 MITM** | 优先采用原生 `http-response-jq` 与 `[Map Local]` 降低脚本内存开销；主订阅零银行/支付/政务/券商 MITM |

> 规则合并时已去重；无 MITM 核心通信白名单排在最前，运行时优先级最高。

## 订阅地址

仓库更新后，以下地址即为最新版（jsDelivr 有几分钟缓存）：

**iPhone 推荐（iOS 轻稳主版）：**
```
https://raw.githubusercontent.com/SherryBX/XiaoQi-sgmodule/main/xiaoqi.sgmodule
https://fastly.jsdelivr.net/gh/SherryBX/XiaoQi-sgmodule@main/xiaoqi.sgmodule
```

**全量归档版（大内存设备可选）：**
```
https://raw.githubusercontent.com/SherryBX/XiaoQi-sgmodule/main/xiaoqi-full.sgmodule
https://fastly.jsdelivr.net/gh/SherryBX/XiaoQi-sgmodule@main/xiaoqi-full.sgmodule
```

安装：Shadowrocket → 首页「配置」→ 模块 →「+」→ 输入上述 URL。

## 注意事项

- `[URL Rewrite]`、`[Body Rewrite]`、`[Map Local]` 与 `[Script]` 需要开启 MITM 解密才能匹配 HTTPS 流量；域名级拦截不受影响。请确保 Shadowrocket 已安装并信任 CA 证书；**切换主配置（`.conf`）后会重置「HTTPS 解密」开关，切换后需重新开启**。
- `[Script]` 引用远程脚本（raw.githubusercontent.com），国内网络拉取可能需要代理。
- 通配符黑名单中 7 条超宽泛模式（`ad.*`、`ads-*`、`ad-*.com` 等）已刻意跳过，避免误杀正常网站。
