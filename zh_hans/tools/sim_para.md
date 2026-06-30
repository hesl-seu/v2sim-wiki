# 多进程并行模拟工具

`v2sim-para` 是一个用于并行模拟的GUI工具。

![示意图](../imgs/10.png)

点击 `Load...` 添加一个案例。打开案例后，您将看到配置对话框（左侧的那个）。根据样本案例创建一组案例，这些案例在特定参数上有所不同。

`Other params` 是添加的案例共享的命令参数。

`Item` 是变化的参数。该参数必须是整数，范围从 `Start` 到 `End`，步长为给定的 `Step`。注意，`Start` 包含在内，而 `End` 不包含。例如，当 `Start = 5, End = 21, Step = 1` 时，参数将设置为从5到20的每个整数，就像Python的切片 `range(5, 21, 1)` 一样。

`Statistics` 是要记录的数据。它也是所有添加的案例共享的。

添加案例后，您可以点击 `Run!` 按钮开始模拟。进度显示在最后一列。当所有案例完成后，您可以安全关闭窗口。

|术语|缩写|翻译|
|---|---|---|---|
|electric vehicle|EV|电动汽车|
|gasoline vehicle|GV|燃油车|
|EV charging station|EVCS|电动汽车充电站|
|charging station|CS|充电站|
|gas station|GS|加油站|
|fast charging station|FCS|快充站|
|slow charging station|SCS|慢充站|
|state of charging|SoC|荷电状态|