高亮  \hl{要高亮的}  
但是遇到\cite、\ref等命令时该方式就容易出错。解决方法很简单，对这些命令进行注册：  
```latex
\usepackage{soul}
\soulregister\cite7 % 针对\cite命令
\soulregister\citep7 % 针对\citep命令
\soulregister\citet7 % 针对\citet命令
\soulregister\ref7 % 针对\ref命令
\soulregister\pageref7 % 针对\pageref命令

\hl{This cation cite{引用ID} will be highlight.}
--------------------- 
作者：shuzfan 
来源：CSDN 
原文：https://blog.csdn.net/shuzfan/article/details/79478211 
版权声明：本文为博主原创文章，转载请附上博文链接！
```
如果不生效，看下macro的定义中，是否下面的被注释：
```latex
%%\renewcommand\hl[1]{#1}
```