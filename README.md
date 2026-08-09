# Yuan Xiong — 个人作品集网站模板

白底 + 暖米色点缀 · 多页面静态 HTML · 无需构建工具，双击 `index.html` 即可预览。

## 文件结构

```
portfolio/
├── index.html              Illustration（24 张，第 7 张为 GIF 位）
├── character-design.html   Character Design（12 张）
├── merchandise.html        Merchandise（10 张）
├── traditional-art.html    Traditional Art（9 张）
├── about.html              关于 / 简历 / 联系方式
├── style.css               全站共享样式
└── assets/
    ├── avatar.svg          左侧虚拟人物占位
    ├── portrait.svg        About 页照片占位
    ├── illustration/       illustration-01.svg … -24.svg
    ├── character/
    ├── merch/
    └── traditional/
```

## 怎么替换成真实作品

1. 把你的图片放进对应的 `assets/<分类>/` 文件夹。
2. 在 HTML 里改 `src` 的文件名和扩展名即可，例如：

```html
<img src="assets/illustration/illustration-01.svg" alt="Illustration 作品 01">
↓
<img src="assets/illustration/illustration-01.jpg" alt="夏日午睡，2025">
```

3. GIF 位在 `index.html` 里是带 `work--gif` 类的那一项，把 `src` 换成 `.gif` 就行：

```html
<figure class="work work--gif">
  <img src="assets/illustration/illustration-07.gif" alt="…">
</figure>
```

若不想显示右上角的 "GIF" 角标，删掉 `work--gif` 这个类名即可。

4. 头像换成你的虚拟人物：替换 `assets/avatar.svg`，或把 `src` 改成 `assets/avatar.png`。
   像素风头像会自动保持锐利（CSS 已设 `image-rendering: pixelated`）。

5. `about.html` 中所有【方括号】文字都是待填占位。

## 常用调整

全部集中在 `style.css` 顶部的变量区：

| 变量 | 作用 |
|---|---|
| `--beige` / `--beige-deep` | 暖米色点缀与占位块底色 |
| `--rule` | 左右两条竖虚线的颜色 |
| `--sidebar-w` | 左侧栏宽度 |
| `--gutter` | 作品之间的间距 |
| `--page-pad` | 内容区内边距 |

**排版模式**：默认用 CSS 多列做出参考图那种错落排版（纯静态，无 JS）。
想改成整齐等高网格，在 `style.css` 的 `.gallery` 处按注释切换即可。

**列数**：`.gallery { column-count: 3 }`，响应式在 1200px / 520px 处自动降为 2 列 / 1 列。

## 新增一个分类

复制任意一个作品页 → 改标题 → 在**所有 5 个页面**的 `<nav>` 里加一行菜单，
并把当前页的 `<a>` 加上 `class="is-active"`。

## 图片建议

- 长边 1600–2000px，JPG 质量 80，单张控制在 500KB 内。
- 图片已加 `loading="lazy"`，首屏之外的作品会延迟加载。
- 建议给每张图写有意义的 `alt`（作品名 + 年份），对搜索和无障碍都有帮助。
