# WHU Reports 武汉大学计算机学院课程实验报告

[查看完整示例 PDF](build/main.pdf) · [快速开始](#快速开始) · [安装与字体](#字体与-macos-环境) · [封面与摘要](#封面与摘要) · [正文与分页](#正文与分页) · [排版示例](#排版示例) · [参考文献](#参考文献) · [交付检查](#交付检查)

本项目提供本科课程实验报告的封面、声明、摘要、目录、正文、结论、文献、附录和教师评语评分页。示例正文同时是一份 LaTeX 教程。开始写实验报告时，先保留完整入口，在自己的副本里替换教程内容。课程有单独要求时，以任课教师给出的格式和提交清单为准。

## 快速开始

在 Mac 上安装 MacTeX 后，进入包含 [main.tex](main.tex) 的目录，先编译一次原样示例。

```sh
latexmk
open build/main.pdf
```

仓库跟踪 `build/main.pdf` 供直接预览，编辑后重新编译会更新同一文件。发布示例前请检查 PDF，避免把个人学号、签名和成绩放进公开预览。

### 从教程改成自己的实验

1. 在 `main.tex` 搜索 `\Ccoursename`，填完同一组的课程、题目、导师、学号、专业、姓名和日期。
2. 打开 [pages/frontmatter.tex](pages/frontmatter.tex)，保留声明和签名位置。替换 `cnabstract` 环境中包括项目网址、列表和提示语在内的所有教学文字，再改关键词。
3. 在 `pages/` 新建自己的章节。把 `main.tex` 正文区域的七条 `\include` 替换成自己的章节列表。保留前后的 `\mainmatter`、`\pagestyle{plain}`、行距和结论入口。
4. 在 [pages/backmatter.tex](pages/backmatter.tex) 写结论，在 [ref/refs.bib](ref/refs.bib) 加文献。只保留实际使用的附录，按课程要求保留评分页。
5. 重新编译，核对封面信息、目录跳转、正文起始页和最后一页。若原来有几十条无关文献，查看[参考文献](#参考文献)中的 `\nocite{*}` 说明。

### 可编译的短例

将下面的内容另存为根目录下的 `quickstart.tex`，运行 `latexmk quickstart.tex` 查看 `build/quickstart.pdf`。短例用于检查封面、摘要、正文和引用。正式交作业时，可沿用 `main.tex` 的声明、结论和评语页。

```latex
\documentclass[forprint,fontset=fandol,AutoFakeBold,AutoFakeSlant]{WHUExperiment}
\begin{document}
\Ccoursename{算法设计与分析}
\title{排序算法对比实验\\Comparison of Sorting Algorithms}
\author{张三}
\Csupervisor{李老师\quad 教授}
\CsupervisorAnother{无}
\CstudentNum{2023000000000}
\Cmajor{计算机科学与技术}
\date{二〇二六年十二月}
\maketitle
\frontmatter
\pagenumbering{Roman}
\begin{cnabstract}
  本实验比较不同输入规模下两种排序算法的运行时间。
\end{cnabstract}
\cnkeywords{排序；时间复杂度；实验设计}
\tableofcontents
\mainmatter
\pagestyle{plain}
\baselineskip=23pt
\chapter{实验设计}
\section{测量方法}
每组输入重复测试，记录各次运行时间。
此处仅演示引用格式\cite{kuhn2004man}。
\chapter{实验结果}
在此填写测得的数据及误差分析。
\bibliographystyle{gbt7714-numerical}
\bibliography{ref/refs.bib}
\end{document}
```

## 字体与 macOS 环境

项目通过 TeX 发行版加载字体，仓库不附带字体文件。建议安装 [MacTeX](https://www.tug.org/mactex/) 并使用 XeLaTeX。使用完整的 TeX Live 或 MacTeX 时通常无需将字体另行安装到系统字体册。

| 用途 | 默认字体 | TeX Live 包 |
| --- | --- | --- |
| 中文正文、标题、楷体和仿宋 | FandolSong、FandolHei、FandolKai、FandolFang | [fandol](https://ctan.org/pkg/fandol) |
| 英文正文、数字及粗斜体 | TeX Gyre Termes | [tex-gyre](https://ctan.org/pkg/tex-gyre) |
| 数学公式 | TeX Gyre Termes Math | [tex-gyre-math](https://ctan.org/pkg/tex-gyre-math)、[unicode-math](https://ctan.org/pkg/unicode-math) |

在终端检查编译工具和主要字库。每一项都应返回路径。

```sh
command -v latexmk xelatex bibtex
kpsewhich FandolSong-Regular.otf
kpsewhich FandolHei-Bold.otf
kpsewhich texgyretermes-regular.otf
kpsewhich texgyretermes-math.otf
```

若 macOS 找不到编译工具，确认 `/Library/TeX/texbin` 位于 `PATH` 中，重新打开终端和编辑器。若某个字体检查没有输出，可通过 TeX Live Utility 安装表中的对应包。使用系统级 MacTeX 且需要管理员权限时，也可执行以下命令。

```sh
sudo /Library/TeX/texbin/tlmgr install fandol tex-gyre tex-gyre-math unicode-math
```

安装后在项目根目录运行 `latexmk -g`。若正文中的少数字仍然空缺，在日志中搜索 `Missing character`，检查相应字体是否收录了这些字。

### 终端与 VS Code

以包含 `main.tex` 和 [`.latexmkrc`](.latexmkrc) 的文件夹为根目录。复制项目时带上隐藏文件。所有源文件使用 UTF-8，图片和文献路径相对于根目录，文件名大小写应保持一致。

| 操作 | 在根目录运行 |
| --- | --- |
| 编译默认入口 | `latexmk` 或 `latexmk main.tex` |
| 保存后自动更新，按 Control + C 结束 | `latexmk -pvc main.tex` |
| 更改宏包或字体后强制重编 | `latexmk -g main.tex` |
| 清理常见辅助文件并保留 PDF | `latexmk -c main.tex` |
| 在 Mac 上打开成品 | `open build/main.pdf` |

1. 在 VS Code 打开整个项目文件夹，安装 LaTeX Workshop。打开 [`main.tex`](main.tex)，从命令面板选择 “LaTeX Workshop: Build with recipe”，使用 `latexmk (XeLaTeX)`。
2. [工作区设置](.vscode/settings.json) 指向 `build/`。从子文件编译时，可在 `pages/` 下的文件首行加 `% !TeX root = ../main.tex`。如果找不到 `latexmk`，先在编辑器内置终端核对 `command -v latexmk`。
3. 编译结束后打开 PDF 预览。开启了 SyncTeX，可在源码与 PDF 间定位。若另有自动构建工具，避免它与 `latexmk -pvc` 同时写入同一输出目录。

`build/main.log` 是排版日志，`build/main.blg` 是处理文献时的日志，`build/pages/` 保存分章辅助文件。[Git 忽略规则](.gitignore) 只放行指定的 PDF 预览，排除其他构建文件。需要交源文件时可省去这个目录，保留模板、正文、资源和构建配置。

主入口通过 `fontset=fandol` 指定中文字体。[WHUExperiment.cls](WHUExperiment.cls) 负责加载西文和数学字体。精简安装还需留意 `ctexbook`、`gbt7714`、`natbib`、`ntheorem`、`algorithm2e`、`physics`、`siunitx`、`xltabular` 和 `pgfplots` 等依赖。遇到 `File 'xxx.sty' not found` 可运行 `tlmgr search --global --file '/xxx.sty'`，再安装该文件所属的包。

## 封面与摘要

### 封面字段

在 `\begin{document}` 之后、`\maketitle` 之前填写。下表的命令区分大小写。

| 字段 | 写法 | 注意事项 |
| --- | --- | --- |
| 课程 | `\Ccoursename{计算机网络}` | 与实验名称分开填写 |
| 实验名 | `\title{网络时延测量\\Network Latency Measurement}` | 用 `\\` 手动换行，只有中文时省去第二行 |
| 姓名与学号 | `\author{张三}`、`\CstudentNum{2023000000000}` | 学号按文本填写，保留前导零 |
| 专业 | `\Cmajor{软件工程}` | 长专业名需预览表格是否越界 |
| 第一导师 | `\Csupervisor{李老师\quad 教授}` | 姓名和职称写在同一字段 |
| 第二导师 | `\CsupervisorAnother{王老师\quad 副教授}` | 默认隐藏，另需启用对应表格行 |
| 日期 | `\date{二〇二六年十二月}` | 固定提交月份可避免重编时日期改变 |

第二导师需要在 `WHUExperiment.cls` 搜索“关闭第二指导教师显示”，取消下一行表格代码开头的 `%`。检查封面仍在一页内。学院名和“本科生课程实验报告”两行直接写在封面实现中，单独设置 `\Cschoolname` 不会更改抬头。跨学院使用时请先确认抬头和声明要求。

### 摘要和关键词

下面的片段替换 `pages/frontmatter.tex` 中的摘要与关键词部分，保留上方的声明。按目的、方法、实际结果和主要结论组织摘要。英文摘要为可选项。

```latex
\begin{cnabstract}
\thispagestyle{empty}
在这里说明实验问题、控制变量和主要结果。
\end{cnabstract}
\cnkeywords{网络测量；时延；丢包率}

\begin{enabstract}
\thispagestyle{empty}
Describe the measurements and main findings here.
\end{enabstract}
\enkeywords{network measurement, latency, packet loss}
```

## 正文与分页

| 顺序 | 入口及文件 | 用途 |
| --- | --- | --- |
| 封面 | `\pdfbookmark`、`\maketitle` | 生成封面与书签 |
| 前置部分 | `\frontmatter`、[frontmatter.tex](pages/frontmatter.tex) | 声明、摘要、罗马数字页码及页码隐藏设置 |
| 目录 | `\tableofcontents` | 由章节标题和辅助文件生成 |
| 正文 | `\mainmatter`、`pages/chapter*.tex` | 阿拉伯数字从 1 开始，默认基线距离 23 pt |
| 结论 | [backmatter.tex](pages/backmatter.tex) | `\acknowledgement` 在这个类里输出“结论”，紧随其后的 `\addcontentsline` 将它加入目录 |
| 文献 | `\bibliography{ref/refs.bib}` | 放在结论后、附录前 |
| 附录 | [appendix1.tex](pages/appendix1.tex)、[appendix2.tex](pages/appendix2.tex) | `\appendix` 之后按字母编号 |
| 教师评语评分 | `main.tex` 末尾的 `teacher` | 保留评语、评分、签名和日期的空间 |

例如，在 `pages/` 下建立 `design.tex`、`results.tex` 两个文件，正文区只保留以下两行。`\include` 会分页并产生独立辅助文件。想在同一章内继续插入小节可用 `\input{pages/metrics}`。

```latex
\include{pages/design}
\include{pages/results}
```

`pages/design.tex` 可以从这里开始。子文件无需重复写导言区或 `document` 环境。

```latex
\chapter{实验设计}\label{chap:design}
\section{实验目的}
比较不同输入规模下的算法耗时。
\section{实验环境}
记录设备型号、软件版本、随机种子和重复次数。
\subsection{控制变量}
同一组比较使用相同输入。
```

模板采用 A4 单面，左右各 3 cm，上 2.5 cm，下 2 cm，底部计算包含页脚。打印用 `forprint` 隐藏链接外观。屏幕阅读时可移除 `forprint,`，保留其余类选项。需要全局改页边距、标题或目录时，请在文档类集中调整。

## 排版示例

原教程的 [第 1 章](pages/chapter1.tex)、[第 2 章](pages/chapter2.tex)、[第 3 章](pages/chapter3.tex) 介绍工具与模板。可按需要查阅[正文排版](pages/chapter4.tex)、[图表](pages/chapter5.tex)、[文献](pages/chapter6.tex)和[代码等示例](pages/chapter7.tex)。

### 公式、单位和交叉引用

```latex
\begin{equation}\label{eq:mean}
  \bar{t}=\frac{1}{n}\sum_{i=1}^{n}t_i
\end{equation}
按式~\eqref{eq:mean} 计算平均耗时，以 \si{\milli\second} 为单位。
```

行内公式写成 `$t_i$`，无编号公式使用 `\[ ... \]`。向量使用 `\symbf{x}`。单位和数值可写成 `\SI{12.5}{\milli\second}`。文档类同时加载 `physics` 和 `siunitx`，`\qty` 由前者占用。公式环境可配合 `definition`、`theorem`、`lemma`、`corollary`、`proposition`、`example`、`remark` 和 `proof`。

### 插图与三线表

本类已设置 `figures/` 搜索路径。将自己的插图放在这里，替换下方文件名。流程图可用矢量 PDF，截图可用 PNG。图的标题通常在图下，表的标题通常在表上，标签紧跟标题。

```latex
\begin{figure}[htbp]
  \centering
  \includegraphics[width=.35\linewidth]{Daisy.jpg}
  \caption{示例输入图像}\label{fig:input}
\end{figure}
如图~\ref{fig:input} 所示。
```

```latex
\begin{table}[htbp]
  \centering
  \caption{耗时记录表示例}\label{tab:time}
  \begin{tabularx}{.8\linewidth}{LCC}
    \toprule
    算法 & 输入规模 & 耗时（ms）\\
    \midrule
    插入排序 & 1000 & 待测 \\
    归并排序 & 1000 & 待测 \\
    \bottomrule
  \end{tabularx}
\end{table}
见表~\ref{tab:time}。
```

`L`、`C`、`R` 分别为左、中、右对齐的弹性列。需要跨页时使用 `xltabular` 或 `longtable`，直接放在正文中，移除外层浮动体 `table`。浮动图表离文字太远时，先检查尺寸和可用空间，再调整位置参数。

### 算法与源代码

```latex
\begin{algorithm}[htbp]
  \caption{计算样本均值}\label{alg:mean}
  \KwData{观测值 $t_1,\ldots,t_n$，$n>0$}
  \KwResult{均值 $m$}
  $s\gets 0$\;
  \For{$i\gets 1$ \KwTo $n$}{
    $s\gets s+t_i$\;
  }
  $m\gets s/n$\;
\end{algorithm}
```

```latex
\begin{lstlisting}[language=Python,caption={计算均值},label={lst:mean}]
def mean(values):
    return sum(values) / len(values)
\end{lstlisting}
```

伪代码使用 `algorithm2e`，源码使用 `listings`。外部文件可用 `\lstinputlisting[language=Python]{src/measure.py}`，先创建对应文件。示例的 JSON 高亮定义在 `main.tex` 导言区，另建入口需要一起复制。

## 参考文献

1. 复制文献数据库提供的 BibTeX 条目到 [ref/refs.bib](ref/refs.bib)。核对题名、作者、年份和出处，为每个条目分配唯一键。
2. 用 `\cite{kuhn2004man}` 引用。`\citet` 和 `\citep` 分别适合叙述式和括号式引用。类还提供 `\upcite`，使用前检查所选样式的上标效果。
3. 示例第 6 章有一条实际执行的 `\nocite{*}`，会输出整个文献库。只想显示引用过的条目时，移除这条命令或停用该教程章。
4. 保留 `\bibliographystyle{gbt7714-numerical}` 和 `\bibliography{ref/refs.bib}`。`latexmk` 自动调用 BibTeX，结果写入 `build/main.bbl`。完全不需要文献的报告，可一并移除所有引用和两条文献输出命令。

## 交付检查

在项目根目录运行以下命令。第一条应成功结束，第二条会列出值得复查的行，匹配不到时 `grep` 返回 1 属于正常现象。

```sh
latexmk -g main.tex
grep -nE '(^!|Error:|Missing character|Font Warning|Overfull|undefined|multiply defined)' build/main.log
```

先处理日志中最早的报错。`file.tex:行号` 指向附近的源码。`Overfull \hbox` 表示内容横向越界，`Overfull \vbox` 表示纵向越界。遇到 `??` 时，检查 `\label` 和 `\ref` 的拼写、文献键以及 `build/main.blg`，修正后让 `latexmk` 跑完全部轮次。

| 现象 | 排查顺序 |
| --- | --- |
| 修改了内容，PDF 仍然是教程 | 打开 `build/main.pdf`，检查 `main.tex` 的 `\include` 列表和保存状态 |
| 找不到 `pages/*.aux` | 检查工作目录和隐藏的 `.latexmkrc`，它会创建 `build/pages/` |
| 图找不到 | 查 `figures/`、文件名大小写和扩展名，确认上传了资源 |
| 结论出现两次 | 保留结论文件中原有的一组标题和目录命令 |
| `unicode-math` 或 `siunitx` 提醒命令重叠 | 检查 `mathtools` 括号和 `physics` 的 `\qty` 实际含义，并抽查对应公式 |
| 多出空页或评分栏跨页 | 检查手工分页、未放置的图表、教师评语区的固定竖直间距 |

交付前确认封面没有 `XXX` 占位符，声明页、摘要和目录完整，正文从第 1 页开始，图表单位齐全，结论能与数据对应，附录无教程内容，评分页完整且留有签名空间。维护模板时参见 [AGENTS.md](AGENTS.md)。

## 来源说明

模板由黄正华老师提供的武汉大学本科生毕业论文 LaTeX 模板修改而成，参见[黄正华的教学信息页面](http://aff.whu.edu.cn/huangzh/)。
