# Design Decisions

最終更新: 2026-12-23

## 採用方針
1. 共通Manifest / CharacterProfile中心
   - キャラクター・素材・タグ・dataset・学習・生成・video・timelineを明示的なJSON等で管理する。
2. 2.5D-first
   - Character identity / shape / view / body controlの基準を2.5D DefinitionとRigに置き、LoRAは質感・細部・中間表現等を補完する。
3. 人間レビューを残す
   - Character Sheet、Clean Frame、Master Asset、Rig、source rights、学習readinessは人間の確認を通す。
4. GPU処理の安全ゲート
   - readiness check、VRAM/temperature diagnostics、短尺/低解像度テストを優先。高負荷処理は明示的に実行する。
5. 外部ツールはアダプターとして連携
   - ComfyUI、Kohya/sd-scripts、FFmpeg、WD14、Unity等を共通データ層に接続する。
6. Wan 2.2の動画生成はA/B両方式を切替可能にする方向
   - A: image-to-video
   - B: text/reference-driven scene generation
   - ただしモデル仕様・VRAM適合性・実装状況を検証するまでは実装済みと扱わない。

## 学習と生成のゲート
- 素材利用権未確認の素材をLoRA学習に進めない。
- Clean Frameは目視reviewを通したものを学習datasetにする。
- readyな2.5D Definitionがない場合は最終LoRA configを生成しない。
- Rig再生成時は既存approvalを失効させる。
- LoRA名やtrigger tagを曖昧一致で推測しない。
- 学習と生成のreadinessは別々に判定する。
- PR #2のtraining runnerでは、readinessと明示的な`--execute`が重要な安全条件。mainに未統合なので、実装を取り込む際はPR差分・テストをレビューする。

## 保留・再検証
- MiniMax H3: 名前と具体的な対象（モデル/API/製品）を確定してから評価する。
- Wan 2.2: RTX 3050 6GBでの実用性を先に検証。GPU heavy runは承認前に実行しない。
- WD14: 実画像で髪・衣装・表情などのタグ品質を測定し、誤検出・manual correctionとの統合を確認する。
- Dashboard / Launcher: 既存Status Dashboardの現状を評価してから拡張する。
