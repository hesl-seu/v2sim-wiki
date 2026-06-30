# 车辆与行程格式

车辆描述文件是一个以名为`root`的根元素开头的XML文件。在根元素中，每个元素均命名为`vehicle`，其属性如下：

+ `id`：车辆名称
+ `soc`：荷电状态，即电池电量百分比
+ `c`：每米消耗的能量，单位：Wh/m
+ `rf`：额定快充功率，单位：kWh（仿真时会通过`rmod`修正得到实际充电功率）
+ `rs`：额定慢充功率，单位：kWh（仿真时会通过`rmod`修正得到实际充电功率）
+ `omega`：描述电动汽车用户单位时间价值的系数
+ `kr`：表示电动汽车用户对路线长度估算的偏移量。*用户估算长度*等于`kr` × *实际行驶距离*。
+ `ks`：慢充的荷电状态阈值
+ `kf`：快充的荷电状态阈值
+ `kv`：V2G放电的荷电状态阈值
+ `eta_c`：充电效率
+ `eta_d`：放电效率
+ `rmod`：充电功率的修正方法
+ （仅SUMO）`cache_route`：仿真期间是否缓存路线

每个`vehicle`元素中包含多个`trip`子元素，其属性如下：


<!-- tabs:start --->

# **SUMO**
+ `id`：行程名称
+ `depart`：出发时间，单位：秒
+ `fromTaz`：出发TAZ
+ `toTaz`：目的TAZ
+ `route_edges`：路线中所有边，按照从起点边到终点边的头尾连接顺序排列。如果只包含两条边，则视为起点边和终点边，仿真时自动寻找路线。
+ `fixed_route`：当`route_edges`中仅包含两条边时，是否固定路线。由于交通网络是动态的，最优路线可能随时间变化。如果`fixed_route`为真，则固定为这对边首次找到的路线。（**注意**：`fixed_route`存在缺陷，可能无法按预期工作！）

# **UXsim**
+ `id`：行程名称
+ `depart`：出发时间，单位：秒
+ `fromNode`：出发节点
+ `toNode`：目的节点

允许添加额外属性以满足自定义需求，但V2Sim-UX不会使用这些属性。

<!-- tabs:end -->

合法示例如下：


<!-- tabs:start -->

# **SUMO**
```xml
<root>
<vehicle id="v0" soc="0.8000" bcap="76.8000" c="0.17066668" rf="100.0000" rs="7.0000" rv="20.0000" omega="7.102858"
  kf="0.2202" ks="0.5023" kv="0.6803" kr="1.0518" eta_c="0.9" eta_d="0.9" rmod="Linear" cache_route="False">
<trip id="trip0_1" depart="35640" fromTaz="TAZ4" toTaz="TAZ10" route_edges="gneE35 gneE26" fixed_route="None" />
<trip id="trip0_2" depart="779340" fromTaz="TAZ10" toTaz="TAZ8" route_edges="gneE26 gneE42" fixed_route="None" />
<trip id="trip0_3" depart="866040" fromTaz="TAZ8" toTaz="TAZ4" route_edges="gneE42 gneE35" fixed_route="None" />
<trip id="trip1_1" depart="120420" fromTaz="TAZ4" toTaz="TAZ3" route_edges="gneE35 gneE23" fixed_route="None" />
<trip id="trip1_2" depart="162120" fromTaz="TAZ3" toTaz="TAZ8" route_edges="gneE23 gneE42" fixed_route="None" />
<trip id="trip1_3" depart="175920" fromTaz="TAZ8" toTaz="TAZ4" route_edges="gneE42 gneE35" fixed_route="None" />
<!--更多行程-->
</vehicle>
<!--更多车辆-->
</root>
```

# **UXsim**
```xml
<root>
<vehicle id="v0" soc="0.8000" bcap="76.8000" c="0.17066667" rf="100.0000" rs="7.0000" rv="20.0000" omega="7.102858"
  kf="0.2202" ks="0.5023" kv="0.7284" kr="1.0518" eta_c="0.9" eta_d="0.9" rmod="Linear">
<trip id="trip0_1" depart="22380" fromType="Home" toType="Work" fromNode="T4" toNode="T6" />
<trip id="trip0_2" depart="70380" fromType="Work" toType="Relax" fromNode="T6" toNode="T12" />
<trip id="trip0_3" depart="77880" fromType="Relax" toType="Home" fromNode="T12" toNode="T4" />
<trip id="trip1_1" depart="127980" fromType="Home" toType="Relax" fromNode="T4" toNode="T8" />
<trip id="trip1_2" depart="131880" fromType="Relax" toType="Home" fromNode="T8" toNode="T1" />
<trip id="trip1_3" depart="145680" fromType="Home" toType="Home" fromNode="T1" toNode="T4" />
<!--更多行程-->
</vehicle>
<!--更多车辆-->
</vehicle>
```

<!- tabs:end -->