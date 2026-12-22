# Current Status — GitHub main snapshot

確認日: 2026-12-23
確認対象: `main` branchのREADME.md、pyproject.toml、関連docs、PR一覧。
注意: GitHub mainの記述を確認したもので、ユーザーPC上の作業ツリーやGPU実機での最新動作を確認したものではない。

## 1. README上で実装済み/入口ありと記載されている機能
- CharacterProfile JSON、キャラクター素材登録
- FFmpeg frame extractionのdry-run/CLI
- baseline / manual / optional WD14 tagging provider、tag sidecar
- LoRA dataset生成、Kohya低VRAM設定生成、学習readiness/smoke
- LoRA artifact registry、ComfyUI/Unity参照用manifest
- ComfyUI workflow templateへのLoRA参照差し込み
- Video import / video-to-training workflow
- Clean Frame crop、review manifest、人間採用済みdataset
- Character Sheet Draft、Character Master Asset
- 2.5D Definition、Simple 2.5D Rig Pipeline
- ControlNet/Depth/Pose/透明PNG等の2.5D補助asset
- Rig review/approval、LoRA binding、generation readiness gate
- Face Repair、任意IPAdapter Plus Face連携とreadiness監視
- character / motion / camera / background / lighting領域別dataset
- CPU軽量trainerおよびneural trainer providerの入口
- Storyboard / Shot管理、ShotEditorのreadiness表示
- Phase 6 voice/lip-sync/SFX/motion cue manifest
- Edit Timeline manifest、revision protection、FFmpeg concat/EDL/FCPXML export、preview movie plan
- Studio Status Dashboard

各機能の「実装済み」はREADMEの説明を転記した要約。実際の実装範囲・制約・テストは該当コードとテストをClaude Codeで再確認すること。

## 2. README上の現在地点
READMEは「Phase 7 編集 / Timeline 仕上げ完了寄り」と説明し、次の候補としてローカルLoRA training smokeを挙げている。
学習はreadiness gateと人間確認を通し、実際のGPU学習は別途明示的に開始する設計。

## 3. pyproject.tomlから確認できたCLI入口
`anime-studio`を中心に、video import/analysis/training、character bootstrap/master/2.5d、clean frame review、dataset builder、domain/neural trainer、status、timeline/export等の多数のconsole scriptが定義されている。CLI名とentry pointの実在はpyproject.tomlで確認。各機能の品質・動作は別途テストが必要。

## 4. 未マージPull Request（mainに含まれるとは扱わない）
- PR #1: https://github.com/mercury41896323-star/anime-lora-training/pull/1
  - PySceneDetect scene capture PoC。状態: open / draft。branch: `poc/pyscenedetect-capture-v4`
- PR #2: https://github.com/mercury41896323-star/anime-lora-training/pull/2
  - explicit local Kohya training runner。状態: open / not draft。branch: `feature/training-execution`
  - readiness passと`--execute`指定後だけローカル学習を起動する意図。
これらはレビュー・差分確認なしにmainへmergeしない。

## 5. 重要な未確認事項
- ユーザーPCの現在のgit branch、未commit変更、pull状態
- RTX 3050実機での現在のGPU/VRAM/温度、モデル配置
- main上のテスト全体の最新pass/fail
- WD14が希望する髪・服・表情等をどの精度で出せるか
- Video Analysisの解析精度と実用上の完了範囲
- Wan 2.2のA/B両方式は設計候補。mainへの実装・RTX 3050実機動作は未確認
- 旧会話に登場するMiniMax H3は、正確な製品/モデル名・用途・利用条件を再確認してから設計へ入れる

## 6. Claude Codeが最初に行う検証
1. `git status --short --branch` と `git log -5 --oneline --decorate`
2. README、pyproject、docs/shared-knowledgeを読み、主要ディレクトリを確認
3. PR #1/#2はローカルmainに含まれていないことを確認し、必要なら差分だけ調査
4. CPU-onlyの軽量テストを選んで実行。GPUモデルをロードしない
5. 結果をこのファイルに「確認日・branch/commit・実行コマンド・結果」で追記
