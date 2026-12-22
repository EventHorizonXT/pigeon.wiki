# 2. 进阶：独立单房间高隔离部署（含管理员审批群）

> **什么时候看这一页？**
> 对绝大多数用户，推荐使用 **[3. Cloudflare Workers 私人中继（推荐默认）](03-Classic-Relay)**——1 个 Worker（应用层不限群组数量，实际容量受 Cloudflare 平台配额约束）即可承载全部私聊与多个加密群聊。
> 只有在以下高隔离需求时，才需要使用本页的 **独立单房间（`pigeon-room/{cloudflare,vercel}`）**：
> - 需要 **物理级「1 个部署 = 1 个房间」隔离**，用完整个 Worker 项目直接删掉；
> - 需要 **群聊管理员审批入群（`JOIN_APPROVAL`）** 与 **固定群主（`ADMIN_FPRS`）**，防止转发邀请链接陌生人直入；
> - 需要偏好 Vercel 托管的 HTTP 同步单房间节点。

```mermaid
flowchart LR
  S1["1. App 侧栏点「新建房间」<br/>→「独立单房间（进阶高隔离）」生成口令"] --> S2["2. 点按钮一键部署到<br/>Cloudflare 或 Vercel"]
  S2 --> S3["3. 在云平台填入<br/>ROOM_MODE / NAME / SECRET<br/>（可选 JOIN_APPROVAL / ADMIN_FPRS）"]
  S3 --> S4["4. 自己先加入房间<br/>把 pigeon://room 链接发给好友"]
```

---

## 一、Cloudflare Workers vs Vercel（独立单房间对比）

| 对比项 | Cloudflare Workers（推荐） | Vercel |
| --- | --- | --- |
| **需要额外数据库吗？** | **不需要**（内置 SQLite Durable Object） | 需要绑一个免费的 **Upstash Redis / Vercel KV** |
| **消息推送速度** | **WebSocket 毫秒级实时推送**（异常时自动降级 HTTP） | HTTP 自适应轮询同步（几秒内同步） |
| **部署耗时** | 约 1 分钟 | 约 2 分钟 |
| **审批入群 / 固定群主** | 支持（`JOIN_APPROVAL` / `ADMIN_FPRS`） | 支持（`JOIN_APPROVAL` / `ADMIN_FPRS`） |
| **离线暂存** | 支持（默认 7 天，单人队列上限 500 条 / 16 MiB） | 支持（默认 7 天，单人队列上限 500 条 / 16 MiB） |

---

## 二、手把手部署：Cloudflare Workers 独立单房间

只需要一个 **GitHub 账号** 和一个 **Cloudflare 免费账号**，全程不用敲代码：

### 第 1 步：在 App 里准备房间参数
1. 点击密鸽侧栏底部的 **「新建房间」**，切换到第二个页签 **「独立单房间（进阶高隔离）」**。
2. 选择房间类型：
   - **私聊（`dm`）**：仅限 2 人，**第 2 个人加入后房间自动锁定**，第 3 个人就算拿到口令也进不来。
   - **群聊（`group`）**：默认最多支持 **128 人**，默认勾选 **「开启群聊管理员审批入群（推荐）」**；也可勾选 **「将我的指纹设为固定群主」**（写入 `ADMIN_FPRS`）。
3. 填写 **房间名称**（比如 `高隔离项目私聊` 或 `审批协作群`）。
4. App 已自动生成高强度随机 **房间口令 `ROOM_SECRET`**（可点「重新生成」）。
5. *（可选）* 勾选 **「将本机 PGP 指纹加入白名单（ALLOWED_FPRS）」** 并填上对方指纹，做到双重把关。

### 第 2 步：一键部署到 Cloudflare
1. 在平台选项卡选择 **「Cloudflare Workers（推荐）」**。
2. 点击 **「一键部署到 Cloudflare Workers」** 按钮（仓库模板为 `pigeon-room/cloudflare`）。
3. 登录 GitHub 和 Cloudflare，自定义名称（例如 `pigeon-dm-laowang`），点击部署。

### 第 3 步：填入房间环境变量（关键！）
为了默认安全（Fail-Closed），**未配置 `ROOM_SECRET` 或 `ALLOWED_FPRS` 的房间会拒绝任何人加入**。

1. 进入 Cloudflare 后台 → **Workers & Pages** → 你的 Worker → **Settings → Variables and Secrets**。
2. 对照 App「需填入的房间变量」框添加/修改：
   - `ROOM_MODE`：`dm`（私聊）或 `group`（群聊）
   - `ROOM_NAME`：房间显示名称
   - `ROOM_SECRET`：点 **Add → Type 选择 Secret（加密存储）**，粘贴生成的口令
   - *（群聊推荐）* `JOIN_APPROVAL`：设为 `true` 开启管理员审批入群
   - *（可选）* `ADMIN_FPRS`：逗号分隔的固定群主 PGP 指纹（留空则首位加入者自动成为群主）
   - *（可选）* `ALLOWED_FPRS`：允许加入的 PGP 指纹白名单
3. 保存并等待重新部署生效，复制 Worker 域名（如 `https://pigeon-dm-laowang.<子域名>.workers.dev`）。

### 第 4 步：自己先加入房间，再分享邀请链接
1. 点击底部 **「第 4 步：部署好了，立即加入此房间」**（名称和口令已自动预填）。
2. 粘贴 Worker 域名，可先点 **「探测房间」** 查看模式与是否开启审批，再点 **「验证并加入」**。
3. 加入后点击 **「复制邀请链接」**，将 `pigeon://room?...` 链接发给好友。

> **安全提醒**：私聊邀请链接附带预期对端指纹 `peer`，防中继在首次加入时篡改对端身份；开启 `JOIN_APPROVAL` 后，新成员即使拿到群邀请链接也须等管理员批准才能入群。

---

## 三、手把手部署：Vercel 独立单房间（备选方案）

1. 先去 [Upstash Console](https://console.upstash.com/)（或 Vercel Marketplace）免费创建 Redis 数据库，记下 `UPSTASH_REDIS_REST_URL` 与 `UPSTASH_REDIS_REST_TOKEN`。
2. 在 App「独立单房间（进阶高隔离）」里切换到 **「Vercel」**，点击 **「一键部署到 Vercel」**。
3. 填入 `ROOM_MODE`、`ROOM_NAME`、`ROOM_SECRET`、可选 `JOIN_APPROVAL` / `ADMIN_FPRS` / `ALLOWED_FPRS`、Upstash 凭证以及唯一的 **`REDIS_KEY_PREFIX`**（共用同一个 Redis 时各房间前缀必须不同）。
4. 部署完成后复制 `.vercel.app` 域名，回到 App 加入房间。

---

## 四、独立单房间的日常管理与节点信息修改

在私聊或群聊窗口点击右上角菜单（`⋮`）进入 **联系人详情 / 群组信息**，可管理已绑定节点：

- **修改节点信息**：节点换了域名或轮换了 `ROOM_SECRET` 时，直接在节点详情里编辑地址、口令、别名或入群附言并重新连接，无需先删会话。
- **审批入群 / 踢人 / 设为管理员**：开启 `JOIN_APPROVAL` 的群聊中，群主/管理员会在侧栏看到待审批角标，可直接批准或拒绝申请。
- **同一个联系人绑定多条私聊线路**：聊天顶部可随时在多条已绑定线路间切换。
- **「仅移除本机」 vs 「退出服务端房间」**：
  - **仅移除本机**：仅断开本机连接，保留本地历史记录和服务端成员席位；
  - **退出服务端房间**：正式向服务端注销成员身份（默认仍保留本地历史记录；群聊可按需勾选删除本机群记录）。

---

返回推荐主力方案 👉 **[3. Cloudflare Workers 私人中继（推荐默认）](03-Classic-Relay)**
