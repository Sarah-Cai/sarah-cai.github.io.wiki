在github的wiki中，可以展现图片，可是，怎么添加图片，从网页上展示的信息来看，不是很清楚。
**添加图片，基本上就是通过下面几步来完成：** 
1. clone wiki 
1. 创建图片目录
1. 在图片目录中添加图片
1. 在wiki中引用图片

**具体操作步骤如下：**
1. clone wiki 
1. git clone https://github.com/xx/xx.wiki.git
(该url可以从clone this wiki locally 拿到)
1. 创建一个images目录
   1. cd xx.wiki
   1. mkdir images
1. 把文件添加到图片目录中
   1. cp a.pn images/
   1. git add -A
   1. git commit -m "add a.pn"
   1. git push
1.  在wiki文件中引用图片
[新图片](images／a.pn). — 不好用
以下好用:
<img src="
https://github.ibm.com/asset-development-coc/data_foundation_wiki/blob/gh-pages/images/db_deploy_diagram.png"/>

github wiki里添加表格
你能做到以下几点，我在那里左对齐的第一列，以中间列居中，右对齐最后一列：
dog | bird | cat 
:-- | :--: | --: 
foo | foo | foo 
bar | bar | bar 
baz | baz | baz 
