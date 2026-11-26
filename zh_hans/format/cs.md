# 站点格式
站点描述文件是一个XML文件，以名为`root`的根元素开始。在根元素中，每个元素命名为`fcs`（快充站）、`scs`（慢充站）或`gs`（加油站），其属性如下：

+ `name`: 站点名称
+ `bind`: 站点所在的边或节点
+ `slots`: 站点内充电枪/加油枪的数量
+ `bus`: 站点所连接的母线（仅限充电站）
+ `x`、`y`: 站点的位置坐标
+ `max_pc`: 单桩最大充电功率，单位 kW（仅限充电站）
+ `max_pd`: 单桩最大放电功率（V2G），单位 kW（仅限充电站）
+ `pc_alloc`: 将充电负荷削减分配给每辆电动汽车的方法（仅限充电站）
+ `pd_alloc`: 将放电负荷分配给每辆电动汽车的方法（仅限充电站）

站点元素还可能包含两个用于定价的子元素：
+ pbuy: 充电/加油价格，所有站点必选。
+ psell: 放电价格，充电站可选。非空售电价格使读取器创建双向充电站（`BiCS`）；加油站不支持 V2G。实际放电还取决于项目充电模式及车辆资格。

合法的示例如下：

```xml
<root>
  <scs name="edge10_1" bind="edge10_1" slots="10" bus="B17" x="inf" y="inf" max_pc="200.00" max_pd="1000.00" pc_alloc="Average" pd_alloc="Average">
  <!--max_pc and max_pd are in kW.-->
    <pbuy>
      <item btime="0" price="1.5"/>
      <item btime="3600" price="1.4"/>
    </pbuy>
    <psell>
      <item btime="0" price="1.0"/>
      <item btime="3600" price="2.0"/>
    </psell>
  </scs>
  <!-- Use fcs for a fast charging station. -->
</root>
```