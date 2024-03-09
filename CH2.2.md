#  Transformer+LLM
## Transformer技术解析
### Attention机制
一段话分成一个一个的token，然后通过Encoder编码器将每一个token转化为特征向量，然后将每一个向量通过前馈神经网络连到一起，然后通过注意力机制匹配权重最高的那个特征向量，最后通过Decoder解码器生成最后的文本
- Q（query）、K（key）、V（value）
- Q、K、V都源于输入特征本身
- Q、K是计算Attention权重的特征向量，V是表示输入特征的向量
- W(Q，K) 相似度
- 

### FNN前馈神经网络（Feedforward Neural Network）
### Dot-product attention（点积型注意力机制）

## 代码实践

### 模型定义
- 通过线性层将输入序列转换为查询向量q、键向量k和值向量v。将查询向量q、键向量k和值向量v分别转换为(batch_size, seq_len, num_heads, head_dim)的形状
- 将查询向量q转置(batch_size, num_heads, seq_len, head_dim)
- 计算注意力权重att
### 数据处理
- 对label进行了均衡处理
- 分别提取数据中的文本（text）和标签（label），进行分词（tokenizer）处理

### 训练
- 设定训练轮次，并训练

### 推理
- 随机样本，分词后对文本进行推理。关注结果和概率。 

## tinyllamas 实践
- 二进制的模型文件转为numpy数组形式
- 创建分词器和模型文件以及模型参数
- prompt生成文本
