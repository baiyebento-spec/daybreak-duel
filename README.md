# daybreak-duel

DawnRing / Daybreak Duel 的在线版本。根目录的 `index.html` 是游戏本体；`mocap/` 下是两套动作备份的离线预览页（单文件，可直接另存后离线打开）。

## 动作备份在线预览

- 预览入口（在线）：<https://baiyebento-spec.github.io/daybreak-duel/mocap/>
- 黑誓战士 · 动作备份：<https://baiyebento-spec.github.io/daybreak-duel/mocap/warrior.html>
- 夜帷刺客 · 动作备份：<https://baiyebento-spec.github.io/daybreak-duel/mocap/assassin.html>

| 角色 | 新动作 | 基线保留 | 动画总计 | 说明 |
|---|---:|---:|---:|---|
| 黑誓战士 BlackVow | 43 | 22 | 65 | 剑术 / 重击 / 跳劈 / 旋风斩 / 冲锋 / 盾冲 / 受击与死亡 |
| 夜帷刺客 Nightglass · 暗甲重铸 | 83 | 13 | 96 | **v4 暗甲重铸**：按参考图重建身体（暗蓝钢甲 / 亮银边 / 血红布饰 / 银色骷髅胸徽 / 尖冠红面罩 / 带刺大肩甲 / 护手 / 胫甲 / 甲靴），保留 v3 的 59 段（KayKit 46 + 基线 13，含 `Mocap_Death`）、23 段站姿脚掌锁定 IK 与双直刃 Nightfang（0.964 m，×1.35）；新增 37 段另一版动作 `Alt_*`（Quaternius UAL1/UAL2 + KinemIQ 剑术，预览筛选「另一版」）；预览动作库 96 段全部可选 |

两套预览页均为单个 HTML 文件：内嵌 Three.js r170、角色 GLB、贴图与全部动画，不依赖 CDN 或服务器接口。页面左侧可按分类筛选动作（夜帷刺客现有 96 段，含「另一版」「原版」筛选），空格播放 / 暂停，← → 切换，R 重播，鼠标拖动旋转、滚轮缩放；手机竖屏时动作库展开为底部抽屉。

> 预览中的动作只存在于备份角色中，不覆盖现行游戏模型。替换或接入步骤见各备份目录的 README（工作区 `Warrior_Mocap_Backup/`、`Assassin_Mocap_Backup/`、`Assassin_Armored_Backup/`）。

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
