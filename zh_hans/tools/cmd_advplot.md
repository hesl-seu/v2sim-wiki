# 高级绘图工具

本程序是一个用于高级图形绘制的命令行工具。

### 命令
+ `plot <series_name> [<label> <color> <linestyle> <side>]`：添加一个序列到图中
+ `title <title>`：设置图的标题
+ `xlabel <label>`：设置x轴标签
+ `yleftlabel/ylabel <label>`：设置左y轴标签
+ `yrightlabel <label>`：设置右y轴标签
+ `yticks <ticks> [<labels>]`：设置y轴刻度及标签
+ `legend <loc>`：设置图例位置
+ `save <path>`：将图保存到路径并关闭图形
+ `exit`：退出绘图

序列名称应符合以下格式：`<results>:<attribute>:<instances>:<start_time>`，其中
+ "results" 是结果文件夹，
+ "attribute" 是要绘制的属性，可以是：

|充电站(CS)|电动汽车(EV)与光伏+风电(PVW)|发电机(GEN)与线路(LINE)|母线(BUS)与储能系统(ESS)|
|---|---|---|---|
|cs_load|ev_soc|gen_active|bus_active_gen|
|cs_wait_count|ev_cost|gen_reactive|bus_reactive_gen|
|cs_net_load|ev_status|gen_costp|bus_active_load|
|cs_price_buy|ev_cpure|line_active|bus_reactive_load|
|cs_price_sell|ev_earn|line_reactive|bus_shadow_price|
|cs_discahrge_load|pvw_p|line_current|ess_p|
|cs_v2g_cap|pvw_cr||ess_soc|

+ "instances" 是实例名称，例如
  对于充电站(CS)："CS1", "CS2", `<all>`, `<fast>`, `<slow>`，
  对于电动汽车(EV)："v1", "v2"，
  对于发电机："G1", "G2"，
  对于母线："B1", "B2"，
  等等，
+ "start_time" 是序列的起始时间，默认为 "0"。此为可选参数。

### 示例
```
plot "results:cs_load:CS1" "CS1 Load" "blue" "-" "left"
plot "results:cs_load:CS2" "CS2 Load" "red" "--" "left"
title "CS1 & CS2 Load"
xlabel "Time"
yleftlabel "Load/kWh"
legend
save "test.png"
```

您可以通过在命令提示符/终端中将命令作为参数从文件加载。