## 自动检测用的`windows`
```tex
\documentclass[twoside,fontset=windows]{ucasthesis/Style/ucasthesis}%
···
\ifartx@windows%
    \setCJKmainfont{SimSun}[AutoFakeBold=2.5,ItalicFont=KaiTi,BoldItalicFont=Noto Sans SC Bold,]%
    \setCJKsansfont{SimHei}[AutoFakeBold=2.5]%
    \setCJKmonofont{FangSong}%
\else\ifartx@mac%
```


## 加粗楷体
* 例一
```tex
\documentclass[UTF8]{ctexart}
\let\kaishu\relax % 清除旧定义
\newCJKfontfamily\kaishu{KaiTi}[AutoFakeBold] % 重定义 \kaishu
\begin{document}

{\kaishu 楷书}

{\bfseries\kaishu 使用伪粗体的楷书}

\end{document}
```
来自 [知乎](https://www.zhihu.com/question/58456658/answer/157120688)

```tex
\documentclass{article}
\usepackage[hscale=0.9]{geometry}
\usepackage{xeCJK}
\usepackage{pgffor}
\setCJKsansfont{KaiTi}

\begin{document}
\fontsize{72}{72}\selectfont
\bfseries\sffamily 

\foreach \i in {true, 3, 2.5, 2, 1, false} {
  \addCJKfontfeatures{AutoFakeBold=\i}
  \i: 氦稳零\par
}
\end{document}
```
`AutoFakeBold=2.5` 合适吧？
来自 [@muzimuzhi](https://github.com/mohuangrui/ucasthesis/issues/195#issuecomment-541134210)