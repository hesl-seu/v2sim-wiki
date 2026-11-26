# 安装

## 准备 Python
V2Sim 是一个 **Python** 程序。你可以访问 `https://www.python.org/download` 获取 Python。我们建议你安装带有自由线程（free-threading）二进制文件的 Python 3.14，以启用 V2Sim 的全部功能。若对体验要求较低，Python 3.9 是所需的最低版本。

## 获取 V2Sim
安装 V2Sim 有两种方式：(1) 从 PyPI 安装，(2) 从源码安装。你可以选择自己偏好的方式。

<!-- tabs:start -->
### **方式一：从 PyPI 安装**
V2Sim 已上传至 PyPI。你可以通过以下命令直接安装。

```bash
pip install v2sim
```

如果你想使用配电网（PDN）仿真，请额外安装 `cvxpy`（凸优化器）和 `cylp`（名为 CBC 的求解器）。注意，最新版本的 CBC 未提供 Windows 二进制文件。

```bash
python -m pip install cvxpy ecos "cylp<0.94.0"
```

### **方式二：从源码安装**
1. **下载代码**。你可以直接点击 GitHub 页面上的 `下载` 按钮下载代码，也可以设置 `git`，然后通过以下任一命令克隆仓库。关于使用 `git` 的官方教程在[这里](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)。

```bash
git clone -b main --single-branch https://github.com/hesl-seu/v2sim.git
```

2. **配置必要的包**。确保你已经随 Python 安装了 `pip`。然后通过以下命令安装依赖以及 V2Sim：

<!-- tabs:start -->
# **常规 Python**

```bash
cd ./v2sim
python -m ensurepip
pip install -e .
```

如果你想使用配电网（PDN）仿真，请额外安装 `cvxpy` 和 `cylp`：

```bash
python -m pip install cvxpy ecos "cylp<0.94.0"
```
# **自由线程 Python**

首先，创建并激活一个 `venv` 虚拟环境：
```bash
cd ./v2sim
python3.14t -m venv ./.venv

# Windows CMD
./.venv/Scripts/activate.bat
# Windows Powershell
./.venv/Scripts/activate.ps1
# Linux/MacOS
source ./.venv/bin/activate
```

然后，确保你的 `pip` 已安装，接着安装依赖：
```bash
python -m ensurepip
pip install -e .
```
<!-- tabs:end -->

<!-- tabs:end -->

## 预定义案例
如果你从源码安装，你会在 `cases` 文件夹中找到 6 个预定义案例：用于 SUMO 的 `sumo_12nodes`、`sumo_37nodes` 和 `sumo_Nanjing`，以及用于 UXsim 的 `ux_12nodes`、`ux_37nodes` 和 `ux_Nanjing`。你可以直接使用这些案例，也可以按照后续章节从头创建新案例。

## 运行程序
V2Sim 提供了图形界面（GUI）和命令行工具。

要启动图形界面，请使用以下命令：
```
v2sim-gui
```
你会看到类似下面的窗口：

![欢迎界面](../imgs/0.png)

要在命令行中直接启动仿真：
```
v2sim -d <案例文件夹>
```

> 求解器须与所选估计器兼容。DistFlow 使用锥规划求解器（如 ECOS）；CBC（CyLP）用于适合的线性/混合整数模型，不是 DistFlow 的通用替代。自由线程环境也需安装兼容的求解器。可用 `python -c "import cvxpy as cp; print(cp.installed_solvers())"` 检查。
