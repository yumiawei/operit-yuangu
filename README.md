# Operit 予安版

Operit 二改版（LGPL-3.0），与官方版共存，包名 `com.ai.assistance.operit.yuangu`，应用名「Operit 予安版」，数据与官方版不互通，需重新配 API / 导角色卡。

## 下载
见 Releases 里的 `Operit-yuangu.apk`（约 422MB，含本地语音/模型 native 库，建议 Wi-Fi 下载）。

SHA-256: `f0bbf70f61ecca597e76c8a6b3bd43ef4a0304326d28eadf427ec59f3148cca8`

## 功能
- EPhone 浅蓝主题预置默认启用
- 分段气泡（显示层分段，零提示词注入，不降智）
- 用户表情包发送（输入栏表情面板，可导入图片）
- 语音条（AI TTS / 用户录音 + STT）
- 酒馆世界书真触发（keys/constant/selective/probability/position 等）
- 酒馆正则真引擎（placement/markdownOnly/promptOnly/捕获组等）

开关在 Waifu 设置页顶部「予安版」卡里。未做真机验证，实测问题请反馈。

## 补丁
`operit-yuangu.patch` 为基于上游 Operit 的完整二改补丁（LGPL-3.0）。
