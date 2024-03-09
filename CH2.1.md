# 生成模型：文生图模型
## 文生图路线四阶段
1. 基于生成对抗网络的（GAN）模型 (GAN - based)
2. 基于自回归(Autoregressive)模型(Autoregressive models)
	1. DALL E
3. 基于扩散(diffusion)模型(Diffusion models)
	1. DALL E 2 , Midjourney 
	2. Stable Diffusion
4. 基于Transformers的扩散（diffusion）模型(Diffusion Transformers)
	5. UViT
	6. Stable diffusion 3
### GAN 优劣势
- 优势：窄分布上生成质量很高，采样速度接近实时；具有语义解耦的可编辑空间（StypleGANs）
- 劣势：训练稳定性差；对复杂数据拟合能力有限；model collapse 问题（尤其对于条件生成）
### 自回归模型优劣势
- 优势：具有良好的scaling up 性质；训练稳定；大数据拟合能力强
- 劣势：推理速度慢，框架灵活性不足，可编辑能力弱
### 扩散模型文生图原理
- 分为两个过程，一个是前向过程，通过向原始数据不断加入高斯噪声来破坏训练数据，最终加噪声到一定步数之后，原始数据信息就完全被破坏，无限接近与一个纯噪声。另外一个过程是反向过程，通过深度网络来去噪，来学习恢复数据。
### 基于Transformers 的框架的Diffusion 模型
- 架构的Diffusion模型设计了一个简单而通用的基于Vision Transformers（ViT）的架构（U-ViT），替换了latent diffusion model中的U-Net部分中的卷积神经网络（CNN），用于diffusion模型的图像生成任务。
- 所有输入（时间、条件和噪声图像patches）都视作为token
 
 推理链路：
- 输入一张256x256x3的图片,经过Encoder后得到对应的latent，压缩比为8，latent space推理时输入32x32x4的噪声，将latentspace的输入token化，图片使用patchify，label和timestep使用embedding。
- 结合当前的step t , 输入label y， 经过N个Dit Block通过 MLP进行输出，得到输出的噪声以及对应的协方差矩阵
- 经过T个step采样,得到32x32x4的降噪后的latent

## 使用魔搭社区的文生图模型


页面体验：[https://modelscope.cn/studios/iic/scepter_studio/summary](https://modelscope.cn/studios/iic/scepter_studio/summary)

体验三阶段
- 提示词（prompt）
- 参考图控制（controlnet）
- 微调训练（lora）
## prompt 提示词结构

一个例子：Beautiful and cute girl, smiling, 16 years old, denim jacket, gradient background, soft colors, soft lighting, cinematic edge lighting, light and dark contrast, anime, super detail, 8k_

| prompt要素 | 内容示例                                                               |
| -------- | ------------------------------------------------------------------ |
| 主体描述     | _Beautiful and cute girl_                                          |
| 细节描述     | _16 years old, denim jacket_                                       |
| 动作描述     | _smiling_                                                          |
| 背景描述     | gradient background                                                |
| 色彩描述     | _soft colors_                                                      |
| 灯光描述     | _soft lighting, cinematic edge lighting,  light and dark contrast_ |
| 风格       | _anime_                                                            |
| 清晰度      | _super detail, 8k_                                                 |
_负向prompts
(lowres, low quality, worst quality:1.2), (text:1.2), deformed, black and white,disfigured, low contrast, cropped, missing fingers_

| 负向prompt要素 | 内容示例                         |
| ---------- | ---------------------------- |
| 低质量        | _low quality, worst quality_ |
| 色彩单一       | _black and white_            |
| 手部问题       | _missing fingers_            |
| 变形         | deformed                     |
| 裁剪         | _cropped_                    |
| 毁容         | _disfigured_                 |
### 魔搭咒语
 通过点击的方式，快速生成不同风格的prompt ，个人后期可以对prompt再做调整。
## 参考图控制
ControlNet是一种用于精确控制图像生成过程的技术组件。它是一个附加到预训练的扩散模型（如Stable Diffusion模型）上的可训练神经网络模块。扩散模型通常用于从随机噪声逐渐生成图像的过程，而ControlNet的作用在于引入额外的控制信号，使得用户能够更具体地指导图像生成的各个方面（如姿势关键点、分割图、深度图、颜色等）。
- OpenPose姿势控制（输入是一张姿势图片和一段prompt，AI将生成相同姿势的AI图片）
- Canny精准控制（输入是一张线稿图和一段prompt，AI将生成线稿图的精准绘制AI图片）
- Hed绘制（输入是一张渐变线条的线稿图和一段prompt，AI将生成线稿图的精准绘制AI图片，比Canny更加灵活）
- Midas深度图绘制（输入是一张深度图和一段prompt，AI将生成深度图绘制AI图片）

## Lora 微调
Lora（LoRA）模型是一种轻量级的微调方法，它代表了“Low-Rank Adaptation”，即低秩适应。Lora不是指单一的具体模型，而是指一类通过特定微调技术应用于基础模型的扩展应用。在Stable Diffusion这一文本到图像合成模型的框架下，Lora被用来对预训练好的大模型进行针对性优化，以实现对特定主题、风格或任务的精细化控制
