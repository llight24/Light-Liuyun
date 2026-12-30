# Light流韵体

一款适合海报、书封与标题的窄身宋体。细横在末端轻轻上挑，撇捺沿弧线收笔。汉字宽高比约为 1∶1.6。

![Light流韵体中英文排版样张](docs/preview.png)

**[下载字体与许可](https://github.com/llight24/Light-Liuyun/releases/download/v0.103/LightLiuyunTi-v0.103.zip)** · [浏览 84 页校样](docs/specimen.pdf) · [查询字符与区位](docs/characters.csv)

## v0.103 修订

与 v0.102 相比，调整了 910 个汉字的轮廓，汉字字宽保持 650 单位。

- 统一 437 个字的草字头，调整木字旁横尾、框形字比例和密字粗细。
- 修整「瑭、鐾、鏖、赡、骧」的接笔，改善「良月」和 fl、fh 等组合的间距。
- 调整拉丁字母与数字的粗细，增加等宽数字、标点紧排和中文竖排支持。
- 更新 84 页校样、SVG 轮廓与逐字测量表。

建议从 48 px 试排。小字号密字仍需按实际输出尺寸检查。

[两版对比](docs/comparison.png) · [修订记录](docs/revisions.md) · [逐字测量](docs/measurements.csv)

[上一版 v0.102](https://github.com/llight24/Light-Liuyun/releases/tag/v0.102)

## 使用

解压后双击 LightLiuyunTi.ttf 安装，在设计软件中选择「Light流韵体」。字面已经收窄，建议保持 100% 水平缩放。小字号下细横可能变淡，请在实际输出尺寸下检查。

v0.103 为试排版，共收录 7,551 个 Unicode 码位，覆盖 GB/T 2312 的 6,763 个汉字和 682 个非汉字字符，另含 95 个可打印 ASCII 字符及 11 个补充字符。

## 字形设计与修订

「永」来自原始笔画设计稿。其余字形以 [Noto Serif SC](https://github.com/notofonts/noto-cjk/tree/main/Serif) 2.02 为底稿，按轮廓特征匹配和调整笔画。部分复杂结构保留了底稿笔形。当前版本尚未逐字精修。

[SVG 轮廓](sources/svg)按校样页码分组，可以在 Illustrator 或 Inkscape 中编辑。每个字的组名对应 Unicode 码位。安装和试排方法详见[使用说明](docs/notes.txt)。

欢迎[提交字形问题](https://github.com/llight24/Light-Liuyun/issues)。请附上具体字符、字号、软件名称和截图，便于复现。

## 许可

字体及字形轮廓按 [SIL Open Font License 1.1](OFL.txt) 发布。上游字体版权信息保留在许可文件与字体内。
