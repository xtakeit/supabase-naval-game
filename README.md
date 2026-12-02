# 海战 · Supabase 多人实时示例

一个多人在线海战游戏：每个登录的玩家控制一艘船，在海上搜寻散落的物资包升级自己，
用舰炮把别人击沉——**被击沉的船，船上所有物资都会掉进海里，谁捡到算谁的**。

技术上它想回答一个问题：**用 Supabase 做实时多人，哪些东西该放前端、哪些必须放服务端？**

| 需求                         | 这个项目怎么做                                                |
| ---------------------------- | ------------------------------------------------------------- |
| 舰种选择、升级数值、平衡参数 | 全部在数据库表里，前端只负责画                                |
| 玩家移动                     | 前端本地预测（60fps 手感）+ 每 250ms 上报，数据库做反瞬移校验 |
| 炮弹命中 / 伤害              | **全在数据库里判定**，前端只上报"朝哪个方向开火"              |
| 物资拾取                     | 数据库校验距离，前端伪造不了                                  |
| 别人的位置                   | Realtime Broadcast（高频、临时、不落库）                      |
| 别人血条 / 战果 / 物资增删   | Realtime postgres_changes（低频、权威、可靠）                 |
| 谁在线                       | Realtime Presence                                             |

---

## 快速开始

前置条件：**Node 24+**、**pnpm**、**Docker 正在运行**（本地 Supabase 是一组容器）。

```bash
pnpm install
pnpm db:start                 # 第一次会拉镜像，比较慢
cp .env.example .env.local    # 填上 db:start 输出的 API URL 和 anon key
pnpm dev                      # → http://localhost:3000
```

**测试多人对战**：再开一个无痕窗口（或无痕 + 另一个浏览器），注册第二个账号登录，
两个窗口都会出现在同一片海里。

注意：**一个账号同一时间只能操控一艘船**。同一个浏览器的多个标签页共用登录态，
后打开的标签页会顶替先打开的（先开的那个会提示“这艘船已在别处接管”）。
想要多个玩家，必须是不同的账号：无痕窗口、另一个浏览器，或者「匿名进入」配合不同的浏览器配置。

操作：`W` 前进 / `S` 后退 / `A` `D` 转向 / `空格` 开火。
开到物资包上会自动拾取。手机上有屏幕开火键。

---

## 数据模型

七张表，每张都有明确的职责划分：

| 表               | 作用                   | 变化频率               | 进 Realtime 发布？ |
| ---------------- | ---------------------- | ---------------------- | ------------------ |
| `ship_classes`   | 三种舰种的基础数值     | 不变                   | ✗                  |
| `game_config`    | 全局平衡参数（单行表） | 不变                   | ✗                  |
| `profiles`       | 船长名                 | 极低                   | ✗                  |
| `ships`          | 血量、战果、船上的货   | 低                     | **✓**              |
| `ship_positions` | 坐标                   | **高（每秒 4 次/人）** | **✗ 刻意排除**     |
| `crates`         | 海面物资包             | 低                     | **✓**              |
| `combat_log`     | 战报（含击杀播报）     | 低                     | ✗                  |

### 为什么坐标要单独一张表

这是整个设计里最关键的一处拆分。

如果把 `x/y` 放在 `ships` 表里，那么每次坐标上报都会触发一次 `postgres_changes`，
广播给所有客户端——**每秒 4 次 × 玩家数**。十个玩家在同一片海里，
实时通道每秒要推 40 条行变更，而玩家真正需要的只是"别人在哪"。

所以：

- 坐标放 `ship_positions`，**不加入 realtime 发布**。这张表只给数据库裁判函数查用。
- 坐标的实时分发走 **Broadcast**：临时消息、不落库、fire-and-forget，每秒 15 次也没关系。
- 血量和物资走 **postgres_changes**：低频、但必须可靠（Broadcast 会丢，战绩不能丢）。

---

## 权限模型：客户端对游戏表只有读权限

```
玩家 ──anon key──▶ 只能 SELECT
                    │
                    └─ 所有写操作必须走 security definer 函数
                              │
                              ▼
                       数据库裁决后才落库
```

`supabase/migrations/20261120010100_rls.sql` 里显式收回了 `anon`/`authenticated`
对七张表的写权限。**这一步不能省**：Supabase 对 `public` schema 默认设置了
`alter default privileges ... grant all on tables to anon, authenticated`，
迁移新建的表默认就带着 INSERT/UPDATE/DELETE。不显式 revoke，
浏览器端拿 anon key 就能直接 `update ships set hp = 9999`。

唯一的例外是列级授权：允许玩家改自己的 `display_name`。

---

## 判定在服务端：`fire_cannon` 是怎么工作的

前端开火时只做一件事——把"我朝哪个方向"告诉数据库：

```ts
await supabase.rpc('fire_cannon', { p_heading: heading })
```

`fire_cannon` 在数据库里做这些事（[完整实现](supabase/migrations/20261120010200_game_logic.sql)）：

1. 锁住自己的行（`for update`），检查装填冷却
2. 取**自己上报过的权威坐标**——不是客户端这次说的坐标
3. 在射程内、射界内找**最近的敌舰**，锁定它的行
4. 扣血；血归零就标记沉没、掉货、记战绩、写战斗日志

客户端拿到的只是一个结果：打中了没、打掉多少血、对方沉了没。
**它伪造不了命中，也伪造不了伤害**，因为整个计算没有用到任何它这次传来的、可伪造的输入。

代价是：坐标是 250ms 前的快照，所以判定必须留余量，
反瞬移能挡住"跨半张地图瞬移"，挡不住"稍微加速一点"。
真要精确得靠独立的游戏服务器（见下面的"已知限制"）。

---

## 平衡参数怎么调

全在 `game_config` 这一行里，改完不用重新部署：

```sql
-- 本地 Studio 的 SQL Editor：http://127.0.0.1:54323
update game_config set crate_target = 40;        -- 海面上保持 40 个物资包
update game_config set respawn_seconds = 3;      -- 重生冷却 3 秒
update game_config set cannon_arc_degrees = 80;  -- 射界放宽，更容易命中
update game_config set max_drop_per_sink = 30;   -- 击沉掉落上限提高
```

舰种数值在 `ship_classes`：

```sql
update ship_classes set base_hp = 300 where class = 'galleon';
```

前端不复制这些常量，所以改完刷新页面就生效。

---

## 已验证 / 未验证

我把能验证的都验证了，但**有一块我在这台机器上验证不了，必须说清楚**。

### 已实测通过

**1. 游戏规则（31 条断言，跑在真实 Postgres 上）**

Docker 没起，所以我用一个一次性 Postgres 实例桩出 `auth` schema
（`auth.uid()` 按 Supabase 线上的做法读 `request.jwt.claim.sub`），
按顺序应用全部 4 个迁移，然后跑行为断言。覆盖：

- 入场：舰种数值、满血、分配坐标；空白名字 / 空舰种被拒
- 重复入场不能变成换舰种回血的手段
- 心跳：坐标更新、越界钳制、限流、**反瞬移**（实测拒绝跨图位移）
- 开火：射程外空炮、射界外空炮、射程内命中扣血、装填冷却、不会打到自己
- 拾取：距离校验、并发抢包只能一人拿到、船体包回血、单项到顶后仍消耗物资包
- 击沉：掉落数量等于船上货量、海面物资真的增加、战绩 +1、船上货清零、战斗日志落库
- 沉船：不能开火、不能捡物资、心跳报告沉没
- 重生：冷却中拒绝、冷却后满血复活、战绩保留、重新分配坐标
- 权限：直接 UPDATE ships / INSERT crates / INSERT ships / DELETE combat_log / UPDATE game_config 全部被拒；
  列级授权允许改自己显示名但改不到别人的
- 读权限：别人的血量战果可见（要画血条），**别人的坐标读不到**
- 未登录：心跳 / 开火 / 入场全部被拒

**2. 前端**

`pnpm typecheck`、`pnpm lint`、`pnpm build` 全绿。
生产服务器冒烟测试：`/login` 200、`/` 200 并渲染出未登录入口、
未登录访问 `/play` 307 跳到 `/login`。

### 未验证 —— 这块要你自己确认

**所有依赖真实 Supabase 栈（Docker）的东西我都没能实测**，因为这台机器上
Docker 守护进程没启动，`supabase start` 起不来。具体包括：

- **Realtime 是否真的连通**：Presence 能不能看到对方、Broadcast 的位置流、
  `postgres_changes` 的血量和物资增删。这是这个项目的核心，也是最需要你实测的部分。
- **RLS 对 postgres_changes 的实际影响**：策略我按文档设计了
  （`crates` 故意用 `using (true)`，否则物资被捡走时新行不可见、事件会被丢掉），
  但没有在真实 Realtime 上验证过。
- **浏览器端通过 PostgREST 调 RPC**：`p_x real` 这类参数由 PostgREST 做类型转换。
  我在 SQL 层验证了 `real` 参数的行为，但"JS number → PostgREST → real"这一跳没跑过。
  万一报 `function does not exist`，把迁移里 `heartbeat` 的参数改成 `double precision` 即可。
- **实际对战手感**：本地预测与服务端校验的配合、插值平滑度、开火节奏，
  这些只有真的两个人对打才知道。

### 验证脚本

断言脚本是临时的，没有留在项目里。想复现的话，思路是：
`initdb` 一个临时集群 → 建 `anon`/`authenticated` 角色和 `auth` schema 桩 →
按顺序 `psql -f` 应用四个迁移 → 用 `set role authenticated` +
`set request.jwt.claim.sub = '<uuid>'` 模拟玩家，用 DO 块断言。

项目本身更适合配 **pgTAP** 做数据库测试（`supabase test db` 就能跑），
把上面那些断言变成可重跑的文件——这是最值得补的下一步。

---

## 已知限制

按"真实项目里最先会痛"的顺序：

1. **判定精度受限于坐标快照频率**。反瞬移挡住了瞬移，但挡不住微小的加速作弊。
   要真正解决需要权威游戏循环：独立游戏服务器，或 Edge Function + 定时 tick。
2. **转向速度没有服务端校验**（前端常数 2.4 rad/s）。转向快一点对判定的影响有限，
   但不是零。
3. **单片海洋，没有分房间**。所有人都在同一片 4000×4000 的海里。
4. **没有延迟补偿**。远端船只只做线性插值，高延迟下看着会有拖影。
5. **世界维护挂在心跳上**（`spawn_crates` 由 `heartbeat` 顺手调用，内部节流 5 秒），
   故意不用 pg_cron：不需要额外扩展、本地和线上行为一致。
   代价是**没有在线玩家时世界不会自己刷物资**——不过那时候也没人捡。
6. **每个玩家每秒 4 次 PostgREST 请求**。几个玩家没问题，几十个就要考虑
   把心跳改成长连接或降频。
7. **没有错误处理的完整链路**。RPC 失败大多只是静默忽略。
8. **没有自动化测试留在仓库里**（见上）。
9. **身份是账号，不是页面。** 同账号多标签页靠会话 id 互斥（后来者顶替先来者），
   不是每个页面一个玩家。若要“一页一人”，需要让每个标签页用独立的匿名会话。
10. **离线判定只看心跳。** 10 秒没心跳的船不会被打中，但仍留在数据库和排行榜里，
    玩家回来可以继续用。
11. **`proxy.ts` 的受保护路径还是 `/todos`**（模板遗留），`/play` 的登录校验靠页面内的 `redirect`，
    不是靠 proxy。功能上没问题，但名字对不上。

---

## 目录结构

```
src/
├── proxy.ts                     # Next 16 的请求拦截入口（旧称 middleware）
├── lib/
│   ├── supabase/                # 连接层：env / client / server / proxy 刷新会话
│   └── game/
│       ├── types.ts             # 前端类型 + RPC 返回结构
│       ├── render.ts            # 纯 canvas 渲染，不含任何游戏逻辑
│       ├── use-ocean.ts         # 一条 Realtime 通道：Presence + Broadcast + postgres_changes
│       └── ...
├── components/game/
│   ├── GameShell.tsx            # 主循环：输入 → 本地预测 → 渲染；心跳、开火、拾取
│   ├── Hud.tsx                  # 血条、货舱、排行榜、战报、沉船遮罩
│   └── JoinForm.tsx             # 选舰种
└── app/
    ├── page.tsx                 # 首页
    ├── login/                   # 登录注册
    └── play/
        ├── page.tsx             # 服务端组件：读配置 + 自己的状态，决定渲染选舰种还是游戏
        └── actions.ts           # 登出
supabase/migrations/
├── 20261120010000_schema.sql      # 枚举、7 张表、索引、默认配置
├── 20261120010100_rls.sql         # RLS + 显式 revoke + 列级授权
├── 20261120010200_game_logic.sql  # 10 个函数：属性推导、入场、心跳、开火、拾取、重生
├── 20261120010300_realtime.sql    # 发布 ships + crates，排除 ship_positions
├── 20261121000000_session_lock.sql  # 单账号单会话：claim_session + 带会话 id 的 heartbeat
└── 20261121000100_offline_ghosts.sql # 10 秒没心跳的船不参与命中和出生点选择
```

关于"多角色"：这个项目里是**多个玩家账号同时在线、各控一艘船**（你原话里的
"每个登录用户控制一艘船"），舰种选择提供了"角色"层面的差异。
所以没有做后端的 RBAC 角色权限体系。
# supabase-naval-game
