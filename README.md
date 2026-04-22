# 確演多媒体框架 · QueYan Media Framework

版本 1.0.0    |    许可证 AGPL v3    |    H.265    |    WebCodecs

確演多媒体框架为確演OS之音视频处理模块，基于WebCodecs与WebAudio实现。视频编码支持H.264/H.265硬件编码与码率控制。音频模块支持PCM与Opus压缩，实现回声消除与降噪。滤镜引擎采用链式处理，支持12种内置滤镜。

技术特征

- 视频编码支持CBR/VBR/CRF三种码率控制模式
- 音频处理实现WebAudio图形管线，支持双二阶滤波
- 滤镜链支持亮度、对比度、饱和度、模糊、锐化
- 相册管理采用IndexedDB存储元数据

性能指标

相机启动：小于280毫秒
拍照延迟：小于90毫秒
视频编码：1080p 60fps
音频延迟：小于18毫秒

编译与部署

git clone https://github.com/9178139191/queyan-media
cd queyan-media
npm install
npm run build

---

English Abstract

QueYan Media Framework provides H.264/H.265 hardware encoding with CBR/VBR/CRF rate control, WebAudio graph processing with biquad filters and echo cancellation, and a chain-based filter engine with 12 built-in effects.

GNU Affero General Public License v3.0

This program is free software: you can redistribute it and/or modify it under the terms of the GNU Affero General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License along with this program. If not, see https://www.gnu.org/licenses/.

Copyright © 2026 確演OS. 保留所有权利。
