# Differentiable Wrap

[Watch the 57-second demo](https://wolegequwangge.github.io/Differentiable-Wrap-Showcase/) · [Download 1080p MP4](https://raw.githubusercontent.com/wolegequwangge/Differentiable-Wrap-Showcase/main/demo.mp4) · [Codex discussion](https://github.com/openai/codex/discussions/68256) · [中文](README.zh-CN.md)

[![One face, animated as a wireframe and two shaded views](assets/animation.gif)](https://wolegequwangge.github.io/Differentiable-Wrap-Showcase/)

I gave Codex calibrated views, mesh-processing tools and facial rig templates. Four heads played the same 21 hand-authored control curves. Jump to **00:27** for the other three subjects.

![From calibrated views to a driven head](assets/overview-en.png)

### What the fit missed

Three cameras per person were kept out of the fit. The last subject had the lowest skin color error and the largest landmark error. The eyes opened too wide.

![Held-out photos and renders](assets/validation-en.png)

### What changed after review

I spotted an eye artifact in an early cut. Codex hid the markers, checked where the parts came from and paired the final skin with the final eyeballs. This fixed the display. The stereo fit stayed the same.

![Debugging the earlier cut](assets/debug-en.png)

This is a noncommercial research demo. This repository contains media only. No raw captures, DNA files or reconstruction code are distributed here.

Source photographs © Meta Platforms, Inc. [MultiFace](https://github.com/facebookresearch/multiface), [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Adapted for geometry fitting, mesh visualization, appearance fitting and animation. No endorsement implied.
