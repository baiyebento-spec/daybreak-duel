# daybreak-duel

DawnRing / Daybreak Duel 的在线版本。根目录的 `index.html` 是游戏本体；`mocap/` 下是两套动作备份的离线预览页（单文件，可直接另存后离线打开）。

## 最新游戏更新（2026-12-30 · 夜帷刺客 v5.2 + 姿态 / 潜行完整版）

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

- 游戏：<https://baiyebento-spec.github.io/daybreak-duel/>
- GitHub Pages 从 `main` 分支根目录构建；`mocap/` 子站随仓库一起发布。
