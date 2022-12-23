从VS Code中打开一个本地的repo的folder后, 便可以在VS Code看到文件版本控制已经打开,可以操作和github的互动了      
### VS code中操作文件的变化步骤有4步:   
1. **ADD**(添加暂存区): VS左边栏的Source Control panel点开后, 在最下面的Changes部分里的文件名字右边选择 + 号后, 文件加入了staged changes 部分
1. **Commit** (提交本地代码库): 在Source Control下面的消息输入栏加入本次修改的comment.然后点击commit
1. **Pull** (拉取同步远程最新代码库): 在source control repository 部分中的repo名字右侧的3个点图标里选择Pull
1. **Push** (推送至远程代码库): 在source control repository 部分中的repo名字右侧的3个点图标里选择Push

### 创建分支并推送到远程代码库
1. 切换到Source Control视图
1. 在本地repo名字右边, 选择需要创建子分支的主分支. 另一种方式也能成功: 在三个点图标下拉选择branch / create branch 
   我们为develop分支创建`feature-20221223`
1. 将新分支推送到远程代码库
   在新分支选中下, 选择本地库右侧的三个点图标, 选择push, 即可推动到远程代码库


### 子分支开发完成后合并到主分支中
> 首先我们在`feature-20220223`子分支中创建一个文件夹和一个文本文件，然后将feature-20210218子分支合并到develop开发分支中合并提交到远程代码库。  

1. 在`feature-20220223`子分支中创建一个文件夹和一个文本文件
1. 使用实际工作开发四步曲（添，提，拉，推）教程将新添加的内容推送到远程代码库.
   在远程代码库中刷新 切换到对应分支查看修改是否成功
1. 将`feature-20221223`子分支合并到develop开发分支：
   1. 首先切换到develop分支中：
   1. 选择需要合并过来的分支：Branch/Merge Branch/选择要合并过来的分支
   1. 推送至远程仓库，查看合并是否成功
1. 另外也可以在远程github中 create不同分支间的pull request. 达到同步分支的目的.
   
### VS Code Git提交修改历史记录查看
需要安装Git History拓展    
安装好后, 右击文件, 选择 `Git: View File History` 或 `open timeline`
