---
title: "Python + FFmpeg で縦型ショート動画を完全自動生成するパイプライン"
emoji: "🎬"
type: "tech"
topics: ["ffmpeg", "python", "automation", "video", "ai"]
published: true
---

## 背景と課題
近年、TikTok や Instagram のリールなどで人気を集めている縦型ショート動画は、1080×1920 の解像度で撮影・配信されることがほぼ標準です。  
しかし、コンテンツ制作においては以下のような課題が存在します。

| 課題 | 具体例 |
|------|--------|
| **自動化の難しさ** | 画像や短い映像を縦型に合わせてリサイズし、テキストオーバーレイや字幕を入れる作業が手作業で多く、時間がかかる。 |
| **字幕の同期** | TTS で生成した音声に合わせて字幕を正確に同期させるには、WordBoundary 情報を SRT に変換する必要がある。 |
| **パイプラインの複雑さ** | Pillow で画像を加工し、ffmpeg で動画合成、edge-tts で音声・字幕生成を連携させると、スクリプトが煩雑になる。 |

本記事では、Python と FFmpeg を組み合わせて、**画像・音声・字幕を自動で縦型動画に統合**するパイプラインを構築する方法を解説します。  
実装例では、Pillow でロゴやテキストをオーバーレイし、edge-tts で生成した音声に WordBoundary を付与した SRT を ffmpeg で組み込みます。

---

## 解決アーキテクチャ
以下の 4 つの主要コンポーネントで構成されます。

1. **画像/映像の前処理**  
   Pillow を使い、1080×1920 へリサイズ・パディングし、必要に応じてロゴやテキストをオーバーレイします。

2. **音声合成**  
   edge-tts を利用して、指定したテキストを音声ファイル（MP3）に変換します。  
   同時に、`WordBoundary` イベントを取得し、SRT 形式に変換します。

3. **動画合成**  
   FFmpeg の `filter_complex` を使い、画像・音声・SRT を統合します。  
   `overlay`, `scale`, `pad`, `subtitles` フィルタを組み合わせて、縦型動画を生成します。

4. **パイプライン自動化**  
   Bash スクリプトで上記処理を順序立てて実行し、最終的に `output.mp4` を出力します。

以下に、実際のコード例を示します。

---

## 実装コード

### 1. Pillow で画像を縦型にリサイズ＆オーバーレイ（Python）

```python
# image_preprocess.py
import os
from PIL import Image, ImageDraw, ImageFont

# 入力画像パス
INPUT_IMG = "input.jpg"
# 出力画像パス
OUTPUT_IMG = "processed.png"

# 1080x1920 へリサイズし、縦長に合わせてパディング
def resize_and_pad(img_path: str, target_size=(1080, 1920)):
    img = Image.open(img_path).convert("RGBA")
    w, h = img.size
    target_w, target_h = target_size

    # アスペクト比を保ったままリサイズ
    ratio = min(target_w / w, target_h / h)
    new_w, new_h = int(w * ratio), int(h * ratio)
    img = img.resize((new_w, new_h), Image.LANCZOS)

    # パディング
    background = Image.new("RGBA", target_size, (0, 0, 0, 255))
    offset = ((target_w - new_w) // 2, (target_h - new_h) // 2)
    background.paste(img, offset, img)
    return background

# テキストオーバーレイ
def add_text(img, text="こんにちは", font_path="NotoSansJP-Regular.otf", font_size=80):
    draw = ImageDraw.Draw(img)
    font = ImageFont.truetype(font_path, font_size)
    text_w, text_h = draw.textsize(text, font=font)
    # 画面下部中央に配置
    position = ((img.width - text_w) // 2, img.height - text_h - 50)
    draw.text(position, text, font=font, fill=(255, 255, 255, 255))
    return img

if __name__ == "__main__":
    img = resize_and_pad(INPUT_IMG)
    img = add_text(img, text="Python + FFmpeg で動画生成")
    img.save(OUTPUT_IMG, format="PNG")
    print(f"Processed image saved to {OUTPUT_IMG}")
```

> **ポイント**  
> * `Image.LANCZOS` を使うことで高品質なリサイズが可能。  
> * `RGBA` で作業し、後で FFmpeg で透明度を扱えるようにしている。

---

### 2. edge-tts で音声合成＆WordBoundary SRT 生成（Python）

```python
# tts_to_srt.py
import asyncio
import json
import subprocess
from pathlib import Path

# edge-tts のインストール: pip install edge-tts
import edge_tts

# テキストと音声出力設定
TEXT = "こんにちは、Python と FFmpeg を使って縦型動画を作ります。"
OUTPUT_MP3 = "audio.mp3"
OUTPUT_SRT = "subtitles.srt"

async def main():
    communicate = edge

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
