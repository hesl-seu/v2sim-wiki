# 插件与统计

你可以在V2Sim中添加插件和统计！

一个插件可以被不同的案例使用。它可用于自定义V2Sim的行为，或为V2Sim添加新功能。

将插件 Python 文件放置在 `~/.v2sim/plugins`（适用于 V2Sim）或 `~/.v2simux/plugins`（适用于 V2Sim-UX）。对于 Windows 用户，如果系统安装在 C 盘，`~` 通常等于 `C:\Users\<你的用户名>`。如果你希望随时修改插件，也可以在上述目录中创建一个 `.link` 文件，并在文件中写入实际插件 Python 文件的路径。文件名必须与插件名称相同。例如，如果你的插件名为 `demo`，则文件名必须为 `demo.py`。**请注意，你的插件名称不得与任何已安装的其他包同名，否则将无法正确导入。**

插件必须继承 `v2sim/plugins/base.py` 中定义的 `PluginBase` 类。方法 `Init` 和 `Work` 是必需的。前者用于初始化插件，后者用于运行插件。还必须包含属性 `Description`。以下是一个插件类的示例：

## 导入必要的包

要构建插件和统计项，请导入以下包：

```py
import xml.etree.ElementTree as ET
from pathlib import Path
from typing import Iterable, Any, Tuple, List, Dict
from feasytools import LangLib # 用于多语言
from v2sim import TrafficInst
from v2sim.plugins import *
from v2sim.statistics import *
# 如果你使用 V2Sim-UX，请将 v2sim 替换为 v2simux
```

## 创建插件

要创建插件，你必须继承抽象类 `PluginBase`。对类名没有特殊要求。必须包含三个基本组件：属性 `Description`、方法 `Init` 和方法 `Work`。我们先展示代码，之后解释每个函数的用法。

```py
class DemoExternalPlugin(PluginBase):
    @property
    def Description(self) -> str:
        return "该插件的描述"
    
    def Init(self, elem:ET.Element, inst:TrafficInst, work_dir:Path, res_dir:Path, plg_deps:'List[PluginBase]') -> object:
        self.SetPreStep(self.Work)
        return None

    def Work(self, _t:int, /, sta:PluginStatus) -> Tuple[bool, None]:
        '''插件在时间 _t 的执行函数'''
        raise NotImplementedError
    
    @staticmethod
    def ElemShouldHave():
        return ConfigDict([
            ConfigItem("demoitem", EditMode.ENTRY, "这是一个可编辑的演示项。", "默认值"),
        ])
```

+ `Description` 是一个属性，应返回插件的描述。模拟启动时，该描述会显示在命令提示符中，用于简要介绍插件，因此不应过长。
+ `Init` 是插件的核心方法。注意，你**不应**定义 Python 类的 `__init__`，因为 `PluginBase` 已将其用于其他目的。这里的 `Init` 函数将在适当的时候由 `PluginBase` 的 `__init__` 调用。让我们看看它的函数签名：
    + `elem`：插件描述符的 XML 元素。你可能会在案例中找到一些 `.plg.xml` 文件，它们定义了该案例中使用的插件。
    + `inst`：交通实例。
    + `work_dir`：工作目录。
    + `plg_deps`：该插件的依赖项。
+ 在 `Init` 函数中，你应该设置插件在不同阶段执行的操作：
    + `self.SetPreSimulation(...)`：在模拟开始且所有其他参数加载完成后执行的操作。需要一个 `PINoRet`。
    + `self.SetPreStep(...)`：在每个交通模拟步骤执行之前执行的操作。需要一个 `PIExec`。
    + `self.SetPreStep(...)`：在每个交通模拟步骤执行之后执行的操作。需要一个 `PIExec`。
    + `self.SetPostSimulation(...)`：在模拟结束后执行的操作。需要一个 `PINoRet`。
    + 函数签名 `PIExec`：`def func(time:int, /, status:PluginStatus) -> Tuple[bool, PIResult]`，其中 `bool` 表示该步骤插件是否成功执行，`PIResult` 是返回值类型。
    + 函数签名 `PINoRet`：`def func() -> None`

+ `Work` 函数是一个 `PIExec` 函数，用于执行每个步骤的实际工作。它可以通过在 `Init` 函数中配置，在交通步骤之前或之后执行。

+ `ElemShouldHave` 定义了插件在插件编辑器 GUI 中的外观。它告诉 GUI 应使用哪些控件来编辑属性以及默认值是什么。`EditMode` 可参考 V2Sim 源代码。

## 创建统计项

要创建统计项，你必须继承抽象类 `StaBase`。对类名没有特殊要求。必须包含三个基本组件：属性 `Description`、方法 `__init__`、方法 `GetLocalizedName`、方法 `GetPluginDependency` 和方法 `GetData`。你可以参考我们内部的统计项示例，位于 `v2sim.statistics`。

```py
class DemoStatisticItem(StaBase):
    @property
    def Description(self)->str:
        return _L["DESCRIPTION"]
    
    def __init__(self, name:str, path:str, items:List[str], tinst:TrafficInst, 
            plugins:Dict[str,PluginBase], precision:Dict[str, int]={}, compress:bool=True):
        super().__init__(name, path, items, tinst, plugins, precision, compress)
        raise NotImplementedError

    @staticmethod
    def GetLocalizedName() -> str:
        '''获取本地化名称'''
        return _L["STA_NAME"]
    
    @staticmethod
    def GetPluginDependency() -> List[str]:
        '''获取插件依赖'''
        return ["demo"] # 示例：该统计项依赖于 "demo" 插件
    
    def GetData(self, inst:TrafficInst, plugins:Dict[str,PluginBase]) -> Iterable[Any]: 
        '''获取数据'''
        raise NotImplementedError
```

## 导出插件和统计项

为了使插件和统计项能够被 V2Sim/V2Sim-UX 识别，你需要设置导出变量：

+ 对于插件，使用 `plugin_exports = (插件名称, 插件类, 插件依赖列表)`，如果没有依赖，则使用空列表。如果不导出插件，请忽略 `plugin_exports`。
+ 对于统计项，使用 `sta_exports = (统计项名称, 统计项类)`。如果不导出统计项，请忽略 `sta_exports`。

以下是一个合法示例：

```py
plugin_exports = ("demo", DemoExternalPlugin, ["pdn"])
sta_exports = ("demo", DemoStatisticItem)
```

如果你正在开发一个基于 V2Sim 的包，还有另一种导出插件和统计项的方法：为你的插件和统计项使用装饰器。（版本要求：>=1.3.2）

```py
from v2sim import RegPlugin, RegStaItem

@RegPlugin(name="demo", dependencies=["pdn"])
class DemoPlugin(PluginBase):
    ...

@RegStaItem(name="demo")
class DemoStatisticItem(StaBase):
    ...
```

然后，当你的包被加载时，插件和统计项将自动在**内部**注册。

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
print(_L("DESCRIPTION"))
print(_L("STA_DEMO"))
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
print(_L("DESCRIPTION"))
print(_L("STA_DEMO"))
```
<!-- tabs:end -->

## 导入和移除插件

将你的 Python 文件和语言文件复制到 `~/.v2sim/plugins/`（适用于 V2Sim）或 `~/.v2simux/plugins/`（适用于 V2Sim-UX）。或者，你也可以使用启动 GUI：点击“工具”菜单，然后选择“插件...”，在弹出的窗口中可以添加或移除插件。

注意：在 Windows 中，`~` 通常是 `C:\Users\<用户名>`。