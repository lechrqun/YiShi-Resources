# 一式 YiShi 1.0.0 正式版 · Windows 资源

这是 Windows x64 版一式 1.0.0 的资源仓库。需要安装软件时请到 [一式程序仓库](https://github.com/lechrqun/YiShi) 的 Releases 选择 Windows 安装包。这里的 ZIP 供安装器和资源管理读取。

## 正常使用

先选轻量中英或中英通话。安装器会下载需要的组件、验证大小和 SHA-256、安装到选定目录，重复安装会检查并复用已就绪的资源。中断后保留原位置重试。需要手动指定时，可以选一个资源 ZIP，或者将含有资源包的 Resources 文件夹拖入安装页。常规 ZIP 请勿改名、拆开或混用不同版本。

[下载资源](https://github.com/lechrqun/YiShi-Resources/releases/tag/resources-1.0.0) · [逐项技术清单](资源清单.tsv) · [校验值](SHA256SUMS) · [模型来源](models.lock.json) · [许可与第三方声明](notices/README.md)

## 41 件发布附件

| 资源 | 用途 |
| --- | --- |
| core-online | 供本机 Python 引擎使用的环境。另需两个固定来源的 PyPI wheel，见下文。 |
| pair、multi | OPUS-MT 中英双向模型、SMaLL-100 多语言模型，使用 CTranslate2 推理和 SentencePiece 分词。 |
| listen | 基础语音识别。Whisper 将声音转成文字，Silero VAD 辅助判断停顿。 |
| voice-en、voice-zh、poly、voice-zh-plus | 英文、中文、多语种和人物语音。多语种模型受独立许可和使用限制约束。 |
| ocr-en、ocr-cjk、ocr-ko、ocr-latin、ocr-eslav | 支持不同文字的 OCR 组件，识别屏幕图像中的字。 |
| lang-* | 15 种语言配置。简体中文与繁体中文分列。 |
| classic、stars、pet0 至 pet9 | 外观与动作资源。 |
| hearing-small | 影视增强识别，单独选装。 |

40 组常规资源与 1 个增强包合计 **3,480,952,575 字节**。每行的下载字节和解包字节不一定相同。安装后的核心组件还包含来自外部 wheel 的指定文件。程序端的 `src/online-assets.tsv`、`src/resource-index.tsv` 与 `src/FilmHearing.cs` 共同决定接受的资源版本。

### 不在这 41 个附件里的组件

- 安装核心环境时，客户端根据固定来源和摘要从 files.pythonhosted.org 取得 [msvc-runtime 14.51.36231](https://pypi.org/project/msvc-runtime/14.51.36231/) 和 [sentencepiece 0.2.3](https://pypi.org/project/sentencepiece/0.2.3/) 的 CPython 3.12 Windows x64 wheel。只读取所需内容，不向系统 Python 安装依赖。
- 支持 NVIDIA 独显的设备可另行选装 cuBLAS 12.8.4.1。影片导出按需使用独立 FFmpeg 9.0.2 Essentials。发送译声需要另行准备可用的虚拟麦克风。请查阅各自的来源和许可。
- 本仓库不托管个人录音、截图、账号数据、密钥、安装器、调试日志或内部审阅包。

## 核对与维护

在下载目录运行 `Get-FileHash -Algorithm SHA256 -LiteralPath .\YiShi-1.0.0-pair.zip`，将结果与本仓库的 SHA256SUMS 对照。更换同名附件可能改变 GitHub 资产编号，先同步程序端清单、完成兼容性验收，再清理无人依赖的旧文件。请避免把重新压缩的文件当作原发布文件。

程序自己的代码按 [GPL-3.0-only](LICENSE) 提供。模型、词典、语音和运行库以各自条款为准，尤其请阅读 [语音组件与分发须知](notices/VOICE.md) 和 [Supertonic 3 使用限制](notices/Supertonic-3-OpenRAIL.txt)。
