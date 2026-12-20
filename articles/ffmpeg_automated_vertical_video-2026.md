---
title: "Python + FFmpeg で縦型ショート動画を完全自動生成するパイプライン"
emoji: "🎬"
type: "tech"
topics: ["ffmpeg", "python", "automation", "video", "ai"]
published: true
---

## 背景と課題

近年、TikTok や Instagram Reels などの縦型ショート動画が急速に普及しています。  
動画制作を自動化したいと考えると、以下のような課題が浮上します。

1. **解像度の統一** – 1080×1920 の縦型フォーマットを標準化したい。  
2. **テキストオーバーレイ** – 画像や動画に文字を重ねる際、フォントや配置を自動で決定したい。  
3. **字幕生成** – 音声から WordBoundary を取得し、SRT 形式で字幕を作成したい。  
4. **パイプライン化** – 画像 → テキスト → 音声 → 動画 → SRT の一連の処理をスクリプトで連携させたい。  

これらを手作業で行うと時間がかかり、ヒューマンエラーも発生します。  
そこで、Python と FFmpeg の filter_complex を組み合わせた完全自動化パイプラインを構築します。

## 解決アーキテクチャ

```
┌───────────────┐
│ 画像・動画素材 │
└───────┬───────┘
        │
        ▼
┌───────────────────────┐
│ Pillow でテキストオーバー │
│  (文字列・フォント・位置) │
└───────┬─────────────────┘
        │
        ▼
┌───────────────────────┐
│ edge‑tts で音声合成   │
│  (WordBoundary 取得) │
└───────┬─────────────────┘
        │
        ▼
┌───────────────────────┐
│ FFmpeg で動画合成     │
│  filter_complex で    │
│  1080×1920 へリサイズ │
│  テキスト・音声・字幕 │
└───────────────────────┘
        │
        ▼
┌───────────────────────┐
│ 出力: MP4 + SRT       │
└───────────────────────┘
```

- **Pillow** で画像にテキストを描画し、PNG で一時保存。  
- **edge‑tts** の `WordBoundary` を利用して SRT を生成。  
- **FFmpeg** の `filter_complex` で複数ストリームを同時に処理し、最終的に 1080×1920 の MP4 を出力。  

## 実装コード

### 1. Pillow でテキストオーバーレイ（Python）

```python
# overlay_text.py
import os
from PIL import Image, ImageDraw, ImageFont

def overlay_text(
    input_path: str,
    output_path: str,
    text: str,
    font_path: str = "NotoSansJP-Regular.otf",
    font_size: int = 80,
    color: str = "#FFFFFF",
    position: tuple[int, int] = (50, 50),
) -> None:
    """
    画像にテキストを重ねて PNG で保存する。
    """
    # 画像を読み込む
    img = Image.open(input_path).convert("RGBA")
    draw = ImageDraw.Draw(img)

    # フォントをロード
    font = ImageFont.truetype(font_path, font_size)

    # テキストを描画
    draw.text(position, text, font=font, fill=color)

    # 透明度を保ったまま保存
    img.save(output_path, format="PNG")

if __name__ == "__main__":
    overlay_text(
        input_path="sample.jpg",
        output_path="overlay.png",
        text="こんにちは、世界！",
    )
```

> **ポイント**  
> - `RGBA` で読み込むことで、後続の FFmpeg でアルファチャンネルを扱いやすくします。  
> - フォントは日本語対応のものを用意してください。  

### 2. edge‑tts で音声合成と SRT 生成（Python）

```python
# synthesize_audio.py
import asyncio
from edge_tts import Communicator, Voice, WordBoundary

async def synthesize(
    text: str,
    output_audio: str,
    output_srt: str,
    voice: Voice = Voice("ja-JP-NanamiNeural"),
) -> None:
    """
    edge‑tts で音声合成し、WordBoundary から SRT を生成する。
    """
    comm = Communicator(voice=voice, text=text)

    # 音声ストリームを書き込み
    with open(output_audio, "wb") as f:
        async for chunk in comm.stream():
            f.write(chunk)

    # WordBoundary から SRT を作成
    srt_lines = []
    for wb in comm.word_boundary:
        start = f"{int(wb.start_time / 1000):02}:{int((wb.start_time % 1000) / 1000):02}:{int((wb.start_time % 1000) % 1000):03}"
        end = f"{int(wb.end_time / 1000):02}:{int((wb.end_time % 1000) / 1000):02}:{int((wb.end_time % 1000) % 1000):03}"
        srt_lines.append(f"{len(srt_lines)+1}\n{start} --> {end}\n{wb.word}\n")

    with open(output_srt, "w", encoding="utf-8") as f:
        f.writelines(srt_lines)

if __name__ == "__main__":
    asyncio.run(
        synthesize(
            text="こんにちは、世界！",
            output_audio="audio.mp3",
            output_srt="subtitle.srt",
        )
    )
```

> **ポイント**  
> - `WordBoundary` は音声合成時に文字ごとの開始/終了時間を取得できるので、SRT を正確に作れます。  
> - `edge_tts` は非同期 API なので `asyncio.run` で呼び出します。  

### 3. FFmpeg で動画合成（Bash）

```bash
#!/usr/bin/env bash
# ffmpeg_pipeline.sh

# 変数設定
INPUT_VIDEO="sample.mp4"          # 元動画（縦型でなくても OK）
OVERLAY_IMG="overlay.png"         # Pillow で生成した PNG
AUDIO_FILE="audio.mp3"            # edge‑tts で生成した音声
SRT_FILE="subtitle.srt"

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
