# Koicha

![动画预览](preview.gif)

[有声短片](demo.mp4) · [大图](example.png) · [创作提示](prompts.md)

盖沿的金线转了半圈，青花鲤游走，另一面露出一尾红鲤。用 Studio 和 Reverse 定位两面。

- Cutout 保存当前角度的透明壶身，去掉蒸汽、花瓣和背景。
- OBJ mesh 保存原始姿态的网格，Y 轴朝上。Glaze map 保存彩色贴图。导入 OBJ 后用自带的 UV 坐标，将 koicha.png 接到基础色。图顶的两条窄带分别对应壶柄和壶嘴。
- 单独尝试[作者的贴图流程](https://github.com/studie-tech/GameAsset-Tex-4B)时，可用网格与一张透明参考图，按所用加载器要求转换格式。转到背面看接缝和图案延续。这个展示模型含相交部件和开口，未附材质库，未做打印处理。高光由浏览器渲染。

### 离线播放与对照

下载 [index.html](index.html) 原文件，用电脑或手机浏览器打开。点画面暂停，拖进度条或聚焦后用方向键逐帧看。开启减弱动态效果时点 Play 播放。Sound 开关配乐，Save PNG 保存当前画面。

要做一张并排图，把[开场](before.png)和[第二视角](after.png)放进 [Teruns 前后对比工具](https://teruns.com/before-after-studio?utm_source=github&utm_medium=koicha&utm_campaign=before-after-studio&utm_content=before-after-studio)，选择 Side by side，分别调整两张图使其完整显示，再导出 PNG。在线工具只负责拼图，场景、动画和音乐都由本地代码生成。

这是针对 [GameAsset-Tex-4B](https://huggingface.co/GameAsset-dev/GameAsset-Tex-4B) 的独立创作练习。片中画面均为程序原创，未调用该模型。离线操作无需账号或密钥。[MIT 许可](LICENSE) 仅覆盖本仓库原创内容。外部模型与服务按各自条款使用。
