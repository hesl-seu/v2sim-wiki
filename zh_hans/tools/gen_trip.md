# 车辆与行程生成器

命令：
```
python gen_trip.py \
    -d <项目文件夹> \
    -n <车辆数量> \
    [-c <行程参数文件夹>] \
    [-v <V2G概率>] \
    [--day <行程天数>] \
    [--mode <auto|taz|poly>] \
    [--cache-route <none|runtime|static>] \
    [--seed <随机种子>] \
```

+ **d**：项目文件夹，例如 `cases/std_12nodes`
+ **n**：要生成的车辆数量，例如 `10000`
+ **c**：行程参数文件夹，默认值：`v2sim/probtable`
+ **v**：每个用户愿意参与 V2G 的概率，默认值：`1.0`
+ **day**：行程生成的天数，默认值：`7`。***注意***：会额外生成一天，详情请阅读 [genveh 页面](zh_hans/genveh)。
+ **mode**：生成行程的模式。共有三种模式，详见 [genveh 页面](zh_hans/usage/2_4_genveh)。默认值：`auto`
+ **cache-route**：如何存储路线缓存，详见 [genveh 页面](zh_hans/usage/2_4_genveh)。默认值：`none`
+ **seed**：随机种子。默认值：当前时间的纳秒数。