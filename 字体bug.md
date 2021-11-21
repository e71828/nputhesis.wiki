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