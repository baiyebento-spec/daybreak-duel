# daybreak-duel

DawnRing / Daybreak Duel 的在线版本。根目录的 `index.html` 是游戏本体；`mocap/` 下是两套动作备份的离线预览页（单文件，可直接另存后离线打开）。

## 动作备份在线预览

- 预览入口（在线）：<https://baiyebento-spec.github.io/daybreak-duel/mocap/>
- 黑誓战士 · 动作备份：<https://baiyebento-spec.github.io/daybreak-duel/mocap/warrior.html>
- 夜帷刺客 · 动作备份：<https://baiyebento-spec.github.io/daybreak-duel/mocap/assassin.html>

| 角色 | 新动作 | 基线保留 | 动画总计 | 说明 |
|---|---:|---:|---:|---|
| 黑誓战士 BlackVow | 43 | 22 | 65 | 剑术 / 重击 / 跳劈 / 旋风斩 / 冲锋 / 盾冲 / 受击与死亡 |
| 夜帷刺客 Nightglass | 46 | 13 | 59 | 双匕首 / 潜行 / 闪避 / 跳跃 / 技能 / 受击；基线含统一死亡动作 `Mocap_Death`；v2 握持方向已校正（跟随 KayKit `handslot`）；v3 两手均为同一把直刃短剑（Nightfang 0.964 m，×1.35），23 段攻击/站姿动作脚掌锁定 + 腿脚 IK 消除滑步；动作库 59 段全部可选（46 新 + 13 原版/基线） |

两套预览页均为单个 HTML 文件：内嵌 Three.js r170、角色 GLB、贴图与全部动画，不依赖 CDN 或服务器接口。页面左侧可按分类筛选动作，空格播放 / 暂停，← → 切换，R 重播，鼠标拖动旋转、滚轮缩放；手机竖屏时动作库收为底部「动作」抽屉。

> 预览中的动作只存在于备份角色中，不覆盖现行游戏模型。替换或接入步骤见各备份目录的 README（工作区 `Warrior_Mocap_Backup/`、`Assassin_Mocap_Backup/`）。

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
