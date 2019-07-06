* 本文转载自:https://liam.page/texlive/
# TeX Live 下载及安装说明
# 关于 CTeX
# CTeX 套装
CTeX 套装是科学院吴凌云研究员的个人作品。在 CTeX 套装刚刚问世之时，因其解决了繁琐的中文字体安装工作，所以广受欢迎。但是，一方面 CTeX 套装已经很久不更新，内里的宏包、工具陈旧；另一方面，随着 XeLaTeX 的发展，以及 xeCJK 等技术的成熟，上述这些繁琐的工作已经没有必要而失去意义；因此，现在不推荐使用 CTeX 套装。

不要安装和使用 CTeX 套装！

# CTeX 宏集
虽然它的名字也是「CTeX」，但是 CTeX 宏集和 CTeX 套装是两个不同的东西。CTeX 宏集是集成了中文支持、操作系统判定、字体选择、版式预设为一体的一组宏包和文档类的合集。我们推荐在任何情况下，优先使用 CTeX 宏集处理中文。

请在任何情况下优先使用 CTeX 宏集在 LaTeX 中处理中文！

# 关于 TeX Live
TeX Live 是 TUG (TeX User Group) 维护和发布的 TeX 系统，可说是「官方」的 TeX 系统。我们推荐任何阶段的 TeX 用户，都尽可能使用 TeX Live，以保持在跨操作系统平台、跨用户的一致性。TeX Live 的官方站点是 https://tug.org/texlive/。

# Mac 用户
TeX Live 在 macOS/OS X 上的名字是 MacTeX，它的官方站点是 https://tug.org/mactex。你可以在这里下载 MacTeX 的安装器，而后安装 MacTeX。

http://tug.org/cgi-bin/mactex-download/MacTeX.pkg
如果你身处中国大陆，发现下载速度很慢，可以尝试清华大学和中国科技大学的镜像站。

https://mirrors.tuna.tsinghua.edu.cn/CTAN/systems/mac/mactex/MacTeX.pkg
https://mirrors.ustc.edu.cn/CTAN/systems/mac/mactex/MacTeX.pkg
关于在 Mac 电脑上使用 MacTeX，你可能会希望阅读以下文章

* [Mac OS X 下的中文配置](https://liam.page/2014/11/02/latex-mactex-chinese-support/)
* [Mac OS X 下如何使用常见的中文模板](https://liam.page/2015/04/14/using-chinese-templates-in-mactex/)
# Windows 和 *nix 用户
TeX Live 的当前版本是 2019，你可以从官方站点下载它们的安装包。点击下列链接，将会「自动选择」距离你最近的镜像下载。

http://mirror.ctan.org/systems/texlive/Images/texlive2019.iso
——当然，这个自动选择可能不太靠谱。如果你身处中国大陆，发现下载速度很慢，可以尝试清华大学和中国科技大学的镜像站。

https://mirrors.tuna.tsinghua.edu.cn/CTAN/systems/texlive/Images/texlive2019.iso
https://mirrors.ustc.edu.cn/CTAN/systems/texlive/Images/texlive2019.iso
你需要使用虚拟光驱软件（对于 Windows 8 及更高版本的微软用户，可以直接加载），加载下载得到的光盘镜像。而后，执行安装脚本，将 TeX Live 安装在你的系统中。

Windows 用户右键单击 install-tl-advanced.bat，以管理员权限执行；
*nix 用户执行 install-tl。
# 更多教程
这里有

* 针对 TeX Live 2014 撰写的[图文教程](https://zhuanlan.zhihu.com/p/19779481?columnSlug=LaTeX)，但 TeX Live 的安装过程没有变化，故仍可参考（注意，文中提到「但最后两个例外」是不对的，除了安装位置，所有选项都应保留默认）；
* 针对 TeX Live 2014 撰写的另一个[图文视频教程](http://www.latexstudio.net/archives/2574.html)，基于同样的理由，可以参考。
* 王昭礼等针对 TeX Live 2017 制作的[小白安装入门视频教程](http://www.latexstudio.net/archives/12221.html)，也可参考。