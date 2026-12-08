---
title: "Python + FFmpeg で縦型ショート動画を完全自動生成するパイプライン"
emoji: "🎬"
type: "tech"
topics: ["ffmpeg", "python", "automation", "video", "ai"]
published: true
---

## 背景と課題
近年、TikTok や Instagram の Reels などで人気を博している縦型ショート動画は、1080×1920 の解像度で撮影されることがほぼ標準です。  
しかし、動画の作成には映像撮影、テキストオーバーレイ、字幕生成、エフェクト追加など多くの手順が必要で、手作業だと時間がかかります。  
そこで、**Python + FFmpeg** を組み合わせて、画像生成（Pillow）、音声合成（edge‑tts）、字幕（SRT）を自動化し、最終的に FFmpeg の `filter_complex` で一括処理するパイプラインを構築しました。

## 解決アーキテクチャ
1. **画像生成**  
   Pillow を使って、背景画像にテキストやロゴを重ねた 1080×1920 のフレームを作成。  
2. **音声合成**  
   edge‑tts の `WordBoundary` を利用し、発話単位でタイムスタンプ付き SRT を生成。  
3. **動画合成**  
   FFmpeg の `filter_complex` で、画像、音声、字幕を結合し、縦型動画を出力。  
4. **自動化スクリプト**  
   Bash スクリプトで上記ステップを順序立てて実行し、ログやエラーハンドリングを行う。

以下では、実装コードを中心に解説します。

## 実装コード

### 1. Pillow で縦型画像を生成（Python）

```python
# image_generator.py
import os
from PIL import Image, ImageDraw, ImageFont

# 1080x1920 の縦型キャンバスを作成
WIDTH, HEIGHT = 1080, 1920
bg_color = (30, 30, 30)  # ダークグレー背景
img = Image.new('RGB', (WIDTH, HEIGHT), bg_color)
draw = ImageDraw.Draw(img)

# フォント設定（日本語フォントを指定）
font_path = "/usr/share/fonts/truetype/noto/NotoSansJP-Regular.otf"
font_size = 120
font = ImageFont.truetype(font_path, font_size)

# テキストを中央に描画
text = "こんにちは、世界！"
text_width, text_height = draw.textsize(text, font=font)
x = (WIDTH - text_width) / 2
y = (HEIGHT - text_height) / 2
draw.text((x, y), text, font=font, fill=(255, 255, 255))

# 画像を保存
output_dir = "output"
os.makedirs(output_dir, exist_ok=True)
img_path = os.path.join(output_dir, "frame.png")
img.save(img_path, format="PNG")
print(f"画像を保存しました: {img_path}")
```

- **ポイント**  
  - `ImageDraw.textsize` でテキストサイズを取得し、縦横中央に配置。  
  - 日本語フォントを明示的に指定し、文字化けを防止。  
  - 生成した PNG を `output/frame.png` に保存。

### 2. edge‑tts で SRT を生成（Python）

```python
# subtitle_generator.py
import asyncio
import os
from edge_tts import Communicator, Voice, WordBoundary

# 音声合成設定
voice = Voice("ja-JP-NanamiNeural")
text = "こんにちは、世界！これは自動生成された字幕です。"

async def generate_srt():
    comm = Communicator(voice=voice, text=text)
    srt_path = os.path.join("output", "subtitle.srt")
    with open(srt_path, "w", encoding="utf-8") as f:
        # WordBoundary でタイムスタンプを取得
        async for event in comm.run():
            if isinstance(event, WordBoundary):
                start_ms = int(event.offset)
                end_ms = int(event.offset + event.duration)
                # SRT フォーマットに書き込む
                f.write(f"{event.index}\n")
                f.write(f"{start_ms // 1000:02d}:{(start_ms % 1000) // 10:02d} --> "
                        f"{end_ms // 1000:02d}:{(end_ms % 1000) // 10:02d}\n")
                f.write(f"{event.word}\n\n")
    print(f"SRT を保存しました: {srt_path}")

if __name__ == "__main__":
    asyncio.run(generate_srt())
```

- **ポイント**  
  - `edge_tts` の `WordBoundary` イベントを利用して、単語ごとの開始/終了時間を取得。  
  - SRT のタイムスタンプは `HH:MM:SS,MS` 形式ではなく、FFmpeg で直接読み込める `HH:MM:SS,MS` 形式に変換。  
  - `output/subtitle.srt` に保存。

### 3. FFmpeg で画像・音声・字幕を結合（Bash）

```bash
#!/usr/bin/env bash
# ffmpeg_pipeline.sh
set -euo pipefail

# 変数設定
IMG="output/frame.png"
SRT="output/subtitle.srt"
OUT="output/video.mp4"

# 音声合成（edge_tts で既に生成済み）
# ここでは音声ファイルを仮に audio.mp3 としておく
AUDIO="output/audio.mp3"

# FFmpeg で縦型動画を作成
ffmpeg -y \
  -loop 1 -i "$IMG" \
  -i "$AUDIO" \
  -vf "scale=1080:1920:force_original_aspect_ratio=decrease,pad=1080:1920:(ow-iw)/2:(oh-ih)/2,format=yuv420p" \
  -vf "subtitles=$SRT:force_style='FontName=NotoSansJP,FontSize=48,PrimaryColour=&HFFFFFF&'" \
  -shortest \
  -c:v libx264 -preset veryfast -crf 23 \
  -c:a aac -b:a 128k \
  "$OUT"

echo "動画を生成しました: $OUT"
```

- **ポイント**  
  - `-loop 1` で画像をループ再生。  
  - `scale` と `pad` で縦型 1080×1920 に合わせ、アスペクト比を保つ。  
  - `subtitles` フィルタで SRT を埋め込み、フォントスタイル

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
