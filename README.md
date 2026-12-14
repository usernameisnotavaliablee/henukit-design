# HENU Kit 视觉与交互设计

2026-12-14 全量快照，含完整的 henukit-design Skill、设计规范、交互式手册与「期末复习，先找真题」公众号物料。

![HENU Kit 资料库](artwork/png/WeChat-Cover-2350x1000.png)

## 公众号用图

| 用途 | 可发布 PNG | 可编辑 SVG |
|---|---|---|
| 公众号头图 | [2350 × 1000](artwork/png/WeChat-Cover-2350x1000.png) | [横封](artwork/sources/WeChat-Cover.svg) |
| 文章内长按识别 | [1536 × 2048](artwork/png/WeChat-Poster-1536x2048.png) | [带码竖版](artwork/sources/WeChat-Poster.svg) |
| 方形缩略图 | [1440 × 1440](artwork/png/WeChat-Square-1440x1440.png) | [方图](artwork/sources/WeChat-Square.svg) |
| 横版原稿 | [2560 × 1440](artwork/png/HENU-Kit-Library-2560x1440.png) · [1920 × 1080](artwork/png/HENU-Kit-Library-1920x1080.png) | [16∶9](artwork/sources/HENU-Kit-Library.svg) |

二维码指向 [HENU Kit 资料库](https://henukit.cn/library)。四个 SVG 为本次最终源稿，保留可编辑文字和矢量线稿。二维码已嵌入竖版 SVG。两个横版分辨率共用一份 16∶9 源稿。

## 设计资料

- [使用入口](henukit-design/SKILL.md) · [视觉与图形](henukit-design/references/identity.md) · [组件与行为](henukit-design/references/interface.md) · [跨媒介编排](henukit-design/references/campaign.md) · [基准与差异](henukit-design/references/baseline.md)
- [独立交互手册](docs/HENU-Kit-Design.html) 下载后在浏览器打开。内含演示数据。
- [字体与许可](henukit-design/assets/fonts) · [组件样式](henukit-design/assets/kit.css) · [图标](henukit-design/assets/icons.svg)

## 恢复与复用

将 henukit-design 整个目录复制到支持 SKILL.md 的技能目录，保留 agents、assets、references、scripts 的相对路径。字体文件连同两份 OFL 许可一并保留。中文使用系统字体，本次成品使用 Noto Sans CJK SC。需要复刻 PNG 时，先安装随附西文字体和中文字体。

在仓库根目录执行下列命令。生成器只依赖 Python 3 标准库。默认模板不含本次专门调整的公众号头图和竖版二维码，如需原样导出，直接使用 artwork/sources。

```bash
python3 henukit-design/scripts/build_guide.py -o guide.html
python3 henukit-design/scripts/compose.py --module library --format poster --title '期末复习|先找真题' --copy '打开资料库，选好科目，再筛选「往年真题」。' -o sample.svg
inkscape artwork/sources/WeChat-Poster.svg -w 1536 -h 2048 -o poster.png
```

使用 `sha256sum -c SHA256SUMS` 或 macOS 的 `shasum -a 256 -c SHA256SUMS` 校验快照文件。按原始字节检出，避免自动转换换行。

学生自主运营 · 非河南大学官方项目
