# 共同邻居计算

## 概述
共同邻居计算算法，目标是求网络中两个节点的共同邻居数，并输出邻居列表。

## 程序参数

| 参数             | 描述                    | 备注                                               |
| ---------------- | ----------------------- | -------------------------------------------------- |
| --thread         | 线程数                  |                                                    |
| --input_edges    | 输入路径                | 支持HDFS。CSV格式边输入路径，无向图，支持 gzip 压缩。格式为src,dst，uint32存储。     |
| --output         | 输出路径                | 支持HDFS。CSV格式边输出路径，使用 gzip 压缩。        |
| --ouput_list     | 是否输出共同邻居列表        | 默认False, 只输出共同个数，格式为src,dst,common_cnt；True时输出共同邻居列表，格式为src,dst,item1,item2,item3                  |
| --common         | 同构/异构节点共同类计算  | 默认false：同构节点的共同邻居计算（仅使用input_edges计算共同数），input_vertices/separator/vdata_bits等参数被忽略；为true时，计算异构节点共同数（使用input_vertices提供的list进行计算），所以INPUT_VERTICES必须非空。                  |
| --input_vertices | 输入节点HDFS路径        | COMMON=true时生效，格式为user,item1:item2:item3。user可以重复出现，会对items进行append操作      |
| --separator      | 输入节点数据分隔符      | 默认':', COMMON=true时生效。如果该值为'/'，代表input_vertices 路径的输入数据格式为user,item1/item2/item3  |
| --vdata_bits     | 输入节点数据存储位数    | COMMON=true时生效，节点数据可以用16/32/64bit存储。不溢出的情况下，尽量选择小的数字 |

### 输入数据格式

输入文件每一行要求如下格式：`<src><sep><dst>`，其中`<src>`和`<dst>`为`uint32_t`类型的数字，表示一条无向边的两个端点。
`<sep>`表示分隔符，可以是空格、逗号、tab字符。
Plato的共同类计算实现认为输入为无向图。
若出现重复的无向边，则会用后面的覆盖掉前面的。
输入示例（非真实数值，仅用于数据格式展示）：

```
4564,823192
...
1996,973033
```

### 输出数据格式

每一行的格式为：`<src>,<dst>,<common_cnt>`
`<src>,<dst>`表示边
`<common_cnt>`表示这条边的两个节点的共同邻居数

输出示例（非真实数值，仅用于数据格式展示）：

```
4564,823192,12
...
1996,973033,3
```

## 代码

https://github.com/Tencent/plato/blob/master/example/mutual.cc