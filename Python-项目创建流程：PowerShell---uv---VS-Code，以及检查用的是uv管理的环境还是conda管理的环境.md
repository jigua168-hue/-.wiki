Python 项目创建流程：PowerShell + uv + VS Code

一、用 PowerShell + uv 创建 Python 项目

假设项目统一放在：

E:\hxy\uvceshi

1. 进入项目存放目录

cd E:\hxy\uvceshi

查看当前路径：

pwd

2. 创建项目

例如项目叫 "myproj00"：

uv init myproj00

uv 会自动创建：

E:\hxy\uvceshi\myproj00

进入项目：

cd myproj00

查看文件：

dir -Force

通常会看到：

myproj00/
├── .gitignore
├── .python-version
├── pyproject.toml
└── README.md

3. 创建虚拟环境

uv venv

之后会出现：

myproj00/
├── .venv/
├── .gitignore
├── .python-version
├── pyproject.toml
└── README.md

".venv" 就是这个项目自己的 Python 虚拟环境。

4. 检查 Python

uv run python --version

检查实际使用的 Python：

uv run python -c "import sys; print(sys.executable)"

理想情况下应该指向：

E:\hxy\uvceshi\myproj00\.venv\Scripts\python.exe

5. 安装依赖

例如：

uv add requests

或者：

uv add langchain
uv add langgraph

uv 会自动修改 "pyproject.toml" 并管理依赖。

6. 运行 Python 程序

uv run python main.py

二、用 VS Code 管理 uv 项目

如果项目已经通过 uv 创建，不需要重新创建。

1. 打开项目

PowerShell 进入项目：

cd E:\hxy\uvceshi\myproj00

然后：

code .

也可以在 VS Code 中选择：

文件 → 打开文件夹 → E:\hxy\uvceshi\myproj00

2. 选择 Python Interpreter

按：

Ctrl + Shift + P

搜索：

Python: Select Interpreter

选择项目自己的：

myproj00\.venv\Scripts\python.exe

不要选择：

E:\Software\miniconda3\python.exe

也不要误选以前的 Conda "agent" 环境。

3. 打开新的 Terminal

关闭旧终端：

Terminal → New Terminal

可能看到：

(base) (myproj00) PS E:\hxy\uvceshi\myproj00>

"(base)" 是 Conda 的 base 环境，"(myproj00)" 是当前项目环境。
不要只看前面的名字判断环境，最好直接检查 Python 路径。

python -c "import sys; print(sys.executable)"

如果得到：

E:\hxy\uvceshi\myproj00\.venv\Scripts\python.exe

就说明当前项目使用的是 ".venv"。
还可以：

where.exe python

检查 Python 路径。

三、以后新建 Python 项目可以直接照这个流程

# 进入项目存放目录
cd E:\hxy\uvceshi

# 创建项目
uv init myproj00

# 进入项目
cd myproj00

# 创建虚拟环境
uv venv

# 用 VS Code 打开
code .

然后在 VS Code：

Ctrl + Shift + P
→ Python: Select Interpreter
→ 选择 .venv\Scripts\python.exe

检查：

python -c "import sys; print(sys.executable)"

安装依赖：

uv add requests

运行：

uv run python main.py

四、今天遇到的问题

问题1：PowerShell 是什么？

看到：

PS E:\hxy\测试>

不知道 "PS" 是什么。
解决： PowerShell 是 Windows 的命令行工具，可以通过命令操作文件、Python、uv、Git 等。
例如：

cd E:\hxy\uvceshi
dir
git status
uv add langgraph

问题2：uv 创建项目为什么出现 Git 相关文件？

看到：

.gitignore

以为 uv 自动安装了 Git。
解决： ".gitignore" 只是 Git 的配置文件，不是 Git 软件。它告诉 Git 哪些文件不要提交，例如：

.venv/
__pycache__/

问题3：Git 和 GitHub 是什么关系？

更准确的理解：

Git
↓
本地版本控制工具

GitHub
↓
远程 Git 仓库 + 协作平台

Git 可以脱离 GitHub 单独使用。通过：

git push
git pull

可以让本地 Git 仓库和 GitHub 上的远程仓库同步。
多人协作时，一般使用：

main
├── 你的分支
├── 师兄的分支
└── 师姐的分支

开发完成后通过 Pull Request、Merge 等方式合并。

问题4：为什么使用 uv 后终端还是显示 "(base)"？

看到：

(base) PS E:\hxy\测试>

怀疑是不是 uv 被 Conda 接管。
解决： "(base)" 只说明 Conda 的 base 环境被激活，并不代表项目一定使用 Conda。
Conda 和 uv 是两套不同的环境管理工具。
真正判断当前 Python 的方法：

python -c "import sys; print(sys.executable)"

或者：

where.exe python

问题5：第一次检查发现确实用了 Conda Python

当时：

where.exe python

得到：

E:\Software\miniconda3\python.exe
C:\Users\admin\AppData\Local\Microsoft\WindowsApps\python.exe

说明当前终端的 "python" 指向 Conda。
甚至：

uv run python -c "import sys; print(sys.executable)"

也得到：

E:\Software\miniconda3\python.exe

所以当时项目环境没有正确切换到 ".venv"。
后来重新创建了新的 uv 学习项目：

E:\hxy\uvceshi\myproj00

终端出现：

(base) (myproj00) PS E:\hxy\uvceshi\myproj00>

这说明项目环境已经被激活，但最终仍应该用：

python -c "import sys; print(sys.executable)"

确认。

五、几个工具分别负责什么？

PowerShell
→ 执行命令的终端
VS Code
→ 写代码、调试、管理项目
Python
→ 运行 Python 程序
uv
→ 管理 Python 项目、依赖、Python 版本和虚拟环境
.venv
→ 当前项目自己的 Python 虚拟环境
Git
→ 本地代码版本控制
GitHub
→ 远程 Git 仓库 + 多人协作
Conda
→ 另一套 Python 环境/包管理工具

最重要的理解：

«PowerShell、VS Code、uv、".venv"、Conda、Git、GitHub 不是同一种东西，它们负责的是不同层面的工作。»

六、推荐的项目结构

E:\hxy
├── uvceshi
│   └── myproj00
│       ├── .venv
│       ├── .gitignore
│       ├── .python-version
│       ├── pyproject.toml
│       └── main.py
├── FloodAgent
│   ├── .venv
│   ├── pyproject.toml
│   └── ...
└── 其他项目

推荐每个项目拥有自己的 ".venv"，不同项目之间互不干扰。
这样以后学习 uv、LangChain、LangGraph、Agent 开发时，就不容易出现“这个包装到了哪个环境里”的问题。