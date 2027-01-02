# daybreak-duel

DawnRing / Daybreak Duel 的在线版本。根目录的 `index.html` 是在线入口：它按 `game/manifest.json` 把 `game/chunks/*.bin` 拼装成完整的单文件游戏（76,397,332 字节，SHA-256 `6E2A11741A2CE64F7FA14957D75C99B7CCF3847874B66F44C1B5BE588128FF13`）后交给全屏 iframe 运行；`mocap/` 下是两套动作备份的离线预览页（单文件，可直接另存后离线打开）；`mage/` 是三曜法师的在线 3D 预览。

## 最新游戏更新（2027-01-02 · 手机全屏、半高石柱与镜头冻结调整）

在线版已更新为最新构建（单文件游戏本体 **76,397,332 字节**，SHA-256 `6E2A11741A2CE64F7FA14957D75C99B7CCF3847874B66F44C1B5BE588128FF13`）。单文件构建按 **4MB × 20 片**存于 `game/chunks/`（`daybreak-6e2a1174-00.bin` … `daybreak-6e2a1174-19.bin`），根目录 `index.html` 加载页按 `game/manifest.json` 顺序取回分片并校验字节数后拼成 Blob 交给全屏 iframe 运行。构建哈希已变化，旧的 20 个分片已从当前目录移除；加载页会继续使用浏览器 Cache Storage，并自动清理不在新清单中的旧分片，首次访问新版本时需下载约 73MB。工作区 `DawnRing-Dev/Daybreak.html` 仍是完整的单文件构建。本版内容：

- **竞技场石柱降为半高**：两根石柱高度由 9.144 米降为 **4.572 米**（原高度的一半），柱心 `(±13.716, 0)`、水平碰撞半径 4.572 米、柱础/柱身/火盆冠顶的横向造型、材质与地面刻度环不变。Blender 源工程 `AshenCourt_Zenith/build.py` 在 `add_pillar()` 中只对本次新增的柱体顶点以地面为基准垂直缩放 `PILLAR_SCALE=0.5`，重新导出 GLB 并内嵌到游戏；`ashen-court.js` 的 `PILLAR_HEIGHT` 同步改为 `5 * YARD`（4.572 米）。绕柱、地面视线、闪现截停等水平规则不变。
- **手机全屏**：手机端首次点击即可请求全屏并隐藏浏览器顶部地址 / 搜索栏，支持 Element Fullscreen 的浏览器会自动尝试锁定横屏；退出全屏后战斗界面顶部中央提供紧凑的「全屏」按钮重新进入。iPhone Safari 不支持普通网页元素全屏，按钮会改为「全屏提示」，指导通过浏览器「分享 → 添加到主屏幕」；新增的 Web App Manifest、192/512 主屏幕图标、`viewport-fit=cover`、主题色与安全区适配让从主屏幕图标启动时保持独立全屏横屏取景。在线加载页的 iframe 保留并补充了全屏授权，游戏内全屏逻辑在 Blob iframe 中同样生效。
- **我方镜头锚定技能栏上方**：战斗镜头根据 `#bar` 实际上沿计算角色脚底的屏幕锚点，预留 `playerBarGap=22px` 与模型下缘 `playerExtent=0.17 NDC`；目标方向只保留水平跟随，不再随目标拉远把角色推向技能栏。手机等无技能栏画面使用 `playerAnchorY=-0.56` 兜底。已在 1280×720、1920×1080 核对法师、战士、刺客 5–30 码范围，角色底部均不与技能栏重叠。
- **法师冻结与碎冰**：寒冰箭 `m0`、次级冰箭 `m3`、冰锥术 `m5` 命中时各自独立以 **30% 概率冻结 5 秒**；冻结掷骰位于碎冰暴击解除原冻结之后，因此破冰后仍可能再次冻结目标。冰霜新星仍必定冻结；冰枪术 `m7` 只利用冻结增伤与破冰，不施加冻结。技能说明已同步。
- **近期音效与战斗修订**：刺客涂抹毒药 `a7` / `a9` 的 `poison.wav` 裁为 1.50 秒（末 200 ms 淡出），毒发生效音保持 0.38 秒；刺客第一列天赋顺序调整为「强化减速毒药 → 速效毒药 → 剧毒渗透 → 致命毒药」，伏击限定从敌人背后发动；战士与刺客的命中音效已改为独立采样；试炼场木桩现在会正确显示冻结、减速等状态特效。此前的音频距离衰减、天赋、镜头与界面改动均包含在本构建中。
- **验证**：`test.cjs` **2340 项**通过，`theme-test.cjs` 验证两根石柱的实际渲染顶点高度均为 **4.572 米**、`pillarHeight` 常量同步更新；`mobile-fullscreen-test.cjs` 验证自动全屏、隐藏导航栏请求、退出后恢复按钮、HUD 避让与 iPhone 安装提示，`mobile.cjs` 的摇杆、轮盘、施法与多分辨率布局回归通过。部署后以分片重组字节数与整文件 SHA-256 校验线上构建。

## 上一版（2026-12-31 · 夜帷刺客双持自动普攻与暴击继承）

该版在线构建（单文件游戏本体 **74,181,922 字节**，SHA-256 `8EFF765D7E3BCFBC4991261B8121A5533FE32B611D628BA5B5A792A86E5B5358`）。由于 GitHub REST API 对超大单文件 blob 的单次上传有限制，在线版把单文件构建按 **4MB × 19 片**存于 `game/chunks/`（`daybreak-8eff765d-00.bin` … `-18.bin`），根目录 `index.html` 是约 7KB 的加载页：按 `game/manifest.json` 顺序取回分片、校验字节数后拼成 Blob 交给全屏 iframe 运行，访问地址与玩法不变。工作区 `DawnRing-Dev/Daybreak.html` 仍是完整的单文件构建。本版内容：

- **普通攻击改版**：双持匕首——进入战斗锁定敌人即开启独立自动普攻，无需先用技能或按键；每 **1.5 秒**触发一次，范围 **8 码**，造成目标最大生命 **2.5%** 的伤害，不占公共冷却、不产生连击点。出手动作左右手交替向前直刺：右手 `Stab`（0.767 s，命中帧 0.24 s），左手 `Stab_L`（运行时由 `Stab` 交换 `.R/.L` 骨骼并镜像旋转/位移生成，不写入 GLB）；`stage.js` 以 `slashTime` 上升沿在没有当前 `act` 时交替播放。潜行、被控、目标潜行/冰障、8 码外或隔柱时暂停；手动按 1 或潜行起手会重置 1.5 秒计时。
- **暴击继承**：双持自动普攻与所有伤害性刺客技能（`a0` 普攻、`a1` 挥砍、`a2` 剔骨、`a11` 毁伤）以及毒药伤害 `a9` 共用刺客本体暴击属性：**基础暴击率 30% +「锐利」每点 +5 个百分点，暴击伤害 200%（×2）**。毒药伤害现在也可以暴击：未暴击为基础 5%，暴击为 10%；毁伤附带的必定毒发同样参与暴击，配合 6 秒「毒伤易伤」（毒伤 +30%）时先算暴击再乘易伤（5% → 10% → 13%）。闪避、冰障/免疫、护盾等原有判定不变。
- **验证**：`assassin-rules-test.cjs` 300 项（含新增 8 项暴击继承/毒药暴击断言）、`assassin-mutilate-test.cjs` 48 项、`test.cjs` 2000 项全部通过；自动普攻浏览器探针（锁定即触发、1.5 秒间隔、每次 2.5%、8 码边界、潜行暂停、`Stab → Stab_L → Stab…` 交替、全程不触发技能动作）、`assassin-test.cjs` 与 `random-foe-test.cjs` 均通过。

## 更早版本（2026-12-31 · 三曜法师 Aether 动捕施法版 + 夜帷刺客 Nightglass-Flow）

该版在线构建（单文件游戏本体 **74,179,651 字节**，SHA-256 `2A1D54DFE4977BFB538158E7E79BFBE2B48E428A83CEAEAAAC039E8A2283B544`）。由于 GitHub REST API 对超大单文件 blob 的单次上传有限制，在线版把单文件构建按 **4MB × 19 片**存于 `game/chunks/`（`daybreak-2a1d54df-00.bin` … `-18.bin`），根目录 `index.html` 是约 7KB 的加载页：按 `game/manifest.json` 顺序取回分片、校验字节数后拼成 Blob 交给全屏 iframe 运行，访问地址与玩法不变。工作区 `DawnRing-Dev/Daybreak.html` 仍是完整的单文件构建。本版内容：

- **三曜法师 Aether（Aether-Mage-Mocap，Rokoko 动捕施法版）**：新外观模型 20,760,068 字节 / 205,184 三角面 / 25 骨 / 14 段动作 / 11 种材质 / 4 张内嵌贴图，SHA-256 `8A1BAEF459346F1912952F73C2D4BE983B2C7D70442D3ADD1532EA7ECB41038B`。法杖 `AstralStaff` 改为悬浮在背后 `BackSocket` 下，角色空手施法；基础动作为 `Alt_Idle` / `Alt_Walk` / `Alt_Jog`、受击后仰与 `Mocap_Death`。
- **动作映射**：需要读条的技能统一改用 `Mocap_BoltCast` —— 寒冰箭（3 s，timeScale 1.333）、火球术（3 s，1.333）、次级冰箭术（1 s，4.0）、变羊术（1 s，4.0）；炎爆术（6 s）→ `Mocap_OrbCast`（timeScale 0.7014）；冰霜新星 → `Mocap_Explosion`（2.083 s）。读条动作按模组 `projectileCues.releaseAt` 对齐出手：`timeScale = releaseAt / 读条秒数`，动作时长 = 读条 + 0.55 s 收势（3.55 / 1.55 / 6.55 s，与旧模型一致）；出手时才生成弹道，伤害/追踪/命中时刻仍由 `combat.js` 决定。其余瞬发/引导技能保留原映射与原特效/判定，新模型暂无同名片段时不再有专属动作（角色回到待机；寒冰屏障停在进入时的姿势，状态名仍为 `IceBlock`）。
- **施法特效改挂手部**：旧的 `HandL + Weapon` 法杖聚气保留为回退；Aether 的 `Mocap_BoltCast` 只挂右手 `HandR`，`Mocap_OrbCast` 双手 `[HandR, HandL]`，两只手各自生成完整一套聚气光效。冰晶、火焰、奥术等配色与形状仍按原法术名（寒冰箭/次级冰箭/变羊/火球/炎爆），冰环/护盾/小羊/弹道拖尾/灼烧/唤醒气旋等其余特效不变。
- **夜帷刺客 Nightglass-Flow（06）**：新刺客 GLB 8,590,000 字节 / 21 段动作，SHA-256 `015A9BF3D33D32D393CA3E98AB3196188C2B81ABF2A733827F9C693D80A3F6E3`；新增 `Alt_Walk`（1.333 s）并接入非潜行行走，`Walk` 同步为 1.333 s，`Idle` 改用 `Alt_Idle` 数据，`StealthIdle` / `StealthWalk` 更新；`Vanish` 的 30-sprite `NightglassSmoke` 消失烟雾保留，战斗判定与时长不变。
- **开场选人画面**：三名英雄并立间距由 1.0 拉开到 1.55（中位到两侧各 1.55，两侧相距 3.1），避免 Aether 长袍与背挂法杖相叠。
- **手机大厅排版修复**：手机上的“城镇配乐”开关原来继承了已删除主题面板的绝对定位，横屏时压在第三张职业卡上；现改为固定在右上角的紧凑胶囊（不再遮挡/占用职业选择区）。手机端取消 `zoom:.82`，矮屏隐藏副标题并收紧标题与卡片间距，三张职业卡一屏完整显示（已验证 844×390、667×375、568×320、390×844、360×640，无需向下滑动）；职业卡放宽到 340 宽避免属性折行；点选职业后“选择角色”按钮在视口内。桌面端布局不变。
- **网页/手机本地缓存（Cache Storage）**：加载页把 19 个分片（约 74MB）写入浏览器 Cache Storage（缓存名 `daybreak-game-chunks`，分片名带构建哈希，不会被旧版本串用；同时清理不在当前清单里的旧分片并请求 `navigator.storage.persist()`）——**首次访问后才需要下载，之后再次打开直接从本地缓存拼装**；原先强制绕过缓存的 `cache:"no-store"` 已移除。如果使用无痕模式、清除了站点数据，或微信等内置浏览器主动清缓存/系统回收存储，仍会重新下载一次。
- **验证**：`_aether_mage_probe.cjs`（14 段动作/骨架/背挂法杖/五段读条对齐/单手与双手手部聚气/新星/冰障/步态）、`champions-test.cjs`、`polymorph-test.cjs`、`mage-talents-test.cjs`、`random-foe-test.cjs`、`theme-test.cjs`（大厅三人三角面预算按新法师 205,184 面上调到 500,000，实测 451,927）与大厅间距探针均通过。

## 更早版本（2026-12-30 · 夜帷刺客 v5.2 + 姿态 / 潜行完整版）

根目录 `index.html` 已更新为完整合并构建（47,555,452 字节，2026-12-30 20:54 构建，SHA-256 `A653374F533D99A6C4D47184424525A68EFDB8B567DAE01CD807AA8CDF303D59`）：夜帷刺客的 7 段 Alt / Dw 动作、攻击特效、音效与毁伤技能已从暗甲备份包抽出并接入游戏，同时单独存放在本仓库的 `Assassin_Skill_Mocap/`（仅这 7 段的皮甲 / 暗甲 GLB、`clips.json`、审核帧与 README）。

- **动作替换**：`a1` 刺击 → **挥砍**（`Alt_AttackStance`，1.533 s，命中 0.56 s）；`a2` 刺骨 → **剔骨**（`Alt_Slash_A`，1.4 s，命中 0.74 s）；新技能 `a11` **毁伤**（`Dw_Light_03`，1.1167 s，命中 0.55 s，键 **F**）。
- **待机 / 移动**：未锁定 / 大厅 `Alt_Idle`（自然待机）；锁定敌人后 `Alt_SwordIdle`（戒备）；奔跑 `Alt_Jog`；「疾跑」期间 `Alt_Sprint`。这四段不加特效音效；潜行仍用 `StealthIdle / StealthWalk`。
- **毁伤**：8 码近战、瞬发、消耗 50 能量、无独立冷却；双匕首造成目标最大生命 10% 的伤害（可暴击）；必定触发一次目标最大生命 5% 的毒药伤害（不暴击，未涂速效毒药也触发，已涂时替代概率掷骰）；使目标 6 秒内受到的毒药伤害提高 30%（只放大 `a9` 毒伤 5% → 6.5%，刷新不叠加，本次自身触发的毒发不吃新附加的易伤）。规则由 `assassin-mutilate-test.cjs`（48 项）与 `assassin-rules-test.cjs`（266 项）覆盖，浏览器回归 `assassin-test.cjs` 通过。
- **特效 / 音效**：三个技能命中时各有专属三维斩击弧光（挥砍紫色横扫、剔骨绯色斜劈、毁伤绿色双匕交叉弧光）；音效 `slash.wav`（挥砍，新合成）、`eviscerate.wav`（剔骨，原有）、`mutilate.wav`（毁伤，新合成）均内嵌在单文件游戏内。
- **战士姿态与刺客潜行**：姿态切换不消耗怒气，切换时最多保留 20 点（0 怒气也能切换），盾牌反射与盾牌猛击仍各消耗 20 点；潜行后的刺客对敌人不可见、只有己方能看到，只有刺客能在 10 码内察觉潜行的刺客，法师与战士始终看不见，范围伤害 / 暴风雪命中后显形。敌方刺客看不见潜行目标时会随机游走，法师会随机施放暴风雪搜索。规则由 `test.cjs`（1816 项）、`assassin-rules-test.cjs`（266 项）、`assassin-mutilate-test.cjs`（48 项）覆盖。

`mocap/assassin.html`（暗甲 132 段备份预览）与 `mocap/warrior.html` 本次未改动。

## 动作备份在线预览

- 预览入口（在线）：<https://baiyebento-spec.github.io/daybreak-duel/mocap/>
- 黑誓战士 · 动作备份：<https://baiyebento-spec.github.io/daybreak-duel/mocap/warrior.html>
- 夜帷刺客 · 动作备份：<https://baiyebento-spec.github.io/daybreak-duel/mocap/assassin.html>

| 角色 | 新动作 | 基线保留 | 动画总计 | 说明 |
|---|---:|---:|---:|---|
| 黑誓战士 BlackVow | 43 | 22 | 65 | 剑术 / 重击 / 跳劈 / 旋风斩 / 冲锋 / 盾冲 / 受击与死亡 |
| 夜帷刺客 Nightglass · 暗甲重铸 | 119 | 13 | 132 | **v5**：新增 36 段**双持新**动作 `Dw_*`（OpenGameArt CC0 · Gres《Humanoid SoulsLike Animations》：双持轻击 1/2/3、奔跑 / 翻滚攻击、两组蓄力四段、双持待机 / 8 向行走 / 冲刺 / 阵亡、12 段定向受击；源自带单帧毛刺用 5–7 帧平滑）。保留 v4 暗甲身体（暗蓝钢甲 / 银边 / 红布饰 / 骷髅胸徽 / 尖冠红面罩 / 带刺重肩甲 / 护手 / 胫甲 / 甲靴）、v3 的 59 段（KayKit 46 + 基线 13，含 `Mocap_Death`）、23 段站姿锁定 IK、双直刃 Nightfang（0.964 m，×1.35）与 37 段另一版 `Alt_*`（UAL1/UAL2 + KinemIQ）；预览 132 段全部可选，默认 `Dw_Light_01`，新增「双持新」筛选与快捷按钮；**v5.1 握持修正**：86 段（原版 13 + Alt 37 + Dw 36）匕首改为固定握持（刀身与手轴 64°、距垂直 26°），KayKit 46 段保持原 handslot 握持 |

两套预览页均为单个 HTML 文件：内嵌 Three.js r170、角色 GLB、贴图与全部动画，不依赖 CDN 或服务器接口。页面左侧可按分类筛选动作（夜帷刺客现有 132 段，含「双持新」「另一版」「原版」筛选），空格播放 / 暂停，← → 切换，R 重播，鼠标拖动旋转、滚轮缩放；手机竖屏时动作库展开为底部抽屉。

> 预览页展示的是备份角色；除本次接入游戏的 7 段 Alt / Dw 动作（见上节）外，其余动作只存在于备份角色中，不覆盖现行游戏模型。替换或接入步骤见各备份目录的 README（工作区 `Warrior_Mocap_Backup/`、`Assassin_Mocap_Backup/`、`Assassin_Armored_Backup/`）。

### 更新预览页

离线预览页重新生成后，直接覆盖 `mocap/warrior.html` 或 `mocap/assassin.html`，提交并推送到 `main`，GitHub Pages 会自动重新发布。

```bash
git add mocap README.md
git commit -m "Update mocap preview pages"
git push origin main
```

## 站点

- 游戏：<https://baiyebento-spec.github.io/daybreak-duel/>（根 `index.html` 加载页 + `game/chunks/*.bin` 分片）
- 三曜法师 3D 预览：<https://baiyebento-spec.github.io/daybreak-duel/mage/>
- GitHub Pages 从 `main` 分支根目录构建；`game/`、`mocap/`、`mage/` 随仓库一起发布。

### 更新在线游戏

1. 在工作区 `DawnRing-Dev/` 运行 `node build.cjs` 生成 `Daybreak.html`（完整单文件），并跑相应回归。
2. 将 `Daybreak.html` 切成 4MB 分片写入 `game/chunks/`（文件名带构建 SHA-256 前 8 位，例如 `daybreak-8eff765d-00.bin`），同时更新 `game/manifest.json` 与根 `index.html` 加载页里的清单（分片名与字节数）。
3. 通过 GitHub Git Data API 逐片创建 blob（base64，每片请求约 5.3MB，避开大请求被拒），再用 `base_tree` 保留 `mage/`、`mocap/` 等已有内容，创建 tree/commit 并把 `main` 快进到新 commit；等待 Pages 构建完成后，用整页 SHA-256 与逐片字节校验确认线上内容与本地构建一致。
