# 东北师范大学答辩 Beamer 模板

[下载答辩模板（ZIP）](https://github.com/Strinnie/nenu/releases/latest/download/NENU-Defense-Beamer.zip) · [本页详细说明](#答辩逐步指南) · [发布页](https://github.com/Strinnie/nenu-template-publish/releases/latest#答辩模板)

| 版式 | 比例 | 解压后的文件夹 |
| --- | --- | --- |
| 校徽蓝 | 4∶3 | `校徽蓝-4x3/` |
| 靛蓝宽屏 | 16∶10 | `靛蓝宽屏-16x10/` |

1. 按投影比例选择一个文件夹，先打开里面的 `main.pdf` 预览。
2. 在 `main.tex` 填写题目、姓名、导师和专业等信息，把示例内容换成自己的内容，保留 `assets/`。
3. 在所选文件夹连续运行三次 `xelatex main.tex`，生成新的 `main.pdf`。

[论文模板分支](https://github.com/Strinnie/nenu/tree/nenu-thesis-template)

<a name="答辩逐步指南"></a>

## 东北师范大学答辩 Beamer 模板

下载并解压答辩模板 ZIP 后，可单独复制所选模板的整个文件夹。两个模板各自包含 `main.tex`、`main.pdf` 和 `assets/`，图片均从当前模板目录读取。

| 模板 | 比例 | 主文件 | 预览 |
| --- | --- | --- | --- |
| 靛蓝宽屏（`靛蓝宽屏-16x10/`） | 16∶10 | `靛蓝宽屏-16x10/main.tex` | 25 页 PDF（`靛蓝宽屏-16x10/main.pdf`） |
| 校徽蓝（`校徽蓝-4x3/`） | 4∶3 | `校徽蓝-4x3/main.tex` | 25 页 PDF（`校徽蓝-4x3/main.pdf`） |

进入所选模板目录，连续运行三次 `xelatex main.tex`，更新章节导航和总页数。编译结果保存在该目录的 `main.pdf`。

### 靛蓝宽屏（16∶10）

在 `靛蓝宽屏-16x10/main.tex` 开头修改论文题目、简称、姓名、导师、专业、学院和日期。校徽、校名和示例插图放在 `靛蓝宽屏-16x10/assets/` 中。请同步替换各节标题、研究内容、插图和文献。

### 校徽蓝（4∶3）

主题文件（`校徽蓝-4x3/NENU.sty`） 和 主文件（`校徽蓝-4x3/main.tex`） 放在同一层，封面与水印共用 assets/emblem.png（`校徽蓝-4x3/assets/emblem.png`）。

1. 在 `main.tex` 开头填写答辩类型、题目、简称、姓名、导师、专业和日期。封面使用 `\MajorName` 显示专业，页脚使用 `\ShortTitle` 显示论文简称。
2. 25 页学位论文答辩示例以一维热方程为例，依次介绍研究背景、连续模型、空间离散、时间推进、数值验证和总结展望。请将定理、证明、TikZ 图和数据表替换为自己的研究内容。
3. 封面沿校徽外缘裁切，正文默认显示顶部章节导航和中央校徽水印。将 `\NENUwatermarktrue` 改为 `\NENUwatermarkfalse` 可关闭水印。将 `\NENUoutlinefalse` 改为 `\NENUoutlinetrue` 可在每节开始时插入目录。
4. 主题色取自配套蓝色校徽。标题、导航、页脚和内容框共用 `NENU.sty` 中的 `NENUblue`，色值为 `#00628F`。

封面主标题、正文页标题、目录条目和定理框标题使用华文中宋（STZhongsong），论文题目用加粗楷体，答辩人、导师和专业三行对齐。中文正文使用楷体（KaiTi）。其他字体包括黑体、宋体、Times New Roman、Arial 和 Courier New。未安装相应字体时自动使用 Fandol 或 TeX Gyre 字体，字形和换行可能略有变化。
