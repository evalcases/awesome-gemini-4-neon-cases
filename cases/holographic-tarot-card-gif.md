# Holographic Tarot Card GIF

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/holographic-tarot-card-gif

Python (OpenCV/NumPy/Pillow) pipeline that turns a flat illustration into a seamlessly looping 3D floating holographic trading-card GIF with card thickness, angle-dependent rainbow foil, sweeping glare and star glints.

| | |
|---|---|
| Model | [Gemini 4 Neon](../README.md) |
| Category | [3D objects](https://www.evalcases.com/categories/object-3d) |
| Tags | Python |
| Author | [@aiiii498](https://x.com/aiiii498) |
| Original post | 339k views · 3.7k likes · 220 reposts · 196 replies (as of 2026-12-07) |

## Prompt

```text
请使用 Python（OpenCV、NumPy、Pillow）直接基于我上传的这张原图，制作一张具有“宝可梦 SAR / UR 级全息闪卡”质感的 3D 悬浮循环 GIF 动图（不要用绘图模型重绘原图，必须 100% 保留原图细节）。

请按以下渲染管线与视觉标准编写并运行代码，最后输出 GIF 文件：

1. 【画布与 3D 实体建模】
- 保持原图宽高比并自动切圆角（带抗锯齿），在卡片外沿生成一圈随角度反光的金属倒角亮边。
- 构建 3D 透视旋转动画：使用正弦/余弦函数生成 48 帧无缝循环（约 22fps），卡片在空间中平滑做 3D 轨道倾摆（Y轴 ±17.5°、X轴 ±10.5°、轻微 Z 轴晃动）并伴随轻柔的上下悬浮。
- 物理厚度：在卡片背面沿 Z 轴堆叠 8 层带金属拉丝质感的厚度切片，旋转时清晰呈现实体卡边厚度。
- 摄影棚光影：根据原图主色调自动匹配深色渐变暗角背景、背后随卡片联动的呼吸氛围光晕，以及随倾斜角度反向位移的高斯模糊悬浮投影。

2. 【宝可梦级分区全息着色器（光随角度动态变化）】
- 分区遮罩：根据原图亮度与边缘自动分离「暗部背景区」「边框与亮部烫金区」和「主体立绘区」。
- 微蚀刻光栅底纹：根据画面主题自动匹配一种精细底纹（如放射光纹 / 丝绸波纹 / 宝可梦 Cosmos 宇宙星斑）叠加斜向微光栅。
- 动态虹彩与扫光：暗部叠加随 3D 倾角实时漂移的双层彩虹衍射光；全图叠加斜向扫过的镜面玻璃高光带与移动聚光灯；边框与亮部叠加高强度金属烫金反光。
- SAR 线稿微浮雕：用 Sobel 边缘梯度模拟油墨微凹凸，让原图线条边缘随光源方向产生细腻的立体高光。

3. 【动态星芒与空间粒子】
- 在画面高光与焦点处锚定若干 4 芒十字星闪，在扫光带经过时触发闪烁峰值。
- 在卡片“后景层”和“前景层”分别加入首尾无缝循环的微光漂浮粒子，色调与原图呼应。

4. 【导出规格】
- 导出尺寸宽约 460px（高度按比例自适应），确保动画首尾无缝衔接。
- 使用 256 色自适应调色板（Median Cut）配合 Floyd-Steinberg 抖动算法压制 GIF，保证彩虹渐变丝滑无色带断层。

【可选自定义项（不填则由你根据原图自动判断）】
- 全息底纹风格：[自动匹配 / 放射太阳纹 / 水波丝绸纹 / 宇宙星斑 Cosmos]
- 金属卡边与烫金色调：[自动匹配 / 鎏金色 / 冰银色 / 幻彩紫金]
- 专属亮点特效：[自动匹配，例如在画面某光源处增加脉冲星芒或流光]
```

## Output

[![Holographic Tarot Card GIF — play on EvalCases](https://files.evalcases.com/cases/holographic-tarot-card-gif/video-1-poster-6765b3cbc82c.jpg)](https://www.evalcases.com/cases/holographic-tarot-card-gif)

▶ [Watch on EvalCases](https://www.evalcases.com/cases/holographic-tarot-card-gif) · [Video file](https://files.evalcases.com/cases/holographic-tarot-card-gif/video-1-94fdc2b40f87.mp4)

[![Holographic Tarot Card GIF — play on EvalCases](https://files.evalcases.com/cases/holographic-tarot-card-gif/video-2-poster-462a70138c39.jpg)](https://www.evalcases.com/cases/holographic-tarot-card-gif)

▶ [Watch on EvalCases](https://www.evalcases.com/cases/holographic-tarot-card-gif) · [Video file](https://files.evalcases.com/cases/holographic-tarot-card-gif/video-2-9cbf72bb6b39.mp4)

[![Holographic Tarot Card GIF — play on EvalCases](https://files.evalcases.com/cases/holographic-tarot-card-gif/video-3-poster-580891b9cbd3.jpg)](https://www.evalcases.com/cases/holographic-tarot-card-gif)

▶ [Watch on EvalCases](https://www.evalcases.com/cases/holographic-tarot-card-gif) · [Video file](https://files.evalcases.com/cases/holographic-tarot-card-gif/video-3-86f7c255bbc0.mp4)

**Note:** Via @aiiii498 on X. Made in the Gemini web app: the model wrote and ran Python on an uploaded illustration (not included) and exported the GIF; three cards shown. Prompt posted in a reply.

---
[Original post](https://x.com/aiiii498/status/2123324330172129294) by @aiiii498 · added to EvalCases on 2026-11-19 · [View on evalcases.com](https://www.evalcases.com/cases/holographic-tarot-card-gif)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-gemini-4-neon-cases/issues/new)._
