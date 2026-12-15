# 从多视图照片到可驱动的人脸

[观看 57 秒演示](https://wolegequwangge.github.io/Differentiable-Wrap-Showcase/) · [下载 1080p 视频](https://raw.githubusercontent.com/wolegequwangge/Differentiable-Wrap-Showcase/main/demo.mp4) · [Codex 讨论帖](https://github.com/openai/codex/discussions/68256) · [English](README.md)

[![网格和材质回放](assets/animation.gif)](https://wolegequwangge.github.io/Differentiable-Wrap-Showcase/)

我把相机标定、多视图照片、网格工具和面部绑定模板交给 Codex。换了四个人，同一组 21 条手工表情曲线都能播放。直接从 **00:27** 看另外三个人。

![从照片到驱动](assets/overview-zh.png)

每人留出三个机位检验。最后一位肤色误差最小，关键点误差却最大。头模眼睛睁得过大，仍需改进。

![四人同机位对照](assets/validation-zh.png)

我在早期视频里还发现了眼球穿插。Codex 关闭标记重新渲染，查出眼球和皮肤来自两个阶段。统一部件版本修正了展示，立体求解结果没有变化。

![眼周穿插排查](assets/debug-zh.png)

本仓库仅展示非商业研究结果，不分发原始采集数据、DNA 或重建代码。

原始照片 © Meta Platforms, Inc. [MultiFace](https://github.com/facebookresearch/multiface)，[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)。照片用于几何拟合、网格可视化、外观拟合与动画展示。数据提供方未为本项目背书。
