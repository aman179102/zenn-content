---
title: "PythonとFFmpegで縦型ショート動画を自動生成する完全パイプライン"
emoji: "🎬"
type: "tech"
topics: ["ffmpeg", "python", "automation", "video", "ai"]
published: true
---

## 背景と課題

近年、TikTokやInstagram Reels などの縦型ショート動画が急速に普及しています。  
そのため、動画制作の自動化はマーケティング担当者やクリエイターにとって必須のスキルとなりました。  
しかし、縦型（1080×1920）動画を作る際に直面する主な課題は次の通りです。

1. **画像・テキストのレイアウト**  
   画面上に複数のテキストやロゴを配置し、かつ縦長に合わせて自動でレイアウトを調整する必要があります。  
2. **字幕の生成**  
   音声合成（edge‑tts など）で生成した音声に対して、WordBoundary 情報を利用した SRT ファイルを自動で作成することが求められます。  
3. **動画合成**  
   画像・字幕・音声を組み合わせ、最終的に1080×1920 の MP4 を出力するために FFmpeg の `filter_complex` を正しく構築する必要があります。  

これらを手作業で行うと時間がかかり、ミスも発生しやすいです。そこで、Python スクリプトと FFmpeg を組み合わせた完全自動化パイプラインを構築します。

## 解決アーキテクチャ

```
┌─────────────────────┐
│ ① 画像・テキスト生成 │
│   (Pillow + Jinja2) │
└─────────────┬───────┘
              │
              ▼
┌─────────────────────┐
│ ② 音声合成 & SRT生成 │
│   (edge‑tts + WordBoundary) │
└─────────────┬───────┘
              │
              ▼
┌─────────────────────┐
│ ③ FFmpeg で動画合成 │
│   (filter_complex) │
└─────────────────────┘
```

1. **画像・テキスト生成**  
   Pillow でベース画像を作成し、Jinja2 テンプレートでテキストを動的に配置します。  
2. **音声合成 & SRT生成**  
   edge‑tts で音声を合成し、`WordBoundary` イベントを取得して SRT を作成します。  
3. **FFmpeg で動画合成**  
   `filter_complex` を使い、画像、音声、字幕を縦型に合わせて結合します。  

## 実装コード

### ① Pillow で縦型画像とテキストオーバーレイを作成

```python
# image_generator.py
import os
from PIL import Image, ImageDraw, ImageFont

# 1080x1920 のベース画像を作成
BASE_W, BASE_H = 1080, 1920
bg_color = (30, 30, 30)  # ダークグレー

def create_base_image(path: str):
    img = Image.new('RGB', (BASE_W, BASE_H), bg_color)
    img.save(path)

# テキストをオーバーレイ
def overlay_text(img_path: str, text: str, output_path: str):
    img = Image.open(img_path).convert('RGBA')
    draw = ImageDraw.Draw(img)

    # フォント設定（システムフォントを使用）
    font_path = "/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf"
    font_size = 120
    font = ImageFont.truetype(font_path, font_size)

    # テキストのサイズ取得
    w, h = draw.textsize(text, font=font)
    # 画面中央に配置
    x = (BASE_W - w) / 2
    y = (BASE_H - h) / 2

    # テキスト描画（白文字、黒縁）
    draw.text((x, y), text, font=font, fill=(255, 255, 255))
    img.save(output_path)

if __name__ == "__main__":
    os.makedirs("output", exist_ok=True)
    base_path = "output/base.png"
    create_base_image(base_path)
    overlay_text(base_path, "こんにちは、世界！", "output/overlay.png")
```

### ② edge‑tts で音声合成と WordBoundary から SRT を生成

```bash
# generate_speech_and_srt.sh
#!/usr/bin/env bash
set -euo pipefail

TEXT="こんにちは、世界！ これは自動生成された字幕です。"
OUTPUT_DIR="output"
mkdir -p "$OUTPUT_DIR"

# edge‑tts で音声合成
edge-tts --text "$TEXT" --voice "ja-JP-NanamiNeural" \
  --output "$OUTPUT_DIR/audio.wav"

# WordBoundary を取得して SRT を作成
edge-tts --text "$TEXT" --voice "ja-JP-NanamiNeural" \
  --output "$OUTPUT_DIR/audio.wav" \
  --write-word-boundary "$OUTPUT_DIR/word_boundary.json"

# SRT 生成スクリプト
python3 - <<'PY'
import json, sys, os
from pathlib import Path

wb_path = Path('output/word_boundary.json')
srt_path = Path('output/subtitle.srt')

with open(wb_path) as f:
    data = json.load(f)

entries = []
for i, word in enumerate(data['WordBoundary']):
    start = word['Offset'] / 1000  # ms to s
    duration = word['Duration'] / 1000
    end = start + duration
    entries.append((i+1, start, end, word['Text']))

with open(srt_path, 'w', encoding='utf-8') as f:
    for idx, start, end, text in entries:
        f.write(f"{idx}\n")
        f.write(f"{format_time(start)} --> {format_time(end)}\n")
        f.write(f"{text}\n\n")

def format_time(seconds):
    hrs = int(seconds // 3600)
    mins = int((seconds % 3600) // 60)
    secs = int(seconds % 60)
    ms = int((seconds - int(seconds)) * 1000)
    return f"{hrs:02}:{mins:02}:{secs:02},{ms:03}"
PY
```

> **ポイント**  
> * `edge-tts` の `--write-word-boundary` オプションで取得した JSON を利用して SRT を作成しています。  
> * SRT のタイムスタンプは `format_time` で `HH:

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
