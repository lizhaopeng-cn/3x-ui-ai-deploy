# AI 参数驱动的服务器代理部署规范

> 文档版本：2.1；审查日期：2026-11-18；配置结构版本：3。
>
> 目标：用户填写第 0 章，AI 完成发现、部署、验证和交付；用户最后只导入配置、打开网页、登录面板。
>
> 架构：3x-ui/Xray + 可选 VLESS/REALITY、Hysteria2 + Cloudflare Tunnel 订阅 + Access 或 SSH 转发管理 + 可选 Tailscale/Exit Node。
>
> 本文是供具备终端、浏览器或平台 API 能力的 AI 使用的执行规范，不是直接运行的 Shell 脚本。第三方登录、验证码、TOTP 与设备授权仍可能需要用户本人完成。文档校验通过不代表已在新服务器实测通过。

## 0. 用户填写区：部署选择集中在这里

### 0.1 填写规则

1. 复制模板作为私有部署文档，只修改下面的 YAML。公开教程保留未填写的模板。
2. `REQUIRED` 必须填写；`AUTO` 由 AI 查询或按规则生成；空字符串表示未指定。关闭功能后，其专属字段不再必填。
3. `example.com`、`owner@example.com`、`203.0.113.10`、`2001:db8::10`、`/Users/alice/...` 都是示例，不能原样部署。
4. 不懂高级参数就保留默认值。能从服务器发现的系统、内存、磁盘、版本等由 AI 查询，不让用户反复填写。
5. 密码、私钥、UUID、Auth、Sub ID、Token、TOTP 秘密不写入本文。只填写秘密保存位置或引用。
6. 正文使用 `{{路径}}` 引用配置；例如 `{{domain.zone}}`。`{{resolved.字段}}` 是 AI 解析后保存的实际值。

按默认方案，主要填写部署名、私有目录、公网 IPv4、SSH 别名/账号/私钥路径、根域名、Cloudflare 账号提示、管理员邮箱、密码管理器及分组。其余可保留默认；账号/设备清单按实际增删。默认一人一个账号，同一人的不同设备共用其标准订阅；新部署默认开启客户端格式自动识别。不要为了填表把密码管理器里的秘密复制过来。

### 0.2 唯一配置块

```yaml
schema_version: 3

deployment:
  name: "REQUIRED"                    # 稳定唯一名，例如 proxy-sg-01；只用小写字母、数字、短横线
  mode: "new"                         # new=新建；reconcile=继续/修复同一部署；migrate=迁移旧部署
  timezone: "Asia/Shanghai"            # 例如 Asia/Singapore；计划任务和报告使用此时区
  local_workspace: "REQUIRED"          # 私有目录，例如 /Users/alice/Deployments/proxy-sg-01
  source_state_file: ""                # migrate 必填，例如 /Users/alice/Deployments/old/deployment-state.json

paths:
  server_state_root: "/var/lib/proxy-deploy" # 其下按部署名隔离状态
  certificate_root: "/etc/proxy-certs"      # 其下按部署名和 HY2 域名隔离证书

server:
  public_ipv4: "REQUIRED"              # 云控制台公网 IP，例如 203.0.113.10（仅示例）
  public_ipv6: ""                      # dual_stack 时填写真实地址或 AUTO；示例 2001:db8::10
  cloud_provider: "AUTO"               # 例如 Tencent Cloud、Alibaba Cloud；不能发现时询问
  region: "AUTO"                       # 例如 Singapore；与所选实例核对
  instance_id: "AUTO"                  # 从已授权云控制台发现，不猜测其他实例
  os_policy: "supported_debian_family" # 受维护的 Ubuntu LTS/Debian + systemd；实际架构由 AI 检查
  console_recovery_available: true     # VNC/串口/救援终端已可用
  network_mode: "ipv4_only"            # ipv4_only | dual_stack

ssh:
  alias: "REQUIRED"                    # 本机别名，例如 proxy-sg；没有则由 AI 创建
  user: "REQUIRED"                     # 例如 ubuntu 或 admin，需要部署所需 sudo 权限
  port: 22                            # 例如 2222；必须与现有服务器监听一致
  private_key_path: "REQUIRED"         # 例如 /Users/alice/.ssh/proxy-sg-ed25519
  host_key_sha256: "AUTO"              # 已信任 known_hosts 可读取；首次连接从控制台核对指纹
  final_public_policy: "keep"          # keep | restrict_ip | tailscale_only
  allowed_source_cidrs: []             # restrict_ip 必填，例如 ["203.0.113.20/32"]（仅示例）

domain:
  zone: "REQUIRED"                     # 自己在 Cloudflare 托管的域名，例如 example.com
  vless_host: "AUTO"                   # AUTO → node-<部署名>.<zone>；可填 node-sg.example.com
  hysteria2_host: "AUTO"               # AUTO → hy2-<部署名>.<zone>；可填 hy2-sg.example.com
  subscription_host: "AUTO"            # AUTO → sub-<部署名>.<zone>；可填 proxy.example.com
  panel_host: "AUTO"                   # AUTO → panel-<部署名>.<zone>；可填 panel.example.com

features:
  vless_reality: true
  hysteria2: true                       # 至少启用一种节点协议
  subscription: true                   # false 时交付私密节点链接/文件/二维码
  panel_access: "cloudflare_access"    # cloudflare_access | ssh_only；不提供裸露公网面板模式
  tailscale: true
  tailscale_exit_node: true             # 依赖 tailscale=true

ports:
  vless_tcp: 443
  hysteria2_udp: 443                    # 同一数字的 TCP 与 UDP 不冲突
  panel_loopback: "AUTO"               # 服务器面板端口，例如 18181；首次选空闲高位端口并保存
  subscription_loopback: "AUTO"        # 服务器订阅端口，例如 18182
  ssh_local_forward: "AUTO"            # 用户电脑端口，例如 18183；与服务器端口分开检查
  tailscale_udp: 41641                  # 核对 tailscaled 实际监听，不是只改防火墙

inbounds:
  vless_remark: "AUTO"                 # AUTO → <部署名>-vr，例如 proxy-sg-01-vr
  hysteria2_remark: "AUTO"             # AUTO → <部署名>-hy2，例如 proxy-sg-01-hy2

software:
  selection: "resolve_then_pin"        # 首次核对稳定版/兼容性后锁定；重跑复用，不自动升级
  x_ui_version: "AUTO"                 # 也可填写官方明确发行标签
  xray_version: "AUTO"                 # 与面板配套并支持启用协议
  cloudflared_version: "AUTO"
  tailscale_version: "AUTO"
  acme_sh_version: "AUTO"

reality:
  target_host: "AUTO"                  # AI 验证候选后选择；手动示例 www.cloudflare.com
  target_candidates: ["www.cloudflare.com"] # 只是候选，不能保证永久适用；失败不得强行使用
  target_port: 443
  server_name: "AUTO"                  # 优先与目标一致，必须符合证书和服务端要求
  client_fingerprint: "chrome"
  flow: "xtls-rprx-vision"
  transport: "raw"                     # 按安装版本映射到 RAW/TCP 字段
  sniffing: false

hysteria2:
  alpn: ["h3"]
  congestion_control: "bbr"             # 核对所选实现是否支持
  port_hopping: false

cloudflare:
  account_hint: "REQUIRED"             # 账号邮箱/名称，例如 owner@example.com；不是密码
  account_id: "AUTO"                   # 在已授权账号内查询核对
  zone_id: "AUTO"                      # 按 domain.zone 查询，供 DNS-01 使用
  auth_method: "one_time_pin"          # one_time_pin | google；Google 需可用 OAuth IdP
  admin_emails: ["REQUIRED"]            # 例如 ["owner@example.com", "ops@example.com"]
  access_session_hours: 24
  tunnel_name: "AUTO"                  # 默认部署名；已有资源按保存的 UUID 复用
  acme_token_ref: "CREATE_VIA_PROVIDER" # 或秘密引用，例如 vault://Proxy/Cloudflare-ACME
  tunnel_token_ref: "CREATE_VIA_PROVIDER" # 平台签发，不能用随机字符串代替

panel:
  username: "AUTO"                     # 首次随机生成，已有部署保留；例如 p_mgr_x7k2
  password_ref: "CREATE_RANDOM"         # 或已有密码库引用，不写密码正文
  web_base_path_ref: "CREATE_RANDOM"    # 首次生成后保存，重跑不变
  api_token_ref: "CREATE_IF_NEEDED"     # 仅自动化确需时由面板签发，否则不启用
  totp: true                           # 首次验证器绑定可能需本人操作

subscription:
  raw_path: "/sub/"                    # 可改成 /s/ 等；以 / 开头和结尾
  json_path: "/json/"
  clash_path: "/clash/"
  refresh_hours: 12                    # 验证客户端是否采用服务端更新提示
  raw_base64: true
  clash_enable: true                   # 原生 Clash/Mihomo 导出；自动识别依赖它
  clash_auto_detect: true              # 新部署默认开启：同一标准 SUB URL 适配下列客户端
  clash_user_agent_regex: "(?i)(clash|mihomo)" # 匹配 Clash Verge、FlClash、Mihomo 默认 UA
  json_enable: true                    # 保留显式 JSON 导出；与 JSON 自动识别是两个开关
  json_auto_detect: false              # 保持关闭，v2rayN/v2rayNG/Shadowrocket 使用通用列表

client_account_policy:
  mode: "per_person"                  # per_person=一人一账号；per_device=每设备独立账号

clients:
  - name: "owner"                       # 稳定唯一 ID；增加朋友复制本条并改为 friend-01 等
    platform: "multi_platform"         # multi_platform | macos | windows | linux | ios | android
    apps: ["clash_verge", "flclash", "shadowrocket", "v2rayn", "v2rayng"] # 按实际保留
    version: "AUTO"                    # 能读取则发现，否则导入时记录
    quota_gib_total: 0                  # 0 不限；非零表示该账号跨关联入站合计额度，须核对版本支持
    expiry_date: ""                    # 空=不到期；或 YYYY-MM-DD，例如 2027-12-31
    ip_limit: 0                        # 初期不开启；非零时核对版本和多网络影响
    hwid_limit: 0                      # 初期不开启，避免不支持 HWID 的 App 无法更新订阅

secret_storage:
  provider: "REQUIRED"                 # 例如 1Password、Bitwarden、Apple Passwords
  vault_or_group: "REQUIRED"            # 例如 Personal/Proxy
  item_prefix: "AUTO"                  # 默认部署名
  access_method: "AUTO"                # CLI/API/已授权 UI；不支持则集中说明人工保存步骤

backup:
  snapshot_policy: "if_available"      # if_available | required | disabled；计费快照需已有授权
  server_dir: "/opt/proxy-backup"      # 实际使用其下 <部署名> 子目录
  daily_at: "03:15"                    # 按 deployment.timezone 每日备份
  server_retention_count: 3
  local_retention_count: 8
  local_pull: "on_login_and_daily"     # 本机登录/每日拉取；关机不能保证实时异地备份
  local_pull_at: "09:00"               # 调度器按配置时区换算
  encryption: "age"                    # 本模板采用接收方公钥加密
  recipient: "AUTO"                    # 首次本机生成；示例 age1...；服务器只保存加密公钥
  identity_ref: "CREATE_RANDOM"        # 用 age 原生工具生成身份，解密身份在本机/密码库
  maximum_pending_days: 7              # 异地传输长期失败告警阈值，不是无限保留承诺

operations:
  cloud_firewall: "manage_owned"       # 只管理本部署规则，已有宽泛规则需核对影响
  host_firewall: "preserve_and_audit"   # 检查 UFW/nftables/iptables，不清空现有规则
  extra_inbound_rules: []              # 例如 [{protocol: tcp, port: 8443, source: "203.0.113.20/32"}]
  retire_legacy: "manual"              # manual | after_observation；停用还需已有明确授权
  observation_days: 7
  allow_host_reboot: false             # true 且有维护窗口才实际重启验收
  allow_delete_existing_resources: false # 不因新建部署删除已有 DNS/Tunnel/账号/旧服务
  allow_credential_rotation: false     # 显式允许并指定对象后才能轮换已有凭据
  log_retention_days: 7
  log_max_mib: 200                     # 本部署日志预算，不改坏整机其他服务日志策略
  disk_warning_percent: 80

# 客户端调试是可选项，默认不修改现有 DNS/TUN/第三方订阅。
client_network:
  apply_profile: false
  mode: "system_proxy"                # system_proxy | tun；切换 TUN 可能影响当前 AI 会话
  dns_profile: "preserve"              # preserve | custom；custom 才使用下列 DNS 参数
  dns_listen: "127.0.0.1:1053"          # 检查占用，不默认向局域网开放 DNS
  dns_ipv6: false
  dns_enhanced_mode: "fake-ip"
  fake_ip_range: "198.18.0.1/16"
  dns_respect_rules: true
  dns_bootstrap: ["223.5.5.5", "119.29.29.29"] # 中国网络示例；其他网络选当地可达解析器
  dns_node_resolvers: ["https://dns.alidns.com/dns-query", "https://doh.pub/dns-query"]
  dns_upstream: ["https://1.1.1.1/dns-query", "https://8.8.8.8/dns-query"]
  dns_direct_resolvers: ["https://dns.alidns.com/dns-query", "https://doh.pub/dns-query"]
  magicdns: "preserve_system"          # 不擅自关闭 Tailscale DNS，验证系统分域解析
  tun_stack: "AUTO"                   # 保留客户端默认/已验证值，不能统一硬编码最优值
  tun_mtu: "AUTO"
  proxy_endpoint: "AUTO"              # 从客户端发现，例如 socks5h://127.0.0.1:17890
  controller_endpoint: "AUTO"         # 查询真实控制 API/socket，不写死 /tmp 路径

verification:
  ipv4_url: "https://api.ipify.org"     # 用 IPv4 连接，核对代理出口与服务器基线
  https_url: "https://www.gstatic.com/generate_204"
  expected_https_status: 204
  timeout_seconds: 20

# 架构固定约定，不是用户调参项，AI 不可自动放宽。
invariants:
  install_method: "native_systemd"
  panel_database: "sqlite"
  management_listen: "127.0.0.1"
  verify_tls: true
  certificate_method: "cloudflare_dns01"
  tailscale_ssh: false                 # 通过 Tailscale 地址使用现有 OpenSSH
  generated_port_min: 10000
  generated_port_max: 49151
  password_min_length: 24
  random_path_min_bytes: 24
  initial_restore_check: true          # 首次恢复验证是固定验收要求，不可关闭后仍宣称备份完整
```

### 0.3 示例如何变成实际部署

假设部署名为 `proxy-sg-01`、根域名为 `example.com`，其他域名留 `AUTO`：

| 输入/结果 | 示例 | 解释 |
|---|---|---|
| 服务器公网 IP | `203.0.113.10` | 必须换成控制台真实地址 |
| SSH 别名/账号 | `proxy-sg` / `ubuntu` | 本机运行 `ssh proxy-sg`，登录服务器 ubuntu 账号 |
| VLESS 域名 | `node-proxy-sg-01.example.com` | 灰云，连接节点 |
| HY2 域名 | `hy2-proxy-sg-01.example.com` | 灰云，申请对应域名证书 |
| 订阅域名 | `sub-proxy-sg-01.example.com` | HTTPS，经 Tunnel 发布 |
| 面板域名 | `panel-proxy-sg-01.example.com` | Access 登录后才可进入面板 |
| 管理员邮箱 | `owner@example.com` | Access 允许的精确邮箱，不是面板账号 |
| 私有目录 | `/Users/alice/Deployments/proxy-sg-01` | 保存状态、加密备份与报告 |

示例域名/IP 仅供理解。Web Base Path、Sub ID 和完整私密入口由 AI 放进密码库，用户不需要填写。

### 0.4 提前准备的人工授权

- 云服务器已购买；公网地址确认；控制台救援可用；SSH 公钥已安装。
- 本机能读取指定私钥，服务器账号具备 sudo 权限。
- Cloudflare 已登录或相应 API 授权可用，域名由该账号托管。
- 启用 Tailscale 时准备完成一次设备授权；初次 Google IdP/TOTP 绑定由本人处理验证码。
- 密码管理器已解锁，允许保存本次部署秘密；AI 必须开工前验证保存与读回渠道。
- 计费快照、整机重启、资源删除或迁移切换需要明确的既有授权和适用维护窗口。

身份授权不能由文档代替。完成后，普通部署、内部检查和日志分析由 AI 负责，不让用户逐阶段敲命令。

### 0.5 发给 AI 的执行指令

```text
请按本文第 0 章执行部署。先只读检查输入、服务器身份、云账号、域名归属、工具权限和秘密保存渠道，集中列出真正缺失的内容；AUTO 项自行解析。按阶段完成部署与内部验收，不让我重复执行诊断命令。默认开启原生标准订阅自动识别，按人建立独立账号，同一人的设备共用其标准链接或二维码。已有资源和凭据优先复用，重跑不得自动轮换密码、UUID、Auth、Sub ID 或覆盖已有域名，也不得停用面板手工新增但未写入旧清单的朋友账号。按功能开关处理部署、备份及失败恢复。最后只让我导入配置、测试启用节点和登录面板。交付私有状态、秘密引用和脱敏报告，明确通过、部分通过或待处理事项。
```

## 1. AI 执行前：输入、依赖和派生结果

### 1.1 输入校验

1. 拒绝未填必需项和示例地址、域名、邮箱。关闭功能的专属字段跳过检查。
2. 校验 IP/CIDR、域名、时区、端口、日期、枚举和列表；字符串 `"false"` 不能当布尔值。
3. 域名属于指定 Zone，不含协议/端口/路径；面板与订阅主机名不同。自动域名只增加一层标签，避免多层子域名证书覆盖问题。
4. 三种订阅路径以 `/` 开头和结尾、互不相同，不含查询串、片段和路径穿越。
5. 同一服务器监听地址上的 TCP 端口不冲突；TCP/UDP 相同数字允许。本机转发端口单独检查。
6. AUTO 端口、版本、密钥和资源 ID 首次解析后保存，重跑不重新随机生成。
7. 实际系统、架构、资源和现有业务由只读发现确定；不支持的环境先说明具体差距，不强套 apt/systemd。
8. YAML 作为数据解析。插入 Shell/JSON/URL/配置时分别正确转义，禁止 `eval`、`source` 用户 YAML 或未转义拼接命令。
9. 固定约定 invariants 被修改时应解释与本架构的冲突，不当成普通调参悄悄接受。备份份数至少为 1；自动域名标签必须符合长度限制；日期按配置时区解释。
10. 开启订阅且 `subscription.clash_auto_detect=true` 时，`subscription.clash_enable` 必须为 true；本模板统一入口策略要求 `subscription.json_auto_detect=false`，需要 JSON 的客户端使用显式 JSON 路径。正则须按所选面板采用的语法编译验证，并覆盖清单内目标 App 的实际默认 UA；不能拿 Python 等其他正则引擎通过当作产品验证。
11. 客户端名称唯一；`client_account_policy.mode` 仅接受 per_person/per_device，`apps` 不为空。不同朋友不得共用 UUID、Auth 或 Sub ID，同一账号关联多个协议入站不应创建成重复账号。
12. 结构版本 3 使用 `quota_gib_total` 和 `apps`。读到旧结构版本 2 的 `quota_gib_per_inbound`、`app` 或旧设备清单时先记录映射：单个 app 可归为 apps；原有身份不因新默认 per_person 自动合并。旧额度为 0 时保留不限量；非零时核对实际旧版本计额方式与用户原意，不静默将“每入站额度”改成“账号合计额度”。

### 1.2 功能依赖及跳过规则

| 条件 | 必须执行的规则 |
|---|---|
| VLESS 与 HY2 都关闭 | 输入无效，至少开启一种协议 |
| 关闭 VLESS | 跳过目标网站、VLESS DNS/入站/TCP 规则及验收 |
| 关闭 HY2 | 跳过 HY2 DNS、DNS-01 Token、ACME/证书、UDP 规则及验收 |
| 订阅开启 | 配置订阅服务、默认标准 SUB 自动识别及其 Tunnel 路由 |
| 订阅关闭 | 跳过订阅域名/服务，私密交付客户端支持的链接/文件/二维码 |
| 订阅关闭 | 自动识别相关字段不应用到服务器，记录 skipped；不是擅自把用户配置改成 false |
| 开启 Clash 自动识别 | 需要版本原生支持、Clash 导出可用、UA 正则及无缓存的统一入口验收 |
| 明确关闭 Clash 自动识别 | 标准 SUB 只返回通用列表，Clash 使用已开启的显式 Clash 入口，不宣称统一入口通过 |
| 关闭 Clash 或 JSON 导出 | 跳过该格式路径的发布/交付/解析验收；目标 App 仍需要该格式时报告需求未达标，不暗改开关 |
| 面板用 cloudflare_access | 精确管理员邮箱必填，创建 Access 和面板 Tunnel 路由 |
| 面板用 ssh_only | 不发布面板域名/Access；不要求管理员邮箱；交付 SSH 转发 |
| 订阅开启，或面板用 Access | 派生 tunnel_required=true，安装 cloudflared |
| 两者均关闭 | 不创建 Tunnel；Cloudflare 仅用于节点 DNS/证书 |
| 关闭 Tailscale | Exit Node 必须同时关闭，跳过相关安装/授权/UDP 规则/测试 |
| tailscale_only 管理 | Tailscale 原生 OpenSSH 跨网络实测及救援通道通过后才收紧公网 SSH |
| restrict_ip 管理 | 来源 CIDR 必填，从允许来源验证第二个 SSH 连接 |
| ipv4_only | 不新增 AAAA；不擅自删除不属于本部署的 AAAA |
| dual_stack | 验证公网 IPv6、路由、出站、监听、防火墙及客户端后再发布 AAAA |

3x-ui/Xray、回环面板、秘密保存和备份是基础功能，不再提供使后续步骤矛盾的安装开关。Cloudflare 账号归属仍需核对，因为本架构的节点域名托管在 Cloudflare。

### 1.3 派生值和路径

AI 将以下结果存为 `resolved`；正文不能另写与顶部冲突的默认值。

| 结果 | 来源 |
|---|---|
| `resolved.vless_host`、`hysteria2_host`、`subscription_host`、`panel_host` | 显式配置优先，否则按 0.3 生成 |
| `resolved.ports.*` | 显式值或首次分配；本机与服务器分别检查；后续复用 |
| `resolved.inbounds.vless_remark`、`hysteria2_remark` | 显式值优先；AUTO 按部署名加 `-vr`、`-hy2`，关闭协议则跳过 |
| `resolved.reality_target`、`reality_sni` | 验证指定目标/候选后确定 |
| `resolved.tunnel_required` | 按 1.2 计算 |
| `resolved.tunnel_uuid`、`access_aud` | 平台返回的真实资源标识 |
| `resolved.cloud_account_id`、`zone_id` | 已授权平台发现，核对归属 |
| `resolved.server_state_dir` | `paths.server_state_root/<部署名>`；权限 0700 |
| `resolved.cert_dir` | `paths.certificate_root/<部署名>/<HY2域名>` |
| `resolved.cert_file`、`cert_key_file` | 上述目录的 `fullchain.pem`、`privkey.pem` |
| `resolved.server_backup_dir` | `backup.server_dir/<部署名>` |
| `resolved.local_backup_dir` | `deployment.local_workspace/backups` |
| `resolved.panel_entry_ref`、`subscription_refs` | 完整私密入口的密码库引用 |
| `resolved.database_path`、服务名称、控制 API | 从实际安装发现，不硬套旧版本路径 |
| `resolved.expected_egress_ipv4`、IPv6 | 服务器实际出站基线；与公网入站地址核对差异 |
| `resolved.subscription_auto_detect` | 实际字段映射、保存/重载结果、正则、格式矩阵及缓存检查，不只记录期望值 |
| `resolved.client_quota_scope` | 所选面板实际版本验证的计额范围；非零 quota_gib_total 必须实现账号合计额度 |

这些目录是派生规则。已有数据库、证书或服务位置不同，先记录并制定迁移，不擅自移动生产文件。现有软件路径属于发现结果，不要求用户事先填写。

## 2. AI 执行合同：秘密、版本、重跑和恢复

### 2.1 秘密工作流

| 类型 | 首次动作 | 重跑 |
|---|---|---|
| CREATE_RANDOM | 系统密码学随机源或产品原生密钥工具生成 | 读取已有引用，不重新生成 |
| CREATE_VIA_PROVIDER | Cloudflare 等平台签发 | 查找本部署已有资源，不拿随机字符串代替 |
| CREATE_IF_NEEDED | 当前操作确需 API 时由产品签发 | 复用并验证，无需时不启用 |
| 具体秘密引用 | 经授权渠道读取 | 失效时恢复/补齐，不偷偷重置 |

先验证密码管理器保存和读回能力，再生成正式秘密。无法直接操作时，集中说明人工保存条目，不能部署一半才发现无处保管，也不能假装实现零交互。

密码长度至少采用 `invariants.password_min_length`，随机路径熵至少采用 `invariants.random_path_min_bytes`；UUID、协议密钥、Short ID 等按产品规定格式生成，不能用统一字符串生成器替代所有密钥类型。

至少保存：SSH 指纹/私钥位置、面板账号/密码/入口、TOTP 恢复方式、必要 API Token、REALITY 密钥、各用户/设备账号的 UUID/Auth/Sub ID/配置、ACME Token、Tunnel Token、备份解密身份。产品不提供 TOTP 恢复码时，记录实际恢复流程，不能编造恢复码。

秘密只存在于密码库、服务必要的受限文件、受控临时文件与加密备份，不进入聊天、公开 Markdown、Git、普通日志或截图。写入使用产品安全接口、受保护标准输入或文件描述符，避免命令行/进程列表/历史泄漏。临时目录 0700、文件 0600，完成后清理。私有状态只存秘密引用；资源标识和真实配置也不默认公开。

### 2.2 状态与可重复执行

私有工作目录保存 `deployment-state.json`、`resolved-config.yaml`；服务器状态目录保存恢复必要的非秘密状态。写入应原子化，避免中断丢失资源映射。

状态包含：部署 ID、实例/SSH 指纹、配置摘要、阶段状态/时间、组件版本、安装来源/校验值、DNS 记录 ID、Tunnel UUID、Access 应用/AUD、入站 ID/备注、用户或设备账号名称/记录 ID/关联入站、秘密引用、订阅自动识别实际状态及验收结果、额度范围、证书安装/重载方式、备份校验和、回滚点、待处理事项。

阶段状态为 `pending/running/passed/failed/skipped`；失败附证据，跳过附对应关闭项。

重跑顺序：**读取状态 → 核对主机身份 → 读取真实资源 → 比较差异 → 只改必要项 → 重新验证**。

- 新建发现同名 DNS、Tunnel、入站、客户端时先核对归属，不覆盖、不制造重复资源。
- reconcile 保留密码、UUID、Auth、Sub ID、路径、端口和证书密钥。
- 从清单删除某设备不等于授权删除线上账号，先标为待处理差异。
- 面板手工新增的朋友账号属于真实资源：只读发现后补入私有状态，保留其启用状态、关联入站、额度、到期及凭据；不能因旧配置只有 owner 就批量禁用或删除其他人。只对有明确授权的对象做修改。
- 账号真实清单以当前面板数据库/原生 API 为准，不能只读取自动化脚本旧运行文件中的 clients 字段就认定没有新朋友；维护脚本应先发现并保留这些手工变更。
- “当时只有 owner 启用”只是某一时点的历史验收，不是永久不变量；给朋友新增账号后不得运行会重新统一/停用其他账号的一次性迁移脚本。
- 凭据轮换需开启配置并明确对象，更新相关客户端，安排恢复窗口。
- 状态丢失先重建映射，不能用卸载重装代替恢复。

### 2.3 版本与来源

首次核对官方发行记录，选择所需功能兼容的版本并锁定；明确版本输入需验证存在及兼容性。记录系统/架构、3x-ui/Xray/cloudflared/Tailscale/acme.sh 和各客户端的实际版本。

使用官方仓库/发行源。有官方签名/校验值则验证；只自行计算 SHA-256 只能记录文件一致性，不能称为发布者身份验证。脚本先下载审阅并记录版本/提交，不直接执行未经审阅的远程文本。

特别核对 HY2 是否被当前面板/核心支持、REALITY 与客户端的兼容要求、订阅格式解析能力。不支持时报告，不临时叠装另一个核心抢占端口。普通重跑不升级；升级另做备份、兼容验证与版本回退。

默认开启的标准订阅自动识别必须由所选版本原生支持。字段不存在或客户端不兼容时标明未达标，保留已有可用订阅与显式格式入口；不得悄悄关闭配置、擅自升级/修改面板源码，或把带凭据的订阅上传第三方转换网站。需要变更方案或升级时另取授权。

### 2.4 操作边界与恢复

常规安装、配置、注册服务、授权范围内创建资源由 AI 连续完成。删除已有资源、关闭公网 SSH、停旧代理、整机重启、轮换秘密按配置和已有授权判断，不重复询问已经明确批准的事项。

每阶段备份将修改的配置，语法检查通过再重载；失败回滚本阶段，保留其他可用服务。SSH/防火墙变更保留现有会话并测试第二条连接，始终保留云控制台救援。

客户端测试优先使用隔离的本地代理端口，保护正在承载 AI/SSH 会话的网络，不直接切断当前全局代理或 Exit Node。

## 3. AI 分阶段部署与内部验收

各阶段均由 AI 操作、检查和排错，用户无需逐条执行命令。

### A. 只读发现和恢复基线

**操作：** 核对 SSH 别名实际地址、主机指纹、系统/架构、sudo、内存/磁盘、时间同步、路由、监听、云防火墙和 UFW/nftables/iptables。记录已有 Docker、旧代理、数据库、证书、Tunnel、Tailscale，区分本部署与其他业务。

首次 SSH 指纹通过可信控制台核对；`ssh-keyscan` 只能采集候选，不能证明身份。快照策略为 required 时，不可创建或未取得所需授权就停止变更；if_available 时按授权创建，不可用则记录替代备份方案；disabled 时跳过。列出已有配置/数据的初始备份清单，阶段 B 在首次业务变更前完成加密备份；新空机记录无历史应用数据，不伪造备份成功。

**通过：** 实例唯一、登录/救援可用、资源足够，已有业务和回滚点清楚。

**失败：** 身份/权限有疑问则停止相关变更，不关闭主机密钥检查绕过。

### B. 解析配置和基础环境

**操作：** 完成第 1 章校验，保存 resolved；核对域名与云账号；安装必要依赖、检查时间同步。新 SSH 别名包含正确 HostName/User/Port/IdentityFile；不覆盖指向其他主机的既有别名。

在改动已有业务配置前，先准备秘密保存渠道及备份加密身份，按阶段 J 的一致性与加密方法完成初始备份；J 再建立长期调度和恢复验收。migrate 必须此时读取 source_state_file、验证来源备份/秘密引用，明确要保留的协议密钥、设备身份、Sub ID、路径和公网入口，并预先映射到目标状态。后续阶段直接使用迁移映射，不能先生成一套新身份到 J 才考虑保留旧身份。

锁定软件版本。需要禁用密码登录时先从第二个连接验证公钥，检查 `sshd -t` 和实际生效配置，再重载和复测。

**通过：** 无无效组合、占位示例和必需未解析项；秘密保存渠道可用。

**失败：** 补齐输入/依赖，不重置已有账号。

### C. 可选 Tailscale/Exit Node

**跳过：** `features.tailscale=false`。

**操作：** 安装或复用 tailscaled，设备名用部署名，首次完成授权。通过 Tailscale IP 测试原生 OpenSSH，不启用 Tailscale SSH。检查云内网共享地址与 tailnet 的路由关系。

开启 Exit Node 时持久化 IP 转发，核对转发/NAT 与访问授权，在控制台批准路由。发布 Exit Node 不等于让服务器自身改用其他 Exit Node。

**本阶段通过：** 设备身份、服务持久化、私网 SSH 正常；Exit Node 开启时转发/授权与发布状态正确。真实设备出口能隔离测试则提前测，否则留到 K/第 4 章，不能为此切断当前 AI 会话或阻塞其余部署。记录 direct/relay，中继成功不能写成直连成功；真实出口未测需标待验收。

**失败：** 保留公网 SSH，不覆盖云监控/控制台网络规则。

### D. 防火墙与 DNS

**操作：** 按启用功能创建精确规则，先放行再收紧。保留已有业务和救援/监控；云厂商内网地址段从当前平台或实际配置核对，不能猜测。

| 对象 | 规则 |
|---|---|
| OpenSSH | TCP `ssh.port`，来源依最终策略；部署期保留可用连接 |
| VLESS | 开启时允许 TCP `resolved.ports.vless_tcp` |
| HY2 | 开启时允许 UDP `resolved.ports.hysteria2_udp` |
| Tailscale | 开启时核对 UDP `resolved.ports.tailscale_udp` 与实际监听 |
| 面板/订阅 | 仅监听 `invariants.management_listen`，不开放公网内部端口 |
| 其他业务 | 保留已确认规则与 `operations.extra_inbound_rules` |

已有全部端口放通规则会使精确规则失去收紧效果；先列清受影响业务再按授权替换，不得只添加规则就声称完成。无法处理则报告未达标项。主机规则需持久化，不能只改临时状态。

创建启用节点的灰云 A；双栈端到端验证后才加 AAAA。订阅/面板 DNS 留待 Tunnel 发布。开启 Clash Fake-IP 时客户端可能得到虚拟地址，应从可信解析路径交叉验证，不能将 Fake-IP 写入云 DNS。

migrate 若保留已有域名，此阶段只准备目标地址和切换差异，不将正式 DNS 提前指向新服务器。新域名可按计划创建；原域名的切换保留到 K 的切换前验证完成之后。

**通过：** 新建 DNS 指向正确实例，规则与真实监听一致，无未解释的公开内部端口。迁移保留旧域名时核对旧指向未改变和待切换计划正确，正式新指向留到 K 复验。

**失败：** 回滚本阶段改动，不清空整机防火墙。

### E. 安装或接管 3x-ui

**操作：** 原生 systemd + SQLite。初装确保面板不暴露公网，优先以受限配置接口设置回环监听，再通过 SSH 转发使用界面。已有安装先备份读取设置。

凭据与路径按秘密工作流创建/复用。内部 HTTP 仅供本机 cloudflared/SSH 转发；公网 TLS 由 Tunnel 提供。启用配置要求的 TOTP 并保存恢复方法；不启用不需要的 Bot/API/公开注册。

```text
用户电脑 127.0.0.1:<resolved.ports.ssh_local_forward>
    → SSH 加密连接
    → 服务器 127.0.0.1:<resolved.ports.panel_loopback>
```

浏览器使用电脑端口；Cloudflare 使用服务器端口。AI 生成正确转发命令和实际面板入口并保存到密码库，不能盲目拼接某旧版本的 `/panel` 路径。

**通过：** 面板只监听回环，登录/TOTP 可用，重载后配置仍生效，x-ui 开机自启。Xray 是子进程还是独立单元按实际安装，不虚构服务名称。

**失败：** 恢复配置/数据库，不默认重置凭据或随机路径。

### F. VLESS/REALITY

**跳过：** `features.vless_reality=false`。

**操作：** 从服务器验证候选的 DNS、TCP、TLS 1.3、证书链、主机名/SNI 和适用 ALPN，结合当前官方版本要求筛选。OpenSSL 使用失败返回选项如 `-verify_return_error` 并检查验证结果，不能只看退出码。目标可达不保证所有运营商路径都可用。

入站使用 `resolved.inbounds.vless_remark`、resolved 域名/TCP 端口、`reality.transport`、resolved 目标/SNI、`reality.sniffing`；按版本把 `reality.flow` 放到客户端记录，把 `reality.client_fingerprint` 放到导出客户端。密钥用核心原生工具首次生成，已有密钥、Short ID、UUID 保留。接管已有入站先复用其记录 ID；默认备注变化不是重建入站的理由。

**本阶段通过：** 语法校验和监听通过，握手参数与待建设备配置准备完成。真实客户端连接需等阶段 H 创建设备后在 K 统一验收，不因尚无客户端而阻塞后续阶段。

**失败：** 分层查版本、SNI、公钥、Short ID、Flow、时钟、网络，不凭一次失败断言 IP 被封。

### G. HY2、证书与续期

**跳过：** `features.hysteria2=false`。

**操作：** Cloudflare Token 限指定 Zone 的 DNS Edit；传入 resolved Zone ID。所用客户端确需区域发现权限时增加最小读取权限。若启用 Token 客户端 IP 限制，应匹配服务器出口而非用户电脑。[acme.sh DNS API 说明](https://github.com/acmesh-official/acme.sh/wiki/dnsapi#1-cloudflare-option)

DNS-01 为 resolved HY2 域名签发证书，通过 ACME 安装机制部署到 `resolved.cert_file` 与 `resolved.cert_key_file`，不直接依赖 ACME 内部缓存目录。核对服务身份与私钥读取权限，不改成全员可读。

完整链为：**计划任务 → DNS-01 → 安装到固定路径 → 配置校验 → 实际服务重载证书 → 记录结果**。保存并验证重载命令；如果需重启 x-ui，记录对现有连接的短暂影响。[ACME 安装和重载说明](https://github.com/acmesh-official/acme.sh#3-install-the-certificate-to-apachenginx)

检查 SAN/有效期、完整链、公私钥匹配、服务实际呈现证书、续期任务用户/环境、Token 有效性。验证计划任务和重载不应反复向生产 CA 强制签发；必要签发演练使用测试环境，测试证书不能当正式证书。

HY2 入站使用 `resolved.inbounds.hysteria2_remark`、resolved 域名/UDP 端口/证书及 `hysteria2` 参数；客户端必须验证证书。

**本阶段通过：** UDP 监听、证书安装/续期/重载准备有证据；阶段 H 后在 K 用真实客户端确认协议和服务实际证书。`nc -u` 或 `UNCONN` 不能单独证明 HY2 成功。

**失败：** 保留已可用节点，检查证书、Auth、版本、UDP 与 MTU；局部网络失败先记待定位。

### H. 用户/设备账号、标准订阅与默认自动识别

#### H.1 身份、关联入站与认证

初始 `clients` 清单由 AI 在本阶段创建，不让用户再去面板重复创建。按稳定账号名及已保存记录 ID 匹配，应用 `client_account_policy.mode`：

- `per_person`：默认一人一个账号，例如本人 owner、朋友 friend-01；同一人的 Mac、手机、Windows 可以共用该账号的一条订阅。统计、额度、撤销权限也一起共享，不再区分设备。
- `per_device`：按设备独立账号，例如 owner-mac、owner-phone，便于单独统计/撤销。不同设备保留不同 UUID/Auth/Sub ID；同一设备的多种 App 可以共用其账号。
- 不同朋友始终使用各自独立随机凭据，不能把 owner 分享给朋友；不能只建立同名备注或复制 Sub ID 来代替面板真实的关联机制。

一个账号关联当前启用的协议入站：VLESS 使用 `resolved.inbounds.vless_remark`，HY2 使用 `resolved.inbounds.hysteria2_remark`，后台以其实际记录 ID 建立关联。只开启一种协议时仅关联一种，节点数量也只应为一个。

认证字段不能混淆：

| 字段 | 用途与默认处理 |
|---|---|
| UUID | VLESS 认证；产品原生工具首次随机生成，重跑保留 |
| Hysteria 认证 / Auth | HY2 的认证秘密，导出配置常叫 password；必须有独立随机值，不能因通用密码栏为空就当作无认证 |
| 通用密码 / Password | 当前 VLESS + HY2 组合不使用，可留空；面板默认生成了也不意味着 HY2 改用此字段 |
| 订阅 ID / Subscription ID | 此账号的私密订阅标识；产品随机生成，每个账号不同 |
| Flow | 有支持 TLS/REALITY 的 VLESS 入站关联后才显示；采用 `reality.flow`，默认普通 Vision；HY2 不使用 |

默认保留普通 `xtls-rprx-vision`。Xray 客户端的 `xtls-rprx-vision-udp443` 表示允许经过该 VLESS 出站、目标为 UDP/443 的流量，不是开放服务端 UDP 端口或启用 HY2；未验证全部目标客户端兼容前不为“更快”擅自替换。3x-ui v3.11.0 生成服务端入站时会将带后缀项转换为普通 Vision；其他版本仍需核对。[Flow 官方说明](https://xtls.github.io/config/outbounds/vless.html)

按 `clients[].quota_gib_total`、到期、IP/HWID 限制设置并验证。0 表示不限额/不限制；到期留空表示不过期。v3.11.0 中同一客户端跨关联入站合并统计，账号总额度不是每协议各一份；服务器云套餐仍由所有用户共同消耗。AI 记录实际版本的 `resolved.client_quota_scope`，不能把旧“每入站额度”假装成共享额度。产品不能实现要求的非零共享额度时报告未达标，不自行翻倍分配或停用其他人。[v3.11.0 流量合并依据](https://github.com/MHSanaei/3x-ui/blob/v3.11.0/internal/web/service/inbound_traffic.go)

#### H.2 统一入口与原生字段映射

订阅开启时只监听回环和 resolved 订阅端口。路径/反向代理 URI 从第 0 章构造：

| 用途 | 前缀，不含秘密 Sub ID |
|---|---|
| **标准 SUB，默认分发这一项** | `https://{{resolved.subscription_host}}{{subscription.raw_path}}` |
| 显式 JSON，进阶兼容入口 | `https://{{resolved.subscription_host}}{{subscription.json_path}}` |
| 显式 Clash/Mihomo，兼容及排错入口 | `https://{{resolved.subscription_host}}{{subscription.clash_path}}` |

保留末尾 `/`，再拼接账号自己的 Sub ID；公网链接不含内部端口。显式 JSON/Clash 是独立导出入口，分别受顶部 json_enable/clash_enable 控制，关闭 JSON 自动识别不等于关闭显式 JSON 导出。关闭的格式不交付不可用链接，也不声称解析通过。界面/API字段按安装版本核对；不支持独立前缀时采用已验证的官方等效配置，不假设手改 URL 一定有效。

新部署默认开启原生自动识别，参考 v3.11.0 的实际字段映射如下；这不是需要修改产品源码的补丁：

| 第 0 章变量 | 面板实际字段 | 默认目标 |
|---|---|---|
| `subscription.clash_enable` | `subClashEnable` | true，提供原生 YAML 导出 |
| `subscription.clash_auto_detect` | `subClashAutoDetect` | true，全局应用到现有和以后新增账号 |
| `subscription.clash_user_agent_regex` | `subClashUserAgentRegex` | 使用顶部配置的正则，不编造其他字段名 |
| `subscription.json_enable` | `subJsonEnable` | true，保留显式完整 Xray JSON 导出 |
| `subscription.json_auto_detect` | `subJsonAutoDetect` | false，通用客户端不误收完整 Xray JSON |
| `subscription.raw_base64` | `subEncrypt` | true，通用列表采用 Base64 编码；Base64 不是秘密加密 |

标准 SUB 地址按请求的 User-Agent（客户端标识）选择格式：

| 客户端默认标识 | 同一个标准 SUB 地址应返回 |
|---|---|
| Clash Verge、FlClash、Mihomo | 原生 Mihomo YAML，包含此账号获准的节点 |
| Shadowrocket、v2rayN、v2rayNG | 通用 Base64 节点链接列表，包含同一组获准节点 |
| 未识别或空 UA | 默认通用列表；不保证未知 App 能解析 |

上表以默认 `clash_auto_detect=true` 为前提。若用户明确关闭自动识别，标准 SUB 对所有上述 App 均返回通用列表，是否 Base64 由 raw_base64 决定；Clash Verge/FlClash 应改用该账号的显式 Clash 路径。若连 clash_enable 也关闭，而清单仍要求 Clash YAML，则报告此需求未达标，不偷偷重新开启或引入第三方转换。

v2rayN 使用哪个核心不决定订阅更新请求的 UA；不要把 v2rayN/v2rayNG/Shadowrocket 加入 Clash 正则。用户自定义 UA 时恢复默认后复测，或使用对应显式格式入口。浏览器携带 `Accept: text/html` 直接打开时可能显示订阅说明页，不能把该页面当成 App 获取的配置。

标准二维码只编码该账号的一条标准订阅 URL，不是同时装了 YAML 和 Base64 两个文件；真正格式在 App 发起订阅更新时由服务器选择。扫描某 App 不支持的导入方式时，改为在其“添加订阅”粘贴同一完整 URL，而不是随意换 JSON。复制完整链接、扫描该项二维码是两种输入方式，不是两种账号。单节点二维码和下载文件只是快照，不替代动态订阅。

自动识别只负责格式，不是访问授权；得到有效私密 URL 的人可以取得其中凭据。因此不能发到公开论坛、在线二维码生成器或第三方订阅转换站。[3x-ui v3.11.0 自动识别实现](https://github.com/MHSanaei/3x-ui/blob/v3.11.0/internal/sub/controller.go)

#### H.3 安全保存与生效

1. 先读取真实设置和当前版本字段，受限保存恢复快照；只改变第 0 章目标与真实状态之间的必要差异。
2. 使用原生设置 UI/API。若接口要求提交整份设置，先读取完整设置视图，按该版本机制保留被遮蔽的 Token、2FA/TOTP 密钥及其他秘密；不得把页面/API返回的空白秘密当作要清空的值，也不能只提交上述几个键而把其余设置重置。
3. 保存前后核对目标字段回读、非目标键没有未解释变更、已有 UUID/Auth/Sub ID、面板凭据和2FA未变。出现意外差异先按受限快照安全恢复，复测；“还没重启”不代表数据库变更尚未生效。秘密和完整设置不输出到普通日志。
4. 按实际版本执行必要重载。v3.11.0 在初始化订阅控制器时读取自动检测及正则，需要重启 x-ui 才加载；该服务也管理 Xray，可能短暂中断节点，须说明影响并在允许窗口执行，随后复测。不要把修改数据库成功当作运行态已应用，也不在没有配置变化时反复重启；上次中断在“已保存未重载”时，即使数据库已是目标值，也须根据运行态检查补做必要重载。
5. 这是一次全局订阅设置。以后通过面板新建普通账号时由面板热添加用户或安排必要的核心更新，不要求用户每次 SSH 重启面板；保存失败或未生效仍需检查实际错误。

#### H.4 本阶段内部验收

开启订阅及自动识别时，本地用同一有效标准 URL 分别模拟上述 UA，检查返回格式可解析、身份正确、节点数等于获准协议数，无错误页/其他用户配置。穿插请求 Clash → Shadowrocket → FlClash → v2rayNG → Clash，保持同一 URL、不靠随机查询串绕过缓存。验证 `Cache-Control` 含 `no-store`，记录 Content-Type、Vary 和缓存状态；Vary 缺失在正确 no-store 下不单独判失败，但不能允许强制缓存串格式。公网检查等 I 发布后在 K 完成。明确关闭自动识别时，核验标准 URL 对所有 UA 均返回通用列表，改测各已开启的显式格式路径，自动识别记为按配置 skipped，不宣称已开启。

无效 Sub ID 不能取得有效配置；已有多个账号时逐一核对其 URL 不返回同一套身份，仅一个账号时不伪报完成多账号隔离实测。开启的显式格式入口也必须可解析，关闭项标 skipped。关闭订阅时仅检查私密文件/链接格式与账号映射，自动识别标 skipped。所有检查不打印完整 URL、响应正文或凭据。

**失败：** 查路径、前缀、监听域名、格式、UA 和缓存。根路径 403 不等于有效订阅路径失败；已存设置但未重载、误用旧账号、客户端自定义 UA 均应分别排查。不能关闭证书验证、上传第三方转换，或静默关闭自动识别后宣称通过。

### I. Cloudflare Access/Tunnel

**跳过：** `resolved.tunnel_required=false`。

**操作：** 仅在 panel_access=cloudflare_access 时先配置面板 Access，再发布面板路由。精确允许 `cloudflare.admin_emails`，不设 Everyone/Bypass，采用指定 IdP 与会话时长。ssh_only 时跳过所有面板公网域名、IdP、Access 和 AUD 操作；若订阅开启，本阶段只发布订阅。

创建或复用登记的 Tunnel，安装连接器，核对出站连接；Token 存受限配置/秘密文件，不进普通日志。只发布启用的路由：

迁移保留旧公网入口时，不把尚未验收的新连接器直接加入承载旧服务的 Tunnel，否则可能提前分流用户请求。先使用独立的目标 Tunnel/隔离验证路径；原 DNS/路由只生成待切换计划，到 K 验证后才应用。

| 路由 | 源站 | Access |
|---|---|---|
| resolved 面板域名 | 回环地址 + resolved 面板端口 | 公网面板模式必须启用 |
| resolved 订阅域名 | 回环地址 + resolved 订阅端口 | 不启用交互式 Access |

公网面板路由启用源站令牌验证，例如 Protect with Access，核对组织和应用 AUD；不套用到订阅。SSH 转发仍直达回环面板，作为 Cloudflare 故障时的应急入口。[Cloudflare 官方说明](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/)

DNS 指向正确 Tunnel，公网证书有效；订阅不返回缓存错误页或浏览器挑战。订阅响应保留 `Cache-Control: no-store`，该主机/路径不使用 Cache Everything、强制 Edge TTL 或忽略源站禁缓存的规则；检查源站与公网响应、交叉 UA 返回格式，记录 Cloudflare 缓存状态，不能只靠刷新浏览器判断。若 WAF/挑战阻断订阅，仅对必要主机/路径最小调整，不关闭整个 Zone 保护。

**通过：** Healthy 且已发布路由的真实请求到源站；公网面板开启时验证 Access 拒绝未授权身份及允许管理员；订阅开启时验证无交互更新。迁移尚未发布的正式路由记录待 K 切换后验收，先验证隔离目标。未启用分支标记 skipped；内部端口公网不可达。

**失败：** 保留 SSH 转发，查源站/TLS/路径/策略/日志；不临时公开面板端口。

### J. 加密备份、维护和迁移

**操作：** 建立每日服务器备份与本机登录/每日拉取任务，记录执行用户、名称、时区、日志。服务器定时任务支持错过后补跑；本机使用其原生调度器，不要求用户持续开终端。

SQLite 使用受支持的在线备份或在批准窗口停止写入后复制，不能只复制正在写的 `.db` 就声明一致。归档包含数据库、配置、协议密钥、证书/续期配置、恢复必要的 Tunnel/秘密材料及状态；秘密进入加密归档，不进报告。

age 公钥在服务器加密，解密身份保存在本机/密码库，不能随服务器备份一同存放。归档用唯一时间戳、校验和、临时文件后原子完成。首次在本机隔离目录解密，检查数据库完整性和关键文件，不启动第二个使用相同身份/域名的服务。

服务器保留 `backup.server_retention_count` 份已完成备份，本机保留 `backup.local_retention_count` 份。新备份成功后才轮换，至少保留一份已验证可恢复的备份。本机关闭时服务器继续备份，上线后拉取仍可用归档；服务器轮换意味着部分中间日期可能无法补齐，报告要说明异地恢复点。

传输/恢复检查失败不删本机旧备份。服务器按约定数量保留，不无限占满磁盘；长期传输失败或达到磁盘阈值，写入异常状态并通过已有告警渠道报告。没有告警渠道时明确记录，不能承诺自动通知。

按 operations 限制本部署日志和检查到期/备份结果。active 不等于重启可恢复，还需 enabled、持久配置和依赖。只有获准且 `allow_host_reboot=true` 才重启验收，否则标注“已检查自启，未实际重启”。

**迁移：** 使用阶段 B 已确认的来源状态和身份映射；此阶段只做最终增量同步与切换准备。新节点先通过 K 的隔离测试，再按获准窗口切换 DNS/订阅并复验，避免两台机器争写同一证书/DNS资源。切换失败回退原路由，旧节点保留至观察期结束且取得停用授权。不可在最终验收前把正式订阅切到未测节点。

**通过：** 首份加密备份、本机拉取、隔离恢复检查、计划任务均验证；维护和迁移待办明确。

**失败：** 保留旧有效备份和运行服务；缺少可恢复备份不能标全部完成。

### K. AI 总体验收

按启用功能检查，关闭项标 skipped：

新建模式此时设备与必要公网路由已创建；迁移模式目标与隔离验证路径已准备。统一执行 F/G/H 留待本阶段的端到端测试。AI 可使用经过版本核对的临时客户端核心和隔离本地代理端口；不修改用户全局网络。无法自动完成的真实设备测试标为待用户第 4 章验收，不伪报通过，也不倒退重复安装。

迁移分两次验收：切换前直接连接新服务器 IP 并保留所需 SNI/Host，或使用独立测试路由，验证目标服务；通过后在授权窗口应用待切换 DNS/路由，再按正式域名复验。切换前正式域名仍指向旧机属预期，不能误判失败，也不能在仅隔离验证后标记迁移全部完成。

- 服务运行、配置语法正确、自启存在，无本次新增的未解释失败。
- DNS、端口、回环/公网边界正确，IPv6 未绕过访问限制。
- 启用协议通过真实客户端明确选中节点测试；服务器直连不能替代代理测试。
- 订阅与设备权限匹配，Access 与应急 SSH 转发正常。
- 开启自动识别时，公网同一标准 URL 的 Clash Verge、FlClash、Shadowrocket、v2rayN、v2rayNG 默认 UA 均取得正确格式和授权节点；交叉顺序、no-store 及显式格式入口均验证，记录实际开关/正则，不拿预期配置代替回读证据。
- Clash 导出开启时，从标准 URL 的 Clash 响应取得完整原生配置；明确关闭自动识别时从显式 Clash 路径获取。在隔离进程逐个选择启用协议，验证出口与 HTTPS；通用订阅同时核对 UUID/Auth、SNI、Flow、节点数量。Clash 导出关闭则用所需的其他原生格式验收并记录该格式 skipped；仅用手写最小配置成功不能替代整份导出配置验收。
- 报告明确区分“模拟 UA 格式测试”“隔离真实内核联网”“各设备原生 App 导入”“其他运营商/网络和长期稳定性”。没有连接的手机或 Windows 不因 Mac 测试通过就标为实机通过。
- 续期重载链、加密备份、恢复和重跑映射有证据。
- 旧服务按授权保留，观察期未结束不自动删除。

最终仅将第 4 章交给用户；排错命令和日志由 AI 处理。

## 4. 用户最终简单测试与交付

### 4.1 首次部署：用户只做简单验收

AI 先把配置放到对应密码库条目，提供条目名称与导入方法，用户不必手抄 UUID/SNI/端口。

1. **导入一次：** 默认自动识别开启，在 App 的“添加订阅/扫码订阅”导入自己的标准 SUB 链接或该项二维码；不是在浏览器打开就完成导入。同一人的其他 App 采用同一入口，per_device 则分别使用各设备自己的入口。明确关闭自动识别时，Clash 使用已开启的显式 Clash 链接，通用客户端使用标准 SUB；订阅关闭则导入对应文件/二维码。确认节点数量与开启协议一致。
2. **切节点、开网页：** 分别选启用的节点，打开 AI 提供的出口 IP 与 HTTPS 检测页面；手机在常用移动网络再测一次。AI 核对出口、实际所选节点和服务端流量。只有一种协议就只测一种。
3. **登录一次面板：** 公网模式先通过 Access，再登录面板/TOTP；SSH 模式由 AI 启动转发并提供本机入口。
4. **仅启用 Exit Node 时：** 在设备选择该 Exit Node 并测出口，完成后恢复用户日常选择；不拿其他隧道的出口当成功证据。

用户只需反馈设备、网络、节点是否成功。未授权身份拒绝、端口边界、格式、备份等由 AI 内部验收。需要切换可能中断当前会话的网络时，AI 先安排可恢复通道。

| 交付项 | 内容 |
|---|---|
| 状态 | 全部通过 / 部分通过 / 未完成；明确未测/失败功能 |
| 版本 | 实际系统、组件、客户端版本及验证日期 |
| 入口 | 密码库条目；公开报告不含完整订阅 URL 和随机路径 |
| 订阅 | 标准统一入口、自动识别实际状态/正则、目标 App 的返回格式；显式格式入口仅作兼容 |
| 管理 | SSH 别名、应急转发、Tailscale/Exit Node 状态 |
| 运维 | 续期/重载、备份任务、最后可恢复点、保留数量 |
| 复跑 | 私有状态位置，再次执行用 reconcile，保留凭据 |
| 限制 | 未实测重启、某移动网络/客户端或异地备份时如实列出 |

### 4.2 后续维护：给朋友添加账号的详细步骤

本小节是部署完成后可选的日常维护说明，**不增加首次部署的手工任务**。初始清单由 AI 在阶段 H 创建；以后用户可以自己按下面步骤操作，或明确让 AI 代建指定朋友账号。以下以当前 v3.11.0 界面及默认自动识别开启为参考；若用户明确关闭，Clash 应使用显式 Clash 链接，其他通用客户端仍用标准 SUB，不能宣称所有 App 共用入口。未来版本先核对中英文名称和字段位置；不要因此更改软件源码。

#### 第一步：进入新增窗口

1. 用自己的管理员身份打开已保存的面板入口。公网面板先通过 Cloudflare Access，再登录面板和 TOTP；ssh_only 模式使用应急 SSH 转发入口。
2. 左侧点击 `客户端 / Clients`。
3. 点击 `添加客户端 / Add Client`。每位朋友建立一个独立账号，例如 friend-01、friend-02，不复制 owner 或上一位朋友的凭据。

朋友只是代理使用者，不是面板管理员；不需要把他加入 Cloudflare 管理员邮箱、Access 策略或 SSH。不要发送面板密码、API Token、ACME Token 或服务器私钥。

#### 第二步：“基本 / Basic”页

| 字段（中 / 英） | 填写方式 |
|---|---|
| 邮箱 / Email | 唯一标识，例如 friend-01；这里不要求真实邮箱，也不会因此发送登录邮件 |
| 关联入站 / Associated Inbounds | 选择 `{{resolved.inbounds.vless_remark}}` 和 `{{resolved.inbounds.hysteria2_remark}}`；只开启一种协议时仅选该项 |
| 启用 / Enable | 开启 |
| 总流量 / Total Traffic | 按需设置；0 不限，非零按所核对版本的账号合计额度执行；不是保证服务器套餐无限 |
| 到期时间 / Expiry Time | 留空不过期，或设置截止日期 |
| 首次使用后计时 / Start After First Use | 没有此需求保持关闭 |
| IP 限制 / IP Limit | 默认 0，避免同一朋友切换网络/多设备时误封；需要限制另行验证 |
| HWID 限制 / HWID Limit | 默认 0，部分 App 不提供硬件标识，不盲目开启 |
| 周期流量重置 / Periodic Traffic Reset | 没有需求保持从不 / Never；要按月重置需同时确认实际计额周期 |
| 备注、分组及其他高级字段 | 按需备注，未使用的保持默认；不添加外部订阅链接 |

入站下拉框应显示本部署的实际备注，不要照抄其他服务器的入站名；若找不到，先确认阶段 F/G 的入站已存在且启用。入站是服务入口，朋友账号是使用权限，两者不是同一对象。

#### 第三步：“凭据 / Credentials”页

1. UUID、订阅 ID、Hysteria 认证/Auth 保留面板新生成的随机值；为空时点击对应随机生成按钮。不要复制本人或其他朋友的值，不用易猜的名字充当认证秘密。
2. 通用“密码 / Password”不是当前 VLESS/HY2 所用字段，可以留空；若面板自动填了随机值也不影响这两种协议，不必拿它当作 HY2 密码。**HY2 使用的是专门的 Hysteria 认证/Auth，不能清空它。**
3. 先在“基本”关联支持 TLS/REALITY 的 VLESS 入站，再回来选择 Flow，采用 `{{reality.flow}}`，顶部默认值为普通 `xtls-rprx-vision`。仅关联 HY2 时没有 Flow 是正常的。
4. “链接 / Links”用于额外外部链接等功能，普通朋友无需填写，保持默认。
5. 点击底部 `创建 / Create`，等待成功。若报错先处理具体错误，不反复点击生成多个同名账号。

普通新增由面板应用到核心，支持时热添加；v3.11.0 必要更新会标记并由周期任务处理，可能等约30秒，也可能短暂影响现有连接。用户无需每次 SSH 重启整个面板。只有保存成功却未生效时才查实际配置/日志，不以重启或重新生成凭据代替定位。[账号应用流程](https://github.com/MHSanaei/3x-ui/blob/v3.11.0/internal/web/service/client_inbound_apply.go)

#### 第四步：只分享这位朋友的标准订阅

1. 回到客户端列表，找到新账号，例如 friend-01，确认其启用并关联预期入站。
2. 打开该行 `订阅信息 / Subscription Information` 或 `客户端信息 / Client Information`。
3. 找到 `标准 / SUB`，点击旁边复制按钮，得到**完整 HTTPS 地址**；蓝色显示文字可能只是 Sub ID，不能只发这一段。
4. 或打开同一项二维码，在私聊中给这位朋友，供客户端内的订阅扫码入口使用；不要发公开群、论坛或在线扫码网站。
5. Clash Verge、FlClash、小火箭、v2rayN、v2rayNG 均先用这条标准入口。不要选 JSON，也不要把下方单条 VLESS/HY2 二维码当成包含两节点的订阅。App 无订阅扫码功能时，在“添加订阅”粘贴同一个 URL。
6. 保持客户端默认 User-Agent。个别旧版本无法识别时，先记录版本并恢复默认 UA；仍不兼容才使用对应显式 Clash/JSON 入口，不能把失败一概归为服务器故障。

#### 第五步：朋友只做简单测试

更新订阅，节点数应等于其获准的协议数。启用双协议时分别连接两个节点，访问 `{{verification.ipv4_url}}`，结果应与 `resolved.expected_egress_ipv4` 一致；再打开普通 HTTPS 网站。手机切换 Wi-Fi/移动数据后重新连接，各测一轮；不要只看 ping/延迟数字。

反馈只需账号名称、App/版本、网络、协议和是否成功，不发送 UUID/Auth/Sub ID/完整链接。朋友同一账号的设备共享统计和额度；需要单设备撤销时另外建独立设备账号，而不是修改公共入站。

#### 第六步：维护、撤销及泄漏处理

- 停止某位朋友使用：只停用该客户端，保留历史，不停用公共入站，不影响其他人的权限。注意已有连接是否立即断开取决于核心应用机制，撤销后要验证新连接被拒绝。
- 链接泄漏：只更换 Sub ID 只能撤销旧的订阅下载地址，**不能撤回已经下载的 UUID/Auth**。先按授权停用泄漏账号，需要恢复服务时轮换其 UUID、HY2 Auth 及 Sub ID，更新相关设备并验证旧身份失效；不擅自轮换其他人或共享 REALITY 服务端密钥。
- 面板手工新增账号后，下次 AI reconcile 先读取真实清单并补充私有状态，不把未列入旧 YAML 的账号视为待删除对象。不要求普通用户手抄凭据去更新 YAML。
- 新增、停用、额度变更或轮换后应补做加密备份；用户可以明确让 AI 执行并核验，或等待已验证的下一次计划任务，未生成前不得声称已有对应恢复点。恢复旧备份可能重新启用已撤销账号，恢复后必须核对账号清单和授权状态。

### 4.3 后续建议与未完成项的交付规则

AI 按实际证据列出已完成、待用户验收、建议增强和主动跳过，不把建议自动当成新授权：

- 新账号各原生 App 与常用 Wi-Fi/蜂窝实测、跨网络与持续运行观察；模拟 UA 或单次内核测试不能证明长期稳定。
- 至少一个完整自动备份周期及本机拉取成功记录；本机常离线时说明异地恢复点缺口，可建议独立异地存储，但外部服务、费用和凭据另取授权。
- 解密身份的独立安全恢复副本由用户确认保管；不把唯一副本留在服务器或同一个易丢设备。AI 不擅自操作用户禁止访问的密码管理器。
- 可建议主动告警覆盖服务、磁盘、证书到期、备份新鲜度和流量；只有日志上限或定时任务不等于告警已接通，要说明接收渠道是否存在并经过测试。
- 文件/数据库级恢复检查与隔离整机灾备演练分开记录；未获新资源/切换授权不部署第二台同身份服务，不把“有备份文件”说成已完成整机恢复。
- SSH 来源收紧、密钥管理、Tailscale/Exit Node 及第二管理员按实际需求安排；保留救援/第二连接，不能只为安全建议贸然关闭唯一公网 SSH。
- 定期安全更新先核对版本兼容、备份、维护窗口及回退方案，不因有新版本就自动升级核心。真实重启验收仍遵循 `operations.allow_host_reboot`。

检查日期和证据日期分开写：仅查看历史本地报告时，不能宣称已检查今日线上运行、当日备份或告警。

## 5. AI 排错附录：按需使用

### 5.1 分层定位

按 DNS → 路由 → TCP/UDP 到达 → 协议握手 → 认证 → 服务器出站 → 目标 HTTPS → 客户端规则检查，保存脱敏证据。

TCP 成功不等于 REALITY 成功，UDP 监听不等于 HY2 成功，ping/延迟不等于网页可用，Tunnel Healthy 不等于源站正常。抓包过滤使用实际目标流量出口，不能假定浏览器查 IP 与 SSH/节点连接一定走相同出口。

### 5.2 明确代理路径的测试

发现客户端实际选中节点和 `client_network.proxy_endpoint`，使用显式 HTTP/SOCKS 代理测试，并清除会使该请求绕过代理的 NO_PROXY 设置。先切待测协议，再建新连接，核对出口与流量；SOCKS 远端解析模式需明确 DNS 语义。

`curl --noproxy '*'` 用于直连基线：系统代理模式会绕开代理，TUN 模式仍可能被虚拟网卡接管，不能当统一代理验收。控制 API/socket 从安装发现，不硬编码 `/tmp` 路径；认证信息安全读取，不输出配置秘密。

### 5.3 DNS/TUN 可选配置

仅 `client_network.apply_profile=true` 时修改客户端。备份当前生效配置和覆写来源，记录恢复方法；不把自动生成文件当持久配置，不全局覆盖其他订阅。

- preserve 保留当前 DNS；custom 从顶部参数渲染并验证解析器可达，中国网络示例不适用于所有地区。
- 使用回环 DNS 监听和空闲端口；开放局域网 DNS 是另一个明确需求。
- respect-rules 仅让 DNS 连接遵循规则，不能保证每份订阅都能到上游；节点域名解析与 DNS 上游域名引导分别验证。
- direct-nameserver 用于 DIRECT 出口，不自动等于国内域名；实际分流由规则决定。
- 不把 `#PROXY` 或第三方订阅私有组名写入跨订阅全局覆写；需要固定 DNS 出口时在对应订阅使用真实存在的组。
- Fake-IP 排除不能让公网 DNS 认识私有 MagicDNS；保留系统分域解析或配置经验证的专属解析路径。
- TUN stack/MTU 根据版本与实际问题选择，不把单次排错值当通用最优值。

字段含义见 [Mihomo DNS](https://wiki.metacubex.one/config/dns/) 与 [TUN](https://wiki.metacubex.one/config/inbound/tun/) 官方文档。

### 5.4 Tailscale 与节点路由

| 场景 | 处理 |
|---|---|
| 仅系统代理 | 不替用户开启 TUN；明确代理端口测试 |
| Clash TUN + Tailscale 私网，无 Exit Node | 检查两者路由/DNS，按需排除已确认的 tailnet 路由 |
| Tailscale Exit Node | 首测单独使用，再验证与其他隧道共存的路由优先级 |
| 自建节点上游连接 | 验证不递归进入自身，结合核心出站绑定和路由排除 |

`100.64.0.0/10` 是共享地址空间，不为 Tailscale 独占；云内网/运营商可能使用其中地址，不能一概当成本 tailnet。IPv6 tailnet 路由也从实际配置核对。

DIRECT 规则不能代替操作系统路由检查。是否排除服务器公网 IP 取决于核心上游连接方式，应先观察，避免把有意使用的链式连接强制改成不可达直连。不硬编码网卡 en0/en1，不盲目关闭 Tailscale DNS。

### 5.5 常见错误判定

- 域名与 Sub ID 粘连：检查前缀末尾 `/`，Raw 同样必须带顶部 raw_path。
- 订阅带内部端口：核对所有格式的公网 URI，不只改 Raw。
- 根路径 403：用有效订阅路径验证；不公开路径和完整响应。
- HTTPS 403：区分访问策略/挑战与连接失败；TLS 成功不代表用户业务已可用。
- 两个空输入哈希相同：不能证明证书匹配。先断言文件存在可读，再用失败即停止的流水线比较公钥。
- 文件证书有效但客户端过期：查服务实际加载证书/重载记录，不关闭验证。
- SSH 转发拒绝连接：分别查本机转发进程、服务器回环监听和面板路由，不混用端口。
- Clash 用标准 SUB 却收到 Base64：核对原生 Clash 导出、自动检测开关、正则、请求实际 UA 和运行态是否完成重载；不要先改 UUID/Auth。
- 同一 SUB 在不同 App 收到相同错误格式：交叉复测并检查强缓存/客户端缓存；禁止用随机查询串掩盖串格式问题后宣称修复。
- 浏览器打开 SUB 显示 HTML：先看 Accept:text/html 与客户端真实更新请求；浏览器说明页不等于错误配置。

## 6. 私有文件与公开教程

公开保留未填写模板。真实配置、状态、客户端文件、日志、截图和备份放私有工作目录，设置权限并在可能的 Git 仓库建立忽略规则；已跟踪文件不能靠 `.gitignore` 自动脱敏。

发布检查包括待提交文件、已跟踪文件和将发布的历史内容。`git diff --check` 只查格式，`git status` 不证明无秘密；人工或使用合适扫描工具核对真实 IP/域名/邮箱、随机路径、UUID/Auth/Sub ID、私钥、TOTP、Token 和备份身份。

公开示例使用 example.com 和文档保留地址。若秘密已公开，处理泄漏凭据及历史副本，不能仅删当前一行就认为泄漏消失。

## 7. 官方资料

- [3x-ui 仓库与发行版](https://github.com/MHSanaei/3x-ui)
- [3x-ui 文档](https://docs.sanaei.dev/docs/)
- [3x-ui v3.11.0 标准订阅自动识别实现](https://github.com/MHSanaei/3x-ui/blob/v3.11.0/internal/sub/controller.go)
- [3x-ui v3.11.0 原生设置与默认 UA 规则](https://github.com/MHSanaei/3x-ui/blob/v3.11.0/internal/web/service/setting.go)
- [3x-ui v3.11.0 客户端表单](https://github.com/MHSanaei/3x-ui/blob/v3.11.0/frontend/src/pages/clients/ClientFormModal.tsx)
- [3x-ui v3.11.0 账号流量合并](https://github.com/MHSanaei/3x-ui/blob/v3.11.0/internal/web/service/inbound_traffic.go)
- [Xray REALITY](https://xtls.github.io/config/transports/reality.html)
- [Xray VLESS 与 Flow](https://xtls.github.io/config/outbounds/vless.html)
- [Tailscale Exit Node](https://tailscale.com/docs/features/exit-nodes/how-to/setup)
- [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/)
- [Cloudflare Access 与源站令牌验证](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/)
- [acme.sh Cloudflare DNS API](https://github.com/acmesh-official/acme.sh/wiki/dnsapi#1-cloudflare-option)
- [acme.sh 证书安装和重载](https://github.com/acmesh-official/acme.sh#3-install-the-certificate-to-apachenginx)
- [Mihomo DNS](https://wiki.metacubex.one/config/dns/)
- [Mihomo TUN](https://wiki.metacubex.one/config/inbound/tun/)
- [age 加密工具](https://github.com/FiloSottile/age)

执行时核对当日官方版本与界面，将采用版本和真实测试证据写入私有状态。本文定义部署目标和流程，不将单台服务器的历史排错结果当作所有网络的保证。
