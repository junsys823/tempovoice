# TempoVoice · Voice Tempo & Interval Timer

语音节拍 + 间歇计时器。单文件、零依赖、离线可用，界面支持**中文 / English** 双语切换。

Voice-cued tempo timer for interval workouts. Single-file, dependency-free, works offline, with a **Chinese / English** UI.

---

## 功能 · Features

| 功能 | Description |
| --- | --- |
| 三阶段自动循环 | Each set runs three phases: `base` → `4×base` → `2×base` |
| 人声报数 | Spoken countdown 1–20 with adjustable speech rate (0.5×–2×) |
| 正计时 / 倒计时 | Count `1·2·3` forward or `3·2·1` reverse |
| 暂停点 | Optional checkpoint after every set or after every phase |
| 节拍提示音 | Web Audio tick beeps, plus chimes on set / session end |
| 常亮待命 | Wake Lock API + canvas keep-alive fallback, screen stays awake |
| 中英双语 | Instant language switch, remembered in `localStorage` |
| 键盘操作 | `Space` start / pause, `R` reset |
| 全屏 | One-tap fullscreen for wall-mounted or gym displays |

## 使用 · Usage

直接用浏览器打开 `index.html` 即可，无需构建、无需服务器。

```bash
# macOS
open index.html

# 或起个本地静态服务
python3 -m http.server 8080
```

Open `index.html` directly in any modern browser — no build step, no server required.

## 参数 · Parameters

- **基础节拍** 1–10 秒 → 自动生成三阶段（基准、4 倍、2 倍）
- **重复组数** 1–20 组
- **暂停点** 关闭 / 每组结束 / 每阶段结束
- **音量** 0–100%，**语速** 0.5×–2×
- 会话结束显示总耗时摘要，可一键重跑

## 技术说明 · Technical notes

- 计时基于 `performance.now()` 与 `requestAnimationFrame`，并叠加一层 250ms 心跳兜底，浏览器后台节流时仍可追帧，停不下来。
- 人声音频以 base64 data URI 内嵌，Web Audio `decodeAudioData` 播放，带 HTML5 Audio 与 `SpeechSynthesis` 三级兜底。
- 无外部依赖、无 CDN 请求，完全离线运行；样式为原生 CSS。

## 兼容性 · Browser support

Chrome / Edge / Safari / Firefox 现代版本；iOS Safari 与 Android Chrome 均可使用。Wake Lock 不支持的浏览器会自动降级为 canvas 保活方案。

## License

MIT © 2026 junsys823
