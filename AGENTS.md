# WHU 实验报告维护指南

## 从入口追踪实际内容

先读 `main.tex` 中生效的命令。`pages/` 含大量教程，`lstlisting`、`\verb` 和注释里的命令是展示内容，修改它们不会改变外部版式。

| 任务 | 文件与实现 |
| --- | --- |
| 封面、章节顺序、文献位置、附录和评分 | `main.tex`。元数据填在 `\begin{document}` 与 `\maketitle` 之间。JSON 语言定义放在导言区 |
| 全局格式 | `WHUExperiment.cls` 基于单面 A4 的 `ctexbook`，管理封面、摘要、纸张、页脚、标题、图表、定理、脚注、代码和算法 |
| 声明和摘要 | `pages/frontmatter.tex`。区分固定声明、签名位置与示例摘要。`cnkeywords` 和 `enkeywords` 是命令 |
| 正文 | `pages/chapter1.tex` 至 `chapter3.tex` 是入门与安装，`chapter4.tex` 至 `chapter7.tex` 是文字、图表、文献、代码等示例 |
| 结论与附录 | `pages/backmatter.tex` 通过 `\acknowledgement` 生成“结论”，另加一次目录条目。`pages/appendix1.tex` 和 `appendix2.tex` 在 `\appendix` 后引入 |
| 图与数据库 | `figures/` 是默认插图目录，`figures/chapter2/` 是教程截图。`ref/refs.bib` 由 BibTeX 处理 |

## 修改时留意

- 封面学号用 `\CstudentNum`，课程用 `\Ccoursename`，专业用 `\Cmajor`。`\CsupervisorAnother` 对应的表格行默认注释。学院名直接写在类中。编辑报告内容时保留声明、教师评分与签名位置。
- `\frontmatter` 和 `\mainmatter` 切换编号。目录页隐藏页码的设置包含写入 `.toc` 的命令。正文采用 `plain` 和 23 pt 基线距离。`forprint` 隐藏链接外观，移除可检查屏幕版本。
- 中文由入口 `fontset=fandol` 选择。类加载 TeX Gyre Termes、Termes Math 和 `unicode-math`。不要叠加全局数学字体包。`mathtools` 与 `unicode-math` 存在命令覆盖提示，`physics` 占用 `\qty`，用 `\SI` 和 `\si` 表示单位。
- 图表先 `\caption` 后 `\label`，标签跨文件唯一。`tabularx` 适合一页内的弹性表，`xltabular` 可跨页。算法用 `algorithm2e`，代码用 `listings`。
- 文献栈为 `natbib`、`gbt7714-numerical` 和 BibTeX。教程第 6 章会执行 `\nocite{*}`。裁剪示例后，核对正文是否仍有引用，检查目录、书签和 `build/main.blg`。

## 构建和交付

这是独立 Git 仓库。先看 `git status --short` 和目标文件的已有改动。路径相对于本仓库根目录，源文件用 UTF-8。用户使用说明和可编译短例在 [README.md](README.md)。

```sh
latexmk main.tex
grep -nE '(^!|Error:|Missing character|Font Warning|Overfull|undefined|multiply defined)' build/main.log
git diff --check
git status --short -uall
```

- `.latexmkrc` 设置 XeLaTeX、输出目录和 `build/pages/`。默认文献工具是 BibTeX。无参数 `latexmk` 等价于编译默认入口。类、主题或依赖变化后用 `latexmk -g`，以最后一轮日志为准。`grep` 无匹配时退出码为 1。
- VS Code 读取 `.vscode/settings.json`。保持编辑器输出和终端一致。新建子文件时可加 `% !TeX root = ../main.tex`。若增加多层 `\include` 目录，同步创建对应辅助目录。
- `build/` 只跟踪 `build/main.pdf`。日志、章节辅助文件、缓存、临时测试 PDF 均应被忽略。用 `git check-ignore build/pages/chapter1.aux build/test.pdf` 验证，勿强制暂存整个目录。保留插图和源 PDF。
- 修改主题或示例后，使用默认入口重新生成预览。检查敏感信息与页面效果。其他配置在独立副本测试，避免覆盖默认 PDF。未要求发布预览时，留意重编带来的二进制差异。
- 不随仓库分发字体。缺字先核对日志中的字体文件与 README 的 `kpsewhich` 检查项。变更公开命令或依赖时，更新说明，并将 README 第一个完整 LaTeX 代码块另存到副本的 `quickstart.tex`，运行 `latexmk quickstart.tex`。
- 需要提交时按构建、功能、文档和预览拆分，使用 Conventional Commits 标题和中文正文。报告实际执行的测试、未覆盖分支和剩余警告。

## 回归检查

- 默认教程在本次环境生成 47 页。抽查封面、声明、摘要、目录续页、正文第一页、三线表、引用、附录和最后的评语页。页数只是基线。
- 改类选项后在副本移除 `forprint,`，验证链接与页码。封面改动还要用长标题、实际长度的学号和双导师进行检查。
- 正文交付前搜索 `XXX`、教学链接、示例结论和占位数据。仅在用户要求生成个人报告时替换这些内容，公开模板应保留可学习的示例。
