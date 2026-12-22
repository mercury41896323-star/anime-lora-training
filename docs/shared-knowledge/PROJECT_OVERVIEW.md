# AnimeStudio Project Overview

最終更新: 2026-12-23
Repository: https://github.com/mercury41896323-star/anime-lora-training
Default branch: main

## 1. 目的
AI Anime Studioは、アニメ映像・画像からキャラクター、画面構成、カメラ、ライティング、動き、タイミング等の情報を整理し、再利用可能な素材・manifestとして蓄積して、画像生成・動画生成・編集へつなぐ制作支援環境。

単なる動画生成ラッパーではなく、CharacterProfile、Asset、Dataset、Training、LoRA、Shot、Generation、Video、EditTimeline等の共通データを中心に複数ツールを統合する。

## 2. 基本方針
- WindowsローカルPCで段階的に動かす。
- RTX 3050 6GB VRAMを主要な制約として設計する。
- 低VRAM・低負荷のCPU処理から検証し、GPU処理は必要な段階だけ行う。
- キャラクターの一貫性、映像表現の再現性、制作素材の再利用性を重視する。
- 自動処理と人間の判断を分離する。Character Sheet、Clean Frame、2.5D Rig、学習素材利用権は人間が確認する。
- まず小さく動くプロトタイプを作り、検証後に拡張する。

## 3. 想定・確認済み環境
### プロジェクトの主対象
- OS: Windows
- GPU: NVIDIA GeForce RTX 3050 6GB VRAM
- Python: 3.10以上（過去のローカル環境ではvenv Python 3.10.11）
- 画像生成: Stable Diffusion 1.5を基準候補
- UI/Workflow: ComfyUI
- LoRA学習: Kohya_ss / sd-scripts
- 動画・画像処理: FFmpeg / OpenCV / PySceneDetect
- タグ付け: WD14 provider
- 編集連携: Unity Timeline、FFmpeg export等

### 過去に確認されたローカル開発環境（再確認が必要）
- Windows作業フォルダ: `C:\Users\pfsgs\Documents\anime-lora-training-main`
- sd-scripts: `C:\tools\sd-scripts`
- Python venv: 3.10.11
- PyTorch: 2.6.0+cu124
- CUDA: 12.4
- GPU: RTX 3050
これらは過去の会話時点の情報であり、現在のPC状態・パス・バージョンを保証しない。

## 4. 大きな構成
- Asset / Character Manager: 素材登録とCharacterProfile管理
- Tagger: baseline / WD14 / manual tagsを統合
- Dataset Builder: clean frameや領域別datasetを作成
- Training: readiness、Kohya config、実行・診断
- 2.5D Character: Character Master、2.5D Definition、Simple 2.5D Rig
- Generation: ComfyUI workflow export、LoRA/ControlNet/IPAdapter等の参照
- Video Analysis: 動画取込、frame/shot抽出、clean-frame review、領域別dataset
- Storyboard / ShotEditor: Shot単位の制作管理
- Phase 6 cues: voice / lip-sync / SFX / motion cue台帳
- Edit / Timeline: EditTimeline manifest、revision保護、FFmpeg export、Unity handoff
- Status Dashboard: 環境・キャラクター・生成・学習・Timeline readinessの確認

## 5. 主要データの考え方
CharacterProfileをキャラクター情報の入口とし、Asset・Tag・Dataset・Training・LoRA・2.5D Definition等をmanifest/JSONで結びつける。UIや外部ツールはこのデータを読み書きするアダプターとして扱う。

## 6. 動画生成の将来方針
ユーザーはWan 2.2をAnimeStudioの動画生成候補として検討し、次の2方式を両方採用して切替可能にする方針を選択した。
- A: 画像から動画を生成する方式（image-to-video）
- B: テキストや参考画像からシーンを生成する方式（正確なモデル仕様を確認して確定）

これは設計方針・採用希望であり、mainブランチに実装済みであることを意味しない。RTX 3050 6GBでの実行可能性、量子化/CPU offload/解像度/フレーム数/時間、モデルの実ライセンスと必要メモリを調査し、安全な実装計画を立てる。高負荷モデルの実行は明示承認を得る。

## 7. この資料の読み方
- `CURRENT_STATUS.md`: GitHub上で確認した実装状況と未統合PR
- `DESIGN_DECISIONS.md`: 採用した設計原則と保留事項
- `DEVELOPMENT_HISTORY.md`: 会話から回収した開発経緯
- `TODO.md`: 次の作業候補と優先順位
- `CHATGPT_HANDOVER.md`: Claude Codeが最初に読む引き継ぎ指示
