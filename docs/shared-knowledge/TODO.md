# TODO / Next Work

最終更新: 2026-12-23
優先順位は実コード・実機状況を確認してから更新する。下記は現時点の候補。

## P0 — 共有基盤と現状確認
- [ ] ユーザーPCで作業ツリーのbranch/statusを確認
- [ ] このbranchをPCへfetch/pullし、ローカルに同じdocsが存在することを確認
- [ ] Claude Codeで`/memory`または`/context`を使い、root `CLAUDE.md`が読み込まれたことを確認
- [ ] CPU-onlyで軽量テストを実行し、テスト対象・結果をCURRENT_STATUS.mdへ記録
- [ ] PR #1/#2の差分・テスト・mainとの関係をレビュー（mergeは別途判断）

## P1 — 学習品質とデータ品質
- [ ] WD14 providerの現行実装・依存・実行条件・実画像でのtag品質を確認
- [ ] 髪・髪型・目・衣装・表情等のcharacter-specific caption品質を評価
- [ ] text / watermark / logoの検出・除外またはreview flagの品質を評価
- [ ] sample_akira等の過去の失敗/改善対象が現行データに残るか確認し、必要なら再評価

## P2 — Video Analysis / 2.5D品質
- [ ] Video Analysis Pipelineの実装済み範囲と精度をコード・テストで棚卸し
- [ ] PySceneDetect PoC（PR #1）を現行video import/shot pipelineと比較
- [ ] Character Sheet / Clean Frame reviewから2.5D Definition/Rigまでの実機workflowを確認
- [ ] 2.5D identity anchor、Depth/Pose/ControlNetの生成品質を短い安全なテストで評価

## P3 — 動画生成（Wan 2.2候補）
- [ ] Wan 2.2の正確なmodel variant、A/B方式、必要VRAM/RAM/disk、ライセンスを調査
- [ ] RTX 3050 6GBで実行可能な低負荷構成があるか調査。無理ならクラウド/外部実行との境界を明示
- [ ] モデルを必要時のみロードし、VRAM/温度/空きRAM/ディスクのpreflight gateを設計
- [ ] 解像度、フレーム数、秒数、batch/concurrencyを制限し、異常時に停止する
- [ ] A/BのUI切替と共通Generation Manifestを設計
- [ ] GPUを使わないmock/dry-runテストを先に実装
- [ ] 実GPUの短尺テストはユーザーの明示承認後に実施

## P4 — 統合UI
- [ ] 現行Status Dashboardを実際に確認し、Launcher/Dashboardの不足を整理
- [ ] Character / asset / tag / training / image generation / video generation / editingを段階的に統合
- [ ] 初心者がPowerShellを直接操作する必要を減らす

## 完了条件
タスクは「コードを追加した」だけでは完了にしない。テスト結果、実機確認の有無、未確認事項、ユーザーが次に行う操作を記録する。
