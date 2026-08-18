# V2Sim

> 当前文档版本：对应 V2Sim 1.6.0。1.6.0 版本更新了仿真机制，行为与旧版本有显著差异。
> 现在配电网仿真已经不再是插件，而是集成在主仿真之中。
> 请注意所有中文文档均由机器翻译产生。可能包括人工修改。

V2Sim 是一个面向城市电力与交通耦合网络的开源 V2G 仿真平台，具有以下特性：

1. 通过外部包 FPowerKit 实现配电网仿真。
2. 基于 SUMO（微观仿真，精确）和 UXsim（中观仿真，快速）的交通仿真。
3. 电动汽车充电与 V2G 放电仿真。
4. 通过将路网划分为区域实现并行仿真。

请按左侧边栏所示的顺序阅读，以便快速上手。**由于 V2Sim 是一个大型项目，首次启动时，主窗口可能需要数分钟才能弹出。**

代码仓库：https://github.com/hesl-seu/v2sim

## 引用 V2Sim

如果您在使用 V2Sim 或 V2Sim-UX，请引用我们的文章：V2Sim: An Open-Source Microscopic V2G Simulation Platform in Urban Power and Transportation Network。论文链接：https://ieeexplore.ieee.org/document/10970754

BIB 格式：
```
@ARTICLE{10970754,
  author={Qian, Tao and Fang, Mingyu and Hu, Qinran and Shao, Chengcheng and Zheng, Junyi},
  journal={IEEE Transactions on Smart Grid}, 
  title={V2Sim: An Open-Source Microscopic V2G Simulation Platform in Urban Power and Transportation Network}, 
  year={2025},
  volume={16},
  number={4},
  pages={3167-3178},
  keywords={Vehicle-to-grid;Partial discharges;Microscopy;Batteries;Planning;Discharges (electric);Optimization;Vehicle dynamics;Transportation;Roads;EV charging load simulation;microscopic EV behavior;vehicle-to-grid;charging station fault sensing},
  doi={10.1109/TSG.2025.3560976}}
```

## 术语表

|术语|缩写|解释|
|---|---|---|
|electric vehicle|EV|电动汽车（带有电池的车辆）|
|gasoline vehicle|GV|燃油车（使用汽油的车辆）|
|EV charging station|EVCS|电动汽车充电站（为电动汽车电池补充电能的场所）|
|fast charging station|FCS|快充站（提供较高充电功率并支持排队功能的充电站）|
|slow charging station|SCS|慢充站（提供较低充电功率且不支持排队功能的充电站）|
|gas station|GS|加油站（为燃油车提供汽油的场所）|
|state of charge|SoC|荷电状态（电动汽车电池剩余电量的百分比）|
|online|-|在线（EVCS的一种状态，表示该充电站正为电动汽车提供服务）|
|reachable|-|可达（指某地点与电动汽车当前所在位置的最短路径距离不超过该车当前SoC所能行驶的里程）|