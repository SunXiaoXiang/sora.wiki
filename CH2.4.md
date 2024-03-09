# TTS（语音合成 Text-to-Speech ）
## 模型框架
- 数据自动化处理和标注
	- 录制音频
	- 额外的标注信息：韵律预测、ASR、VAD和语音增强（TTS-Autolabel自动化数据标注工具）
- 韵律建模SAMBERT声学模型
	- 针对基频（pitch）、能量（energy）和时长（duration）三种韵律表征分别建模
	- 基于Parallel结构的改良版
- 基于说话人特征信息的个性化语音合成
## 体验魔搭TTS
根据手册 [SambertHifigan个性化语音合成-中文-预训练-16k · 模型库 (modelscope.cn)](https://modelscope.cn/models/iic/speech_personal_sambert-hifigan_nsf_tts_zh-cn_pretrain_16k/summary) 体验魔搭的tts
