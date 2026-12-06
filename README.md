<div align="center">

<img src="images/cover.webp" alt="大魔法师 Small Magic: Eclipse" width="720">

# 大魔法师 · Small Magic: Eclipse 中文版

**原作：[oddava/small-magic](https://patch.gg/games/oddava/small-magic)（基于 [blendi/small-magic](https://patch.gg/games/blendi/small-magic)）**
**汉化与优化：梦神**
**交流群：QQ 984074316**

</div>

---

## 截图

<p align="center"><img src="images/screenshot-sandbox.png" alt="游戏内实机画面" width="900"></p>

<p align="center"><i>沙盒实机画面（本仓库构建产物直接运行）</i></p>

<table>
<tr>
<td width="50%"><img src="images/screenshot-spellbook.png" alt="法术书"><br><sub>法术书：24 个法术汉化</sub></td>
<td width="50%"><img src="images/screenshot-credits.png" alt="制作名单"><br><sub>制作名单：保留原作者，标注汉化者</sub></td>
</tr>
</table>

## 这是什么

《大魔法师》是网页 3D 法杖魔法游戏的**简体中文版**：

- **沙盒**：24 种法术，可破坏的草地、房屋、山丘
- **三场 BOSS 战**：灰烬之王「奥凡」、神将「摩合罗迦」、太阳行者「许珀里翁」
- **决斗**：与另一名巫师 1v1（需 [Patch](https://patch.gg) 房间服务）
- 开场即可解锁摩合罗迦（存档脚本自动写入）

## 汉化范围

| 模块 | 状态 |
|---|---|
| 主菜单 / 暂停菜单 / 返回标题 | ✅ |
| 设置页 / 操作说明（全部按键） | ✅ |
| 24 个法术名 + 每个法术的说明 | ✅ |
| 战斗评级、姿态崩溃、热冲击等提示 | ✅ |
| 训练场 9 条实战提示 | ✅ |
| 三场 BOSS 的名字、绰号、召唤咒语、臣服横幅 | ✅ |
| 制作名单（保留原作者，追加汉化者与 QQ 群） | ✅ |
| 法术书中少量手写批注、书页底部操作提示 | ⚠️ 仍为英文 |
| 游戏内英文语音 | 原样保留（未重配音） |

## 本地运行

```bash
cd src
npm install --ignore-scripts      # 首次
node build.mjs                    # 产出 dist/
node tools/serve.mjs dist 5600    # 打开 http://127.0.0.1:5600/
```

> 需要带硬件加速的浏览器（WebGL2）。软件渲染下游戏会主动拦下并提示。

## 汉化方式（可复现）

1. 以原作 v2.12.0 的源码为基线（`src/`）
2. 界面文案：锚定 `text:` / `title:` / `name:` 等字段做替换（`tools/i18n-src.mjs`）
3. 法术名与说明：直接改 `src/src/spells.js`（24 条）
4. BOSS 名与横幅：`mahoraga.js`、`king.js`、`combat-hud.js`、`boss-mode.js`
5. 制作名单：重写 `main.js` 的 `credits` 页文本
6. `node build.mjs` 重新打包

> 曾经用「压缩产物字符串替换」的方式，结果把 WebGL 常量 `RENDERBUFFER` 里的 `REND` 翻成了中文，导致黑屏。现在全部走源码层，不再碰产物。

## 版权与署名

- **原作**：oddava（Patch 平台），源自 blendi 的 *Small Magic*
- **原作许可**：Patch 许可（见 [LICENSE-original.txt](LICENSE-original.txt)），代码与美术不随本仓库重新授权
- **本仓库**：只包含**文本汉化与少量界面调整**，游戏内容、模型、音乐、音效均来自原作
- **汉化**：梦神 · QQ 984074316

如需商用或再分发，请先取得原作者（oddava / blendi）授权。

## 已知问题

- 法术书里几处英文手写涂鸦未翻译（图内文字，改起来收益低）
- 决斗与快速匹配依赖 Patch 的房间服务，自建静态站下不可用
- 手机端不支持触屏（原作只实现键鼠 / 手柄）
