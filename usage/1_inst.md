# Installation

## Prepare Python
V2Sim is a **Python** program. You can visit `https://www.python.org/download` to get Python. We recommend you to install Python 3.14 with free-threading binaries to enable all the features of V2Sim. For reduced experience, Python 3.9 is the minimum version required.

## Get V2Sim
There two ways to install V2Sim: (1) From PyPI and (2) From source. You can select the way you preferred.

<!-- tabs:start -->
### **From PyPI**
V2Sim has been uploaded to PyPI. You can directly install them by the following command.

```bash
pip install v2sim
```

If you want to use the power distribution network (PDN) simulation, please install `cvxpy` (a convex-optimizer) and `cylp` (a solver, named CBC) in addition. Note the newest version of CBC does not provide a Windows binary.

```bash
python -m pip install cvxpy ecos "cylp<0.94.0"
```

### **From source**
1. **Download code**. You can directly download code by clicking the `download` button on GitHub page, or you can setup `git` and clone the repository by one of the following command. The official tutorial about using `git` is [here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

```bash
git clone -b main --single-branch https://github.com/hesl-seu/v2sim.git
```

2. **Setup necessary packages**. Ensure you have installed `pip` together with Python. Then install dependencies and V2Sim by the following commands:

<!-- tabs:start -->
# **Normal Python**

```bash
cd ./v2sim
python -m ensurepip
pip install -e .
```

If you want to use the power distribution network (PDN) simulation, please install `cvxpy` and `cylp` in addition:

```bash
python -m pip install cvxpy ecos "cylp<0.94.0"
```
# **Free-threading Python**

Firstly, create and activate a `venv` virtual environment.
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

Then, ensure your `pip` is installed, and then install the dependencies.
```bash
python -m ensurepip
pip install -e .
```
<!-- tabs:end -->

<!-- tabs:end -->

## Pre-defined cases
If you have installed from the source, you will find 6 pre-defined cases in the `cases` folder: `sumo_12nodes`, `sumo_37nodes`, and `sumo_Nanjing` for SUMO, and `ux_12nodes`, `ux_37nodes`, and `ux_Nanjing` for UXsim. You can utilize these cases directly, or create a new case from scratch by following sections.

## Run program
V2Sim provides both GUI and command line tools.

To start up GUI, use the following command:
```
v2sim-gui
```
You will see a window like this:

![welcome](../imgs/0.png)

To directly start simulation in the command line:
```
v2sim -d <case folder>
```

> Select a solver compatible with the estimator. DistFlow needs a conic solver such as ECOS; CBC (CyLP) is for suitable linear/mixed-integer models, not a general replacement for DistFlow. Install compatible solvers in the free-threaded environment as well. Check with `python -c "import cvxpy as cp; print(cp.installed_solvers())"`.
