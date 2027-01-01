# 语音、朗读与英语词典

一式自身的程序和自编例句使用 [GPL-3.0-only](../LICENSE)。下列模型、词表和数据由各自权利人提供，权重及词表保持上游文件原样。各模型的来源版本、大小和 SHA-256 见 [models.lock.json](../models.lock.json)。语音识别与朗读可在资源管理中按需安装，安装后可在本机离线使用。下列模型路径相对于 1.0.0 的资源目录。

## 额外 12 种语音的独立许可

单独下载的 `poly` 资源包是 [Supertone / Supertonic 3](https://huggingface.co/Supertone/supertonic-3/tree/3cadd1ee6394adea1bd021217a0e650ede09a323) 的文件子集，含 4 个 ONNX 网络、参数、索引、F1 与 M1 风格及原许可。用于合成日语、韩语、法语、德语、西班牙语、意大利语、葡萄牙语、俄语、乌克兰语、荷兰语、土耳其语和波兰语。

**该模型的使用及再分发适用 [BigScience Open RAIL-M 许可全文](Supertonic-3-OpenRAIL.txt)。第 5 条和附件 A 的所有使用限制均是本模型使用及分发协议中具有约束力的条款。** 使用模型即须遵守这些限制。分发时须按第 4 条将第 5 条所述限制作为具有约束力的条款传递，通知后续使用者，向接收者提供完整许可，保留署名和其他相关权利声明，并显著标注修改过的模型文件。

The Supertonic 3 model in this distribution is subject to the BigScience Open RAIL-M License dated August 18, 2022. Paragraph 5, including all use restrictions in Attachment A, is incorporated in full as a binding and enforceable condition of use and distribution of this model and its derivatives. Recipients must comply with it and pass these requirements on under paragraph 4. See the accompanying [unmodified license](Supertonic-3-OpenRAIL.txt).

- 首次点以上语言的朗读按钮会显示完整协议。只有选择同意并再次点击朗读后才会合成声音。可在「通话翻译」或「点词跟读」点「语音包」查看或停用。停用后，屏幕翻译、输入翻译、语音识别和中英文朗读仍可使用。
- 向他人播放、转发或发布用该模型生成的内容时，须明确、清楚地告知内容由机器生成。不要用来冒充他人、骚扰他人、传播伤害性虚假信息或提供医疗建议。完整范围以附件 A 为准。
- 原文也随模型保存在 `poly/LICENSE`。在另一个设备使用时，接收者应自己查阅并选择，分享原始发行文件即可，不要转交个人偏好。
- 本应用的额外语音推理代码为独立编写，见 `src/polyglot.py`。以上模型许可不改变一式自有源码的 GPL 授权。

## 中英文朗读

英语与普通话朗读分别由 `voice-en` 和 `voice-zh` 资源包提供。

- 英语使用 hexgrad 的 [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) 和 [onnx-community 英语模型](https://huggingface.co/onnx-community/Kokoro-82M-v1.0-ONNX)，音色为 `af_heart` 和 `am_michael`。
- 简体中文、繁体中文使用 [Kokoro-82M v1.1-zh](https://huggingface.co/hexgrad/Kokoro-82M-v1.1-zh) 和 [onnx-community 中文模型](https://huggingface.co/onnx-community/Kokoro-82M-v1.1-zh-ONNX)，均以普通话朗读。音色为 `zf_001` 和 `zm_010`。
- 发音表分别来自 csukuangfj 的 [v1.0 英文词表](https://huggingface.co/csukuangfj/kokoro-multi-lang-v1_0) 与 [v1.1 中文词表](https://huggingface.co/csukuangfj/kokoro-multi-lang-v1_1)。附 [Apache License 2.0](Apache-2.0.txt) 和词表仓库各自的 `LICENSE`。
- 演示中的人声均为本地 AI 合成。没有使用通话录音、真人录音或第三方服务的语音。

## 语音识别与词义

- [OpenAI Whisper](https://github.com/openai/whisper) 多语言 base 模型，使用 [SYSTRAN 的 CTranslate2 版本](https://huggingface.co/Systran/faster-whisper-base)。MIT 许可随模型保存在 `listen/whisper-LICENSE.txt`。
- [Silero VAD](https://github.com/snakers4/silero-vad) 用于定位说话区间。MIT 许可随模型保存在 `listen/silero-LICENSE.txt`。
- [Princeton University WordNet® 3.0](https://wordnet.princeton.edu/license-and-commercial-use) 的英文释义、同义词和部分例句来自 [NLTK 数据镜像](https://github.com/nltk/nltk_data/tree/gh-pages/packages/corpora)。WordNet 3.0 Copyright 2006 by Princeton University. All rights reserved. 分发时保留 [WordNet 3.0 许可](WordNet-3.0.txt)。本项目独立开发，未获 Princeton University 推荐。
- 一式另附 `phrases.tsv` 自编搭配、例句与中文解释。外语词义及例句的机器翻译可能偏离语境。跟读比较的是本机识别到的文字，不能判定口音或音素是否准确。

## 中文角色与手动译文朗读

`voice-zh/mandarin/dialogue` 中的示范按原创学习文本在本机预生成，24 kHz 单声道。每一角色以该角色的预设合成样句统一音色。没有使用真人参考录音、用户的通话或跟读数据。小禾、阿川、晴晴、林叔是此项目的练习角色名，分别使用 Vivian、Dylan、Serena、Uncle_Fu 预设的合成样本。示范可能存在发音或韵律误差。

- 语音模型来自 [Qwen3-TTS CustomVoice](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice)、[Qwen3-TTS Base](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-Base) 和 [Qwen3-TTS Tokenizer](https://huggingface.co/Qwen/Qwen3-TTS-Tokenizer-12Hz)。开发时使用 [Serveurperso 的 GGUF 转换](https://huggingface.co/Serveurperso/Qwen3-TTS-GGUF/tree/b7ee2e8c7459c3bea99da23e3d178125a7d1713c)，语音生成模型为 Q4_K_M，编解码模型为 Q8_0。见 [Apache 2.0](Apache-2.0.txt)。
- 用户可单独选择的 `voice-zh-plus/natural` 只包含 CustomVoice 和 Tokenizer 的上述量化文件及 CPU 运行库，不包含 Base。学习页只会调用四个预设。未提供任何导入参考录音的入口。
- 运行库在本机从 [qwentts.cpp](https://github.com/ServeurpersoCom/qwentts.cpp/tree/f7e9ad57e01b2fb6a3f55785d683e09a19cc0153) 和 [ggml](https://github.com/ServeurpersoCom/ggml/tree/9b044a1dabb929ba14444fab3fdff5ddebe067ee) 编译。可选组件内包括两份 MIT 许可、MinGW-w64 与 winpthreads 许可、GCC 运行库例外和 GPL-3.0 文本。
- 这些可选文件的大小和 SHA-256 见一式 1.0.0 的 [模型清单](../models.lock.json)。运行前还会核对可选组件中的三份二进制文件。若设备条件或校验不符，本次朗读回到基础模型。
