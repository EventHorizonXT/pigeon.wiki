# 3. 私人中继：1 分钟部署 Workers 承载私聊与多群聊（推荐默认）

> **一句话结论**：只需 **1 个 Cloudflare Worker**，应用层不限群组数量即可承载你的**全部私聊与多个加密群组**（实际容量受 Cloudflare 平台配额约束），零 VPS、零外置数据库、低运维成本！

---

## 一、为什么把 Cloudflare Workers 私人中继设为默认推荐？

| 对比维度 | Cloudflare Workers 私人中继（推荐默认） | 独立单房间（进阶高隔离） | Rust / Docker 自建中继 |
| --- | --- | --- | --- |
| **需要自己买服务器吗？** | **不需要**（Workers 免费计划） | 不需要（CF / Vercel） | 需要常驻 VPS / NAS |
| **一个部署能建几个群？** | **应用层不限群组数 + 全部私聊**（受 Cloudflare 平台配额约束） | **1 个部署 = 1 个房间** | 应用层不限群组数 + 全部私聊（受服务器磁盘/内存约束） |
| **内置数据库与实时推送** | 内置 SQLite Durable Object + WS Hibernation | CF 同左；Vercel 需 Upstash Redis | 本地 SQLite + WS |
| **访问控制** | 默认 Fail-Closed：`RELAY_SECRET` / `ALLOWED_FPRS` | 默认 Fail-Closed：`ROOM_SECRET` / `ALLOWED_FPRS` + 可选 `JOIN_APPROVAL` | 内网/反代或自控 |
| **分享接入方式** | 一键复制 **`pigeon://relay?...`** 邀请链接 | 一键复制 `pigeon://room?...` 邀请链接 | 手动填 `wss://` 地址 |
| **端到端加密强度** | OpenPGP + 抗量子双层，服务端盲转发 | OpenPGP + 抗量子双层，服务端盲转发 | OpenPGP + 抗量子双层，服务端盲转发 |

> **小提示**：三者可以**同时混用**！日常用 1 个 Cloudflare Workers 私人中继聊全部私聊和群聊，遇到需要物理隔离或管理员审批入群的场景再单独开一个 **[独立单房间](02-Independent-Room-Deploy)**。

---

## 二、1 分钟一键部署 Cloudflare Workers 私人中继（推荐默认）

只需要一个 **GitHub 账号** 和一个 **Cloudflare 免费账号**，全程不用敲代码：

### 第 1 步：生成 `RELAY_SECRET`
1. 点击密鸽 App 侧栏最底部的 **「私人中继」**。
2. 切换到 **「1 分钟部署 Workers 中继（推荐）」** 页签。
3. 填写 `RELAY_NAME`（默认 `密鸽私人中继`），App 已自动生成高熵随机 **`RELAY_SECRET`**（可点「重新生成」）。
4. *（可选）* 勾选 **「将本机 PGP 指纹加入白名单（ALLOWED_FPRS）」** 并填入好友指纹（支持逗号/换行分隔和 4 位分组空格），只允许名单内设备接入。

### 第 2 步：一键部署并设置 Secret
1. 点击 **「一键部署到 Cloudflare Workers」**（自动克隆独立的 `pigeon-relay/cloudflare` 模板）。
2. 登录 GitHub 和 Cloudflare，完成 Worker 创建。
3. 进入 Cloudflare Dashboard → **Workers & Pages** → 你的 Worker → **Settings → Variables and Secrets**：
   - 修改 `RELAY_NAME`（可选）
   - 添加加密 Secret **`RELAY_SECRET`**（Type 选 **Secret**），粘贴 App 生成的口令
   - *（可选）* 填写 `ALLOWED_FPRS`
4. 保存并等待生效，复制 Worker 域名（类似 `https://pigeon-relay.<子域名>.workers.dev`）。

> **安全说明**：未配置 `RELAY_SECRET` 或 `ALLOWED_FPRS`（且未显式开启 `ALLOW_PUBLIC_RELAY=true`）时，中继默认 **Fail-Closed** 返回 `500 bad_config` 拒绝开放；`key_lookup` 仅限已认证成员调用，陌生人无法枚举或抓取公钥；`/health` 不泄露任何账号、群组或指纹信息；本机保存 `RELAY_SECRET` 时始终通过本地数据密钥静态加密存储在 `relaySecretEnc` 中，锁屏即从内存清空。

---

## 三、连接私人中继与分享 `pigeon://relay` 邀请链接

### 你自己连接
1. 在 App 弹窗点击 **「部署好了，去连接中继」**（会自动切到「连接私人中继」并预填刚才生成的 `RELAY_SECRET`）。
2. 粘贴 Worker 域名，可先点 **「探测中继」** 确认状态与是否需要口令，再点 **「连接私人中继」**。
3. 连接成功后状态变为绿色 **「已连接：中继名称」**。

### 邀请好友 / 群成员接入（对方只需 5 秒）
1. 在已连接状态栏点击 **「复制中继邀请链接」**，得到 `pigeon://relay?url=...&secret=...&name=...`。
2. 发给好友后，对方只需在 App 侧栏点 **「加入房间」**（或「私人中继」→「连接私人中继」）直接粘贴链接，**密鸽会自动识别并填充地址和口令**，点一下即可完成签名接入！

---

## 四、在私人中继上加好友、建群与管群

### 添加联系人
- **同中继成员（推荐）**：连上私人中继后，在 **「添加联系人 → 同中继成员」** 可直接浏览并搜索同中继上开启可见的成员，点击 **「添加」** 后本机会重新拉取公钥材料，本地派生并核验 OpenPGP 指纹（忽略服务端返回的昵称；若对方附带 `BundleV2` 密钥束，则额外校验 Ed25519 + ML-DSA-65 双自签名与 PGP 绑定签名）。
- **按指纹查找**：让好友复制他的 PGP 指纹（40 或 64 位十六进制），你在 **「添加联系人 → 按指纹查找」** 粘贴即可拉取对方的公钥/抗量子密钥束（对已选择隐藏的成员依然有效）。
- **手动导入公钥**：见 **[4. 离线密文块与端到端加密文件](04-Offline-Ciphertext-And-Files)**。

### 「在此中继中隐藏我」隐私开关
- 打开 **「私人中继 → 连接私人中继」**，勾选 **「在此中继中隐藏我（不被同中继成员目录发现）」**；
- 偏好按**每个中继地址（规范化 URL）独立加密保存**，不会串到其他中继；连接前勾选即可在首次握手帧中携带隐藏标记（零暴露窗口），连接后切换会严格等待服务端确认 `visibility_ok`；
- 默认策略：配置了 `RELAY_SECRET` 或 `ALLOWED_FPRS` 的私人中继默认开启成员目录，公开开放中继（`ALLOW_PUBLIC_RELAY=true` 且无口令/白名单）默认关闭（均可通过环境变量 `ALLOW_DIRECTORY` 显式覆盖；自建 Rust 中继另支持 `--disable-directory`）；
- 开启隐藏后，你不会出现在别人的「同中继成员」和建群目录列表中，但好友仍可通过你主动分享的完整指纹精确添加你。

### 创建多个群组（应用层不限数量）
1. 确保底部「私人中继」处于 **已连接** 状态。
2. 点击侧栏 **「新建房间」**（无论在线还是离线，都默认位于 **「私人中继群聊（推荐）」** 页签）。
3. 输入群名称，既可勾选已有联系人，也可直接在 **「同中继可发现成员」** 中勾选尚未添加的队友（提交建群前会自动在本机拉取并核验公钥/签名后再加入联系人与群组），点击 **「创建群组」**。
4. 可重复创建任意多个群组（默认单群上限 128 人），群内成员随时可在右上角「群组信息」继续拉人或退群。

> **安全与可靠性**：消息在进入在线推送前一律**先持久化写入队列再直推**，配合有界在途窗口（64 条）与显式批量 `ack` 确认；在**发送方已被中继接收入队、未超出队列上限、且接收方在 TTL 到期前上线完成 ACK** 的前提下可避免断连丢包。多设备场景下，私人中继按收件人的每台已登记设备独立入队与隔离 ACK；若某收件人的某台离线旧设备已满队但其他在线设备仍有容量，中继仅跳过满队旧槽而不影响在线设备及整群收发。各后端默认配额不同：
> - **Cloudflare Workers 私人中继**：默认保留 **7 天**，单设备槽上限 **500 条 / 16 MiB**（仅当某收件人全部目标设备均满队时整条原子回滚返回 `queue_full`，不产生部分收件人漏投）；
> - **自建 Rust `pigeon-relay`**：默认保留 **7 天**，单设备槽上限 **500 条**（无 16 MiB 字节上限，受服务器磁盘/内存约束）；
> - **独立单房间（CF / Vercel）**：默认保留 **7 天**，单收件人上限 **500 条 / 16 MiB**，另有独立的 HTTP/WS 单页同步字节预算（`SYNC_MAX_BYTES <= 1,500,000 B`）。
> 此外，应用层不限制群组数量，但实际可承载规模仍受 Cloudflare 或自有宿主平台免费/付费配额限制。即便使用旧会话令牌重连（`resume`），服务端也会实时重检存储公钥活性以及会话绑定设备是否仍存在，失效公钥或已被移除设备的令牌会被立即拒绝并清理。

---

## 五、同身份多设备实时同步与 6 位验证码历史迁移（`v26.12.25` 新增）

当你通过 **[完整加密备份（`.pigeon.json`）](06-Backup-Restore-And-FAQ)** 在手机、电脑等多台设备恢复同一个身份，并连接到同一个 **Cloudflare Workers 私人中继** 或 **自建 Rust `pigeon-relay`** 时（每账号最多登记 **16 台**设备；独立单房间不参与多端同步），密鸽会自动提供以下同步能力：

### 1. 日常实时自动同步（零云端明文）
- **入站消息多端扇出**：好友和私人中继群发来的密文会按你的每台设备独立入队和推送，每台设备独立 ACK 互不抢消费；离线 7 天内的设备上线后自动补全。
- **已发消息与联系人镜像**：本机发送的私聊/群聊文字、联系人增删改查会经 `PigeonSeal v2` 加密给自身（绑定独立域 `relay-self-sync:<指纹>`），通过中继 `sync_send` 镜像给其他设备；联系人同步强制防止 `BundleV2` 降级与异常 PQ 身份锚覆盖。
- **图片与文件策略**：可在 **设置 → 已连接设备与多端同步** 开关 **「多端同步 ≤ 2 MB 图片」**（默认开启）；大于 2 MB 的文件或关闭开关后仅同步轻量占位卡片（显示「来自其他设备 · 本机未缓存原件」），绝不把大文件重复塞进中继。

### 2. 新设备 6 位验证码加密历史迁移（云端零留存）
新设备刚恢复身份并连上同一私人中继后，可以把旧设备里的联系人、私人中继群组与聊天记录加密迁移过来：
1. 在新设备打开 **设置 → 已连接设备与多端同步**，找到在线的旧设备并点击 **「同步历史记录」**。
2. 新设备弹出等待窗口并显示一组 **6 位核对验证码（`XXX XXX`）**；同时旧设备无论停留在哪个页面都会自动弹出确认窗口，独立计算并展示同样的 6 位验证码以及待发送的联系人、群组与消息数量。
3. 人工核对两台设备屏幕上的 6 位验证码完全一致后，在旧设备点击 **「允许同步」**。
4. 旧设备将历史快照（自动排除独立单房间数据，附件仅传占位信息不含原件）按 ~48 KiB 分批加密定向单播至新设备（绑定独立会话域 `relay-history-sync:<指纹>:<sessionId>:<发端设备>:<收端设备>`），配合逐批 `batch-ack` 流控；新设备每批确认落盘后再向中继 ACK，**中继立即删除该批次密文，云端零永久留存**。

### 3. 已连接设备管理与封装钥滚动提醒
- 在 **设置 → 已连接设备与多端同步** 中可随时修改当前设备名称、刷新在线/离线设备列表，或点击 **「移除」** 立即踢下线某台闲置/丢失设备并清理其在中继上的会话令牌与离线队列（不会删除该设备本地已保存的数据）。
- **多端滚动封装钥注意**：若在某台设备上点击了 **「立即滚动封装钥」**，新封装私钥**不会**自动通过中继同步给其他设备；请在本机重新导出更新后的 `.pigeon.json` 完整加密备份并在其他设备上重新导入，以确保各端都能解密联系人使用新封装钥发来的消息。

---

## 六、进阶：本地 Wrangler CLI 部署 Workers 中继

```bash
cd pigeon-relay/cloudflare
npm install
npx wrangler deploy --name pigeon-relay --var 'RELAY_NAME:我的私人中继'
npx wrangler secret put RELAY_SECRET --name pigeon-relay
```

---

## 七、进阶：自建 Rust / Docker 私人中继（VPS / NAS）

如果你已有 Linux VPS、NAS 或内网服务器，也可以用 `pigeon-relay/` 源码或 Docker 自建单二进制中继（支持开放或配合反向代理自控）：

```bash
git clone https://github.com/EventHorizonXT/pigeon.git
cd pigeon/pigeon-relay
docker build -t pigeon-relay .
docker run -d --name pigeon-relay --restart unless-stopped \
  -p 7347:7347 \
  -v pigeon-relay-data:/data \
  pigeon-relay --port 7347 --name "我的密鸽中继" --data /data
```

公网建议挂一层 **Nginx / Caddy** 开启 `wss://` 加密传输，在 App「连接私人中继」填入 `wss://你的域名`（口令留空）即可连接。

```nginx
location / {
    proxy_pass http://127.0.0.1:7347;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
}
```

更多参数参见 [pigeon-relay/cloudflare/README.md](https://github.com/EventHorizonXT/pigeon/blob/main/pigeon-relay/cloudflare/README.md) 与 [pigeon-relay/README.md](https://github.com/EventHorizonXT/pigeon/blob/main/pigeon-relay/README.md)。

---

下一篇：需要物理级单房间高隔离或审批群？看 👉 **[2. 独立单房间部署（进阶）](02-Independent-Room-Deploy)**
