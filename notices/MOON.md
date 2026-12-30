# 「摇落月」使用的月面数据

本项目使用 [NASA's Scientific Visualization Studio 发布的 CGI Moon Kit](https://science.nasa.gov/svs/cgi-moon-kit/)。可视化制作者为 Ernie Wright（USRA），科学顾问为 Noah Petro（NASA/GSFC）。数据来自 Lunar Reconnaissance Orbiter（LRO）任务的两支仪器团队。

- **颜色**来自 LRO Camera 团队的 LROC Wide Angle Camera 月表拼图（Arizona State University 等）。[下载原始 JPEG](https://assets.science.nasa.gov/content/dam/science/cds/svs/a000000/a004700/a004720/lroc_color_2k.jpg)。
- **地形**来自 Lunar Orbiter Laser Altimeter（LOLA）团队的数字高程模型。[下载原始 TIFF](https://assets.science.nasa.gov/content/dam/science/cds/svs/a000000/a004700/a004720/ldem_4_uint.tif)。

源码的 `src` 目录和可单独下载的 `classic` 外观资源包内保留以下原始文件。程序运行时根据球上的经纬度采样，用高程差估算光照法线，加上蓝白色调、光晕和水面反射。单月的比例、照明、倒影和远岸构图均为艺术设计。月面之外的笔触及树影来自为本项目生成的两张原创素材，笔路和水波由程序绘制。

| 文件 | SHA-256 |
| --- | --- |
| `lroc_color_2k.jpg` | `f7130a1822681fa7512d7dcfd40db8c10b9ba4f06777910348698260ed7a2170` |
| `ldem_4_uint.tif` | `e6668bec27fc9b8fbb02d198c7ddfb08eedeeb790167b494f95e6b34201da05e` |

以上数据单独注明来源，项目的 GPL 声明仅适用于项目自身的代码与原创内容。使用数据时请保留署名并查阅 [NASA 图像与媒体使用指引](https://www.nasa.gov/nasa-brand-center/images-and-media/)。本项目独立开发，未获得 NASA 赞助、认可或推荐。

Lunar data courtesy of NASA’s Scientific Visualization Studio, LRO, LROC and LOLA science teams. Visualization by Ernie Wright (USRA). Scientist Noah Petro (NASA/GSFC). No NASA endorsement is implied.
