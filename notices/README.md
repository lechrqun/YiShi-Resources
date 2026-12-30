# 一式使用的本地模型与组件

本目录记录一式按需资源的来源及许可。模型的下载地址、版本和摘要见 [models.lock.json](../models.lock.json)。

## 语音、朗读和英文词典

识别使用 Whisper 和 Silero VAD，中英文朗读使用 Kokoro，英语词典来自 Princeton WordNet。其余 12 种朗读语言使用 Supertonic 3，适用独立的 BigScience Open RAIL-M 许可，包含第 5 条和附件 A 的使用限制。详见[语音组件与分发须知](VOICE.md)及[完整许可](Supertonic-3-OpenRAIL.txt)。

## 机器翻译

- OPUS-MT 由赫尔辛基大学 Helsinki-NLP 团队开发。英语到中文使用 [Helsinki-NLP/opus-mt-en-zh](https://huggingface.co/Helsinki-NLP/opus-mt-en-zh) 的 [sankity INT8 转换](https://huggingface.co/sankity/opus-mt-en-zh-ct2-int8)。原模型卡标注 Apache 2.0，转换说明也收录了 OPUS-MT 项目给出的 CC BY 4.0 署名要求。
- 中文到英语使用 [Helsinki-NLP/opus-mt-zh-en](https://huggingface.co/Helsinki-NLP/opus-mt-zh-en) 及 [sankity INT8 转换](https://huggingface.co/sankity/opus-mt-zh-en-ct2-int8)，按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 署名。两种方向的原始模型说明保留在`pair` 资源包的相应模型目录中。
- 多语言引擎使用 Alireza Mohammadshahi 等人的 [SMaLL-100](https://huggingface.co/alirezamsh/small100) 及 [luonluonvn 的 INT8 转换](https://huggingface.co/luonluonvn/small100_ct2_quant_int8)，使用原模型的 SentencePiece 文件。见 [MIT 许可](SMaLL-100-MIT.txt) 与[研究论文](https://arxiv.org/abs/2210.11621)。
- 推理使用 [OpenNMT CTranslate2](https://github.com/OpenNMT/CTranslate2)（[MIT](CTranslate2-MIT.txt)）及 [Google SentencePiece](https://github.com/google/sentencepiece)（Apache 2.0）。

## 文字识别

- [Windows.Media.Ocr](https://learn.microsoft.com/en-us/uwp/api/windows.media.ocr.ocrengine) 和中文字形转换来自用户的 Windows 系统，未随程序分发。
- [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) 的 PP-OCRv6 tiny 检测、small 识别和 PP-OCRv5 系列英文、韩文、拉丁字母及东斯拉夫语识别模型来自 [xberg-io 的 ONNX 转换](https://huggingface.co/xberg-io/paddleocr-onnx-models)，许可证为 Apache 2.0。应用实现了适合水平屏幕文字的检测框提取、解码和缓存。

## 动作、美术与圣诞音乐

一式的公共外观使用 OpenAI 图像工具及豆包辅助创作，另经选片、抠像、逐帧检查和程序绘制。圣诞主题内的 SnowLetter.wav 为 Sound 为本项目生成的短配乐。

## 月面数据

「摇落月」载入 NASA Scientific Visualization Studio 的 CGI Moon Kit 月面颜色与高程数据。详见[数据来源、作者、使用说明与摘要](MOON.md)。项目源码中的着色器与相机路径由一式项目实现。

## 运行库

Python 3.12 的许可在 `core` 资源包的 `engine/LICENSE.txt`。NumPy、OpenCV、ONNX Runtime、PyYAML、Protobuf、FlatBuffers 及 Packaging 的许可或第三方声明保留在该资源包的 `engine/Lib` 下各组件和相应 dist-info 目录。应用使用 CPU 推理。CTranslate2 附带的 Intel OpenMP 动态库与 [intel-openmp 2025.3.0](https://pypi.org/project/intel-openmp/2025.3.0/) 的 Windows x64 版本摘要一致，见 [Intel 许可](Intel-OpenMP.txt)。不打包 CUDA 或 cuDNN 运行库。

Windows 依赖从上游 [msvc-runtime 14.51.36231](https://pypi.org/project/msvc-runtime/14.51.36231/) 和 [SentencePiece 0.2.3](https://pypi.org/project/sentencepiece/0.2.3/) 的 PyPI 发行包按需获取，相关文件未随核心 ZIP 分发。请参阅[上游说明](MSVC-runtime.txt)和[微软组件条款](https://learn.microsoft.com/visualstudio/releases/2022/redistribution)。


许可文本包括 [Apache 2.0](Apache-2.0.txt)、[CC BY 4.0](CC-BY-4.0.txt)、[CTranslate2 MIT](CTranslate2-MIT.txt) 和 [SMaLL-100 MIT](SMaLL-100-MIT.txt)。
