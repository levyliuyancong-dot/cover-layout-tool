# 五步封面 · FiveStep Cover

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="calmsky-logo-dark.svg">
  <img src="calmsky-logo.svg" alt="by CALMSKY · Culture Technology Studio" width="240">
</picture>

免费的在线封面与海报排版工具。设计原则只有一条：**五步之内找不到你要的东西，就是没用的**——所以界面只露当前图层的设置，常用任务全部 3 步以内。AI 出图解决「有没有画面」，标题压哪、字多大、留白多少还是手搓的活——这个工具就做手搓那一半：做抖音封面、小红书封面、活动海报不用开 Photoshop，拖入照片、改标题、点导出。单文件、零依赖，所有处理都在本地浏览器完成，不上传任何图片，手机也能用。首次打开有三步上手引导，右上角「? 教程」随时可重看。当前版本 **v1.2.1**，遇到问题或想要新功能，点右上角「反馈」。

## ▶ 在线使用（免安装）

**👉 https://levyliuyancong-dot.github.io/fivestep-cover/**

打开即用，首次打开需联网加载字体，之后浏览器会缓存。

## ⬇ 下载 ZIP 本地使用

仓库页点绿色 **Code → Download ZIP**，解压后用浏览器打开 `index.html` 即可（单文件，字体从 jsDelivr CDN 加载，首次打开需联网）。

![五步封面截图](screenshot.png)

## 五步法

一步 = 一次点击/定位。常用任务实测步数：

| 任务 | 步数 |
|---|---|
| 换照片（拖入画布） | 1 |
| 改标题文字 / 颜色 / 字号 | 2 |
| 加一层正文 / 加贴纸 | 1 |
| 加形状 | 2 |
| 调照片亮度 / 切换竖排 | 3 |
| 换画布比例 / 导出 PNG / 撤销 | 1 |
| 导出 JPG | 2 |
| 套海报版式预设 / 加信息块 / 换字体搭配 / 换配色 | 2 |
| 样机预览 / 印刷检查 | 2 |
| 批量导出 / 系列海报变体 / 本地去底色 | 3 |

## 功能

- **图层列表 + 属性面板**：照片、色块、标题、正文、贴纸/形状、Logo 全部成层；点哪层只显示哪层的设置，图层可拖动排序、显隐、复制、删除，冷门项折在「更多设置」里。
- **撤销/重做**：按钮或 Ctrl/Cmd+Z，最多 50 步。
- **画布比例**：封面 3:4、9:16、1:1、4:5、16:9，海报 A 系 1:1.414、50×70、电影 2:3、18×24、易拉宝，另可自定义宽高；切换比例时各层等比换算、文字溢出自动收字号，一步撤销回原比例。海报导出按 dpi 分档映射真实毫米（A4/A3/A2 用 300dpi，A1/A0 用 150dpi），是真像素不是拉伸。
- **海报版式预设**：9 款一键套用（瑞士网格·展览讲座 / 大字报·活动宣言 / 极简留白·品牌发布 / 电影海报·短片首映 / 复古旅行·城市漫游 / Art Deco·晚宴派对 / 拼贴超现实·市集快闪 / 纯排印书封·新书分享 / 新中式节气·茶会雅集），保留你的文字、照片、贴纸与信息块，长标题自动收字号。
- **信息块**：日期 / 地点 / 票价 / 编号 / 角标 / 卖点句 / 二维码成组添加，各自独立成层；二维码本地生成（不联网），可扫验证。
- **字体搭配与配色库**：10 套按气质命名的字体三件套、10 套整套配色，一键换、可与版式预设组合。
- **装饰元素**：网格线、条形码条、圆环字、空心字、重复字纹理、网点纸纹、英文小字填充、描边叠加字、双色调照片，全部代码绘制、独立图层。
- **形状裁切与拼贴格**：主照片拱形 / 圆形 / 斜切 / 圆角裁切；双图、三图拼贴槽位分别上传。
- **品牌套件**：本地保存多套 logo / 品牌色 / 字体组合，一键套用。
- **本地去底色**：色键法抠纯色背景，容差/羽化可调；复杂背景效果有限，界面里明说。
- **样机预览**：成品贴进墙面画框 / 手机 / 街头海报栏三场景导出，预览即导出，不改设计。
- **印刷检查 + PDF**：出血 3mm、安全区 10mm、最小字号、照片有效 dpi、二维码模块尺寸逐项报数值；PDF 带真实毫米尺寸与裁切标记（RGB，非 CMYK，界面明说）。
- **系列海报变体**：多标题 × 多配色 × 多照片轮换，一次打包 ZIP。
- **文字**：标题 + 任意多层正文（可增删复制），每层字体/字号/位置/旋转/颜色/对齐/行距/字距/描边/阴影/不透明度/底色条/竖排，控件互不耦合。
- **贴纸/形状层**：可上传多张贴纸图；形状 7 种（圆/椭圆、矩形、圆角矩形、三角形、箭头、星形、分割线），填充/描边可调。
- **照片处理**：缩放、偏移、旋转、翻转，亮度/对比/饱和/模糊、暗角、渐变压暗。
- **色块**：角度、占比、双色渐变、分割线、阴影全部可调，与标题旋转互不带动；所有颜色可输色号，共用 8 个色板。
- **吸附与键盘**：拖动吸附中线/边缘/安全边距并显示参考线，一键居中贴边；方向键微调、Ctrl/Cmd+D 复制、Delete 删除。
- **批量导出**：一行一个标题，一套版式批量出图，打包 ZIP 一次下载。
- **导出**：PNG / JPG / WebP（JPG、WebP 带质量调节），尺寸随画布比例可选。
- **字体**：25 款免费字体（19 款 jsDelivr CDN 在线加载 + 6 款 Mac 系统字体），包括站酷快乐体、优设标题黑、庞门正道、阿里妈妈数黑、钉钉进步体、猫啃珠圆体、马善政、霞鹜文楷等，均为可免费商用字体，各自遵循其原始授权；也可上传自己的字体。
- **模板与存档**：排版自动存档，刷新自动恢复；模板 JSON 导出/导入，方便备份与分享。
- **本地处理**：图片不上传服务器；首次打开需联网加载字体，之后浏览器缓存。访问与导出次数用 GoatCounter 匿名统计，不收集图片和个人信息（详见下方「隐私」）。

## 使用

两种方式：①在线使用——打开上面的演示链接；②本地使用——下载 ZIP 解压后用浏览器打开 `index.html`（用本地服务器打开效果最佳，如 `python3 -m http.server`）。两种方式首次打开都需联网加载字体。

## 字体来源（CDN）

内置字体不打包进仓库，运行时从 jsDelivr 的 npm 包加载（版本已锁定）：

| 字体 | npm 包 |
|---|---|
| 钉钉进步体 | `cn-fontsource-ding-talk-jin-bu-ti-regular@1.0.3` |
| 猫啃珠圆体 | `cn-fontsource-maoken-zhuyuan-ti-regular@1.0.1` |
| 得意黑 | `cn-fontsource-smiley-sans-oblique-regular@1.0.1` |
| 马善政 / 志莽行书 / 龙藏体 / 站酷小薇体 / 站酷快乐体 / 庆科黄油体 / 霞鹜文楷 | `@fontsource/ma-shan-zheng@5.3.2`、`@fontsource/zhi-mang-xing@5.3.1`、`@fontsource/long-cang@5.3.1`、`@fontsource/zcool-xiaowei@5.3.1`、`@fontsource/zcool-kuaile@5.3.1`、`@fontsource/zcool-qingke-huangyou@5.3.1`、`@fontsource/lxgw-wenkai@5.3.1` |
| 朱雀仿宋 | `@free-fonts/zhuque-fangsong@1.0.0` |
| 优设标题黑 / 庞门正道标题体 / 阿里妈妈数黑 / 阿里普惠特粗 / 优设标题圆 / 猫啃什锦黑 / 阿里妈妈刀隶 / 沐瑶软笔手写 | `@fontpkg/you-she-biao-ti-hei@1.0.0`、`@fontpkg/pang-men-zheng-dao-biao-ti-ti-mian-fei-ban@4.0.0`、`@fontpkg/alimama-shu-hei-ti@1.0.5`、`@fontpkg/alibaba-pu-hui-ti-3-0@3.1.2`、`@fontpkg/you-she-biao-ti-yuan@1.5.0`、`@fontpkg/maoken-assorted-sans@1.62.1`、`@fontpkg/alimama-dao-li-ti@1.0.5`、`@fontpkg/muyao-softbrush@1.0.0` |

另有苹方粗黑、圆体、娃娃体、报隶、行楷、宋体为 Mac 系统字体引用，不随仓库分发。

## English summary

FiveStep Cover is a single-file, zero-dependency cover and poster layout editor, built on one rule: if you can't find what you need within five steps, the tool is useless — every common task takes at most three. AI can generate the picture; where the title sits, how big the type is, and how much whitespace breathes is still hand work — this tool does the hand half. Layer list plus per-layer inspector, undo/redo, drag-to-reorder layers, unlimited text layers with vertical typesetting and text backplates, sticker/shape layers, photo adjustments, snap guides, keyboard shortcuts, batch export as ZIP, and PNG/JPG/WebP export. Poster side: A-series / 50×70 / 2:3 movie / 18×24 / roll-up ratios with true-millimetre dpi-mapped export, 9 one-click layout presets that keep your text and photo, info blocks (date/venue/price/number/badge/tagline/QR code, generated locally), font-pairing and colour-scheme presets, code-drawn decorations, shape crops and collage grids, brand kits, local background-colour removal, mockup previews (framed wall / phone / street board), print checks with PDF export, and series variants packed as ZIP. Ships with 25 free Chinese fonts (19 from the jsDelivr CDN, 6 macOS system fonts), autosaves locally, supports template JSON import/export and touch dragging. Editing runs locally in your browser — no image uploads; fonts are fetched from the CDN on first load. Visits and export counts are measured anonymously with GoatCounter; no images or personal information are collected.


## 更新日志

- **v1.2.1（2026-12-16）**：接入 GoatCounter 匿名访问统计，分别统计普通导出、批量导出、样机导出、PDF 导出与系列导出次数；界面与 README 明说隐私边界，统计脚本被拦截或离线时工具照常使用。
- **v1.2.0（2026-12-16）海报版**：海报比例与印刷尺寸、9 款版式预设、信息块（含本地二维码）、一键改尺寸、字体搭配、配色方案库、装饰元素包、形状裁切与拼贴格、品牌套件、本地去底色、样机预览、印刷检查 + PDF、系列海报变体；三步教程引导；反馈入口。
- **v1.1.0（2026-12-14）**：十二项功能补全（撤销/重做、图层顺序、正文增删复制、旋转翻转、文字底色条、贴纸/形状层、照片处理、竖排、吸附参考线、键盘操作、批量导出、多比例与多格式导出），界面重排为图层列表 + 属性面板，改名「五步封面 · FiveStep Cover」并加 CALMSKY 出品署名。
- **v1.0.0（2026-12-13）**：初版封面排版工具——单文件、25 款免费字体、模板 JSON 导入导出、多尺寸 PNG 导出。

## 隐私

匿名统计访问与导出次数，不收集图片和个人信息，图片只在你的浏览器里处理。统计使用 [GoatCounter](https://www.goatcounter.com/)（无 cookie 的匿名统计）：记录页面访问，以及普通导出、批量导出、样机导出、PDF 导出、系列导出这五类事件的次数；不记录你做的图、输入的文字或文件名。统计脚本加载失败、被浏览器拦截或离线打开时，工具照常使用。

## 反馈

哪里不好用、想要什么功能，欢迎提：[GitHub Issues](https://github.com/levyliuyancong-dot/fivestep-cover/issues/new)（工具右上角「反馈」按钮会自动带上模板）；没有 GitHub 账号的话，在工具里点「反馈 → 复制模板」，填好后从你找到这个工具的地方发给作者。

## 许可证

代码采用 [MIT License](LICENSE)。内置字体为各字体作者发布的免费字体，遵循其各自的原始授权（如 SIL Open Font License 等，站酷快乐体/庆科黄油体/得意黑的 OFL 原文见 `licenses/`），使用时请遵守相应条款。
