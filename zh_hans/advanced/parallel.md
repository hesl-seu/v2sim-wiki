## 运行分区与并行仿真

本页说明如何使用 V2Sim 的操作工具进行并行案例执行和分区交通仿真。

涵盖三个常见任务：

1.  使用 `v2sim-para` 运行多个案例；
2.  使用 `v2sim-split` 分割 UXsim 和 SUMO 路网；
3.  编辑 SUMO 分区文件，为每个分区选择微观或中观模式。

本页聚焦于用户操作，不详细解释内部仿真机制。

---

## 1. “并行”的两种不同含义

在 V2Sim 中，有两种容易混淆的不同概念。

第一种是**同时运行多个案例**。这正是 `v2sim-para` 的主要用途。它可以并行启动多个独立的 V2Sim 仿真。每个案例拥有自己的输入文件夹、输出文件夹、参数和进度。

第二种是**一个案例内的分区交通仿真**。在此模式下，一个案例的路网被划分为多个分区。交通后端分别处理这些分区。

这两种特性可以独立使用。

例如：

```text
使用 v2sim-para：
    同时运行案例 A、案例 B 和案例 C。

使用 v2sim-split：
    将一个大型路网分割成多个分区。

同时使用两者：
    同时运行多个已经分区的案例。可能导致 CPU 资源超额分配，应谨慎进行性能对照测试。
```

---

## 2. Python 版本要求

只有当 Python 支持并行运行 CPU 密集型线程时，分区 UXsim 仿真才能从真正的并行执行中获益。

推荐环境：

```text
Python 3.14 free-threaded 构建
```

如果使用启用了 GIL 的标准 CPython 构建，UXsim 分区可能退化为单世界执行，或无法带来有意义的加速。

对于 SUMO 分区，这个 Python 要求对加速来说不那么重要。V2Sim 中的 SUMO 分区主要用于模型组织和多尺度仿真，不应期望它能加速仿真。

---

## 3. 使用 v2sim-para 运行多个案例

`v2sim-para` 用于同时运行多个 V2Sim 案例。

当你想要以下场景时，它很有用：

*   一起运行几个案例文件夹；
*   比较不同的参数设置；
*   进行小范围参数扫描；
*   为多次运行更改充电站插槽、仿真时间或交通步长；
*   在一个窗口中监控所有运行的进度。

#### 打开 v2sim-para

你可以通过两种方式之一打开并行运行器。

从命令行：

```bash
v2sim-para
```

或从 V2Sim GUI 欢迎窗口：

```text
打开 V2Sim GUI
    -> 选择 并行/参数仿真工具
```

窗口显示一个表格。每一行代表一个仿真任务。

![alt text](/../imgs/10.png)

典型列包括：

```text
case      案例名称
par       仿真参数
alt       临时参数变更
output    输出文件夹
path      案例文件夹路径
prog      进度
```

#### 在 v2sim-para 中加载案例

添加案例：

```text
点击 Load Case
    -> 选择一个 V2Sim 案例文件夹
```

该案例将被添加到表格中。

你可以重复此步骤加载多个案例。

例如：

```text
case_sumo_01
case_sumo_02
case_ux_01
case_ux_02
```

每个加载的行可以有自己独立的输出文件夹和参数设置。

移除案例：

```text
选中案例行
    -> 点击 Remove Case
```

#### 在 v2sim-para 中编辑仿真参数

加载案例组时，V2Sim 提供额外的参数区域。

这些参数类似于单案例仿真器使用的命令行选项。

常见示例包括：

```text
b            仿真开始时间
e            仿真结束时间
break-at     提前停止仿真
l            交通步长
seed         随机种子
gen-veh      重新生成车辆行程
gen-fcs      重新生成快速充电站
gen-scs      重新生成慢速充电站
no-plg       禁用插件
plot-script  仿真后运行绘图脚本
```

例如，要运行一个为期七天的案例：

```text
e = 604800
break-at = 604800
```

更改随机种子：

```text
seed = 12345
```

更改交通步长：

```text
l = 10
```

这些参数与普通的单案例运行一样传递给相同的仿真后端。

#### 在 v2sim-para 中使用替代命令

`v2sim-para` 还支持称为替代命令的几种临时变更。这些变更在案例加载后应用，不会永久编辑案例文件。

常见的替代命令包括：

```text
start_time
end_time
traffic_step
scs_slots
fcs_slots
gs_slots
```

例如，如果你想测试不同的快速充电站插槽数量，可以选择：

```text
模式项目: fcs_slots
起始值: 5
结束值: 25
步长: 5
```

这将创建几个仿真任务，例如：

```text
fcs_slots = 5
fcs_slots = 10
fcs_slots = 15
fcs_slots = 20
```

每个任务在表格中显示为单独的一行。

这对于简单的参数扫描很有用。

---

#### 运行任务

所有案例加载完毕且参数设置完成后：

```text
点击 Run
```

V2Sim 将为每一行启动一个独立的工作进程。

进度列会显示如下消息：

```text
0.00%
23.50%
86.20%
Done
```

当所有任务完成后，表格将显示完成状态和经过时间。

每个任务将其结果写入自己的输出文件夹。

---

## 4. 使用 v2sim-split 分割路网

`v2sim-split` 用于创建分区案例。

基本命令：

```bash
v2sim-split -i <输入案例文件夹> -o <输出案例文件夹> -p <分区数>
```

例如：

```bash
v2sim-split -i cases/sumo_city -o cases/sumo_city_part4 -p 4
```

这意味着：

```text
输入案例:      cases/sumo_city
输出案例:      cases/sumo_city_part4
分区数:        4
```

输出文件夹必须不存在。如果输出文件夹已存在，请将其删除或选择另一个名称。

#### 分割 UXsim 案例

对于 UXsim 案例，`v2sim-split` 对 V2Sim 路网进行分区，并将分区 ID 写入路网文件。

示例：

```bash
v2sim-split -i cases/ux_city -o cases/ux_city_part4 -p 4
```

分割后，输出案例包含一个路网，其中每条边都有一个 `world_id`。

当 V2Sim 加载分区的 UXsim 路网时，它可以创建多个 UXsim 世界。每个世界处理一个分区。

为了加速，请使用支持真正并行执行的 Python 环境，例如 Python 3.14 free-threaded 构建。

#### 分割 SUMO 案例

对于 SUMO 案例，`v2sim-split` 按边对 SUMO 路网进行分区。

示例：

```bash
v2sim-split -i cases/sumo_city -o cases/sumo_city_part4 -p 4
```

该工具在输出案例中创建一个分区文件夹。在当前实现中，旧文件夹名称通常为：

```text
partitions/
```

在此文件夹内，你可能会看到如下文件：

```text
0.edges.txt
1.edges.txt
2.edges.txt
3.edges.txt

0.net.xml
1.net.xml
2.net.xml
3.net.xml
```

边文本文件列出每条边属于哪个分区。`.net.xml` 文件是为每个分区生成的子路网。

输出案例还包含一个分区元数据文件，通常为：

```text
partitions.json
```

一些较新的构建可能使用：

```text
partition/partition.json
```

V2Sim 接受两种命名风格。

#### SUMO 分区元数据文件

SUMO 分区文件描述哪些边属于哪个分区，以及每个分区使用微观还是中观仿真。

一个简单示例：

```json
{
    "nodes": {
        "0": ["n1", "n2", "n3"],
        "1": ["n4", "n5", "n6"]
    },
    "edges": {
        "0": ["e1", "e2", "e3"],
        "1": ["e4", "e5", "e6"]
    },
    "meso": {
        "0": false,
        "1": true
    }
}
```

最重要的字段是：

```text
edges
    每个分区的边列表。

meso
    每个分区是否使用 SUMO 中观模式。
```

`nodes` 字段可用于参考，但分区主要基于边。

---

## 5. 将 SUMO 分区设置为微观或中观模式

`meso` 字段控制每个 SUMO 分区的交通尺度。

使用：

```json
false
```

进行微观仿真。

使用：

```json
true
```

进行中观仿真。

示例：

```json
"meso": {
    "0": false,
    "1": false,
    "2": true,
    "3": true
}
```

这意味着：

```text
分区 0：微观
分区 1：微观
分区 2：中观
分区 3：中观
```

这创建了一个多尺度的 SUMO 仿真。

#### 将所有 SUMO 分区设置为微观模式

要使所有 SUMO 分区成为微观：

```json
"meso": {
    "0": false,
    "1": false,
    "2": false,
    "3": false
}
```

当到处都需要详细的车辆行为时，这很有用。

---

#### 将所有 SUMO 分区设置为中观模式

要使所有 SUMO 分区成为中观：

```json
"meso": {
    "0": true,
    "1": true,
    "2": true,
    "3": true
}
```

当整个路网可以在更聚合的层面进行仿真时，这很有用。

---

#### 设置 SUMO 多尺度仿真

对于多尺度仿真，将重要区域设置为微观模式，将背景区域设置为中观模式。

示例：

```json
"meso": {
    "0": false,
    "1": true,
    "2": true,
    "3": false
}
```

这意味着：

```text
分区 0：微观
分区 1：中观
分区 2：中观
分区 3：微观
```

一个典型的使用场景是：

```text
市中心区域：      微观
充电枢纽区域：    微观
郊区区域：        中观
高速公路走廊：    中观
```

这样 V2Sim 只在需要的地方使用详细的交通仿真。

---

#### 如何知道哪个分区包含哪些道路

运行 `v2sim-split` 后，检查这些文件：

```text
partitions/0.edges.txt
partitions/1.edges.txt
partitions/2.edges.txt
...
```

每个文件包含该分区中的边 ID。

例如：

```text
partitions/0.edges.txt
```

可能包含：

```text
edge_001
edge_002
edge_003
```

那么分区 `0` 对应于这些边。

要更改该区域的模式，请编辑：

```json
"meso": {
    "0": false
}
```

或：

```json
"meso": {
    "0": true
}
```

---

## 6. 运行分区案例

案例分割完成后，像运行普通 V2Sim 案例一样运行它。

单次运行：

```bash
v2sim -d cases/sumo_city_part4
```

或使用主 GUI 打开案例文件夹并运行。

多次运行：

```bash
v2sim-para
```

然后：

```text
Load Case
    -> 选择分区案例文件夹
    -> 如果需要，设置参数
    -> 点击 Run
```

V2Sim 在加载案例时会自动检测分区元数据文件。

如果案例包含有效的 SUMO 分区文件，则使用 SUMO 分区模式。

如果 UXsim 路网包含分区 ID，则可能根据 Python 运行时和配置使用 UXsim 分区模式。

---

## 7. 常见工作流程

#### SUMO 多尺度案例

典型的 SUMO 多尺度工作流程为：

```text
1. 准备一个普通的 SUMO V2Sim 案例。
2. 运行 v2sim-split 创建一个分区案例。
3. 打开 partitions/*.edges.txt 了解每个分区。
4. 编辑 partitions.json。
5. 将重要分区设置为 "meso": false。
6. 将背景分区设置为 "meso": true。
7. 运行分区案例。
8. 检查输出日志和结果。
```

示例命令：

```bash
v2sim-split -i cases/sumo_city -o cases/sumo_city_multiscale -p 4
```

示例 `meso` 设置：

```json
"meso": {
    "0": false,
    "1": true,
    "2": true,
    "3": false
}
```

#### 常见工作流程：UXsim 并行案例

典型的 UXsim 分区工作流程为：

```text
1. 准备一个普通的 UXsim V2Sim 案例。
2. 运行 v2sim-split 创建一个分区案例。
3. 如果需要加速，使用 Python 3.14 free-threaded 构建。
4. 像普通案例一样运行分区案例。
5. 比较运行时间和结果一致性。
```

示例命令：

```bash
v2sim-split -i cases/ux_city -o cases/ux_city_part4 -p 4
```

然后运行：

```bash
v2sim -d cases/ux_city_part4
```

或使用：

```bash
v2sim-para
```

同时运行多个分区 UXsim 案例。

---

## 8. 关于性能的说明

当环境支持真正并行执行时，UXsim 分区可以加速仿真。

不应期望 SUMO 分区能够加速。它主要用于：

```text
多区域建模
多尺度微观/中观仿真
分离重要区域和背景区域
```

简而言之：

```text
使用 UXsim 分区可以实现可能的加速。
使用 SUMO 分区可以实现灵活的交通模型分辨率。
```

---

## 9. 故障排除

#### 输出文件夹已存在

`v2sim-split` 不会覆盖输出文件夹。

使用新的输出路径，或先删除旧文件夹。

示例：

```bash
rm -r cases/sumo_city_part4
v2sim-split -i cases/sumo_city -o cases/sumo_city_part4 -p 4
```

#### 未检测到 SUMO 分区模式

检查分区元数据文件是否存在。

可接受的形式包括：

```text
partition/partition.json
partitions/partitions.json
partitions.json
```

同时检查分区文件夹是否包含所需的子路网文件：

```text
0.net.xml
1.net.xml
2.net.xml
...
```

#### 分区模式错误

打开分区 JSON 文件并检查 `meso` 字段。

记住：

```text
false = 微观
true  = 中观
```

#### UXsim 分区未加速

检查 Python 构建。

如果启用了 GIL，UXsim 分区可能无法真正并行运行 CPU 密集型交通世界。

使用 free-threaded Python 构建进行加速。

---

## 10. 总结

当你想要同时运行多个案例或多种参数设置时，使用 `v2sim-para`。

当你想要将一个路网分成多个分区时，使用 `v2sim-split`。

对于 SUMO，编辑分区 JSON 文件以决定每个分区使用微观还是中观仿真。

对于 UXsim，当 Python 运行时支持真正并行执行时，分区可以提高速度。

对于 SUMO，分区主要用于多尺度建模，而非加速。

> 3.14 自由线程构建是本文推荐的环境，并非由此推断的硬性最低版本。实际运行需确认 GIL 未启用，且所有依赖支持当前解释器；可用 `python -c "import sys; print(getattr(sys, '_is_gil_enabled', lambda: True)())"` 检查（`False` 表示 GIL 未启用）。
