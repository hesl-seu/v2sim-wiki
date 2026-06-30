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
    [--pbuy <购电价格> | --randomize-pbuy] \
    [--psell <售电价格> | --randomize-psell] \
    [--seed <随机化种子>] \
    [--n-station <站点数量> | --station-names <站点名称>] \
    [--n-bus <公交线路数量> | --bus-names <使用的公交线路>] \
    [--silent]
```

+   `-d`: 项目文件夹
+   `--type`: 充电站类型，默认为 `fcs`，可选 `fcs`（快充站）、`scs`（慢充站）、`gs`（加油站）
+   `--slots`: 充电桩数量，默认为 10
+   `--seed`: 随机化种子。默认：当前时间的纳秒值。
+   名称前缀/后缀：
    -   `--name-case-sensitive`: 边/节点名称区分大小写
    -   `--name-start-with`: 仅考虑具有给定前缀的边/节点
    -   `--name-end-with`: 仅考虑具有给定后缀的边/节点
    -   `--name-not-start-with`: 仅考虑不具有给定前缀的边/节点
    -   `--name-not-end-with`: 仅考虑不具有给定后缀的边/节点
+   价格：
    -   `--pbuy`: 购电价格，默认为 1.5 元/千瓦时
    -   `--randomize-pbuy`: 随机化购电价格
    -   `--psell`: 售电价格，默认为 1 元/千瓦时
    -   `--randomize-psell`: 随机化售电价格
+   站点选择：
    -   默认情况下，使用所有可用站点，可通过以下选项更改：
    -   `--n-station`: 站点数量，指定此选项将使站点选择变为随机
    -   `--station-names`: 站点名称，指定此选项将使站点选择为指定站点
    -   以上两个选项不能同时使用
+   公交线路选择：
    -   默认情况下，使用所有公交线路，可通过以下选项更改：
    -   `--n-bus`: 使用的公交线路数量，指定此选项将使公交线路选择变为随机
    -   `--bus-names`: 使用的公交线路，指定此选项将使公交线路选择为指定线路
    -   以上两个选项不能同时使用
+   `--silent`: 静默生成