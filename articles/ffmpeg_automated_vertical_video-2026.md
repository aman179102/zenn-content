---
title: "Python + FFmpeg で縦型ショート動画を完全自動生成するパイプライン"
emoji: "🎬"
type: "tech"
topics: ["ffmpeg", "python", "automation", "video", "ai"]
published: true
---

## 背景と課題

近年、TikTok や Instagram Reels などの縦型ショート動画が急速に拡大しています。  
そのため、1 本の映像を **1080×1920** の縦長フォーマットに自動で変換し、  
テキストオーバーレイや字幕を付与するワークフローが求められています。

主な課題は次の通りです。

| 課題 | 具体例 |
|------|--------|
| **映像のリサイズとアスペクト比保持** | 横長の 1920×1080 を縦長に変換する際、黒帯を入れずにトリミングしたい |
| **字幕の自動生成** | 音声認識ではなく、テキストを入力して WordBoundary を含む SRT を作成したい |
| **画像オーバーレイ** | 背景画像やロゴを縦長に合わせて配置し、テキストと合わせて合成したい |
| **パイプラインの自動化** | 複数のツール（Python, Pillow, edge-tts, FFmpeg）を連携させ、CLI から一括実行したい |

## 解決アーキテクチャ

以下の 4 つの主要コンポーネントで構成します。

1. **Python スクリプト**  
   - `edge-tts` を呼び出して WordBoundary を含む SRT を生成  
   - `Pillow` でオーバーレイ画像を作成（ロゴ・テキスト）  
2. **Bash スクリプト**  
   - 上記 Python スクリプトを順次実行  
   - FFmpeg の `filter_complex` を構築し、映像・音声・字幕・画像を合成  
3. **FFmpeg**  
   - `scale`、`crop`、`overlay`、`subtitles` フィルタを組み合わせて 1080×1920 の縦長動画を生成  
4. **エラーハンドリング**  
   - 失敗時にログを残し、再実行可能にする

## 実装コード

### 1. `generate_srt.py` – edge-tts で WordBoundary を含む SRT を作成

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

"""
edge-tts を使ってテキストから WordBoundary を含む SRT を生成します。
"""

import sys
import asyncio
from pathlib import Path
from edge_tts import Communicator, AudioConfig, SrtConfig

async def main(text: str, output: Path):
    # edge-tts の設定
    comm = Communicator()
    comm.set_language("ja-JP")          # 日本語
    comm.set_voice("ja-JP-NanamiNeural")  # 好みの音声に変更可

    # SRT の設定
    srt_cfg = SrtConfig(
        word_boundary=True,            # WordBoundary を有効化
        word_boundary_interval=0.1,    # 0.1 秒ごとに区切り
    )

    # 音声合成 + SRT 生成
    await comm.synthesize(
        text,
        audio_config=AudioConfig(output=output.with_suffix(".wav")),
        srt_config=srt_cfg,
        srt_output=output,
    )
    print(f"SRT と音声を生成しました: {output}")

if __name__ == "__main__":
    if len(sys.argv) != 3:
        print("Usage: generate_srt.py <text> <output.srt>")
        sys.exit(1)

    text = sys.argv[1]
    output_path = Path(sys.argv[2])
    asyncio.run(main(text, output_path))
```

> **ポイント**  
> * `word_boundary=True` で WordBoundary が付いた SRT が出力されます。  
> * `srt_config.word_boundary_interval` を調整すると、単語ごとのタイミングを細かく制御できます。

---

### 2. `create_overlay.py` – Pillow で縦長オーバーレイ画像を生成

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

"""
Pillow を使って 1080×1920 の縦長オーバーレイ画像を作成します。
ロゴとタイトルテキストを配置します。
"""

from pathlib import Path
from PIL import Image, ImageDraw, ImageFont

def create_overlay(
    width: int,
    height: int,
    logo_path: Path,
    title: str,
    output_path: Path,
):
    # 背景は透明
    overlay = Image.new("RGBA", (width, height), (0, 0, 0, 0))
    draw = ImageDraw.Draw(overlay)

    # ロゴ読み込み
    logo = Image.open(logo_path).convert("RGBA")
    logo_w, logo_h = logo.size
    # 画面上部に配置
    overlay.paste(logo, (int((width - logo_w) / 2), 50), logo)

    # フォント設定（システムフォントを指定）
    font = ImageFont.truetype("NotoSansJP-Regular.otf", 80)
    text_w, text_h = draw.textsize(title, font=font)
    # タイトルはロゴ下に配置
    draw.text(
        ((width - text_w) / 2, 50 + logo_h + 30),
        title,
        font=font,
        fill=(255, 255, 255, 255),
    )

    # 透明 PNG として保存
    overlay.save(output_path, "PNG")
    print(f"Overlay 画像を生成: {output_path}")

if __name__ == "__main__":
    import argparse

    parser = argparse.ArgumentParser(description="縦長オーバーレイ画像生成")
    parser.add_argument("--logo", required=True, help="ロゴ画像パス")
    parser.add_argument("--title", required=True, help="タイトル文字列")

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
