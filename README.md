# 个人简历（肖升哲）

本仓库 fork 自 [sb2nov/resume](https://github.com/sb2nov/resume)（作者 Sourabh Bajaj，MIT License），原模板为 **LaTeX** 版式（`sourabh_bajaj_resume.tex`，保持原样未改动）。

## HTML 输出版

- `index.html` —— 简历的 **HTML 唯一主本**，自包含单文件（CSS 内联，无外部依赖）。版式与字体观感与空间「个人简历完整版」现行版一致（模板出处仍为本 fork 的 sb2nov 版式）：
  - 纯白单栏、内容列宽约 820px 居中；页首姓名大字，其下为联系方式行与年龄/学历/求职意向行；
  - 章节标题：粗体中文标题，配整幅规则线，线与下文留有净空隙；
  - 条目两行式：首行粗体名称＋日期右对齐，职责/要点用圆点（•）条目逐条列出；
  - 页脚一行小字版本号（当前为「2026-12-03 版」，打印时隐藏）；
  - 字体声明：`"AnthropicSerif"`（英文/数字）＋ `"Source Han Serif SC"`（中文），未装字体时回退到系统宋体/衬线体；
  - 内容与空间「个人简历完整版」逐字一致，同步更新；DOCX/PDF 不再单独维护，需要 PDF 时由本页打印输出（A4，2 页）。

### 预览

直接用浏览器打开 `index.html` 即可；或在本目录起一个静态服务器：

```bash
python3 -m http.server 8000
# 浏览器访问 http://localhost:8000/
```

### 打印 / 导出 PDF

在浏览器中打开 `index.html` 后打印（Ctrl/Cmd + P）：

- 纸张选 **A4**，边距选「默认」（页面已内置 @page 规则）；
- 目标版式为 **2 页**，与屏幕显示一致。

## 原 LaTeX 版

原模板的编译方式见上游说明（Docker / pdflatex），文件未作任何修改。
