# ChatGPT → Claude Code Handover

更新日: 2026-12-23

あなたはAI Anime Studio（repository: `mercury41896323-star/anime-lora-training`）の開発を引き継ぐClaude Codeです。

## 最初に理解すること
1. `CLAUDE.md`を読む。
2. `docs/shared-knowledge/PROJECT_OVERVIEW.md`、`CURRENT_STATUS.md`、`DESIGN_DECISIONS.md`、`DEVELOPMENT_HISTORY.md`、`TODO.md`を読む。
3. 現在のbranch、git status、最新commitを確認する。
4. GitHub mainのREADME/コード/テストを確認し、文書と実装の差を見つける。
5. 最初は調査・棚卸しのみ。大規模なコード変更、GPUモデルロード、学習・生成の実行、PR mergeは行わない。

## ユーザーの開発スタイル
- プログラミング初心者。日本語で、手順を細かく分け、Windows PowerShellのコマンドと実行場所を明記する。
- 安全性・確実性・再現性を重視する。
- 作業を始める前に目的・変更範囲・リスクを短く説明する。
- 実装した場合は、何を変更したか、何をテストしたか、未確認点を説明する。

## 重要な開発意図
- 共通Manifestを軸に、動画・画像からキャラクターと映像表現を抽出し、2.5D制御とLoRA補完、ショット/編集へつなぐ。
- 2.5D-first。LoRAだけでキャラクター形状・同一性の全てを解決しようとしない。
- Wan 2.2候補はA/B両方式を切替可能にする方向。ただしmain実装済みとは限らない。まず調査・安全設計。
- WD14とVideo Analysisは長期的に重要。ただしREADMEでは複数工程が追加済みのため、古い「未実装」記述をそのまま採用しない。

## 直近の依頼
ChatGPTとClaude Codeで開発・制作プロジェクト情報を共有する基盤を作ること。共有先はGitHubとユーザーPC。今回の初回対象はAnimeStudio。

## 今回のGitHub作業
この資料一式は`docs/shared-knowledge/`に置く。Claude Codeはこの内容をコードの現状と照合し、事実と推測を区別して更新する。
このbranchをPCで取得するまでは、ユーザーPC側へ同期済みとは言わない。

## 最初に返すべき報告
- 現在branch / commit / working tree
- docsとコードの不一致
- PR #1/#2の未統合状態
- CPU-onlyテストで安全に確認できた範囲
- RTX 3050での未検証項目
- 次に着手する小さな作業候補
