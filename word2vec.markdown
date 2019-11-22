# 表示学习-word2vec
## 概述

​[Word2vec](https://zh.wikipedia.org/wiki/Word2vec)为[Tomas Mikolov在2013年提出的词向量表示模型](https://arxiv.org/pdf/1301.3781.pdf)，模型由3层神经网络构成，对输入文本中的词进行向量化，训练完成可用来映射每个词到一个向量，向量能够表示词对词之间的关系。Word2Vec 主要有Skip-Gram和CBOW两种模型实现，从直观上理解，Skip-Gram是给定input word来预测上下文，CBOW是给定上下文，来预测input word。Plato 提供了基于Skip-Gram的实现。


## 程序参数：
| 参数  | 描述                    | 备注    |
| ---------------- | ----------------------- | ------------------ |
|<img width=260/>|<img width=500/>| <img width=200/>|
|  batch_size    | mini batch sgd训练时的mini-batch 大小，建议值：4096，建议区间：(1024, 8192)|           |
|  embed_size    | Embedding特征维度，训练时间与Embedding特征维度成正比，建议为2的整数幂如128,256 |           |
|  neg_size      | 每个正样本对应的负样本数目，计算量与该参数成倍数关系，建议区间3-10 |           |
|  window_size  | 训练上下文大小，例如：WindowSize=3表示中间点的左右两侧各有3个节点作为上下文节点。实际每个点对应的WindowSize为random(1, 最大WindowSize)。计算量与该参数成正比关系 | | 
|  lr_rule       | 学习率调整规则，目前支持三种格式：\"[(constant,0.1)]\" 表示学习率固定为0.1；\"[(linear,0.1,0.01)]\"表示学习率从0.1到0.01线性调整，第一个epoch学习率为0.1，最后一个epoch学习率为0.01；\"[(exp,0.1,0.01)])]\"表示学习率从0.1到0.01指数调整，0.1与0.01分别为第一个epoch以及最后一个epoch学习率 |           |
| epochs         | 所有训练数据训练一次称为一个epoch（轮） |           |
| ckpt_epoch     | 每个给定数目个epoch，将训练模型保存于HDFS上，同时删除上一个checkpoint。checkpoint路径为\"<模型保存路径>-<epoch>\" |           |
| data_path      | 位于HDFS上的训练样本路径。要求：1. 每一行为\"<src><sep><dst>\"格式，其中<src>和<dst>为uint32_t类型数字，表示一条边，<sep>可以是空格、逗号、tab字符。2. 训练样本文件可以为以上格式的GZIP压缩文件（要求该路径下的文件名以gz结尾）。3. TDW服务器必须可以访问到该HDFS路径。  4. 目前LINE训练认为输入数据为有向图。 5. 为了让模型训练效果更好，建议数据为shuffle之后的。 6. 为了保证资源得到最大利用，要求输入数据的partitoin数目要大于等于训练机器数（实例数） 输入路径样例：hdfs://<host_or_ip>:<port>/path/to/data 或 hdfs://<clustername>/path/to/data | |
|  save_model   | 模型保存路径。注：模型保存时会重新创建该路径，所以，若该路径已经存在，会删除该路径下的所有数据。模型保存路径样例：hdfs://<host_or_ip>:<port>/path/to/data 或 hdfs://<clustername>/path/to/data |  |
| load_model    | 从给定的路径读取模型Checkpoint文件进行模型参数初始化。注意：目前不支持参数的增量运算（增加参数个数）。该参数为空表示模型随机初始化为[-0.5, 0.5]之间的随机值除以embedding维度。路径格式要求同训练样本路径 | |
|  fp16         | 打开后将使用16bit-float进行参数通信和梯度更新 | |
|  nthr_worker  | 每个实例（进程）的worker线程数。建议值区间（4,16） | |
|  nthr_server  | 每个实例（进程）的server线程数。建议区间：（4,8） | | 
|  nthr_io      | 每个实例的io线程数，建议区间（2:4），建议值4 | |
|  onthefly     | 每个实例允许的正在计算的batch数的最大值，建议使用默认值：512 | | 




### 输入数据格式：
每一行代表一个句子或者walk，要求格式为`<w_1><sep><w_2><sep><w_3><sep>...`，
其中`w_x`为`uint32_t`类型的数字，代表一个单词或者图节点的id,
`<sep>`表示分隔符，可以使空格、逗号、tab字符。

### 输出数据格式：
对于一个节点，训练两个embedding向量，称之为_major_和_assist_向量。PlatoEmbedding按照如下格式保存模型：
每一行的格式为：
`<id>:<embedding_master_array>:<embedding_assist_array>`
其中`:`字符用于区分三个字段。
`<id>`表示图节点或单词id。
`embedding_master_array`（主向量）和`embedding_assist_array`（辅向量）是用逗号隔开的float数组。
当float的值较小时，会保存为科学计数法的方式，例如`1.07461237e-05`

输出示例（非真实数值，仅用于数据格式展示）：
```
1**1:-0.0222586151,-0.0500095934:0.00603271136,-0.0705917925
1**2:-0.0122258615,-0.0512341239:1.07461237e-05,-0.0989898989
```


#### 注意事项

	1. 训练样本文件格式须为CSV（逗号分隔）或TSV（tab或者空格分隔）格式
 	2. 训练样本文件可以为以上格式的GZIP压缩文件（要求该路径下的文件名以gz结尾）
 	3. 为保证模型训练效果，用户需保证输入数据是经过random shuffle的


## 代码

https://git.code.oa.com/TencentGraph/plato

