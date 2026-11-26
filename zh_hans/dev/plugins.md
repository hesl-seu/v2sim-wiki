# 插件与统计

你可以在V2Sim中添加插件和统计！

一个插件可以被不同的案例使用。它可用于自定义V2Sim的行为，或为V2Sim添加新功能。可以使用启动 GUI：点击“工具”菜单，然后选择“插件...”，在弹出的窗口中可以添加或移除插件。

自行操作的方式为：将插件 Python 文件放置在 `~/.v2sim/plugins`。对于 Windows 用户，如果系统安装在 C 盘，`~` 通常等于 `C:\Users\<你的用户名>`。如果你希望随时修改插件，也可以在上述目录中创建一个 `.link` 文件，并在文件中写入实际插件 Python 文件的路径。文件名必须与插件名称相同。例如，如果你的插件名为 `demo`，则文件名必须为 `demo.py`。**请注意，你的插件名称不得与任何已安装的其他包同名，否则将无法正确导入。**

插件必须继承 `v2sim/plugins/base.py` 中定义的 `PluginBase` 类。需实现 `Init`、`Description`、`ElemShouldHave` 以及状态保存和加载接口。执行回调可自行命名，`Work` 只是示例名称。以下是一个插件类的示例：

## 导入必要的包

要构建插件和统计项，请导入以下包：

```py
import xml.etree.ElementTree as ET
from pathlib import Path
from typing import Iterable, Any, Tuple, List, Dict
from feasytools import LangLib # 用于多语言
from v2sim import TrafficInst
from v2sim.plugins import *
from v2sim.stats import *
```

## 创建插件

要创建插件，你必须继承抽象类 `PluginBase`。对类名没有特殊要求。必须提供初始化、描述、配置和状态接口；在 `Init` 中注册需要的回调。我们先展示代码，之后解释每个函数的用法。

```py
class DemoExternalPlugin(PluginBase):
    @property
    def Description(self) -> str:
        return "Counts execution epochs"

    def Init(self, elem: ET.Element, inst: TrafficInst, work_dir: Path,
             res_dir: Path, plg_deps: List[PluginBase]) -> int:
        self.count = 0
        self.SetPostStep(self.Work)
        return 0

    def Work(self, _t: int, /, sta: PluginStatus) -> Tuple[bool, int]:
        if sta == PluginStatus.EXECUTE:
            self.count += 1
        return True, self.count

    def _save_state(self) -> object:
        return self.count

    def _load_state(self, state: object) -> None:
        self.count = int(state)

    @staticmethod
    def ElemShouldHave():
        return ConfigDict()
```

+ `Description` 是一个属性，应返回插件的描述。模拟启动时，该描述会显示在命令提示符中，用于简要介绍插件，因此不应过长。
+ `Init` 是插件的核心方法。注意，你**不应**定义 Python 类的 `__init__`，因为 `PluginBase` 已将其用于其他目的。这里的 `Init` 函数将在适当的时候由 `PluginBase` 的 `__init__` 调用。让我们看看它的函数签名：
    + `elem`：插件描述符的 XML 元素。你可能会在案例中找到一些 `.plg.xml` 文件，它们定义了该案例中使用的插件。
    + `inst`：交通实例。
    + `work_dir`：工作目录。
    + `res_dir`：结果输出目录。
    + `plg_deps`：已实例化的依赖插件列表。
+ 在 `Init` 函数中，你应该设置插件在不同阶段执行的操作：
    + `self.SetPreSimulation(...)`：在模拟开始且所有其他参数加载完成后执行的操作。需要一个 `PINoRet`。
    + `self.SetPreStep(...)`：在每个交通模拟步骤执行之前执行的操作。需要一个 `PIExec`。
    + `self.SetPostStep(...)`：在每个交通模拟步骤执行之后执行的操作。需要一个 `PIExec`。
    + `self.SetPostSimulation(...)`：在模拟结束后执行的操作。需要一个 `PINoRet`。
    + 函数签名 `PIExec`：`def func(time:int, /, status:PluginStatus) -> Tuple[bool, PIResult]`，其中 `bool` 表示该步骤插件是否成功执行，`PIResult` 是返回值类型。
    + 函数签名 `PINoRet`：`def func() -> None`

+ `Work` 函数是一个 `PIExec` 函数，用于执行每个步骤的实际工作。它可以通过在 `Init` 函数中配置，在交通步骤之前或之后执行。

+ `ElemShouldHave` 定义了插件在插件编辑器 GUI 中的外观。它告诉 GUI 应使用哪些控件来编辑属性以及默认值是什么。`EditMode` 可参考 V2Sim 源代码。

> `PluginStatus.EXECUTE` 表示到达执行周期；`HOLD` 表示保持；`OFFLINE` 表示不在线。只在 `EXECUTE` 时更新计数。`_save_state` / `_load_state` 用于状态恢复；无状态插件可分别返回 `None` 和执行空操作。`Init` 返回初始缓存结果。

## 创建统计项

要创建统计项，你必须继承抽象类 `StaBase`。对类名没有特殊要求。必须提供 `__init__(path, tinst, plugins)`、`GetLocalizedName()` 和 `GetData()`；可通过 `GetPluginDependency()` 声明依赖（默认无依赖）。`Description` 不是必需接口。你可以参考我们内部的统计项示例，位于 `v2sim.stats`。

```py
class DemoStatisticItem(StaBase):
    def __init__(self, path: str, tinst: TrafficInst,
                 plugins: Dict[str, PluginBase]):
        super().__init__("demo", path, ["count"], tinst, plugins,
                         compress=False)

    @staticmethod
    def GetLocalizedName() -> str:
        return "Demo counter"

    @staticmethod
    def GetPluginDependency() -> List[str]:
        return ["demo"]

    def GetData(self, inst: TrafficInst,
                plugins: Dict[str, PluginBase]) -> Iterable[Any]:
        return [plugins["demo"].count]
```

## 导出插件和统计项

为了使插件和统计项能够被 V2Sim 识别，你需要设置导出变量：

+ 对于插件，使用 `plugin_exports = (插件名称, 插件类, 插件依赖列表)`，如果没有依赖，则使用空列表。如果不导出插件，请忽略 `plugin_exports`。
+ 对于统计项，使用 `sta_exports = (统计项名称, 统计项类)`。如果不导出统计项，请忽略 `sta_exports`。

以下是一个合法示例：

```py
plugin_exports = ("demo", DemoExternalPlugin, [])
sta_exports = ("demo", DemoStatisticItem)
```

如果你正在开发一个基于 V2Sim 的包，还有另一种导出插件和统计项的方法：为你的插件和统计项使用装饰器。（版本要求：>=1.3.2）

```py
from v2sim import RegPlugin, RegStaItem

@RegPlugin(name="demo", dependencies=[])
class DemoPlugin(PluginBase):
    ...

@RegStaItem(name="demo")
class DemoStatisticItem(StaBase):
    ...
```

然后，当你的包被加载时，插件和统计项将自动在**内部**注册。

## 启用与检查

将示例代码及两个导出变量放入 `demo.py`，安装后使用 `v2sim --ls-com` 检查是否注册。在案例的 `.plg.xml` 中配置：

```xml
<root>
    <demo interval="60" />
</root>
```

运行 `v2sim -d <case> --log fcs,scs,demo`。`demo.csv` 应记录计数。`GetData()` 返回值顺序和数量必须与传给 `StaBase` 的 `items` 一致。PDN/V2G 自 1.6 起是内置核心，不要将 `pdn` 或 `v2g` 声明为旧插件依赖。使用装饰器时应在创建插件池前导入包，不要对同一名称同时使用两种注册机制。

## 国际化（i18n）

V2Sim 支持简单的国际化，由 `feasytools` 提供支持。你可以为不同语言定义描述。实现国际化有两种方式：**单文件**和**多文件**。

<!-- tabs:start --->
# **单文件**

假设文件名为 `demo.py`，则必须创建一个名为 `demo.langs` 的语言文件，其内容如下：

```
[en_US]
DESCRIPTION=Plugin description
STA_NAME=Demo

[zh_CN]
DESCRIPTION=插件描述
STA_NAME=示例统计项
```

要加载语言文件，请使用以下 Python 代码：

```py
# 加载语言
from feasytools import LangLib
_L = LangLib.LoadFor(__file__)

# 访问项
print(_L["DESCRIPTION"])
print(_L["STA_NAME"])
```
# **多文件**

应在文件同级目录下创建一个名为 `_lang` 的文件夹。在该文件夹中，存储语言文件。文件命名应为 `<区域名称>.lang`，例如 `en_US.lang` 和 `zh_CN.lang`。

#### 文件内容

+ `en_US.lang`
```
DESCRIPTION=Plugin description
STA_NAME=Demo
```

+ `zh_CN.lang`
```
DESCRIPTION=插件描述
STA_NAME=示例统计项
```

要加载语言文件，请使用以下 Python 代码：

```py
# 加载语言
from feasytools import LangLib
_L = LangLib.Load(__file__)

# 访问项
print(_L["DESCRIPTION"])
print(_L["STA_NAME"])
```
<!-- tabs:end -->

## 内置过流保护插件

`ocur` 是辅助插件，需要内置 PDN、DistFlow 估计器，且不能启用 `smartcharge`。示例：

```xml
<root>
    <ocur interval="60" />
</root>
```

插件在 PDN 求解后按其在线时间及执行周期检查越限集合；一次动作会切除集合内所有线路，随后重新求解，并关闭失电孤岛的充电站。通过 `current_protect.log` 核对实际跳闸时间。保护周期不是 PDN 潮流更新周期，也不等于实际继电保护动作延时。若两条线路同批切除，不能仅凭负荷下降认定为车辆转移引发的级联故障。
