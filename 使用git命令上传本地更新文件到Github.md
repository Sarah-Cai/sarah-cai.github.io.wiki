1. 在本地项目文件夹下完成更新操作
比如添加图片,添加新文件, 添加文件夹等等。 
1. `git add . (git add -A)`
1. `git commit -m '这里写comment'` ，申明修改
1. `git push -u origin main`
   > 注意是main，不是master，否则可能会报错：Git error:'fatal: Couldn't find remote ref master'，原因是因为master现在被认为是有种族歧视的，GitHub将其换成了main 
1. 最后刷新GitHub，新文件已经上传到GitHub！
