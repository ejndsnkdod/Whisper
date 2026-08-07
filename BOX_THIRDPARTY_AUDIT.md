# boxproxy/box 第三方依赖源码审查报告

审查日期：2026-08-07  
审查对象：`https://github.com/boxproxy/box`（1.2.8）安装/更新时会下载的第三方组件  
本地材料目录：`security-audit/`（已 gitignore，仅本机审查用）

## 审查方法

1. 将第三方仓库浅克隆到 `security-audit/sources/`
2. 与官方上游做文件级/补丁级对比
3. 对源码做恶意模式扫描（外传、挖矿、反弹 shell、硬编码后门等）
4. 下载部分 Release 二进制做 `file` / `strings` / SHA256 抽查

## 本地目录结构

```text
security-audit/
├── sources/          # 第三方源码克隆
│   ├── taamarin-yq/
│   ├── mikefarah-yq/          # 官方对照
│   ├── stunnel-static-curl/
│   ├── vernesong-mihomo/
│   ├── metacubex-mihomo/      # 官方对照
│   ├── vernesong-leaves/
│   ├── ref1nd-sing-box/
│   ├── sagernet-sing-box/     # 官方对照
│   ├── ref1nd-sing-box-releases/
│   └── zephyruso-zashboard/
├── binaries/         # Release 二进制抽查
└── reports/          # 中间扫描输出
```

## 总表

| 组件 | 来源 | 官方？ | 开源？ | 默认会下？ | 源码审查结论 |
|------|------|--------|--------|------------|--------------|
| mihomo | MetaCubeX/mihomo | 是 | 是 | 是 | 可信（未本轮深挖上游本体） |
| sing-box | SagerNet/sing-box | 是 | 是 | 是 | 可信 |
| xray / v2fly / hysteria | 各自官方仓库 | 是 | 是 | 是 | 可信 |
| yq | **taamarin/yq** | **否** | 是（MIT fork） | **是（utils）** | 未见恶意；落后官方 |
| curl | **stunnel/static-curl** | **否（社区构建）** | 是 | **是（utils）** | 未见恶意 |
| mihomo_smart | **vernesong/mihomo** | **否** | 是 | 可选 | 未见后门；补丁面大 |
| sing-box_ref1nd | **reF1nd/sing-box** | **否** | 是 | 可选（tool） | 未见后门；改动很大 |
| WebUI | Zephyruso/zashboard | 非 Meta 官方 | 是（MIT） | 维护时 | 未见恶意 |

---

## 1. taamarin/yq（默认 utils）

### 结论：未见病毒/后门；非官方；实质是“Android 重打包的过时 yq”

- 官方上游：`mikefarah/yq`
- GitHub compare：相对上游 **ahead 1 / behind 364**
- 相对上游**新增业务 Go 代码基本没有**；独有文件主要是：
  - `.github/workflows/yq-android.yml`（NDK 交叉编译 Android）
  - `.github/taamarinbot.py`（Telegram 发版通知）
- Release 资产 `yq_android_arm64`：
  - ELF aarch64，Go 构建
  - strings 仅见 `mikefarah/yq`、cobra、go.dev 等正常引用
  - SHA256：`9f886f97e4651cd50e773e5007900f1c10f73b6652fabd8914e8c08e21a5eb4a`

风险：信任链在第三方维护者 + 版本过旧；不是“放了病毒”，而是“不必优先信任”。

---

## 2. stunnel/static-curl（默认 utils）

### 结论：未见恶意；社区静态编译 curl，不是 curl.org 官方二进制

- 仓库公开构建脚本，从 curl/openssl/nghttp2 等上游拉源码编译
- 抽查二进制 `curl-linux-aarch64-glibc-8.21.0`：
  - 静态链接 ELF aarch64
  - strings 主要为 `curl.se` 文档与证书/CA URL
  - SHA256：`b4dc444e76f5c977fcc892a7479359bbc1fe62516a24cf7fdb1caf846f465f3b`

风险：相信其 GitHub Actions 未被投毒；对高安全场景可自己编 curl。

---

## 3. vernesong/mihomo（可选 mihomo_smart）

### 结论：开源功能 fork；未见典型后门；不要与官方 mihomo 等同

相对 `MetaCubeX/mihomo` Alpha，本轮浅克隆对比中 **仅 vernesong 多出约 22 个文件**，核心是 Smart 策略组：

- `adapter/outboundgroup/smart.go`
- `component/smart/**`（统计、权重、LightGBM）
- `component/updater/update_lgbm.go`

关键发现：

1. Smart 逻辑主要是**本地**记录延迟/流量/成功率并选节点
2. 唯一显著外连：下载模型  
   `https://github.com/vernesong/mihomo/releases/download/LightGBM-Model/Model.bin`  
   （HTTP GET，未见把用户数据 POST 出去）
3. `github.com/vernesong/leaves` 为 `dmitryikh/leaves` 的轻量 fork（ML 推理），未见网络后门
4. 仓库另有 `Mitm` 分支（HTTPS 中间人相关代码），但 **Release 构建来自 Alpha**，不是 Mitm
5. 命中的 `exec.Command("sh")` 来自上游同款 `common/cmd`，不是 vernesong 独有植入

风险：补丁面大、模型文件不透明、作者另有 Mitm 能力分支；无明确需求不建议装。

---

## 4. reF1nd/sing-box（可选 sing-box_ref1nd）

### 结论：开源增强 fork；CI 从源码构建；未见典型后门；默认安装不会用

- 发布仓：`reF1nd/sing-box-releases`（workflow 从 `reF1nd/sing-box` 编译）
- 相对官方 `SagerNet/sing-box` testing，本轮对比 **多出约 152 个文件**
- 主要新增：eBPF inbound、outbound provider、loadbalance、snell/simple-obfs 等增强

二进制抽查（`sing-box-1.13.16-reF1nd-android-arm64`）：

- ELF aarch64，stripped
- strings 无清晰挖矿/C2；偶发 `Stratum`/`evil` 为公共后缀/字典假阳性
- SHA256：`7c8a3315c09b734ab18d90dfe307201bc0f73ff5d8f1cd13795efc65008ef45c`

风险：eBPF/透明劫持能力本身极强（代理类软件常见）；信任面远大于官方。

---

## 5. Zephyruso/zashboard（WebUI）

### 结论：开源面板；未见恶意外传

- 主要请求本地 clash/sing-box API，以及常见 IP/Geo/延迟探测域名
- `localStorage` 用于面板设置，属正常前端行为
- 在线演示站 `board.zash.run.place` 仅文档/设置里提及

---

## 综合判断

1. **没有发现**可确认的病毒、挖矿木马、账号短信窃取、隐蔽 C2 后门。  
2. **默认一键下载**里，真正“非官方发布”主要是 **yq（taamarin）** 和 **curl（stunnel）**；代理内核默认走官方仓。  
3. **可选第三方内核**（vernesong / reF1nd）源码可审计且本轮未见后门，但补丁大、信任成本高。  
4. 静态审查**不能保证**未来 Release 永远干净；第三方仓可能随时变更。

## 使用建议

- 优先默认官方内核：mihomo / sing-box / xray / v2fly / hysteria  
- 跳过 `mihomo_smart`、`sing-box_ref1nd`（除非明确需要其增强功能）  
- 关闭 `use_ghproxy` / `ghfast.top`  
- 高安全场景：自行编译 yq/curl，或换官方渠道二进制并核对哈希
