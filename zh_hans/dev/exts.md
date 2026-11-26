# 扩展

在论文中，我们提到许多部分可以通过添加扩展进行自定义。现在，我们将向您展示如何将您自己的扩展添加到V2Sim中。

案例目录可放置一个 Python 扩展文件（建议命名 `ext.py`）。`DetectFiles()` 检测 `.py` 文件；`V2SimInstance.from_project()` 在创建仿真实例前读取并通过 `exec()` 执行该文件。不要在案例目录同时放置多个 Python 文件。扩展注册池是进程级对象；同一进程顺序运行不同案例时，不应假定注册会自动撤销。只运行可信扩展。

## AllocEnv

大多数扩展函数都涉及一个数据类 `AllocEnv`，其定义如下：
```py
@dataclass
class AllocEnv:
    cs: CS            # 相关的充电站，可以是 FCS 或 SCS
    EVs: Iterable[EV]   # 相关的电动汽车
    CTime: int          # 当前时间
```

## 自定义 V2G 策略 (V2GAlloc/PdAlloc)

如果您希望将某充电站的 V2G 分配方案设置为以下函数，请在 `*.scs.xml` 文件中将该充电站的 `pd_alloc` 属性设置为 "MyAverage"。

V2G 分配函数的输入如函数签名所示。站点模型调用此回调时，应设置车辆电池侧临时放电功率。

示例：

```py
import v2sim
from v2sim import EV, AllocEnv

def MyAverageAllocFunc(env:AllocEnv, veh_cnt: int, v2g_demand: float, v2g_cap: float):
    """
    自定义 V2G 策略
        env: 环境，包含 SCS、电动汽车和当前时间
        veh_cnt: 涉及的电动汽车数量
        v2g_demand: 电网调度器要求的 V2G 功率
        v2g_cap: SCS 的最大 V2G 功率输出
    无返回值
    """
    if veh_cnt == 0: return
    pd = min(max(v2g_demand, 0.0), max(v2g_cap, 0.0)) / veh_cnt

    # 重要：必须通过 set_temp_pd(...) 设置每辆涉及电动汽车的实际 V2G 功率
    for ev in env.EVs:
        ev.set_temp_pd(pd / ev._ed if ev._ed > 1e-12 else 0.0)

v2sim.V2GAllocPool.add("MyAverage", MyAverageAllocFunc)
```

## 自定义充电功率分配策略 (PcAlloc)

有时电网提供的充电功率无法满足充电电动汽车的需求。这时，我们需要设计一种策略来分配充电功率。以下函数是一个示例。要使用它，请在 `*.fcs.xml` 和 `*.scs.xml` 文件中将充电站的 `pc_alloc` 属性设置为 "MyAverage"。

充电功率分配函数的输入如函数签名所示。必须在函数中设置每辆电动汽车的实际充电功率。

```py
import v2sim
from v2sim import AllocEnv

def MyAverageMaxPcAllocator(env: AllocEnv, vcnt:int, max_pc0: float, max_pc_tot: float):
    """
    平均最大充电功率分配器
        env: 分配环境
        vcnt: 正在充电的车辆数量
        max_pc0: 单桩最大充电功率，kWh/s
        max_pc_tot: PDN 给出的整个 CS 的最大充电功率，kWh/s
    无返回值
    """
    if vcnt == 0: return
    pc0 = min(max_pc_tot / vcnt, max_pc0)

    # 重要：必须通过 set_temp_max_pc(...) 设置每辆涉及电动汽车的实际充电功率
    for ev in env.EVs:
        ev.set_temp_max_pc(pc0)

v2sim.MaxPCAllocPool.add("MyAverage", MyAverageMaxPcAllocator)
```

## 自定义电动汽车电池修正函数 (BCF)

电池修正函数 (BCF) 描述了电动汽车在特定情况下的实际充电功率 (Pc)。例如，电动汽车在不同 SOC 水平下的实际充电功率可能不同，而标称充电功率是固定值。在这种情况下，就需要用到 BCF。

如果您希望将某辆电动汽车的 BCF 设置为名为 "MyEqualChargeRate" 的函数，请在 `*.veh.xml` 文件中将该电动汽车的 `rmod` 属性设置为 "MyEqual"。

BCF 的输入如函数签名所示，其输出为实际充电功率。

一个 BCF 示例如下：

```py
import v2sim
from v2sim import EV

def MyEqualChargeRate(rate: float, ev: EV) -> float:
    """
    充电功率修饰器
        rate: 标称充电功率
        ev: 电动汽车对象
    返回实际充电功率
    """
    return rate

v2sim.ChargeRatePool.add("MyEqual", MyEqualChargeRate)
```

> **单位和适用范围**：分配回调内部功率单位为 kWh/s（乘以 3600 转为 kW）。`v2g_demand` 是电网侧功率，`set_temp_pd` 接受电池侧功率，示例按放电效率 `_ed` 折算；实际出力还受单车功率及电量限制。该平均分配示例不保证在车辆能力不均匀时精确跟踪调度指令。内置市场 V2G 按报价段分配，不能假定所有 V2G 路径都会调用该策略。
