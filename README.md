# 封面排版工具 · Cover Layout Tool

免费的在线封面排版工具：做抖音封面、小红书封面不用开 Photoshop。拖入照片、改标题和字体、放上 logo，一键导出 1080×1440（3:4）PNG。单文件、零依赖，所有处理都在本地浏览器完成，不上传任何图片，手机也能用。

## ▶ 在线使用（免安装）

**👉 https://levyliuyancong-dot.github.io/cover-layout-tool/**

打开即用，首次打开需联网加载字体，之后浏览器会缓存。

## ⬇ 下载 ZIP 本地使用

仓库页点绿色 **Code → Download ZIP**，解压后用浏览器打开 `index.html` 即可（单文件，字体从 jsDelivr CDN 加载，首次打开需联网）。

![封面排版工具截图](screenshot.png)

## 功能

- **画布**：3:4 封面预览（1080 × 1440），斜切色块 + 大标题 + 照片的经典封面版式；色块角度、占比、双色渐变、分割线、阴影全部可调，色块与标题旋转互不带动。
- **文字图层**：1 个标题 + 4 层正文，每层可单独写字、拖拽、调字体/字号/位置/旋转/颜色/对齐/行距/字距/描边/阴影/不透明度/隐藏。
- **字体**：25 款免费字体（19 款通过 jsDelivr CDN 在线加载 + 6 款 Mac 系统字体），包括站酷快乐体、优设标题黑、庞门正道、阿里妈妈数黑、钉钉进步体、猫啃珠圆体、马善政、霞鹜文楷等，均为可免费商用字体，各自遵循其原始授权；也可上传自己的字体。首次打开需联网加载字体，之后浏览器会缓存。
- **照片与 Logo**：拖入照片调位置缩放；logo 独立图层全画布自由拖放，可缩放、调不透明度、反白/反黑、加阴影。
- **颜色**：色块/标题/正文/描边/分割线均可输入色号，共用最多 8 个常用色板。
- **导出**：PNG 导出，尺寸可选 1080×1440（3:4）、1242×1660（3:4 高清）、1080×1080（1:1 居中裁切）、1920×1080（16:9 居中裁切）。
- **模板**：排版自动存档，刷新自动恢复；可导出/导入模板 JSON，方便备份与分享。
- **移动端**：支持触控拖拽，手机浏览器也能用。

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

A single-file, zero-dependency cover layout editor for short-video thumbnails. Drag in a photo, edit the title and up to four text layers (font, size, rotation, color, stroke, shadow, opacity), add a logo layer, and export PNG at 1080×1440 (3:4), 1242×1660, 1080×1080, or 1920×1080. Ships with 25 free Chinese fonts (19 loaded from the jsDelivr CDN, 6 macOS system fonts), autosaves locally, supports template JSON import/export and touch dragging. Editing runs locally in your browser — no image uploads; fonts are fetched from the CDN on first load.

## 许可证

代码采用 [MIT License](LICENSE)。内置字体为各字体作者发布的免费字体，遵循其各自的原始授权（如 SIL Open Font License 等，站酷快乐体/庆科黄油体/得意黑的 OFL 原文见 `licenses/`），使用时请遵守相应条款。
