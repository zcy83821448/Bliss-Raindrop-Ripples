# bliss 2.1.2 Raindrop Ripples (Chocapic13' Shaders edit)

非官方改版光影包：基于 **Bliss 2.1.2**（作者 X0nk 及贡献者）修改，Bliss 基于 **Chocapic13 Shaders**。
本改版重新设计了雨滴涟漪的整体呈现效果。

> 本改版为非官方修改版，与 X0nk、Chocapic13 无隶属或背书关系。

![Raindrop ripples](screenshot.jpg)

## 功能

- 离线 2D 有限水深重力-毛细波模拟，烘焙 256 帧（约 10 秒）循环涟漪图谱 `texture/RainRippleAtlas.png`；
- 256 帧无缝循环、三层不同尺度/旋转/速度/相位采样，并叠加非周期域扭曲与阵雨密度区；
- 涟漪按水坑深度分层：
  - 湿膜微涟漪：更小、更快、更细；
  - 浅水涟漪：较小的快速圆环；
  - 深水涟漪：更大、更慢的多圈交替波峰波谷；
- 玻璃等透明方块顶面同步显示涟漪；被玻璃/水覆盖的下层地面不错误显示涟漪；侧面不显示拉伸涟漪；
- 过滤原版强蓝色雨滴溅水粒子（`splash_0..3`），保留雨丝与其他非蓝色粒子；
- 水坑生成、湿润变暗、孔隙率和镜面反射保持 Bliss 2.1.2 原版实现；
- 雨滴密度、雷雨密度、低分辨率涟漪与 LOD 滑块可用。

## 更新说明

- 重新设计涟漪整体呈现效果：
  - 使用长波场 256 帧随机图谱替代旧版短循环；
  - 增加多层不同尺度/旋转/速度叠加与非周期域扭曲；
  - 按水深区分湿膜/浅水/深水涟漪；
  - 保留原版 Bliss 水坑系统；
  - 过滤原版蓝色雨滴溅水粒子；
  - 清理过时说明与残留引用。

## 设置滑块（位于 Porosity / Puddles 页面）

| 设置项 | 默认值 | 说明 |
| --- | --- | --- |
| 雨天雨滴密度（%） | 100% | 普通雨天涟漪密度/强度，范围 20%～200% |
| 雷雨雨滴密度（%） | 150% | 雷雨时涟漪密度/强度，范围 20%～240% |
| 低分辨率涟漪 | 5 | 0 关闭；1～4 极轻微；5 默认轻微体素感；6～10 逐渐明显 |
| LOD 中距起始距离（格） | 25 格 | 超过该距离切换到中距密度 |
| LOD 远距起始距离（格） | 45 格 | 超过该距离切换到远距密度 |
| LOD 最大显示距离（格） | 95 格 | 超过该距离不再计算涟漪 |
| 中距密度（占近处%） | 60% | 中距离保留近处密度的百分比 |
| 远距密度（占近处%） | 20% | 远距离保留近处密度的百分比 |

界面标签和说明已添加到 `en_us.lang` 与 `zh_cn.lang`。

## 下载与安装

- 最新发布：[Releases](../../releases/latest)
- 仓库内安装包：`bliss 2.1.2 Raindrop Ripples (Chocapic13' Shaders edit).zip`

安装方式：

1. 将 zip 放入 `.minecraft/shaderpacks/`；
2. 在 Iris 光影菜单中选择本包（需要 Iris）；
3. 默认 Puddles 已开启；可在光影设置中调整涟漪密度与 LOD。

测试环境：Iris 1.7.6、Minecraft 1.20.4（Fabric）。

## 来源与署名

- 基础光影：Chocapic13 Shaders — <https://www.curseforge.com/minecraft/customization/chocapic13-shaders>
- Bliss：X0nk 及 Bliss 贡献者 — <https://github.com/X0nk/Bliss-Shader>
- 完整贡献者与翻译者名单见 `CREDITS.txt`。

本改版新增内容：

- 涟漪着色器：`shaders/lib/rain_ripples.glsl`
- 烘焙波场图谱：`shaders/texture/RainRippleAtlas.png`
- 相关挂钩、设置、本地化与粒子过滤

新增着色器代码和波场图谱为本改版原创（在 AI 协助下模拟、编写并经过测试），不包含 Derivative 等第三方光影的代码或贴图。

## 许可证与分享说明

- 包内保留原版 `LICENSE.md`（`© 2020 Chocapic13. All rights reserved.`）和 `CREDITS.txt`，未修改原版权声明。
- 本改版按 Chocapic13 的改版分享规则发布：标题包含 `(Chocapic13' Shaders edit)`，明确署名原作者，不声称原版代码为本改版作者所有。
- 请勿将本改版声称为官方 Bliss 或官方 Chocapic13 更新。
- 本改版仅供免费、非商业分享；原版代码与资源版权归原作者所有。如原作者对本改版有异议，将按要求处理。
