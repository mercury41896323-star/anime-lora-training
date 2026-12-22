# Development History (Conversation Handover)

この文書は過去のChatGPT相談から回収した開発・制作プロジェクトの経緯。日付は会話記録に基づく。実装の現在状態はCURRENT_STATUS.mdとコードを優先する。

## AnimeStudio
### 2026-08〜10頃
- プロジェクトを`anime-lora-training`として構築。初心者向けにWindows/PowerShellで段階的に進める方針。
- 開発優先順位としてWD14 tags auto本格化、Video Analysis Pipeline、AI Anime Studio Launcher/Dashboardを提示。
- 当初のbaseline tags autoはファイル名ベース。WD14で髪色・髪型・服装・表情等を画像内容から推定し、manual tags / rejected tagsと統合する構想。
- 動画をFFmpegでフレーム化し、キャラクター・表情・ポーズ・カメラ・ライティング・ショット構造を分析する構想。
- ComfyUIで画像生成・2秒程度の動画生成テストを実施。品質・効率面で課題を認識し、生成品質改善を重視する話し合いがあった。
- 2.5D簡易リグ、Rig JSON、ControlNet mask、Depth、Pose、透明分離レイヤーを重視。Live2D級は将来候補。
- 3D化用の入力画像セットとして正面/斜め上半身、正面/背面全身などを検討。
- テストキャラクターは黒山墨字から柊雪風へ変更する決定があった。
- 初期生成テストではsample_hiiragiが良好な再現性の基準、sample_chiyokoは良好、sample_yonagiは文字/透かし課題、sample_akiraはデータ/Caption品質課題として記録された（当時のテスト結果）。
- 動画分割専用のPython GUIツールを希望。PySceneDetect 0.7.1で32 scenes / 2160 frames / 平均約2.8秒の検出結果を確認。threshold 30を好み、短すぎるclip・長い残り・黒画面/フェードのみのclipを減らしたい。
- 開発環境の過去記録: Windows、VS Code日本語化、venv Python 3.10.11、RTX 3050、PyTorch 2.6.0+cu124、CUDA 12.4。sd-scriptsの過去パスは`C:\tools\sd-scripts`。

### 2026-12
- GitHub READMEの現状はPhase 7 Edit/Timelineが仕上げ段階。動画からCharacter Master/2.5D制御までの工程、Clean Frame review、領域別dataset、trainer、Timeline handoff等が記載されている。
- 2026-12-21頃、Wan 2.2を動画生成候補として相談。A:画像→動画、B:テキスト/参考画像→シーン生成の両方式を採用し、AnimeStudio内で切替可能にする方針を選択。
- RTX 3050で安全に動作する設計を要求。モデルを必要時だけ読み込み、低VRAM設定、実行前のGPU/VRAM/温度/メモリ確認、解像度・フレーム数・同時生成制限、異常時停止を重視。
- これらWan 2.2の希望は現時点で設計意図。GitHub mainでの実装確認は未了。

## 制作プロジェクト / キャラクター制作（AnimeStudio関連）
- Actors PV: オリジナルキャラクター企画。アクタージュへのオマージュ要素、氷菓/KyoAni系の画作りを参考にしたい意向。
- PVは台詞・ナレーションなし、音楽と効果音中心。目→感情/アクションmontage→目の構成、動→静（10秒以内）→動→TITLE。
- 音楽案: SUNO v4.5all、90秒、女性ボーカル、アニソン×J-Rock、アップテンポ、ギター/ピアノ/ドラム。
- 夜凪景: 長い濃紺〜黒のウェーブ髪、アホ毛1本、深い紺の星空の瞳、セーラー服、紺襟、えんじ色リボン、紺スカート。dataset 01–70の検討記録。
- 星アキラ: 16:9から3:4の年上高校生方向への調整履歴。
- 黒山墨字: 中央分けの髪型へリセット調整を試行。
- 柊雪風: 今後のテスト対象として黒山墨字の代わりに使用する方針。
- 秒針/フィルム送り/シャッター等のアナログSEはActors PV素材調達段階で検討する。

## 注意
- この文書の古い優先順位・テスト結果は履歴であり、現在の実装状況や最新の優先順位を上書きしない。
- 会話に出た製品名・モデル名は、名称の誤記や仕様変更の可能性を調べてから実装判断する。
