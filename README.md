# bliss 2.1.2 Raindrop Ripples (Chocapic13' Shaders edit)

非官方改版光影包：基于 **Bliss 2.1.2**（作者 X0nk 及贡献者）修改，Bliss 基于 **Chocapic13 Shaders**。
本改版在 Bliss 原有水坑系统之上加入了原创的程序化雨滴涟漪效果。

> 本改版为非官方修改版，与 X0nk、Chocapic13 无隶属或背书关系。

![Raindrop ripples](screenshot.jpg)

## 功能

- 雨滴水坑涟漪：干净的圆形波纹。
- 两层中大型圆环。
- 每个格子内全格均匀随机落点（2×2 邻域采样避免格子边界裁切），每个生命周期重新随机位置和尺寸。
- 恒定向外扩散速度，配合长尾平滑淡出。
- 雷雨密度联动：通过 Iris `thunderStrength`，满雷雨时默认密度 +50%。
- 性能设计：随机数据贴图 `RainHashNoise.png` + `texelFetch`，以及按世界距离分级的 LOD。
- 所有水坑生成、湿润变暗、孔隙率和镜面反射代码均保持 Bliss 2.1.2 原版实现。
- 玻璃等透明方块顶面同步显示涟漪，被玻璃覆盖的下层方块不再错误显示涟漪；玻璃保持 Bliss 原生透明处理。

## 更新说明

- 略微简化了部分代码；
- 修复了玻璃上无法出现涟漪的问题。

## 设置滑块（位于 Porosity / Puddles 页面）

| 设置项 | 默认值 | 说明 |
| --- | --- | --- |
| 雨天雨滴密度（%） | 100% | 普通雨天密度（100% = 每格 5 滴），范围 20%～200% |
| 雷雨雨滴密度（%） | 150% | 满雷雨密度（默认 +50%），范围 20%～240% |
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
3. 如看不到涟漪，请在光影设置中开启原版 Puddles 相关选项（本改版保留 Bliss 默认反射/水坑设置不变）。

测试环境：Iris 1.7.6、Minecraft 1.20.4(Fabric)(非完全原版，包含少量视效模组)。

## 来源与署名

- 基础光影：Chocapic13 Shaders — <https://www.curseforge.com/minecraft/customization/chocapic13-shaders>
- Bliss：X0nk 及 Bliss 贡献者 — <https://github.com/X0nk/Bliss-Shader>
- 完整贡献者与翻译者名单见包内 `CREDITS.txt`。

本改版新增内容：

- 涟漪着色器代码：`shaders/lib/rain_ripples.glsl`
- 随机数据贴图：`shaders/texture/RainHashNoise.png`
- 相关挂钩、设置与本地化

新增着色器代码和随机贴图为本改版原创（在 AI 协助下编写并经过测试）

## 许可证与分享说明

- 包内保留原版 `LICENSE.md`（`© 2020 Chocapic13. All rights reserved.`）和 `CREDITS.txt`，未修改原版权声明。
- 本改版按 Chocapic13 的改版分享规则发布：标题包含 `(Chocapic13' Shaders edit)`，明确署名原作者，不声称原版代码为本改版作者所有。
- 请勿将本改版声称为官方 Bliss 或官方 Chocapic13 更新。
- 本改版仅供免费、非商业分享；原版代码与资源版权归原作者所有。如原作者对本改版有异议，将按要求处理。
