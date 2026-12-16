---
title: "Python＋FFmpegで縦型ショート動画を完全自動生成するパイプライン"
emoji: "🎬"
type: "tech"
topics: ["ffmpeg", "python", "automation", "video", "ai"]
published: true
---

## 背景と課題
近年、TikTokやInstagram Reels などの縦型ショート動画が急速に普及しています。  
動画制作を自動化したいと考えると、以下のような課題が浮上します。

| 課題 | 詳細 |
|------|------|
| **解像度の統一** | 1080x1920 の縦型解像度に合わせた映像を作成し、横長の素材をリサイズする必要がある。 |
| **テキストオーバーレイ** | 画像や動画にテキストを重ねる際、フォントや配置を自動で決定したい。 |
| **字幕生成** | 音声から自動で SRT を作成し、WordBoundary で正確にタイムスタンプを付与したい。 |
| **パイプラインの統合** | 画像生成 → 音声→字幕 → 動画合成 の一連の処理をシームレスに結合したい。 |

## 解決アーキテクチャ
以下の 4 つのコンポーネントで構成します。

1. **Pillow** で 1080x1920 のベース画像を生成し、テキストを重ねる。  
2. **edge-tts** で音声合成し、`WordBoundary` イベントを利用して SRT を自動生成。  
3. **FFmpeg** の `filter_complex` を使い、画像・音声・字幕を 1 本の動画に統合。  
4. **Bash** スクリプトで上記を順序立てて実行し、パイプラインを完結させる。

### 主要なフロー
```
テキスト → Pillow で画像生成
音声 → edge-tts で音声ファイルと SRT 生成
画像＋音声＋SRT → FFmpeg filter_complex で 1080x1920 動画生成
```

## 実装コード

### 1. Pillow で縦型画像を生成（Python）

```python
# overlay_generator.py
import os
from PIL import Image, ImageDraw, ImageFont

# 1080x1920 の縦型キャンバスを作成
WIDTH, HEIGHT = 1080, 1920
bg_color = (30, 30, 30)  # ダークグレー
image = Image.new('RGB', (WIDTH, HEIGHT), bg_color)

draw = ImageDraw.Draw(image)

# フォント設定（日本語フォントを指定）
font_path = "/usr/share/fonts/truetype/noto/NotoSansJP-Regular.otf"
font_size = 120
font = ImageFont.truetype(font_path, font_size)

# テキスト配置
text = "こんにちは、世界！"
text_width, text_height = draw.textsize(text, font=font)
x = (WIDTH - text_width) // 2
y = (HEIGHT - text_height) // 2

# テキスト描画
draw.text((x, y), text, font=font, fill=(255, 255, 255))

# 画像を保存
output_dir = "output"
os.makedirs(output_dir, exist_ok=True)
image_path = os.path.join(output_dir, "overlay.png")
image.save(image_path, format="PNG")
print(f"Overlay image saved to {image_path}")
```

> **ポイント**  
> * `ImageFont.truetype` で日本語フォントを指定。  
> * 文字列の幅・高さを取得し、中央揃えにする。  
> * PNG で保存するとアルファチャンネルを保持できるので、後の合成で透明度を調整可能。

### 2. edge-tts で音声と SRT を生成（Python）

```python
# tts_and_srt.py
import asyncio
import os
from edge_tts import Communicator, Voice, WordBoundary

async def main():
    # 音声合成設定
    text = "こんにちは、世界！ 今日は素晴らしい日です。"
    voice = Voice("ja-JP-NanamiNeural")  # 日本語音声
    output_dir = "output"
    os.makedirs(output_dir, exist_ok=True)

    # 音声ファイルパス
    audio_path = os.path.join(output_dir, "speech.mp3")
    # SRT ファイルパス
    srt_path = os.path.join(output_dir, "subtitles.srt")

    # Communicator で音声合成
    communicator = Communicator(voice=voice, text=text)
    await communicator.save(audio_path)

    # WordBoundary でタイムスタンプを取得
    word_boundaries = []
    async for event in communicator:
        if isinstance(event, WordBoundary):
            word_boundaries.append(event)

    # SRT 生成
    with open(srt_path, "w", encoding="utf-8") as f:
        for idx, wb in enumerate(word_boundaries, start=1):
            start_ms = int(wb.offset)
            end_ms = int(wb.offset + wb.duration)
            start = f"{start_ms//3600000:02}:{(start_ms//60000)%60:02}:{(start_ms//1000)%60:02},{start_ms%1000:03}"
            end = f"{end_ms//3600000:02}:{(end_ms//60000)%60:02}:{(end_ms//1000)%60:02},{end_ms%1000:03}"
            f.write(f"{idx}\n{start} --> {end}\n{wb.text}\n\n")

    print(f"Audio saved to {audio_path}")
    print(f"SRT saved to {srt_path}")

if __name__ == "__main__":
    asyncio.run(main())
```

> **ポイント**  
> * `edge-tts` の `WordBoundary` イベントを利用して、単語ごとの開始/終了時間を取得。  
> * SRT のタイムスタンプは `HH:MM:SS,ms` 形式で書き出す。  
> * `Communicator.save()` で音声ファイルを直接保存できる。

### 3. FFmpeg で画像・音声・字幕を合成（Bash）

```bash
#!/usr/bin/env bash
# ffmpeg_pipeline.sh
set -euo pipefail

# 変数設定
OVERLAY_IMG="output/overlay.png"
AUDIO_FILE="output/speech.mp3"
SRT_FILE="output/subtitles.srt"
OUTPUT_VIDEO="output/final_video.mp4"

# FFmpeg コ

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
