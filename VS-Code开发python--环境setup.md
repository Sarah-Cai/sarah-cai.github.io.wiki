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

### 重构 Python 代码

Python 扩展提供了基本的重构功能，例如重命名符号、提取方法、提取变量等。例如，要将 palindrome() 方法名称更改为 check_palindrome()，请右键单击方法名称，然后选择 Rename Symbol 选项：

在文本框中输入新名称 check_palindrome，然后按 Enter 重命名. 现在我们可以看到所有回文相关名称都已更改为 check_palindrome

下面让我们尝试 extract method 功能，创建一个新的 Python 文件并将以下代码粘贴到其中

> height = 5
>
> width = 4
>
> area = height * width
>
> print("Room's area =", area, "square meters")

选择第三行，右键单击，然后从上下文菜单中选择重构选项

然后点击 Extract method 按钮，在出现的文本框中输入新名称calc_area，然后回车重命名

### Python 交互窗口

一个非常重要的功能是 Visual Studio Code 支持使用 Jupyter Notebooks。要在交互式窗口中运行当前文件，可以在资源管理器窗格中右键单击文件名，然后从上下文菜单中选择“在交互式窗口中运行当前文件”选项，如下所示

如果尚未安装 Jupyter 包，它会显示一个对话框并要求安装它

安装完成后会出现一个交互窗口，此时需要输入一个名字来判断是否为回文

最后，可以在交互窗口中看到结果，如下

此外，要在 VS Code 中创建新的 Jupyter Notebook，需要打开命令面板，然后选择 Jupyter: Create New Jupyter Notebook，如下所示

它将创建一个新的 Jupyter Notebook，可以在 VS Code 中简单地创建 markdown 和代码单元

### 常用命令
选择python interpreter: `fn+f1`

