# 圣诞快乐 · Noel

一棵用代码画出来的圣诞树 —— 绿冷杉、金红丝带、红金白绿玻璃球、白色雪花、暖白灯串、树底礼盒、金色顶星，配一段开场动画和常驻的呼吸灯、落雪、光晕。

**所有画面都是程序实时绘制的，没有任何图片素材。** 整个作品只有一个 `index.html`。

---

## 本地看

双击 `index.html` 就行（Chrome / Edge / Safari / 手机浏览器都可以，不需要联网、不需要服务器）。

> 如果双击打开是空白：说明文件被截断了，重新拷一遍完整文件。

## 传到 GitHub Pages

1. 在 GitHub 新建一个仓库，比如 `noel`，选 **Public**（Pages 免费版要公开仓库）。
2. 把本文件夹里的 `index.html` 和 `preview.png` **两个文件**上传到仓库根目录（网页上点 *Add file → Upload files* 拖进去即可）。
3. 仓库 → **Settings → Pages** → *Build and deployment* 下 Source 选 **Deploy from a branch**，
   Branch 选 **main**、目录选 **/(root)**，点 **Save**。
4. 等 1～2 分钟，访问：

   ```
   https://<你的用户名>.github.io/noel/
   ```

   发给别人就是这条链接。

命令行版（可选）：

```bash
git init
git add index.html preview.png
git commit -m "noel"
git branch -M main
git remote add origin https://github.com/<用户名>/noel.git
git push -u origin main
```

之后同样在 Settings → Pages 里选 main / root。

> 建议仓库名和路径都用英文小写，避免中文路径在部分环境里出问题。

---

## 操作

| 操作 | 作用 |
| --- | --- |
| 空格 / 右下角 ❚❚ | 暂停 / 继续 |
| `R` / ⟲ | 重新播放开场 |
| `S` / ⤓ | 保存当前画面为 PNG |
| `F` / ⛶ | 全屏 |
| `T` | 隐藏 / 显示题字 |

手机上右下角按钮会自动出现，画面自适应横竖屏。

---

## 时间轴

| 时刻 | 发生什么 |
| --- | --- |
| 0.30s | 冷杉自下而上生长 |
| 1.00s | 金红丝带沿螺旋展开 |
| 1.90s | 灯串自下往上逐颗点亮 |
| 3.30s | 玻璃球、红蝴蝶结、白雪花自上而下弹入 |
| 3.45s | 顶星炸亮，一圈柔光向外扩散 |
| 3.70s | 树底礼盒落位 |
| 4.90s | 题字淡入 |

之后进入常驻画面：灯火呼吸、挂饰轻摆、细雪飘落、光晕缓慢流动。

---

## 想改点什么

都在 `index.html` 里，改完保存刷新即可。

- **整体配色**：搜 `const PAL = {`。`red / gold / ivory / silver / emerald` 是挂饰色，
  `deep ~ tip` 是针叶从暗到亮五档。
- **红多还是金多**：搜 `const bag = [` 那 10 行，数组里红色条目多加几条，红球比例就上去了。
- **树的高矮胖瘦**：`D.TREE_H`（高度）、`D.TREE_HW`（底部半宽）。
- **每个阶段的时间**：`T_GROW0 / T_RIBBON0 / T_LIGHT0 / T_STAR / T_ORN0 / T_GIFT0 / T_TEXT`。
- **灯的数量**：`buildLamps()` 里的 `n = 240`。
- **挂饰数量**：`buildOrnaments()` 里的 `orn.length < 132`。

---

技术细节：纯 Canvas 2D，设计空间 1280×800，等比缩放到窗口；冷杉由 33 层枝条 +
程序生成的针叶簇拼成（2 倍超采样烘焙后缩回，边缘干净）；玻璃球用"压暗同色"而不是加白，
所以红球不会发灰；光晕层半分辨率叠加 + 三级降采样做 bloom。桌面端 60fps，手机自动降一档。
