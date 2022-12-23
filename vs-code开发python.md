* [vs code开发python](https://zhuanlan.zhihu.com/p/92733726)

https://developer.aliyun.com/article/932005

### 格式化 Python 代码
Python 有一个著名的 Python 代码风格指南，称为 PEP 8，它使我们的代码易于阅读和理解。我们可以在 Python 官方网站上查看该风格指南 [https://www.python.org/dev/peps/pep-0008/](https://www.python.org/dev/peps/pep-0008/)

接下来我们将学习如何使用 Autopep8 包自动将格式应用于我们的代码。这个包可以使用 pip 命令安装，自动格式化 Python 代码以符合 PEP 8 风格指南。毫无疑问 VS Code 支持使用 Autopep8 包进行自动代码格式化
让我们看看如何安装包并在 VS Code 中启用它
首先，在集成终端中执行以下命令安装 Autopep8 包

`pip3 install autopep8`

安装完成后，关闭终端。现在打开 VS Code 的设置，搜索“Python formatting”，`Autopep8 Path` 和 `Provider` 字段都需要填写为 `autopep8`

最后一步是在保存时启用自动格式化

当我们保存文件时，启用此功能会在 Python 源文件上应用所有 PEP 8 规则