### [安装](https://github.com/PaddlePaddle/PaddleOCR/tree/release/2.6/doc/install/mac)
### 安装和使用Anaconda: 
   1. 下载安装文件 [link here](https://www.anaconda.com/products/distribution) 按图形界面提示安装
   2. paddle安装python环境文档: [link here](https://github.com/PaddlePaddle/PaddleOCR/blob/release/2.6/doc/doc_ch/environment.md#1.2)
   1. Conda常用的命令   
      * 查看conda版本: `conda --version`
      * 更新conda版本: `conda update conda`
      * 查看都安装了那些依赖库: `conda list`
      * 创建新的python环境: `conda create --name myenv`
      * 指定新环境中python的版本: `conda create -n myenv python=3.8`
      * 创建新环境并指定包含的库: `conda create -n myenv scipy`
      * 可以指定库的版本: `conda create -n myenv scipy=0.15.0`
      * 复制环境: `conda create --name myenvclone --clone myenv`
      * 查看是不是复制成功了: `conda info --envs`
      * 激活、进入某个环境: `source activate myenv`
      * 退出环境: `source deactivate`
      * 删除环境: `conda remove --name myenv --all`
      * 查看当前的环境列表: `conda info --envs` or `conda env list`
      * 查看某个环境下安装的库: `conda list -n myenv`
      * 查找包: `conda search XXX`
      * 安装包: `conda install XXX`
      * 更新包: `conda update XXX`
      * 删除包: `conda remove XXX`
      * 安装到指定环境: `conda install -n myenv XXX`
### PaddleOCR 快速开始. [link here](https://github.com/PaddlePaddle/PaddleOCR/blob/release/2.6/doc/doc_ch/quickstart.md)