# Sora的能力边界探索
1. 最大支持60秒高清视频生成，以及基于已有短视频的前后扩展，同时保持人物/场景的高度一致性
2. 非常丝滑过渡的视频融合能力（多个不同视频的融合）
3. 同一场景的多角度/多镜头的能力
4. 具有动态摄像机运动的视频。随着摄像机的移动和旋转，人和其他场景元素在三维空间中一致地移动
5. 支持任意分辨率，宽高比的视频输出
6. sora 对物理规则的理解依然十分有限
7. 具有text to image 文生图的能力 2048*2048输出

# Sora 的模型训练流程
1. 原始视频数据切分未Patches通过VAE编码器压缩成低维度表示（Visual Encoder）
2. 基于Diffusion Transformer完成从文本语义到图像语义的再映射
3. DiT生成的低维空间表示，通过VAE解码器恢复成像素级的视频数据

Sora 是一个在不同时长、分辨率和宽高比的视频及图像上训练而成的扩散模型，同时采用了Transformer架构。

扩散模型
DDPM扩散模型（doiseing diffusion probabilistic models）
基于扩散模型的主干U-Net

# Sora 关键技术拆解
## ViT（Vision Transformer）
1. ViT 尝试将标准Transformer结构直接应用于图像
2. 图像被划分为多个patch后，将二维patch转换为一维向量作为Transformer的输入
3. 理解时空编码：spacetime latent patches
4. Diffusion Transformer， DiT = VAE encoder + ViT + DDPM + VAE

## 技术难点
1. 如何构建训练数据
2. Transformer scale up 到底多大
3. 如何从头训练到收敛trick 
4. 如何实现Long context（长达1分钟）的支持 ？如何切断和优化
5. 如何保证视频中的实体高质量和一致性？
