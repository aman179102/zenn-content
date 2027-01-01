---
title: "Python + FFmpeg で縦型ショート動画を完全自動生成するパイプライン"
emoji: "🎬"
type: "tech"
topics: ["ffmpeg", "python", "automation", "video", "ai"]
published: true
---

## 背景と課題
近年、TikTokやInstagram Reels などの縦型ショート動画が爆発的に人気を集めています。  
しかし、動画を 1080×1920 の縦長フォーマットに合わせて編集し、テキストオーバーレイや字幕を自動で付与する作業は、手作業だと時間がかかります。  
特に、**音声読み上げ**（edge‑tts）で生成した WordBoundary SRT を使って字幕を同期させる場合、複数のツールを組み合わせる必要があります。  

本記事では、Python と FFmpeg を組み合わせた完全自動パイプラインを構築し、  
1. Pillow で画像オーバーレイを生成  
2. edge‑tts で音声と WordBoundary SRT を取得  
3. FFmpeg の filter_complex を使って 1080×1920 の縦長動画に統合  
という一連の流れを実装例とともに解説します。

## 解決アーキテクチャ
```
┌───────────────┐
│ ① Pillow      │
│ 画像オーバーレイ生成 │
└───────┬───────┘
        │
┌───────▼───────┐
│ ② edge‑tts    │
│ 音声 & WordBoundary SRT 生成 │
└───────┬───────┘
        │
┌───────▼───────┐
│ ③ FFmpeg      │
│ filter_complex で 1080×1920 縦長動画に統合 │
└───────────────┘
```

- **Pillow**: テキストや図形を描画した PNG を作成し、後で FFmpeg で合成。  
- **edge‑tts**: `--word_boundary` オプションで SRT を取得。  
- **FFmpeg**: `-filter_complex` で映像・音声・字幕・オーバーレイを同時に処理。  
- **Python**: 上記をスクリプト化し、パラメータを外部化して再利用性を高める。

## 実装コード

### 1. Pillow でオーバーレイ画像を生成（Python）

```python
# overlay_generator.py
import os
from PIL import Image, ImageDraw, ImageFont

def create_overlay(text: str, output_path: str, size=(1080, 1920)):
    """
    1080x1920 の縦長画像にテキストを描画し PNG で保存
    """
    # 背景は透明に設定
    img = Image.new('RGBA', size, (0, 0, 0, 0))
    draw = ImageDraw.Draw(img)

    # フォント設定（システムフォントを使用）
    font_path = "/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf"
    font = ImageFont.truetype(font_path, 120)

    # テキストサイズ取得
    text_width, text_height = draw.textsize(text, font=font)

    # 画面中央に配置
    x = (size[0] - text_width) / 2
    y = (size[1] - text_height) / 2

    # テキスト描画（白色、影付き）
    shadow_color = (0, 0, 0, 128)
    draw.text((x+5, y+5), text, font=font, fill=shadow_color)
    draw.text((x, y), text, font=font, fill=(255, 255, 255, 255))

    # PNG で保存
    os.makedirs(os.path.dirname(output_path), exist_ok=True)
    img.save(output_path, format='PNG')
    print(f"Overlay saved: {output_path}")

if __name__ == "__main__":
    create_overlay("こんにちは！", "output/overlay.png")
```

- **ポイント**  
  - 透明背景 (`RGBA`) を使うことで、後の合成時にレイヤーとして重ねられます。  
  - フォントパスは環境に合わせて変更してください。  

### 2. edge‑tts で音声と WordBoundary SRT を取得（Python）

```python
# tts_generator.py
import subprocess
import json
import os

def synthesize(text: str, output_dir: str):
    """
    edge‑tts で音声と WordBoundary SRT を生成
    """
    os.makedirs(output_dir, exist_ok=True)
    audio_path = os.path.join(output_dir, "audio.mp3")
    srt_path = os.path.join(output_dir, "subtitles.srt")

    # edge‑tts CLI コマンド
    cmd = [
        "edge-tts",
        "--text", text,
        "--voice", "ja-JP-NanamiNeural",
        "--output", audio_path,
        "--word_boundary", srt_path
    ]

    # 実行
    subprocess.run(cmd, check=True)
    print(f"Audio saved: {audio_path}")
    print(f"SRT saved: {srt_path}")

if __name__ == "__main__":
    sample_text = "今日は天気がいいですね。"
    synthesize(sample_text, "output/tts")
```

- **ポイント**  
  - `--word_boundary` オプションで SRT を自動生成。  
  - `--voice` は日本語の音声に合わせて変更可能。  

### 3. FFmpeg で縦長動画を合成（Bash スクリプト）

```bash
#!/usr/bin/env bash
# ffmpeg_pipeline.sh
set -euo pipefail

# 変数設定
VIDEO_IN="input/scene.mp4"          # 1080x1920 でない場合はリサイズ
OVERLAY_IMG="output/overlay.png"
AUDIO_IN="output/tts/audio.mp3"
SRT_IN="output/tts/subtitles.srt"
OUTPUT="output/final_video.mp4"

# 1. 入力動画を 1080x1920 にリサイズ（必要なら）
ffmpeg -y -i "$VIDEO_IN" -vf "scale=1080:1920:force_original_aspect_ratio=decrease,pad=1080:1920:(ow-iw)/2:(oh-ih)/2" \
       -c:a copy "temp/scene_resized.mp4"

# 2. filter_complex でオーバーレイ・字幕・音声を統合
ffmpeg -y -i "temp/scene_resized.mp4" -i "$OVERLAY_IMG" -i "$AUDIO_IN" -vf \
"overlay=0:0, \
subtitles='$SRT_IN':force_style='FontName=DejaVu Sans,FontSize=48,PrimaryColour=&HFFFFFF&'" \
-c:a aac -b:a 192k -movflags +faststart "$OUTPUT"

echo "

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
