# zxbio-figures

生信论文解读的原图归档仓库。解读文档中的图片统一引用本仓库的 GitHub raw 直链。

## 路径约定

```text
<日期>/<论文英文短名>/figures/FigN.jpg
```

示例：`2026-11-29/GastricTLS/figures/Fig1.jpg`

- 用英文路径，避免 URL 编码问题。
- 同一张图只上传一次；文稿中只插入一次，其余位置用文字回指。
- 仓库必须保持 Public，否则 raw 直链对外返回 404。

## 引用格式

```markdown
![图N 简要说明](https://raw.githubusercontent.com/BioRookies/zxbio-figures/main/<日期>/<英文短名>/figures/FigN.jpg)
```

图注另起一行，用灰色斜体写「图源：原文 Fig.N（分图说明）」。

## 其他

- `common/zhenxi.png` 是已停用的品牌尾图素材，仅保留，不再引用。
- 本地仓库：`E:\ZXBIO\paper_interpretation\content\github-figures`，分支 `main`。
