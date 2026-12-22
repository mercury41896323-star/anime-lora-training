# GitHub ↔ Windows PC ↔ ChatGPT / Claude Code Sync Workflow

## Source of truth
- GitHubのtracked source/docsを共有の基準にする。
- Windows PCはcloneしたworking copy。未commitの変更がある場合はpull前に必ず確認する。
- ChatGPTはGitHub上の共有docsとコードを参照して設計・レビューする。
- Claude CodeはPCのworking copyを直接調査・編集し、変更をGitHub branch/PRへ反映する。

## First-time setup on Windows
既存作業フォルダを使う場合、先にPowerShellで次を実行する。

```powershell
cd C:\Users\pfsgs\Documents\anime-lora-training-main
git status --short --branch
git remote -v
```

未commit変更がある場合は、内容を確認し、必要なものをcommitまたは退避してから進む。無条件にreset/cleanしない。

今回の共有資料branchを取得する:

```powershell
git fetch origin
git switch docs/shared-knowledge-bootstrap
git pull --ff-only origin docs/shared-knowledge-bootstrap
```

もしローカルに同名branchがない場合:

```powershell
git switch --track origin/docs/shared-knowledge-bootstrap
```

Claude Codeを起動する:

```powershell
claude
```

新しいClaude Codeセッションで`/memory`または`/context`を実行し、repository rootの`CLAUDE.md`が読み込まれていることを確認する。

## Daily workflow
1. 作業開始前に`git status --short --branch`。
2. 最新情報を取得する場合は、未commit変更がないことを確認してから`git fetch` / `git pull --ff-only`。
3. Claude Codeはfeature branchで作業する。
4. 作業後はテスト、`git diff`、`git status`を確認。
5. CURRENT_STATUS / TODO / DESIGN_DECISIONSのうち、変更した事実に関係する文書だけ更新。
6. commit/pushしてPRでレビュー。mainへのmergeはユーザーが判断する。
7. ChatGPT側で続きを相談するときは、branch名・commit SHA・変更内容・テスト結果を伝えるか、GitHub上の更新済みdocsを参照する。

## Safety
- GitHub token、API key、個人認証情報、ローカル絶対パスの秘密情報をtracked docsへ書かない。
- `.env`、model weights、datasets、generated videos、個人素材をGitへ追加しない（既存の.gitignoreとLFS方針を確認）。
- pull前にworking treeを確認。ユーザーのローカル変更を上書きしない。
- GPU-heavy jobsはユーザーの明示承認を得てから実行。
