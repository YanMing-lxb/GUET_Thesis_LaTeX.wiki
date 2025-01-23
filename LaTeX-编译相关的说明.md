$\LaTeX$ 编译是需要进行多次编译的。以该模板为例，需要进行 `xelatex` --> `biber` --> `makindex` --> `xelatex` --> `xelatex` 编译，共进行六次编译。
如果只进行一次编译肯定不会得到正确的结果。

## 自动化编译
### PyTeXMK
[PyTeXMK](https://github.com/YanMing-lxb/PyTeXMK) 
是作者开发的一个基于 Python 的 $\LaTeX$ 编译工具，可以自动识别当前项目需要的编译次数并按顺序进行自动编译。
能够一定限度的提高编译速度，并显示编译时长相关的统计，`PyTeXMK `依赖于 Python 环境，请确保您的电脑中已经安装了 Python3.8 及以上版本的 Python 环境。
对于该学位论文模板中的 `makindex` 编译部分，`PyTeXMK `无需像 `LaTeXMK `一样需要配置系统 `latexmkrc `文件才能成功编译符号索引相关内容，`PyTeXMK `可以无需任何额外配置即可成功编译。

1. 安装方法：
``` bash
pip install pytexmk
```
2. 使用方法：
   终端项目路径下输入：
```bash
pytexmk
```

具体内容请看[项目主页](https://github.com/YanMing-lxb/PyTeXMK)。

### LaTeXMK
`LaTeXMK` 是一个用于处理LaTeX文档的实用工具。它的主要目的是简化 $\LaTeX$ 文档的编译过程。使用 `LaTeXMK`，用户无需手动多次输入编译命令来处理 $\LaTeX$ 文档中的各种引用、索引等相关元素的编译。它能够自动检测源文件的变化，并且根据需要多次调用 $\LaTeX$ 编译器以及相关的辅助程序，如 `bibtex` 用于处理参考文献等，从而方便地生成最终的正确的 PDF 或其他格式的文档，大大提高了使用 $\LaTeX$ 进行文档编写和排版的效率。

Overleaf 和 TeXPage 上默认使用 `latexmk` 进行自动化编译。
Overleaf 和 TeXPage 编译速度快是因为在 linux 服务器上编译的，Linux 系统上 $\LaTeX$ 的编译速度要远快于 Windows。

## 推荐内容
遇到编译问题，推荐阅读以下内容可以解决

1. VSCode中配置 $\LaTeX$（包括 `latexmk` 的配置）： [YM-VSCode-Configurations-for-LaTeX](https://github.com/YanMing-lxb/YM-VSCode-Configurations-for-LaTeX)；
1. $\LaTeX$ 的编译： [LaTeX文档多次编译问题详解](https://www.bilibili.com/video/BV1qa4y1v7my/?spm_id_from=333.880.my_history.page.click&vd_source=bb2c2a891bafc541caa3e4567ccb5cdf)。
1. [关于图片、表格和公式的浮动体在文中排序问题]( https://github.com/YanMing-lxb/GUET_Thesis_LaTeX/discussions/9?sort=new#discussioncomment-9130289)

 

