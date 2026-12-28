---
title: "Python + FFmpeg で縦型ショート動画を完全自動生成するパイプライン"
emoji: "🎬"
type: "tech"
topics: ["ffmpeg", "python", "automation", "video", "ai"]
published: true
---

## 背景と課題
近年、TikTok や Instagram Reels などの縦型ショート動画が急速に拡大しています。  
そのため、動画制作の自動化が求められる場面が増えてきました。  
しかし、縦型動画は 1080×1920 の解像度で、テキストオーバーレイや字幕を正確に配置する必要があります。  
さらに、音声合成で生成した SRT ファイルを使い、字幕を自動で同期させることも重要です。  

主な課題は次の通りです。

1. **画像オーバーレイ**：Pillow でテキストやロゴを縦長レイアウトに合わせて描画。  
2. **字幕同期**：edge‑tts の WordBoundary 出力を SRT に変換し、正確なタイミングで表示。  
3. **FFmpeg の filter_complex**：複数の入力（映像、オーバーレイ画像、字幕）を組み合わせ、縦型にリサイズ。  
4. **パイプラインの自動化**：Python から Bash スクリプトへ、またはすべて Python で実行できる構成。  

## 解決アーキテクチャ
以下のような構成で実装します。

```
┌───────────────┐
│ ① 画像生成 (Pillow) │
└─────┬─────────┘
      │
┌─────▼─────────┐
│ ② SRT 生成 (edge‑tts) │
└─────┬─────────┘
      │
┌─────▼─────────┐
│ ③ FFmpeg で合成 │
└─────┬─────────┘
      │
┌─────▼─────────┐
│ ④ 出力動画 (1080x1920) │
└────────────────┘
```

- **画像生成**：Pillow でタイトル・サブタイトル・ロゴを縦長に配置し、PNG で保存。  
- **SRT 生成**：edge‑tts の WordBoundary JSON をパースし、`start` と `end` をミリ秒単位で計算。  
- **FFmpeg 合成**：`filter_complex` で `scale`, `overlay`, `subtitles` を組み合わせ、縦型にリサイズ。  
- **自動化**：Python で全工程を呼び出し、必要に応じて Bash スクリプトで FFmpeg を実行。

## 実装コード

### 1. Pillow で縦型オーバーレイ画像を作成

```python
# overlay_generator.py
import os
from PIL import Image, ImageDraw, ImageFont

# 1080x1920 の縦長キャンバスを作成
WIDTH, HEIGHT = 1080, 1920
bg_color = (255, 255, 255)  # 白背景
image = Image.new('RGBA', (WIDTH, HEIGHT), bg_color)
draw = ImageDraw.Draw(image)

# フォント設定（日本語対応）
font_path = "/usr/share/fonts/truetype/noto/NotoSansJP-Regular.otf"
title_font = ImageFont.truetype(font_path, 120)
subtitle_font = ImageFont.truetype(font_path, 80)

# テキスト配置
title = "縦型ショート動画"
subtitle = "Python + FFmpeg で自動生成"
draw.text((50, 200), title, font=title_font, fill=(0, 0, 0))
draw.text((50, 350), subtitle, font=subtitle_font, fill=(100, 100, 100))

# ロゴを左下に配置（任意）
logo = Image.open("logo.png").convert("RGBA")
logo = logo.resize((200, 200))
image.paste(logo, (WIDTH - 250, HEIGHT - 250), logo)

# 画像を PNG で保存
output_path = "overlay.png"
image.save(output_path, format="PNG")
print(f"Overlay image saved to {output_path}")
```

> **ポイント**  
> - `ImageFont.truetype` で日本語フォントを指定。  
> - `overlay.png` はアルファチャンネル付きで保存し、FFmpeg の `overlay` フィルタで透明度を保ちます。

### 2. edge‑tts で生成した WordBoundary を SRT に変換

```python
# srt_generator.py
import json
import subprocess
import sys
from pathlib import Path

def generate_srt(json_path: Path, srt_path: Path):
    with open(json_path, "r", encoding="utf-8") as f:
        data = json.load(f)

    # WordBoundary は start, end をミリ秒で返す
    words = data["WordBoundary"]
    with open(srt_path, "w", encoding="utf-8") as out:
        for i, w in enumerate(words, start=1):
            start_ms = int(w["start"])
            end_ms = int(w["end"])
            text = w["word"]

            # SRT タイムスタンプ形式
            def ms_to_srt(ms):
                h = ms // 3600000
                m = (ms % 3600000) // 60000
                s = (ms % 60000) // 1000
                ms2 = ms % 1000
                return f"{h:02}:{m:02}:{s:02},{ms2:03}"

            out.write(f"{i}\n")
            out.write(f"{ms_to_srt(start_ms)} --> {ms_to_srt(end_ms)}\n")
            out.write(f"{text}\n\n")

    print(f"SRT file generated: {srt_path}")

if __name__ == "__main__":
    # edge‑tts で生成した JSON を引数で渡す
    json_file = Path(sys.argv[1])
    srt_file = Path(sys.argv[2])
    generate_srt(json_file, srt_file)
```

> **ポイント**  
> - `edge‑tts` の `WordBoundary` は JSON で出力されるため、Python で簡単にパース。  
> - SRT タイムスタンプは `HH:MM:SS,mmm` 形式に変換。

### 3. Bash スクリプトで FFmpeg を実行

```bash
#!/usr/bin/env bash
# ffmpeg_pipeline.sh

set -euo pipefail

# 入力映像（縦型にリサイズ済み）
INPUT_VIDEO="input.mp4"

# 生成したオーバーレイ画像と SRT
OVERLAY_IMG="overlay.png"
SUBS_SRT="subtitles.srt"

# 出力動画
OUTPUT_VIDEO="final_output.mp4"

# FFmpeg filter_complex
# 1) 1080x1920 にスケール
# 2) overlay で PNG を合成
# 3) subtitles で SRT を表示
ffmpeg -y -

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
