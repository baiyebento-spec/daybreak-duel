# 夜帷刺客 · 技能动作抽取包（Assassin Skill Mocap）

从暗甲备份 `Assassin_Armored_Backup/assassin-nightglass-armored.glb`（132 段动作）中抽出的 **7 段**动作，
放在本文件夹独立保存；同一批动画已合入游戏 `DawnRing-Dev/public/assets/models/assassin-nightglass.glb` 并在游戏内生效。

- 骨架：Nightglass 25 骨 / 29 节点；60 Hz；每段 75 条通道（25 骨 × 平移 / 旋转 / 缩放）。
- 两套 GLB 的这 7 段动画逐字节同源，仅所带模型 / 材质不同（皮甲 = 游戏原模型；暗甲 = v5.1 重铸外观）。

## 文件

| 文件 | 大小 | 内容 |
|---|---:|---|
| `assassin-skills.glb` | 3,532,840 字节 | 游戏原皮甲刺客模型 / 骨架 / 材质 + **仅这 7 段动画** |
| `assassin-skills-armored.glb` | 10,723,980 字节 | 暗甲重铸模型（v5.1）+ **仅这 7 段动画**（预览 / 对照用） |
| `clips.json` | — | 7 段动作的来源、用途、时长、帧数与游戏映射（`gameUse`） |
| `review/Loco.jpg` | — | 4 段待机 / 移动动作的审核帧（皮甲模型，各 4 帧） |
| `review/Alt_AttackStance.jpg` / `Alt_Slash_A.jpg` / `Dw_Light_03.jpg` | — | 3 个技能各 12 帧的连环帧，带时间标签（据此确定命中帧） |

## 7 段动作与游戏映射

| 动作 | 时长 | 帧数 | 用途（用户指定） | 游戏内接入 |
|---|---:|---:|---|---|
| `Alt_Idle` | 2.500 s | 151 | 自然待机（脱战 / 大厅） | 未锁定敌人时的待机循环（大厅默认） |
| `Alt_SwordIdle` | 1.667 s | 101 | 戒备姿势（锁定敌人后） | 战斗中 / 已锁定时的待机循环 |
| `Alt_Jog` | 0.933 s | 57 | 正常跑 | 非疾跑状态下的奔跑（`a.sprint <= 0`） |
| `Alt_Sprint` | 0.667 s | 41 | 疾跑 | 技能「疾跑」生效期间（`a.sprint > 0`）的奔跑 |
| `Alt_AttackStance` | 1.533 s | 93 | 挥砍（原「刺击」，键 2） | 技能 `a1`，命中帧 **0.56 s** |
| `Alt_Slash_A` | 1.400 s | 85 | 剔骨（原「刺骨」，键 3） | 技能 `a2`，命中帧 **0.74 s** |
| `Dw_Light_03` | 1.117 s | 68 | 毁伤（新技能，键 F） | 技能 `a11`，命中帧 **0.55 s** |

未列出的原生动作保持不变：`Attack`（普通攻击 a0）、`Stab`（减速毒药/速效毒药读条 a7/a9 复用）、
`CheapShot`（偷袭 a4）、`KidneyShot`（晕击 a5）、`Vanish`（潜行/消失 a3/a6）、`StealthIdle / StealthWalk`（潜行）、
`Walk`（低移速与大厅选人展示仍用原生 Walk）、`Idle / Run / Hit / Eviscerate / Mocap_Death`（保留原地不动，供未替换处与回退）。

## 游戏内规则与表现（DawnRing-Dev）

- **挥砍**（a1）：8 码、消耗 30 能量、5% 伤害、+1 连击；天赋「强化挥砍」每级 +10% 伤害、-5 能量。动作换成 `Alt_AttackStance`（1.533 s，命中 0.56 s），命中时紫色横扫斩击弧光 + `slash.wav`。
- **剔骨**（a2）：终结技，8 码、消耗 20 能量并消耗全部连击，每点 5% 伤害（最多 25%）。动作换成 `Alt_Slash_A`（1.4 s，命中 0.74 s），命中时绯色斜劈弧光 + `eviscerate.wav`。
- **毁伤**（a11，新技能）：8 码近战、瞬发、**消耗 50 能量**、无独立冷却（正常进入公共冷却与动作锁），可暴击（35% / 200%）。
  - 双匕首造成 **目标最大生命 10%** 的直接伤害；
  - **必定触发一次毒药伤害**（目标最大生命 5%，不暴击）：即使没有涂速效毒药也触发；已涂速效毒药时以必定触发替代概率掷骰，不会额外再触发一次；减速毒药仍独立掷 30% 概率；
  - 随后使目标 **6 秒内受到的毒药伤害提高 30%**（`poisonVuln`）：只作用于 `a9` 毒药伤害（5% → 6.5%），不放大直伤或其他技能；重复施放只刷新回 6 秒、不叠加；本次毁伤自己触发的毒发先于易伤结算，不吃新附加的增伤；
  - 表现：两记交叉的绿色双匕弧光（`Dw_Light_03`）、毒环 / 上升毒雾粒子、目标状态栏「毒伤易伤」倒计时、`mutilate.wav`；AI 在能量 ≥ 70 且目标没有毒伤易伤时会优先使用。
- **待机 / 移动**：未锁定（大厅）`Alt_Idle`；锁定敌人后 `Alt_SwordIdle`；正常奔跑 `Alt_Jog`；疾跑增益期间 `Alt_Sprint`。这四段不加特效与音效；潜行仍用 `StealthIdle / StealthWalk` 并保留透明度淡出。
- **三个技能的特效与音效**（仅这三个技能）：命中帧在施法者前方生成三维斩击弧带（`stage.js` 的 `slashFX`，带尖端月牙 + 外圈柔光，沿扫掠方向抹出并淡出），目标处叠加火花与地面环、伤害数字与镜头震动；音效 `slash.wav`（挥砍，合成）、`eviscerate.wav`（剔骨，原有）、`mutilate.wav`（毁伤，合成）由 `play.js` 在命中事件播放，暴击另叠加 `crit.wav`。

## 重新生成 / 验证

- 抽取 + 生成独立 GLB 与游戏合并 GLB：`node _work/game_assassin/merge_skills.cjs`（从备份 GLB 按动画名复制这 7 段，重映射到游戏 GLB 的同名 25 骨；不复制材质）。
- 皮甲模型连环帧：`blender -b --factory-startup -P _work/game_assassin/render_strips.py`，再 `python _work/game_assassin/make_strips.py` 拼表。
- 规则测试：`node DawnRing-Dev/assassin-rules-test.cjs`（244 项）、`node DawnRing-Dev/assassin-mutilate-test.cjs`（48 项，毁伤专项）。
- 浏览器接入回归：`node DawnRing-Dev/assassin-test.cjs`（Playwright + Chrome；含模型 20 段动作、F 键毁伤、Alt 待机 / 奔跑 / 疾跑、斩击特效与手机轮盘）。

游戏内的 `assassin-nightglass.glb`（20 段 = 原 13 段 + 本包 7 段）为 3,633,644 字节，
SHA-256 `1d66576ce8558fb0d7be2a37236d86031192cab0be53c2b8a1e5ef45d9b8be73`。
原始 13 段游戏 GLB 备份在 `_work/game_assassin/assassin-nightglass.orig.glb`
（SHA-256 `e70c882f625355230bbc0e3ec25111ca2aba5b76cdc317b4d306414cd6f8a0df`）。

## 来源与许可

这 7 段是从暗甲备份包中按名称原样复制（并把关键帧与骨架节点重映射到游戏 GLB）的动画，未改动动作数据本身；来源与许可沿用原包记录：

| 动作 | 来源 | 许可 |
|---|---|---|
| `Alt_Idle`、`Alt_SwordIdle`、`Alt_Jog`、`Alt_Sprint` | Quaternius **Universal Animation Library 1**（重定向进 Nightglass） | CC0 1.0 |
| `Alt_Slash_A` | Quaternius **Universal Animation Library 2**（重定向进 Nightglass） | CC0 1.0 |
| `Alt_AttackStance` | **KinemIQ** 免费剑术动作（重定向进 Nightglass） | CC0（沿用原包记录，商用前建议复核） |
| `Dw_Light_03` | **Gres · Humanoid SoulsLike Animations**（OpenGameArt，双持轻击 3） | CC0 1.0 |

详情见 `Assassin_Armored_Backup/README.md` 第 7 节「来源与许可」。游戏新增的两个音效 `slash.wav`、`mutilate.wav` 为本项目用 numpy 本地合成的原创波形（`_work/game_assassin/make_sfx.py`），不含第三方采样。
