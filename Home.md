Welcome to the latex-study wiki!
用winedt的时候新建文件一定要记得选择文件为UTF-8，否则中文会出乱码
关于一般会用到的宏包：
geometry包，可以设计页面尺寸，\usepackage{geometry} \geometry{a6paper,centering,scale=0.8}放在导言区中
graphicx包，插入图片用

\zihao{-5}\kaishu 表示该环境或分组中的字体是小五号字，是楷书字体，分组可以用{}来创造
环境的一般格式是\begin{环境名}+内容+\end{环境名}

数学公式：
行内数学公式用$ 内容 $
行间公式用equation环境
角度°用^\circ表示

插图\includegraphics[width=3cm]{xiantu.pdf}，注意如果图片文件和tex文件不在一起的时候文件路径用/而不是\
width可以替换成scale或者height,使用 xelatex命令编译，支持的图形格式包括 PDF、 PNG、 JPG、 EPS 

使用浮动体的根本目的是避免不合理的分页或者大块的空白。在 LaTeX 中，默认有 figure 和 table 两种浮动体。（当然，你还可以自定义其他类型的浮动体）在这些环境中，可以用 \caption{} 命令生成上述简短的描述。至于编号，也是用 \caption{} 生成的。这类编号遵循了 TeX 对于编号处理的传统：它们会自动编号，不需要用户操心具体的编号数值。比如\begin{figure}[ht]
至于「别的地方」是哪里，LaTeX 为浮动体启用了所谓「位置描述符」的标记。基本来说，包含以下几种

h – 表示 here。此类浮动体称为文中的浮动体（in-text floats）。
t – 表示 top。此类浮动体会尝试放在一页的顶部。
b – 表示 bottom。此类浮动体会尝试放在一页的底部。
p – 表示 float page，浮动页。此类浮动体会尝试单独成页
如果希望彻底禁止某个浮动体的浮动效果，可以使用 float 宏包提供的 H 位置选项。\begin{figure}[H]但是记得在前面要导入float包
\label 命令则给图形定义一
个标签，使用这个标签就可以在文章的其他地方引用 \caption 产生的编号