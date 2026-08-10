# 音乐台 Music Box 🎵

一个单文件、零依赖的音乐律动可视化应用:播放音乐时,频谱柱与粒子光效随之起舞。

## 运行方式

直接双击 `index.html` 用浏览器打开即可,无需安装任何东西,完全离线可用。

## 功能

- **3 首内置演示曲目**:Web Audio 实时合成(不同 BPM/调式/配色)
  - Neon Pulse(120 BPM · A 小调)
  - Midnight Drive(100 BPM · E 小调)
  - Solar Flare(140 BPM · C 大调)
- **上传本地音频**:点击「上传音乐」或直接把音频文件拖进窗口(支持 MP3 / WAV / OGG 等)
- **播放控制**:播放/暂停、上一首/下一首、进度条拖动、音量调节、空格键播放/暂停
- **律动可视化**:
  - 64 根对数映射频谱柱(低频端不压扁)+ 渐变配色 + 镜像倒影
  - 粒子系统:节拍爆发 + 空闲余烬,加法混合发光
  - 低频能量节拍检测,随强鼓点闪光

## 技术要点

- Web Audio API:`AudioContext → AnalyserNode → masterGain → destination`,演示曲目与上传文件共用同一分析器
- 音频图在首次用户手势时懒加载并 `resume()`(浏览器自动播放策略)
- 演示曲目用 lookahead 调度器实时合成,无缝循环

## 说明

- 曲目配色会联动整个界面的渐变主题
- 上传的音频仅在浏览器本地播放,不会上传到任何服务器

## 音乐版权

随仓库附带的 4 首音乐来自 [Incompetech](https://incompetech.com)(作者 Kevin MacLeod),
采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授权,需署名:

- **Mechanolith**
- **Hot Pursuit**
- **Electrodoodle**
- **Volatile Reaction**

Kevin MacLeod (incompetech.com),CC BY 4.0

