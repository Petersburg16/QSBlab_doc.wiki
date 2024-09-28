vscode本身仅仅只是一个代码编辑器，其本质和记事本、notepad++、vim、nano等文本编辑器无异。配置环境变量后也可以使用命令`code <file_name>`命令使用vscode打开文件进行编辑。作为开发用途的代码编辑器。vscode除了提供行号显示、代码高亮、补全等功能，还可以通过安装插件，可以使其实现python调试、远程连接、管理开发环境等功能。

# 常用插件

开发用途的核心插件包括但不限于：

1. Chinese (Simplified)：中文语言包
2. Python：包括运行.py文件、代码高亮、补全、环境选择
3. Python Environment Manager：可视化的环境选择、包管理
4. Remote - SSH：提供远程连接的能力
5. Jupyter（可选）：打开.ipynb文件， 无需访问jupyter服务器
6. Docker（可选）：管理docker环境，基本可以被docker desktop替代
7. Dev Containers（可选）：微软官方的容器开发插件

在左侧点击扩展图标后安装如上客户端，即可在已有的开发环境中进行进行代码开发了。（开发环境配置详见Anaconda环境配置）。

> 为了安全起见，vscode不会运行不信任的代码，如果你发现代码文件只读，无法修改，请在提示窗选择信任工作区文件夹。