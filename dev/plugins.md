# Plugins and Statistics
You can add plugins and statistics to V2Sim!

A plugin can be used by different cases. It can be used to customize the behavior of V2Sim, or to add new features to V2Sim. You can use the start-up GUI: Click the "Tool" menu and select "Plugins...", then you can add or remove plugins in the pop up window.

You can also add plugins manually. Place the plugin Python file in `~/.v2sim/plugins`. For Windows users, `~` usually equals to `C:\Users\<your user name>` if your system is installed on Disk C. If you wish to modify the plugin at any time, you can also create a `.link` file in the above directory and write the actual plugin Python file path in the file. The file name must be same as the plugin name. For example, if your plugin is called `demo`, then the file name must be `demo.py`. **Please note that your plugin must not share the same name as any other package installed; otherwise it could not be imported correctly.**

A plugin must inherit the class `PluginBase` defined in `v2sim/plugins/base.py`. Implement `Init`, `Description`, `ElemShouldHave`, and state save/load methods. Execution callbacks can have any name; `Work` is only an example. The following is an example of a plugin class:

## Import necessary packages
To construct plugins and statistics, please import the following packages:
```py
import xml.etree.ElementTree as ET
from pathlib import Path
from typing import Iterable, Any, Tuple, List, Dict
from feasytools import LangLib # for multi-languages
from v2sim import TrafficInst
from v2sim.plugins import *
from v2sim.stats import *
```

## Create a Plugin
To create a plugin, you have to inherit from the abstract class `PluginBase`. There is no special demand for the class name. Implement initialization, description, configuration, and state interfaces, and register the desired callbacks in `Init`. We will present you the code first, and later explain the usage of each function.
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

+ `Description` is a property, which should return the description of the plugin. The description will be displayed in the command prompt when simulation starts to briefly introduce the plugin, so it should not be too long.
+ `Init` is a core method of a plugin. Note that you should not define `__init__` of Python class because `PluginBase` has occupied it for other purposes. `Init` function here will be called at proper opportune by `PluginBase`'s `__init__`. Let's take a look at its function signature:
    + `elem`: XML element of the plugin descriptor. You may find some `.plg.xml` file in your case, which defines the plugin to be used in that case.
    + `inst`: The traffic instance.
    + `work_dir`: Working directory.
    + `res_dir`: Result output directory.
    + `plg_deps`: List of instantiated dependency plugins.
+ In the `Init` function, you should set what the plugin does at different stages:
    + `self.SetPreSimulation(...)`: Things done before the simulation starts and after all other parameters are loaded. Require a `PINoRet`.
    + `self.SetPreStep(...)`: Things done before each traffic simulation step is performed. Require a `PIExec`.
    + `self.SetPostStep(...)`: Things done after each traffic simulation step is performed. Require a `PIExec`.
    + `self.SetPostSimulation(...)`: Things done after the simulation ended. Require a `PINoRet`.
    + Function signature `PIExec`: `def func(time:int, /, status:PluginStatus) -> Tuple[bool, PIResult]`, where the `bool` indicates whether the plugin is executed successfully at this step, and `PIResult` is the type of return value.
    + Function signature `PINoRet`: `def func() -> None`

+ `Work` function is a `PIExec` function to conduct the actual work of each step. It can be executed either before or after a traffic step, by configuring the `Init` function.

+ `ElemShouldHave` defines how the plugins look like in the plugin editor GUI. It tells the GUI which controls should be used to edit the properties and what is the default values. `EditMode` can be referred to V2Sim source code.

> Update state only on `PluginStatus.EXECUTE`; `HOLD` and `OFFLINE` calls need not execute the workload. `_save_state` / `_load_state` support resuming; stateless plugins may return `None` and do nothing respectively. `Init` returns the initial cached result.

## Create a Statistic Item
To create a statistic item, you have to inherit from the abstract class `StaBase`. There is no special demand for the class name. Implement `__init__(path, tinst, plugins)`, `GetLocalizedName()` and `GetData()`. Override `GetPluginDependency()` when needed (default: no dependencies). `Description` is not required. You can take a look at our internal statistic items as examples, at `v2sim.stats`.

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

## Export plugins and statistics
To make the plugins and statistics can be recognized by V2Sim, you need to set export variables:
+ For plugins, use `plugin_exports = (Plugin name, Plugin class, Plugin dependency list)`, if there is no dependency, use an empty list. If you don't export a plugin, please ignore `plugin_exports`.
+ For statistics, use `sta_exports = (Statistic item name, Statistic item class)`. If you don't export a statistic item, please ignore `sta_exports`.

Here is a legal example:
```py
plugin_exports = ("demo", DemoExternalPlugin, [])
sta_exports = ("demo", DemoStatisticItem)
```

There is another way to export plugins and statistics if you are developing a package based on V2Sim. Use a decorator for your plugins and statistical items.  (Version required: >=1.3.2)

```py
from v2sim import RegPlugin, RegStaItem

@RegPlugin(name="demo", dependencies=[])
class DemoPlugin(PluginBase):
    ...

@RegStaItem(name="demo")
class DemoStatisticItem(StaBase):
    ...
```
Then, when your package is loaded, the plugins and statistical items are automatically registered **internally**.

## Enable and check

Put the example classes and both export tuples into `demo.py`. After installation, check registration with `v2sim --ls-com`. Configure the case `.plg.xml`:

```xml
<root>
    <demo interval="60" />
</root>
```

Run `v2sim -d <case> --log fcs,scs,demo`. `demo.csv` should record the count. `GetData()` must return values in the order and number of `items` passed to `StaBase`. PDN/V2G are integrated core features since 1.6; do not declare legacy `pdn` or `v2g` plugin dependencies. When using decorators, import the package before creating the pools and do not register the same name through both mechanisms.

## Internationalization (i18n)
V2Sim supports simple i18n, which is powered by `feasytools`. You may define the description for different languages. There are two ways to realize i18n: `Single File` and `Multiple File`.

<!-- tabs:start --->
# **Single File**
Assuming that the file is named `demo.py`, a language file named `demo.langs` must be created, whose content is shown below:
```
[en_US]
DESCRIPTION=Plugin description
STA_NAME=Demo

[zh_CN]
DESCRIPTION=插件描述
STA_NAME=示例统计项
```

In order to load the language file, use the following Python code:

```py
# Load languages
from feasytools import LangLib
_L = LangLib.LoadFor(__file__)

# Access the items
print(_L["DESCRIPTION"])
print(_L["STA_NAME"])
```
# **Multiple File**
A folder named `_lang` should be created at the same level of your file. In the folder, files of languages are stored. The name of the files should be `<Locale name>.lang`, such as `en_US.lang` and `zh_CN.lang`.

#### File contents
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

In order to load the language file, use the following Python code:

```py
# Load languages
from feasytools import LangLib
_L = LangLib.Load(__file__)

# Access the items
print(_L["DESCRIPTION"])
print(_L["STA_NAME"])
```
<!-- tabs:end -->

## Built-in overcurrent protection

`ocur` is an auxiliary plugin. It requires the integrated PDN and DistFlow estimator, and is incompatible with `smartcharge`. Example:

```xml
<root>
    <ocur interval="60" />
</root>
```

After a PDN solve, the plugin checks the overflow set subject to its online window and execution interval. One action may cut all lines in the set, then re-solve and shut down charging stations in failed islands. Inspect `current_protect.log` for trip times. The plugin interval is neither the PDN update cadence nor a physical relay delay. A simultaneous trip is not by itself evidence of vehicle-induced cascading failure.
