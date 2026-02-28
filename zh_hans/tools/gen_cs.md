# 站点生成程序

命令：

```
v2sim-gen-cs \
    -d <项目文件夹> \
    [--type <scs|fcs|gs>] \
    [--name-case-sensitive]
    [--name-start-with <前缀>] \
    [--name-end-with <后缀>] \
    [--name-not-start-with <前缀>] \
    [--name-not-end-with <后缀>] \
    [--slots <充电桩数量>] \
    [--pbuy <购买价格> | --randomize-pbuy] \
    [--psell <出售价格> | --randomize-psell] \
    [--seed <随机种子>] \
    [--n-station <站点数量> | --station-names <站点名称>] \
    [--n-bus <母线数量> | --bus-names <使用的母线>] \
    [--slient]
```

+ d: 项目文件夹
+ type: 站点类型，默认为快充站(fcs)，可选快充站(fcs)、慢充站(scs)或加油站(gs)
+ slots: 充电桩/加油泵数量，默认为 10
+ seed: 随机种子。默认值：当前时间的纳秒值
+ 名称前后缀:
  - name-case-sensitive: 道路/路口节点的名称大小写敏感
  - name-start-with: 只考虑具有特定前缀的道路/路口节点
  - name-end-with: 只考虑具有特定后缀的道路/路口节点
  - name-not-start-with: 不考虑具有特定前缀的道路/路口节点
  - name-not-end-with: 不考虑具有特定后缀的道路/路口节点
+ 价格：
  - pbuy: 购买价格，默认为 1.5 元/千瓦时
  - randomize-pbuy: 随机化购买价格
  - psell: 出售价格，默认为 1 元/千瓦时
  - randomize-psell: 随机化出售价格
+ 站点选择：
  - 默认情况下，使用所有可用的站点，可通过以下选项更改：
  - n-station: 站点数量，指定此选项将使站点的选择变为随机
  - station-names: 站点名称，指定此选项将使站点的选择变为指定
  - 以上两个选项不能同时使用
+ 母线选择：
  - 默认情况下，使用所有母线，可通过以下选项更改：
  - n-bus: 使用的母线数量，指定此选项将使母线的选择变为随机
  - bus-names: 使用的母线，指定此选项将使母线的选择变为指定
  - 以上两个选项不能同时使用
+ silent: 静默生成