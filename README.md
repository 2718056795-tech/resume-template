# 个人简历（肖升哲）

本仓库 fork 自 [sb2nov/resume](https://github.com/sb2nov/resume)（作者 Sourabh Bajaj，MIT License），原模板为 **LaTeX** 版式（`sourabh_bajaj_resume.tex`，保持原样未改动）。

## HTML 输出版

- `index.html` —— 按 sb2nov 原版版式以 HTML/CSS 复刻的简历页，自包含单文件（CSS 内联，无外部依赖）：
  - 页首两栏表头：姓名大字居左，Email / Mobile 右对齐；
  - 章节标题：英文小型大写（small caps）＋中文，配整幅规则线，线与下文留有净空隙；
  - 条目两行式：首行粗体名称＋日期右对齐，次行斜体小字（职责/学位）；
  - 二级条目符号为 ◦，与原版 `\labelitemii` 一致；
  - 字体声明：`"AnthropicSerif"`（英文/数字）＋ `"Source Han Serif SC"`（中文），未装字体时回退到系统宋体/衬线体。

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
