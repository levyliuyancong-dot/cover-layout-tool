# 五步封面 · FiveStep Cover

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="calmsky-logo-dark.svg">
  <img src="calmsky-logo.svg" alt="by CALMSKY · Culture Technology Studio" width="240">
</picture>

免费的在线封面排版工具。设计原则只有一条：**五步之内找不到你要的东西，就是没用的**——所以界面只露当前图层的设置，常用任务全部 3 步以内。做抖音封面、小红书封面不用开 Photoshop：拖入照片、改标题、点导出。单文件、零依赖，所有处理都在本地浏览器完成，不上传任何图片，手机也能用。

## ▶ 在线使用（免安装）

**👉 https://levyliuyancong-dot.github.io/fivestep-cover/**

（仓库原名 cover-layout-tool，旧演示地址会自动跳转到新地址。）打开即用，首次打开需联网加载字体，之后浏览器会缓存。

## ⬇ 下载 ZIP 本地使用

仓库页点绿色 **Code → Download ZIP**，解压后用浏览器打开 `index.html` 即可（单文件，字体从 jsDelivr CDN 加载，首次打开需联网）。

![五步封面截图](screenshot.svg)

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
| 批量导出 | 3 |

## 功能

- **图层列表 + 属性面板**：照片、色块、标题、正文、贴纸/形状、Logo 全部成层；点哪层只显示哪层的设置，图层可拖动排序、显隐、复制、删除，冷门项折在「更多设置」里。
- **撤销/重做**：按钮或 Ctrl/Cmd+Z，最多 50 步。
- **画布比例**：3:4、9:16、1:1、4:5、16:9 真画布 + 自定义宽高，切换时各层自动换算。
- **文字**：标题 + 任意多层正文（可增删复制），每层字体/字号/位置/旋转/颜色/对齐/行距/字距/描边/阴影/不透明度/底色条/竖排，控件互不耦合。
- **贴纸/形状层**：可上传多张贴纸图；形状 7 种（圆/椭圆、矩形、圆角矩形、三角形、箭头、星形、分割线），填充/描边可调。
- **照片处理**：缩放、偏移、旋转、翻转，亮度/对比/饱和/模糊、暗角、渐变压暗。
- **色块**：角度、占比、双色渐变、分割线、阴影全部可调，与标题旋转互不带动；所有颜色可输色号，共用 8 个色板。
- **吸附与键盘**：拖动吸附中线/边缘/安全边距并显示参考线，一键居中贴边；方向键微调、Ctrl/Cmd+D 复制、Delete 删除。
- **批量导出**：一行一个标题，一套版式批量出图，打包 ZIP 一次下载。
- **导出**：PNG / JPG / WebP（JPG、WebP 带质量调节），尺寸随画布比例可选。
- **字体**：25 款免费字体（19 款 jsDelivr CDN 在线加载 + 6 款 Mac 系统字体），包括站酷快乐体、优设标题黑、庞门正道、阿里妈妈数黑、钉钉进步体、猫啃珠圆体、马善政、霞鹜文楷等，均为可免费商用字体，各自遵循其原始授权；也可上传自己的字体。
- **模板与存档**：排版自动存档，刷新自动恢复；模板 JSON 导出/导入，方便备份与分享。
- **本地处理**：图片不上传服务器；首次打开需联网加载字体，之后浏览器缓存。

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

FiveStep Cover is a single-file, zero-dependency cover layout editor for short-video thumbnails, built on one rule: if you can't find what you need within five steps, the tool is useless — every common task takes at most three. Layer list plus per-layer inspector, undo/redo, drag-to-reorder layers, unlimited text layers with vertical typesetting and text backplates, sticker/shape layers, photo adjustments (brightness, contrast, saturation, blur, vignette), snap guides, keyboard shortcuts, batch export as ZIP, canvas ratios 3:4 / 9:16 / 1:1 / 4:5 / 16:9 plus custom size, and PNG/JPG/WebP export. Ships with 25 free Chinese fonts (19 from the jsDelivr CDN, 6 macOS system fonts), autosaves locally, supports template JSON import/export and touch dragging. Editing runs locally in your browser — no image uploads; fonts are fetched from the CDN on first load.

## 许可证

代码采用 [MIT License](LICENSE)。内置字体为各字体作者发布的免费字体，遵循其各自的原始授权（如 SIL Open Font License 等，站酷快乐体/庆科黄油体/得意黑的 OFL 原文见 `licenses/`），使用时请遵守相应条款。
