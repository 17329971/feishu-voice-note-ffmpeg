# 飞书语音气泡 ffmpeg 方案

解决飞书 IM 语音气泡问题——通过 ffmpeg 将 TTS 输出的 mp3 转为飞书支持的 ogg-opus 格式。

Published on ClawHub: https://clawhub.ai/17329971/feishu-voice-note-ffmpeg

## 核心原理

```
TTS 引擎（Edge TTS）
 → 输出 mp3（Edge TTS 原生仅支持 mp3 和 webm-opus）
 → ffmpeg 转码为 ogg-opus
 → 飞书 API 接收 ogg → 显示语音气泡 ✅
```

## 为什么需要转码

- Edge TTS 仅支持 mp3 和 webm-opus 格式
- 飞书官方只将 ogg-opus 识别为语音消息（msg_type: audio）
- webm 容器的 opus 文件飞书不识别
- mp3 文件在飞书中只能作为文件附件发送

## 飞书官方推荐命令

```bash
ffmpeg -i input.mp3 -acodec libopus -ac 1 -ar 16000 output.opus
```

参数说明：
- `-acodec libopus` — 使用 Opus 编码器
- `-ac 1` — 单声道（语音消息标准）
- `-ar 16000` — 16kHz 采样率（语音质量与体积的平衡点）

## 格式验证

```bash
ffprobe output.opus
ffprobe -show_streams output.opus | grep codec
```

文件扩展名必须为 `.opus`，MIME 类型应为 `audio/opus` 或 `audio/ogg`。

## 出错降级

ffmpeg 转码失败 → 降级返回原始 mp3 作为文件附件发送，不会导致崩溃。

## 已知限制

- ffmpeg 必须安装在系统 PATH 中
- 转码增加约 50-200ms 延迟
- 临时文件需及时清理
- 更新 TTS provider 后集成代码可能需要重新应用

## License

MIT-0
