# 分圈算法 - FastUnfolding

## 概述
FastUnfolding是基于模块度的图网络分圈算法。模块度（ https://zh.wikipedia.org/wiki/%E6%A8%A1%E5%9D%97%E5%BA%A6 ） 是度量社区划分优劣的重要标准，划分后的网络模块度值越大，说明社区划分的效果越好，Fast Unfolding算法便是基于模块度对社区划分的算法。同时，Fast Unfolding算法是一种迭代的算法，主要目标是不断划分社区使得划分后的整个网络的模块度不断增大。
（论文：Fast unfolding of communities in large networks - https://arxiv.org/abs/0803.0476 ）


## 程序参数
| 参数               | 描述                                                         | 备注 |
| ----------------- | ------------------------------------------------------------| ---- |
| --input           | 输入数据所在的路径                                              |      |
| --output          | 输出结果的路径，结果包含两列，分别是node id和node label             |      |
| --threads         | 线程数，默认为-1，即自动获取单机cpu核数作为线程数                    |      |
| --outer_iteration | 执行模块度优化过程并将相同社区节点合并构造新的图网络的次数，默认为3       |      |
| --inner_iteration | 模块度优化过程中的迭代次数，默认为2                                |      |
| --is_directed     | 输入数据为有向图还是无向图，默认为false，即无向图                    |      |

### 输入数据格式
输入文件每一行要求如下格式：`<src><sep><dst><sep><weight>`，其中`<src>`和`<dst>`为`uint32_t`类型的数字，表示一条无向边的两个端点。
`<sep>`表示分隔符，可以是空格、逗号、tab字符。`<weight>`为可选项，可填可不填，不填默认权重为1
Plato的fastun folding实现默认输入为无向图，如若输入为有向图，请保证图中每条边均有对应的反向边。
若出现重复的边，将视为不同的两条边
输入示例（非真实数值，仅用于数据格式展示）：
```
4564,823192,0.12
1996,973033,0.88
```

### 输出数据格式
每一行的格式为：
`<vertex_id>,<cluster_id>`
`<vertex_id>`表示图节点。
`<cluster_id>`表示分组结果的cluster编号（结果中不保证cluster_id的集合从是1开始的连续整数，因为folding过程当中会消除部分cluster_id）

输出示例（非真实数值，仅用于数据格式展示）：
```
66720,827192
99086,639730
```

## 代码路径
https://github.com/Tencent/plato/tree/master/plato/algo/fast_unfolding

​	