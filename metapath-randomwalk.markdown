# 随机游走metapath-randomwalk
## 概述

​	本算法为基于元路径的随机游走，常用于异构网络表示学习任务中。Meta path是定义在 Network schema上链接两类对象的一条路径，它刻画了对象之间的语义关系，而这种语义关系的挖掘是后续各类任务的基石。通过设计首尾类型相同的元路径，可以不断地重复基于相同元路径的游走生成序列语料，后面可对接Skip-Gram训练获得节点的向量表示。基于原路径的随机游走，以及将它用于表示学习任务可以参考论文[Metapath2vec](https://ericdongyx.github.io/papers/KDD17-dong-chawla-swami-metapath2vec.pdf)。


​	

## 程序参数

| 参数             | 描述                    | 备注                                     |
| ---------------- | ----------------------- | ---------------------------------------- |
| --input | 输入边数据                | CSV格式边输入路径，格式为：src_id,dst_id[,weight]（权重为可选字段），支持 gzip 压缩                                 |
| --types   | 顶点类型表 | CSV 格式，顶点编码与‘输入边数据’保持一致，格式为：id,type-id，支持 gzip 压缩       |
| --output | 游走结果存储路径        | CSV格式边输出路径，使用 gzip 压缩   |
| --is_directed | 输入边是否为有向is_direct        | 当输入边为A-B对时，请注意无向图还是有向图。无向意思为： AB互为连边， 输入中只有AB, 没有BA。程序会自动展开为AB, BA |
| --is_weighted | 支持带权重的随机游走 |  |
| --metapath | 元路径设置        | Metapath路径，例如：0-1 |
| --epoch | 游走轮数，每一轮都会根据metapath所有指定类型的节点为起点进行游走        |  |
| --step | 游走步数        |  |
| --rate | 每轮BSP启动 walker 比例，取值范围 (0, 1]        | 越小程序运行时内存占用越少，越大程序运行速度越快。 |

### 输入数据格式
输入文件每一行要求如下格式：`<src><sep><dst>`，其中`<src>`和`<dst>`为`uint32_t`类型的数字，表示一条边的源点和汇点。
`<sep>`表示分隔符，仅支持英文逗号。


### 输出数据格式
对于一个节点，输出为一个多行的文本文件，每一行为空格分隔的顶点序列：
每一行的格式为：
`<nod1> <nod2> <nod3> <nod4> …`



输出示例（非真实数值，仅用于数据格式展示）：
```
1 2 3 4
1 3 8 2

```



#### 注意事项

	1. Metapath会根据步长循环出现，例如metapath='0-1'，步长=5，其中0为A类型节点，1为B类型节点，那么游走路径为：A-B-A-B-A
 	2. 支持带边权的游走，支持有向or无向的游走


## 代码
https://github.com/Tencent/plato/blob/master/example/metapath_randomwalk.cc
