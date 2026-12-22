# AnimeStudio 統合引き継ぎ資料

最終更新: 2026-12-23
対象: ChatGPT / Claude Code / Windows PC
Repository: https://github.com/mercury41896323-star/anime-lora-training

> このファイルをAnimeStudioの共有情報の入口とする。実装状況は必ず最新のソースコード・テスト・Git状態で再確認する。過去の会話・設計希望・READMEの説明だけで「実装済み」と断定しない。

---

## 1. プロジェクト概要

AI Anime Studioは、アニメ映像・画像からキャラクター、画面構成、カメラ、ライティング、動き、タイミング等を整理し、再利用可能な素材・manifestとして蓄積して、画像生成・動画生成・編集へつなぐ制作支援環境。

単なる動画生成ラッパーではなく、CharacterProfile、Asset、Dataset、Training、LoRA、Shot、Generation、Video、EditTimeline等の共通データを中心に複数ツールを統合する。

### 基本目標
- キャラクターの同一性・外見・動きを一貫して管理する。
- 動画からキャラクターや映像表現を抽出し、再利用可能なデータへ変換する。
- 2.5D制御とLoRAを組み合わせ、キャラクター再現性を高める。
- 画像生成・動画生成・ショット管理・編集を一つの制作フローへつなぐ。
- WindowsローカルPCで段階的に開発し、RTX 3050 6GB VRAMを前提に安全性を優先する。

### 設計の基本原則
1. 共通Manifest / CharacterProfile中心。
2. 2.5D-first。キャラクターの形状・視点・制御の基準を2.5D Definition/Rigに置き、LoRAは質感・細部等を補完する。
3. 自動処理と人間の判断を分離する。Character Sheet、Clean Frame、Master Asset、Rig、素材利用権は人間が確認する。
4. 低VRAM・低負荷のCPU処理から検証し、GPU処理は必要な段階だけ行う。
5. ComfyUI、Kohya_ss/sd-scripts、FFmpeg、WD14、Unity等は共通データ層に接続する外部アダプターとして扱う。
6. 小さく動くプロトタイプを作り、テスト後に拡張する。

---

## 2. PC・開発環境スペック

### 2.1 過去の会話で確認できた情報

| 項目 | 確認できた情報 | 確度・備考 |
|---|---|---|
| OS | Windows | Windows環境で開発していることを確認。Windows 10/11の別は未確認 |
| GPU | NVIDIA GeForce RTX 3050 | ユーザー申告 |
| GPU VRAM | 6GB | ユーザー申告。AnimeStudioの主要な設計制約 |
| Python（仮想環境） | 3.10.11 | 過去のローカル環境で確認 |
| Python（システム） | 3.14.4 | 過去の `py --version` 結果 |
| PyTorch | 2.6.0+cu124 | 過去の環境で確認 |
| CUDA | 12.4 | 過去のPyTorch環境で確認 |
| エディタ | Visual Studio Code（日本語化） | 過去の会話で確認 |
| sd-scripts | `C:\\tools\\sd-scripts` | 過去の配置先。現在も同じか未確認 |
| AnimeStudio作業フォルダ | `C:\\Users\\pfsgs\\Documents\\anime-lora-training-main` | 過去の配置先。現在も同じか未確認 |

### 2.2 未確認のPCハードウェア情報

以下は過去の会話から正確な数値を確認できていない。推測で埋めないこと。

- CPUのメーカー・型番・コア数
- メインメモリ容量・速度
- マザーボード型番
- システムドライブの種類・容量・空き容量
- データ用ドライブの種類・容量・空き容量
- GPUドライバーのバージョン
- Windowsの正確なエディション・バージョン・ビルド
- PC本体のメーカー・型番、電源容量、冷却構成

### 2.3 PCスペックを正確に採取するPowerShellコマンド

ユーザーPCで次をPowerShellに貼り付けて実行すると、PC情報をまとめて表示できる。GPUモデル名やVRAMはドライバー情報の取得可否に依存する。

```powershell
$os = Get-CimInstance Win32_OperatingSystem
$cpu = Get-CimInstance Win32_Processor
$gpu = Get-CimInstance Win32_VideoController
$ram = Get-CimInstance Win32_ComputerSystem
$board = Get-CimInstance Win32_BaseBoard
$disks = Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3"

"===== OS ====="
$os | Select-Object Caption, Version, BuildNumber, OSArchitecture
"===== CPU ====="
$cpu | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors, MaxClockSpeed
"===== MEMORY ====="
[PSCustomObject]@{
  TotalGB = [math]::Round($ram.TotalPhysicalMemory / 1GB, 2)
}
"===== GPU ====="
$gpu | Select-Object Name, DriverVersion, AdapterRAM
"===== MOTHERBOARD ====="
$board | Select-Object Manufacturer, Product, Version
"===== DISKS ====="
$disks | Select-Object DeviceID,
  @{Name="SizeGB";Expression={[math]::Round($_.Size / 1GB, 2)}},
  @{Name="FreeGB";Expression={[math]::Round($_.FreeSpace / 1GB, 2)}}
"===== PYTHON ====="
py --version
"===== NVIDIA ====="
nvidia-smi
```

表示結果をChatGPTへ貼り付ければ、PCスペック表を確定できる。シリアル番号、ユーザー名、個人ファイル名などは共有しない。

### 2.4 RTX 3050 6GB向けの安全ルール
- 6GB VRAMに収まると確認できないモデルを安易にロードしない。
- SD 1.5級、低解像度、batch size 1、短尺previewを優先する。
- モデルを必要時だけロードし、処理後に解放する設計を検討する。
- GPU処理前にVRAM、RAM、ディスク空き容量、温度等を確認する。
- 解像度・フレーム数・秒数・同時実行数に上限を設ける。
- 異常時に停止できる仕組みを用意する。
- 調査・CPU-onlyテスト中にGPUモデルをロードしない。
- 学習・動画生成などGPU負荷の高い処理はユーザーの明示承認後に行う。

---

## 3. 過去に確認されたローカル開発環境

以下は過去の会話時点の情報であり、現在のPC状態を保証しない。

- Windows作業フォルダ: `C:\\Users\\pfsgs\\Documents\\anime-lora-training-main`
- sd-scripts: `C:\\tools\\sd-scripts`
- システムPython: 3.14.4
- venv Python: 3.10.11
- PyTorch: 2.6.0+cu124
- CUDA: 12.4
- GPU: RTX 3050 6GB
- トレーニングsmoke testで使った過去のコマンド例:

```powershell
anime-studio training smoke --character-id sample_akira --pretrained-model C:\models\sd15\v1-5-pruned-emaonly.safetensors --kohya-root C:\tools\sd-scripts --min-images 28
```

過去の記録ではmanifest `manifests\\training\\sample_akira`、dataset `datasets\\lora\\sample_akira` が使われ、sd-scripts側の問題に進む前にReady=Trueとなった時点があった。現在のファイル状態や再現性は未確認。

---

## 4. AnimeStudioの構成・機能領域

GitHub mainのREADMEおよびpyproject.tomlに記載されている主な機能領域。個々の実装・テストの実態はClaude Codeがコードで確認すること。

- Asset / Character Manager: 素材登録、CharacterProfile管理
- Tagger: baseline / WD14 / manual tags
- Dataset Builder: clean frameや領域別datasetの作成
- Training: readiness、Kohya config、実行・診断
- 2.5D Character: Character Master、2.5D Definition、Simple 2.5D Rig
- Generation: ComfyUI workflow、LoRA / ControlNet / IPAdapter等の参照
- Video Analysis: 動画取込、frame/shot抽出、clean-frame review
- Storyboard / ShotEditor: Shot単位の制作管理
- Phase 6 cues: voice / lip-sync / SFX / motion cue台帳
- Edit / Timeline: EditTimeline manifest、revision保護、FFmpeg export、Unity handoff
- Status Dashboard: 環境・キャラクター・生成・学習・Timeline readiness

READMEではCharacterProfile、動画解析、Clean Frame review、Character Sheet、2.5D Rig、領域別dataset、trainer、Shot/Timeline、export等の機能が記載されている。説明の存在は実装品質や実機動作の証明ではない。

---

## 5. GitHubの確認状況

Repository: https://github.com/mercury41896323-star/anime-lora-training
Default branch: `main`

### 2026-12-23時点で確認した未マージPR
- PR #1: PySceneDetect scene capture PoC
  https://github.com/mercury41896323-star/anime-lora-training/pull/1
  branch: `poc/pyscenedetect-capture-v4`。open / draftとして確認。
- PR #2: explicit local Kohya training runner
  https://github.com/mercury41896323-star/anime-lora-training/pull/2
  branch: `feature/training-execution`。openとして確認。readiness passと明示的な `--execute` 指定後に学習を起動する意図。
- PR #3: Claude Code向け共有資料
  https://github.com/mercury41896323-star/anime-lora-training/pull/3
  branch: `docs/shared-knowledge-bootstrap`。この統合資料を含むドキュメント変更のPR。状態は最新のGitHubで再確認する。

PR #1/#2を差分・テスト確認なしにmergeしない。PR #3もユーザーのレビュー前に自動mergeしない。

---

## 6. 設計決定・重要な制作方針

### 6.1 2.5D-first
- 簡易2.5Dリグを先行する。
- Rig JSON、ControlNet用mask、Depth、Pose、透明分離レイヤーを扱う。
- Live2D級の本格リグは将来候補。
- 3D化の将来入力候補: 正面上半身、45度上半身、正面全身、背面全身。
- テストキャラクターは黒山墨字ではなく柊雪風を使用する方針。

### 6.2 WD14 / Dataset
- ファイル名由来のbaseline tagsだけでなく、画像内容から髪色・髪型・目・衣装・表情等を推定するタグ付けを重視。
- WD14推定タグ、manual tags、rejected tagsを分離・統合する。
- text / watermark / logo等の混入もreview対象にする。
- 実画像で精度を測り、誤検出と手修正の手順を確認する。

### 6.3 Video Analysis
- 動画からframe/shotを抽出し、キャラクター・表情・ポーズ・カメラ・ライティング・背景・動き等を分析する構想。
- 動画分割専用のPython GUIツールを希望。StreamlitではなくデスクトップGUIを希望。
- 過去にPySceneDetect 0.7.1で32 scenes / 2160 frames / 平均約2.8秒を確認。
- threshold 30を好み、短すぎるclip、長い残り、黒画面/フェードのみのclipを減らしたい。
- PR #1のPoCとmain側のvideo pipelineを比較する。

### 6.4 Wan 2.2動画生成方針
Wan 2.2を候補として、次の2方式を両方採用し、AnimeStudio内で切替可能にする方向をユーザーが選択した。
- A: Image-to-Video（入力画像から動画生成）
- B: テキストや参考画像からシーンを生成する方式（正確なモデルvariant・仕様を要確認）

これは設計希望であり、main実装済みではない。RTX 3050 6GBでの実行可能性、量子化、CPU offload、解像度、フレーム数、ライセンス、必要RAM/VRAM/ディスクを調査する。実GPUテストは明示承認後。

### 6.5 未確定のモデル名
過去の会話に「minmax h3」として登場したものは、正確な製品・モデル名・用途を確認してから評価する。誤った名称を前提に実装しない。

---

## 7. 開発・制作履歴の要約

### AnimeStudio開発
- 2026年夏〜秋: anime-lora-trainingプロジェクトを構築。初心者向けのWindows/PowerShell手順を希望。
- 開発上の重要課題としてWD14タグ付け、Video Analysis Pipeline、Launcher/Dashboardを挙げた。
- ComfyUIで画像生成・短い動画生成を試し、品質と効率に課題を感じた。生成品質改善を重視。
- sample_hiiragiが当時の再現性基準として良好、sample_chiyokoは良好、sample_yonagiは文字/透かし課題、sample_akiraはデータ/Caption品質課題として記録された。現在のdatasetを再確認すること。
- 2026年12月時点のREADMEはPhase 7 Edit/Timelineが仕上げ段階と説明している。

### Actors PV / キャラクター制作
- Actors PVはオリジナルキャラクター企画で、アクタージュへのオマージュ要素、氷菓/KyoAni系の画作りを参考にしたい意向。
- 台詞・ナレーションなし、音楽と効果音中心。
- 構成案: 目 → 感情/アクションmontage → 目。動 → 静（10秒以内）→ 動 → TITLE。
- 音楽案: SUNO v4.5all、90秒、女性ボーカル、アニソン×J-Rock、アップテンポ、ギター/ピアノ/ドラム。
- 夜凪景: 長い濃紺〜黒のウェーブ髪、アホ毛1本、深い紺の星空の瞳、セーラー服、紺襟、えんじ色リボン、紺スカート。dataset 01–70の検討履歴。
- 星アキラ: 16:9から3:4の年上高校生方向への調整履歴。
- 黒山墨字: 中央分けの髪型へリセット調整を試行。
- 柊雪風: 今後のテスト対象として使用する方針。
- 秒針、フィルム送り、シャッター等のアナログSEは素材調達段階で検討する。

---

## 8. 次の作業候補

### P0: 共有・現状確認
- [ ] この統合資料をClaude Codeの主要な参照資料にする。
- [ ] ユーザーPCのgit branch / working tree / remoteを確認。
- [ ] CPU-onlyの軽量テストを選び、結果を記録。
- [ ] PR #1/#2/#3の差分・テスト・mainとの関係を確認。mergeは別判断。
- [ ] 本資料のPCスペック欄をPowerShell採取結果で更新する。

### P1: データ・学習品質
- [ ] WD14 providerの現行実装・依存・実行条件・実画像tag品質を確認。
- [ ] 髪・髪型・目・衣装・表情等のcaption品質を評価。
- [ ] text / watermark / logoの検出・除外・review flag品質を評価。
- [ ] sample_akira等の過去の課題が現行データに残るか確認。

### P2: Video Analysis / 2.5D
- [ ] Video Analysis Pipelineの実装範囲と解析精度を棚卸し。
- [ ] PySceneDetect PoC（PR #1）を現行pipelineと比較。
- [ ] Character Sheet / Clean Frame reviewから2.5D Definition/Rigまでの実機workflowを確認。
- [ ] Depth/Pose/ControlNetの品質を短く安全なテストで評価。

### P3: 動画生成
- [ ] Wan 2.2のmodel variant、A/B方式、必要VRAM/RAM/disk、ライセンスを調査。
- [ ] RTX 3050 6GBで実用的な低負荷構成があるか確認。
- [ ] GPU preflight gateと異常停止設計。
- [ ] GPUを使わないmock/dry-runテストを先行。
- [ ] 実GPUテストはユーザーの明示承認後。

### P4: 統合UI
- [ ] Status Dashboardの実装と不足を確認。
- [ ] Character / asset / tag / training / image generation / video generation / editingを段階的に統合。
- [ ] 初心者がPowerShellを直接操作する必要を減らす。

---

## 9. Claude Codeへの共通指示

あなたはAI Anime Studioの開発を引き継ぐClaude Codeです。

1. まずこの統合資料とrootの `CLAUDE.md` を読む。
2. 現在のbranch、git status、最新commitを確認する。
3. 実装状況はソースコードとテストを根拠に判定する。
4. 最初は調査・棚卸しを優先し、大規模変更を行わない。
5. GPUモデルロード、学習、動画生成はユーザーの明示承認なしに実行しない。
6. readiness、source-rights、review済dataset等の安全ゲートを迂回しない。
7. 既存ファイルやユーザー素材を無断で上書き・削除しない。
8. open PRを勝手にmergeしない。Git履歴を書き換えない。
9. 初心者向けに日本語で、Windows/PowerShellの実行場所・コマンド・目的を説明する。
10. 変更後は実行したテスト、未実施テスト、GPU実機確認の有無を正確に報告する。
11. 仕様・実装・テスト結果が変わったらこの統合資料を更新する。
12. 秘密情報、API key、token、.env、model weights、個人素材をGitに追加しない。

### 最初の調査で報告する内容
- 現在branch / commit / working tree
- 統合資料とコードの不一致
- PR #1/#2/#3の状態
- CPU-onlyテストで確認できた範囲
- RTX 3050実機で未検証の項目
- 次に着手する小さな作業候補

---

## 10. GitHub・PC同期手順

既存作業フォルダで、まず未コミット変更を確認する。

```powershell
cd C:\\Users\\pfsgs\\Documents\\anime-lora-training-main
git status --short --branch
git remote -v
```

未コミット変更がある場合は内容を確認し、必要に応じてcommitまたは退避する。無条件にreset/cleanしない。

共有branchを取得する:

```powershell
git fetch origin
git switch docs/shared-knowledge-bootstrap
git pull --ff-only origin docs/shared-knowledge-bootstrap
```

ローカルにbranchがない場合:

```powershell
git switch --track origin/docs/shared-knowledge-bootstrap
```

Claude Codeを起動:

```powershell
claude
```

日常の流れ:
1. 作業開始前に `git status --short --branch`。
2. 未コミット変更を確認してからpull。
3. Claude Codeはfeature branchで作業。
4. 作業後にテスト、`git diff`、`git status`を確認。
5. 必要な文書を更新してcommit/push。
6. PRでレビューし、mainへのmergeはユーザーが判断。
7. ChatGPTへ戻るときはbranch名、commit SHA、変更点、テスト結果を共有する。

---

## 11. 情報の確度について

- **ユーザーが明示した情報**: GPU RTX 3050、VRAM 6GB、Windows環境、過去のPython/PyTorch/CUDA環境。
- **GitHubで確認した情報**: README、pyproject.toml、PRの状態など、確認日を付けた内容。
- **過去の会話に基づく設計希望**: Wan 2.2 A/B切替、2.5D-first、WD14強化等。実装済みとは限らない。
- **未確認情報**: CPU、RAM、ストレージ、マザーボード、Windows build、GPU driver等。実機から採取するまで空欄扱いとする。

この区別を維持し、推測を事実として記録しない。
