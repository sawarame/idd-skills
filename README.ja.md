# idd-skills

[English](./README.md) | [日本語](./README.ja.md)

**Google Antigravity**・**Claude Code** などに対応した Issue 駆動開発（Issue-Driven Development: IDD）プラグイン／スキル集です。

用途に応じて連携する 4 つのスキルを提供します：
- **`idd-issue`**: やりたいことを AI と対話しながらブレスト・要件整理し、**ローカルでログイン中の `gh` ユーザーとして** GitHub Issue を起票します。
- **`idd-clarify`**: 既存の Issue 番号を指定して Issue 本文・既存コメント・コードベースを読み込み、仕様として不足・曖昧な点を洗い出して AI と対話形式で仕様を固め、**ローカルでログイン中の `gh` ユーザーとして** Issue コメントに追記します。
- **`idd-implement`**: 既存の Issue 番号または Pull Request 番号を起点に、要件確認・実装・テスト検証・PR 作成／レビュー対応までを `git worktree` 上で自律実行します。
- **`idd-changelog`**: GitHub の Issue・PR・Git タグ・GitHub Release から Keep a Changelog 形式で `CHANGELOG.md` を新規作成／差分追記します。各項目に Issue / PR リンクとリリースタグ・リリース済みステータスを備え、`idd-issue`・`idd-clarify`・`idd-implement` が過去の改修経緯を辿るリファレンスも兼ねます。

## `idd-issue` スキル概要

アイデアや課題のメモから、`idd-implement` ですぐに実装に着手できる粒度の GitHub Issue を対話的に作成するスキル（[使い方・プロンプト例](./skills/idd-issue/README.ja.md) / [`SKILL.md`](./skills/idd-issue/SKILL.md)）です。

- **全体フロー**: 作りたいもの・課題の初期入力 → 読み取り専用でのリポジトリ・既存 Issue 調査 → 対話型ブレストによる要件の具体化 → 構造化 Issue ドラフトの作成 → 投稿前の完全プレビュー＆明示的承認 → `gh issue create` による起票 → `/idd-implement <番号>` への導線案内
- **読み取り専用でのリポジトリ調査**: コードベースやプロジェクト規約（`CONTRIBUTING.md` / `AGENTS.md` / `README*` 等）、`.github/ISSUE_TEMPLATE/`、既存のオープン Issue（重複・関連確認）、利用可能なラベルを読み取り専用で参照します（ファイルやブランチの変更は行いません）。
- **対話型ブレスト・要件整理**: 背景・目的、要件・仕様、対象外（Out of Scope）、技術的考慮事項、受け入れ条件を AI と壁打ちしながら整理し、後続の `/idd-implement` で不明点（Goal A）により停止しない粒度へ落とし込みます。
- **投稿前の完全プレビューと承認ゲート**: `gh issue create` の実行前に、対象リポジトリ・投稿アカウント・タイトル・ラベル／Assignee（任意）・本文のプレビューを提示し、ユーザーの明示的な許可を得てから投稿します。
- **ローカルログインユーザーとして投稿**: `gh-as-bot.mjs` や GitHub App Bot は使用せず、ローカルの `gh` CLI でログイン中のユーザーアカウントで直接 `gh issue create` を実行します（ユーザー自身の起票であるため `（🤖AIによる投稿）` などの AI 投稿マーカーは付与しません）。なお、GitHub Projects（Projects v2）への登録・ステータス設定は対象外です。
- **`idd-implement` への導線**: 起票完了後は Issue 番号と URL を報告し、実装へ進むための `/idd-implement <番号>` を案内します。

---

## `idd-clarify` スキル概要

既存の GitHub Issue 番号を指定して Issue 本文・既存コメント・コードベースを調査し、仕様として不足・曖昧な点をユーザーと対話形式で固めた上で Issue コメントに追記するスキル（[使い方・プロンプト例](./skills/idd-clarify/README.ja.md) / [`SKILL.md`](./skills/idd-clarify/SKILL.md)）です。

- **全体フロー**: 対象 Issue 番号／URL の指定 → 読み取り専用での Issue・既存コメント・リポジトリ調査 → 仕様の不足・曖昧点の洗い出し → 対話形式での仕様確認・確定 → 投稿前の完全プレビュー＆明示的承認 → `gh issue comment` によるコメント投稿（`question` ラベル付与時は承認の上で解除） → `/idd-implement <番号>` への導線案内
- **読み取り専用での Issue・コードベース調査**: `gh issue view <番号> --comments` で Issue 本文と既存コメント（レビュアーや前回の `/idd-implement` Goal A で残された未回答の質問を含む）を取得し、プロジェクト規約や関連ソースコードを読み取り専用で確認します（ファイルやブランチの変更は行いません）。
- **対話形式での仕様確認**: すでに明確な内容を整理した上で、対象範囲（Out of Scope）、機能仕様・入出力、エッジケース・エラーハンドリング、技術的な設計判断、受け入れ条件などの不足点を、コードベースを踏まえた選択肢・推奨案とともにユーザーと確認して確定します。
- **投稿前の完全プレビューと承認ゲート**: `gh issue comment` の実行前に、対象リポジトリ・対象 Issue・投稿アカウント・`question` ラベル解除の有無（付与時）・コメント本文のプレビューを提示し、ユーザーの明示的な許可を得てから投稿します。
- **ローカルログインユーザーとしてコメント投稿（本文は保持）**: 元の Issue 本文は上書きせず、`gh-as-bot.mjs` や GitHub App Bot を使わずにローカルの `gh` CLI でログイン中のユーザーアカウントで直接 `gh issue comment` を実行します（ユーザー自身が確認・承認して投稿するため `（🤖AIによる投稿）` などの AI 投稿マーカーは付与しません）。なお、GitHub Projects（Projects v2）への登録・ステータス設定は対象外です。
- **`idd-implement` への導線**: コメント投稿後はコメント／Issue の URL を報告し、自律実装へ進むための `/idd-implement <番号>` を案内します。

---

## `idd-implement` スキル概要

GitHub の Issue 番号または Pull Request 番号を起点として、以下のフローを確認待ちなしで自律的に完結させるスキル（[使い方・プロンプト例](./skills/idd-implement/README.ja.md) / [`SKILL.md`](./skills/idd-implement/SKILL.md)）です。

- **新規 Issue 実装フロー**: 要件・不明点の確認 → 仕様・技術要件コメントの投稿（または確認コメントを投稿して `question` ラベルを付与し終了） → `question` ラベルの解除と GitHub Project `Status` の `In Progress` への更新（実装直前） → `git worktree` 上での実装とテスト・ビルド検証 → Pull Request の作成 → GitHub Project `Status` の `In Review` への更新（選択肢がある場合） → 元のブランチへの復帰
- **PR レビュー対応フロー**: PR 番号（またはオープン中の PR を持つ Issue 番号）を指定すると、PR のレビュー・通常コメント・インラインの差分レビューコメント（未解決スレッド）および紐づく Issue を確認 → 不明点があれば PR へ確認コメントを投稿して終了 → 紐づく Issue の `Status` を `In Progress` に更新 → PR の既存ブランチを `git worktree` でチェックアウトして修正・テスト検証 → コミット＆プッシュ → インラインコメントへの返信・PR サマリーコメント投稿・再レビュー依頼 → `Status` を `In Review` に更新（選択肢がある場合） → 元のブランチへの復帰

同梱のスクリプト [`scripts/gh-as-bot.mjs`](./skills/idd-implement/scripts/gh-as-bot.mjs) および [`scripts/git-as-bot.mjs`](./skills/idd-implement/scripts/git-as-bot.mjs) により、**`~/.config/github-app/.env` が存在し Bot 認証に成功した場合は専用の GitHub App（`<app-name>[bot]`）として** Issue / PR コメント・レビュー返信・ラベル操作・PR 作成に加えて **`git commit` / `git push` も Bot として実行**し、設定情報がない場合や認証・権限に通らなかった場合は **ローカルで設定・ログイン中の GitHub / Git ユーザーへフォールバック** します（`gh-as-bot.mjs` でローカルユーザーとしてコメント・レビュー返信を投稿する場合は、AI による投稿であることを明示するため、コメント本文の言語に応じた AI 投稿マーカー—日本語では `（🤖AIによる投稿）`、英語などでは `(🤖 Posted by AI)`—が最初の見出しの後に自動で記載されます；見出しがない本文では先頭に付与されます）。GitHub Projects（Projects v2）の `Status` 更新については、[`scripts/update-project-status.mjs`](./skills/idd-implement/scripts/update-project-status.mjs) が Organization リポジトリでは Bot トークンを使用し（未設定・認証失敗時はローカル認証へフォールバック）、個人（`User`）リポジトリではローカルで認証済みの `gh` CLI を使用します（GitHub App の Installation Access Token では個人所有の Projects v2 にアクセスできないため）。

---

## `idd-changelog` スキル概要

GitHub の Issue・PR・Git タグ・GitHub Release から `CHANGELOG.md` を新規作成または差分更新するスキル（[使い方・プロンプト例](./skills/idd-changelog/README.ja.md) / [`SKILL.md`](./skills/idd-changelog/SKILL.md)）です。

- **全体フロー**: 環境確認＆既存 `CHANGELOG.md` の解析 → Git タグ・GitHub Release・マージ済み PR・完了クローズ済み Issue の読み取り専用収集 → リリースタグ紐づけ・リリース状態判定・重複排除 → Keep a Changelog v1.1.0 形式での整形（PR / Issue リンク付き） → `CHANGELOG.md` の作成・差分追記
- **既存履歴を保持する差分追記**: 既存の `CHANGELOG.md` がある場合は最新の日付・タグ・記載済み PR / Issue 番号を自動検出し、過去履歴や手動編集を壊さずに最新日付以降の差分のみを追記・昇格します。
- **Keep a Changelog 準拠＋Issue / PR リンク＋リリース状態表示**: 標準カテゴリ（`Added` / `Changed` / `Deprecated` / `Removed` / `Fixed` / `Security`）および末尾の比較・リリースリンクに準拠しつつ、各項目へクリック可能な `[PR #N](...)` / `[Issue #M](...)` リンクを付与し、リリースタグとリリース状態（`Released` / `Pre-release` / `Draft release` / `Tagged only` / `Unreleased`）を明記します。
- **AI エージェント向けのリファレンス連携**: `idd-issue`・`idd-clarify`・`idd-implement` は、リポジトリに `CHANGELOG.md` が存在する場合にそれを参照し、過去の改修履歴や関連する Issue / PR を辿って要件整理・仕様確認・実装に活かします。
- **GitHub 側は読み取り専用＆安全なローカル編集**: ローカルの `gh` CLI を読み取り専用で使用（`gh pr list` / `gh issue list` / `gh release list`。`gh-as-bot.mjs` や GitHub への書き込みは行いません）し、ローカルでも `CHANGELOG.md` の作成・更新のみを行い勝手な `git commit` / `git push` / `git tag` は実行しません。

---

## 動作仕様（認証の切り替えルール）

> [!NOTE]
> 以下の Bot / ローカル認証の切り替えルールは **`idd-implement`** に適用されます。**`idd-issue`**（`gh issue create`）、**`idd-clarify`**（`gh issue comment` / 任意の `gh issue edit`）、および **`idd-changelog`**（読み取り専用の `gh pr list` / `gh issue list` / `gh release list`）は常にローカルの `gh` CLI でログイン中のユーザーとして直接実行します（`（🤖AIによる投稿）` などの AI 投稿マーカーも付与しません）。

| 条件 | 使用される認証主体 | コメント本文および Git コミット・プッシュの挙動 |
| :--- | :--- | :--- |
| `~/.config/github-app/.env` が **存在し、Bot 認証に成功した** | `.env` で指定された GitHub App（`<app-name>[bot]`）の Installation Access Token | コメント・PR はそのまま投稿（GitHub 上で `[bot]` バッジが表示）；`git commit` は `<app-slug>[bot]`（`<bot-user-id>+<app-slug>[bot]@users.noreply.github.com`）名義で作成；`git push` は Bot トークンで HTTPS 認証して実行 |
| GitHub App の情報がない、または **認証・権限に通らなかった** | 警告を出力した上でローカル環境の `gh` CLI でログイン中のユーザー（`gh auth status`）およびローカルの `git` 設定・認証情報 | コメントは本文の言語に応じた AI 投稿マーカー（日本語では `（🤖AIによる投稿）`、英語などでは `(🤖 Posted by AI)`）を最初の見出しの後に自動追記；`git commit` / `git push` はローカルの `git` 著者設定・認証情報へフォールバック |

> [!NOTE]
> **ローカルユーザーへのフォールバックと AI 投稿の明示**
> `~/.config/github-app/.env` が存在しない場合に加えて、設定値の不足や `.pem` ファイルの欠落、対象リポジトリへの未インストール、API 認証エラーなどで GitHub App の認証が通らなかった場合は、警告を出力してローカルでログイン中の `gh` ユーザーへフォールバックします。その際、`gh-as-bot.mjs` はコメント本文の言語を自動判定し、`issue comment` / `pr comment` / `pr review` およびレビュー返信 API 呼び出しの本文にある最初の見出しの直後に言語別の AI 投稿マーカーを自動付与します（日本語の例: `### 仕様・機能要件（🤖AIによる投稿）`、英語の例: `### Specifications & Functional Requirements (🤖 Posted by AI)`）。見出しが含まれない本文の場合は先頭に付与し、すでに記載済みの場合は重複付与しません。

---

## 前提条件

- **Node.js**（v18 以上推奨。標準モジュールのみを使用するため `npm install` は不要です）
- **GitHub CLI (`gh`)**
  - GitHub App を使用しない場合は `gh auth login` で認証済みであること
  - **個人（`User`）アカウント** のリポジトリで **GitHub Projects（Projects v2）** を使用する場合は、コメントや PR 作成に GitHub App Bot を使っていても、ローカルの `gh` CLI に `project` スコープが必要です（`gh auth refresh -s project`）。
- **Git**（`git worktree` に対応していること）
- **GitHub Projects（Projects v2）** *(ステータス自動更新を行う場合に必要)*
  - 旧来の Projects (classic) は非対応です。**Projects v2** をご利用ください。
  - 対象リポジトリや Issue が公開中の Projects v2 を利用していない場合、スキルは Project ステータスの更新を自動でスキップして処理を続行します。

---

## GitHub Projects（Projects v2）およびラベルの準備

`idd-implement` 実行時にステータスを自動更新するには、リポジトリに紐づいた（または対象 Issue を登録した）公開中の **GitHub Projects（Projects v2）** を用意し、単一選択フィールド **`Status`** に以下の選択肢を設定してください。

| ステータス選択肢 | 必須度 | 更新タイミング | 選択肢が存在しない場合の挙動 |
| :--- | :---: | :--- | :--- |
| **`In Progress`** | 推奨 | 実装開始の直前（仕様コメント投稿後、`git worktree` 作成およびコード実装の前） | 警告を出力して実装を続行 |
| **`In Review`** | 任意 | Pull Request 作成の直後 | 警告を出さずにスキップ |

- その他の一般的なステータス（着手前の `Todo` / `Backlog`、PR マージで Issue がクローズされた際に GitHub 標準ワークフローで遷移する `Done` など）は通常通り自由に設定できます。
- **`question` ラベル**: 要件に不明点がある場合（Goal A）は自動で `question` ラベルを付与します（リポジトリに未作成の場合は作成を試みます）。不明点が解消され実装に進む場合（Goal B）は自動で `question` ラベルを外します。

---

## インストール方法

### Google Antigravity の場合（グローバルプラグイン）

このリポジトリを `~/.gemini/config/plugins` 配下にクローンすることで、グローバルの **Antigravity** プラグインとして自動認識・有効化されます。

```bash
# plugins ディレクトリが存在しない場合は作成
mkdir -p ~/.gemini/config/plugins

# ディレクトリに移動してクローン
cd ~/.gemini/config/plugins
git clone https://github.com/sawarame/idd-skills.git
```

SSH 経由でクローンする場合は以下を実行してください。

```bash
cd ~/.gemini/config/plugins
git clone git@github.com:sawarame/idd-skills.git
```

### Claude Code の場合（グローバル利用：`git clone` + シンボリックリンク）

このリポジトリを任意の場所へクローンし、各スキルフォルダを `~/.claude/skills/<スキル名>` へシンボリックリンクで紐づけることで、Claude Code の全プロジェクトから `/idd-issue`・`/idd-clarify`・`/idd-implement`・`/idd-changelog` を利用できます。

#### 1. リポジトリのクローン

```bash
# 保存先ディレクトリを作成してクローン（SSH の場合は git@github.com:sawarame/idd-skills.git に読み替え）
mkdir -p ~/.local/share
git clone https://github.com/sawarame/idd-skills.git ~/.local/share/idd-skills
```

> [!TIP]
> **Google Antigravity と併用する場合**: 上記の手順で `~/.gemini/config/plugins/idd-skills` にクローン済みであれば、改めてクローンする必要はありません。次の手順の `IDD_SKILLS_DIR` に `"$HOME/.gemini/config/plugins/idd-skills"` を指定して同じ実体を共有できます。

#### 2. `~/.claude/skills` へ各スキルのシンボリックリンクを作成

すでに他の Claude Code 用スキルを置いている環境とも共存できるよう、スキル単位で絶対パスのシンボリックリンクを作成します。

```bash
# クローン先のパスを指定（Antigravity と併用する場合は "$HOME/.gemini/config/plugins/idd-skills" に変更）
IDD_SKILLS_DIR="$HOME/.local/share/idd-skills"

# Claude Code のグローバルスキルディレクトリを作成
mkdir -p ~/.claude/skills

# 4 つのスキルそれぞれへのシンボリックリンクを作成（必要なスキルだけに絞ることも可能）
for skill in idd-issue idd-clarify idd-implement idd-changelog; do
  ln -sfn "$IDD_SKILLS_DIR/skills/$skill" "$HOME/.claude/skills/$skill"
done
```

リンクが正しく作成されているか確認します：

```bash
ls -la ~/.claude/skills/idd-*
```

リンク作成後、Claude Code を起動（すでに起動中の場合は再起動）すると、`/idd-issue`・`/idd-clarify`・`/idd-implement`・`/idd-changelog` が利用可能になります。

#### 3. 更新とリンク解除

クローン元で `git pull` するだけで、リンク先のすべてのスキルが最新版へ反映されます。

```bash
# 最新版へ更新（Antigravity 併用時は ~/.gemini/config/plugins/idd-skills を指定）
git -C ~/.local/share/idd-skills pull

# リンクを解除する場合
rm ~/.claude/skills/idd-issue ~/.claude/skills/idd-clarify ~/.claude/skills/idd-implement ~/.claude/skills/idd-changelog
```

> [!NOTE]
> - **スクリプトのパス（`idd-implement`）**: [動作確認](#動作確認) のコマンドを手動実行する際は、`~/.gemini/config/plugins/idd-skills/skills/idd-implement/scripts/...` を `~/.claude/skills/idd-implement/scripts/...` に読み替えて実行できます。
> - **GitHub App 設定の共有**: `~/.config/github-app/.env` はホームディレクトリ配下に配置するため、Antigravity でも Claude Code でも同じ Bot 認証設定がそのまま利用できます（未設定時はローカルの `gh` / `git` 認証へフォールバックします）。

### Antigravity 以外の AI エージェント / プロジェクト単位で利用する場合（`git subtree`）

`skills/idd-issue`、`skills/idd-clarify`、`skills/idd-implement`、および `skills/idd-changelog` をそれぞれ `git subtree split` で切り出した専用ブランチ（`idd-issue` / `idd-clarify` / `idd-implement` / `idd-changelog`）を用意しています。これを使うことで、Google Antigravity 以外の AI コーディングエージェントでも対象リポジトリの `.agents/skills` 配下に配置して各スキルを利用できます。

利用したいリポジトリのルートディレクトリ（作業ツリーがクリーンな状態）で、導入したいスキルのコマンドを実行してください。

```bash
# idd-issue（対話的な要件整理・Issue 起票）
git subtree add \
  --prefix=.agents/skills/idd-issue \
  https://github.com/sawarame/idd-skills.git \
  idd-issue \
  --squash

# idd-clarify（既存 Issue の不足仕様の洗い出し・対話確認・コメント追記）
git subtree add \
  --prefix=.agents/skills/idd-clarify \
  https://github.com/sawarame/idd-skills.git \
  idd-clarify \
  --squash

# idd-implement（Issue 実装・PR レビュー対応の自律実行）
git subtree add \
  --prefix=.agents/skills/idd-implement \
  https://github.com/sawarame/idd-skills.git \
  idd-implement \
  --squash

# idd-changelog（Issue・PR・タグからの CHANGELOG.md 生成・差分更新）
git subtree add \
  --prefix=.agents/skills/idd-changelog \
  https://github.com/sawarame/idd-skills.git \
  idd-changelog \
  --squash
```

SSH 経由で取得する場合は、リポジトリ URL を `git@github.com:sawarame/idd-skills.git` に置き換えて実行してください。

> [!NOTE]
> - **AI エージェントに応じた `--prefix` の調整**: 多くの AI エージェントはプロジェクトローカルのスキルを `.agents/skills/` から読み込みますが、利用するツールによっては `.agent/skills/` や `.claude/skills/` などを参照する場合があります。使用するツールに合わせて `--prefix`（例: `--prefix=.agent/skills/idd-issue`、`--prefix=.agent/skills/idd-clarify`、`--prefix=.agent/skills/idd-implement`、`--prefix=.agent/skills/idd-changelog`）を読み替えてください。
> - **スクリプトのパス（`idd-implement`）**: `idd-implement` の同梱スクリプトは配置したスキルディレクトリ配下の `scripts/`（例: `.agents/skills/idd-implement/scripts/`）に含まれます。[動作確認](#動作確認) のコマンドを手動実行する際は、`~/.gemini/config/plugins/idd-skills/skills/idd-implement/scripts/...` を配置先のパスに読み替えてください。（`idd-issue`・`idd-clarify`・`idd-changelog` はローカルの `gh` CLI を直接利用するため同梱スクリプトはありません。）
> - **GitHub App 設定の共有**: `~/.config/github-app/.env` はホームディレクトリ配下に配置するため、どのリポジトリへ導入した場合も `idd-implement` で同様に Bot 認証が利用できます（未設定時はローカルの `gh` / `git` 認証へフォールバックします）。

導入後、各スキルを最新版へ更新する場合は以下を実行します。

```bash
# idd-issue の更新
git subtree pull \
  --prefix=.agents/skills/idd-issue \
  https://github.com/sawarame/idd-skills.git \
  idd-issue \
  --squash

# idd-clarify の更新
git subtree pull \
  --prefix=.agents/skills/idd-clarify \
  https://github.com/sawarame/idd-skills.git \
  idd-clarify \
  --squash

# idd-implement の更新
git subtree pull \
  --prefix=.agents/skills/idd-implement \
  https://github.com/sawarame/idd-skills.git \
  idd-implement \
  --squash

# idd-changelog の更新
git subtree pull \
  --prefix=.agents/skills/idd-changelog \
  https://github.com/sawarame/idd-skills.git \
  idd-changelog \
  --squash
```

---

## GitHub App（Bot）の作成手順

AI による Issue コメントや Pull Request を個人アカウントから分離し、`[bot]` バッジ付きで投稿したい場合は、以下の手順で専用の GitHub App を作成します。

1. GitHub にログインし、右上のプロフィールアイコンから **Settings** → 左サイドバー最下部の **Developer settings** → **GitHub Apps** → **New GitHub App** を開きます。
2. 基本情報を入力します：
   - **GitHub App name**: 任意の一意な名前（`<app-name>[bot]` として表示されます。例: `yourname-ai-agent`）。
   - **Homepage URL**（必須）: 有効な `https://...` URL（Web サーバーの稼働は不要で、ご自身のプロフィール `https://github.com/<username>` やリポジトリ URL で構いません）。
   - **Identifying and authorizing users（Callback URL 等）**: すべて **空欄** のままにします。
3. **Webhook** セクションの **Active のチェックを外します**（ローカル実行であり Webhook 受信サーバーを使用しないため）。
4. **Permissions** → **Repository permissions** で以下の権限を設定します：
   - **Issues**: `Read and write`（Issue の閲覧、コメント投稿、`question` 等のラベル操作に必要）
   - **Pull requests**: `Read and write`（PR の作成・更新に必要）
   - **Contents**: `Read and write`（`git-as-bot.mjs` で Bot トークンを使って `git push` を行う場合に必要。`Read-only` の場合は警告を出力した上でローカルの `git` 認証情報へフォールバックして push します）
   - **Metadata**: 自動的に `Read-only` になります。
   - *(**Organization** で GitHub Projects v2 を利用する場合)* **Permissions** → **Organization permissions** にある **Projects** も `Read and write` に設定してください（Repository permissions 側の Projects は旧 Projects (classic) 用であるため混同しないよう注意してください）。Organization へのインストールや権限変更後は、インストール設定画面で **Accept new permissions** を承認してください。
5. **Where can this GitHub App be installed?** で **Only on this account** を選択し、**Create GitHub App** をクリックします。
6. 作成された App の設定画面で、**About** セクションにある **App ID**（数値）を控えます。
7. 同ページ下部の **Private keys** セクションで **Generate a private key** をクリックし、`.pem` ファイルをダウンロードします。
8. 左サイドバーの **Install App** を開き、対象アカウントに対して **Install** をクリックして、対象リポジトリ（または **All repositories**）へインストールします。

---

## `.pem` ファイルと `.env` の配置

### 1. `.pem` ファイルを安全な場所へ移動

秘密鍵（`.pem`）を Git リポジトリやクラウド同期フォルダ（iCloud 等）には置かず、`~/.config/github-app/` 配下に権限を絞って配置します。

```bash
mkdir -p ~/.config/github-app
chmod 700 ~/.config/github-app

# ダウンロードした .pem ファイルを移動し、所有者のみ読み書き可能にする
mv ~/Downloads/<downloaded-filename>.pem ~/.config/github-app/<app-name>.pem
chmod 600 ~/.config/github-app/<app-name>.pem
```

### 2. `~/.config/github-app/.env` の作成

以下の内容で `~/.config/github-app/.env` を作成し、パーミッションを `600` に設定します。

```dotenv
GITHUB_APP_ID=123456
GITHUB_APP_PRIVATE_KEY_PATH=~/.config/github-app/<app-name>.pem
```

```bash
chmod 600 ~/.config/github-app/.env
```

#### 設定可能な変数一覧

| 変数名 | 必須 | 説明 |
| :--- | :---: | :--- |
| `GITHUB_APP_ID` | 必須 | GitHub App 設定画面の **App ID**（数値） |
| `GITHUB_APP_PRIVATE_KEY_PATH` | 必須 | `.pem` ファイルのパス。`~`、`$HOME`、`${HOME}`、または `.env` からの相対パスを指定可能 |
| `GITHUB_APP_INSTALLATION_ID` | 任意 | 特定の Installation ID を固定したい場合のみ指定（未指定時は対象リポジトリから自動検出） |
| `GITHUB_APP_ENV_FILE` | 任意 | 環境変数として指定した場合、デフォルトの `~/.config/github-app/.env` の代わりに使用する `.env` ファイルパス |

---

## 動作確認

GitHub App をインストール済みのリポジトリディレクトリ内で以下の読み取り専用コマンドを実行すると、設定を確認できます（Issue や PR の変更は行いません）。

### Bot 認証の確認

```bash
# アクセス可能なリポジトリ数が返れば成功
node ~/.gemini/config/plugins/idd-skills/skills/idd-implement/scripts/gh-as-bot.mjs api /installation/repositories --jq '.repositories | length'

# 特定の Issue 取得テスト
node ~/.gemini/config/plugins/idd-skills/skills/idd-implement/scripts/gh-as-bot.mjs issue view <issue-number> --json number,title
```

> [!NOTE]
> Bot の Installation Access Token で `api /user` を呼び出すと `HTTP 403: Resource not accessible by integration` が返りますが、これは個人ユーザーではなく GitHub App（Installation Token）として認証されていることを示す正常な挙動です。

### `.env` が存在しない場合のフォールバック確認

```bash
# 一時的に存在しないパスを指定すると、ローカルでログイン中の gh ユーザー名が表示される
GITHUB_APP_ENV_FILE=/tmp/nonexistent-gh-bot.env \
  node ~/.gemini/config/plugins/idd-skills/skills/idd-implement/scripts/gh-as-bot.mjs api /user --jq .login

# git-as-bot.mjs 経由の git コマンド動作確認
node ~/.gemini/config/plugins/idd-skills/skills/idd-implement/scripts/git-as-bot.mjs status --short
```

---

## セキュリティ設計と運用上の注意

- **秘密鍵とトークンを AI コンテキストに露出させない設計**
  `gh-as-bot.mjs` と `git-as-bot.mjs` は `.env` と `.pem` を内部で読み込み、取得した Installation Access Token をインメモリのみから子プロセスへ渡します（`gh` には `GH_TOKEN` 環境変数、`git` には一時 `GIT_ASKPASS` スクリプトと `IDD_GIT_BOT_TOKEN` 環境変数を使用し、CLI 引数・リモート URL・`.git/config` やディスクへのトークン保存、標準出力への表示は行いません）。[SKILL.md](./skills/idd-implement/SKILL.md) でも AI エージェントが `.env` や `.pem` を直接読み取ることを禁止しています。
- **`git commit` / `git push` 時の Bot 名義と認証**
  GitHub App が設定され認証に成功した場合、`git-as-bot.mjs` は Bot の GitHub アカウント情報（`<app-slug>[bot]` / `<bot-user-id>+<app-slug>[bot]@users.noreply.github.com`）でコミットを作成し、Bot の Installation Access Token を使って HTTPS 経由で `git push` を実行します（ローカルの `origin` リモートが SSH の場合も、`.git/config` を書き換えずに一時的な `-c` オプションで HTTPS 認証に切り替えます）。Bot 設定がない場合・認証失敗時・`Contents: Read and write` 権限不足時は、警告を出力して通常のローカル `git` 著者設定・認証情報へフォールバックします。
  *補足: コミットや PR を Bot 名義で作成することで、AI による変更を分離し、ご自身の個人 GitHub アカウントから PR をレビュー・Approve できるようになります。*

---

## トラブルシューティング

- **`Failed to retrieve GitHub App installation information for repository owner/repo`（`HTTP 404`）**
  - 対象の GitHub リポジトリに GitHub App がインストールされていません。GitHub App 設定の **Install App** から対象リポジトリを追加してください。
- **`Resource not accessible by integration`（`HTTP 403`）または `git push` がローカル認証へフォールバックする**
  - GitHub App の **Repository permissions** で `Issues: Read and write`、`Pull requests: Read and write`、または `Contents: Read and write`（Bot での `git push` に必要）が不足している可能性があります。権限変更後は GitHub 上のインストール画面で変更の承認（**Accept new permissions**）が必要な場合があります。
- **コメント・コミット・PR が個人アカウントのまま作成される**
  - `~/.config/github-app/.env` のパスとファイル名が正確か、また実行時の標準エラー出力に `[gh-as-bot] Warning:` や `[git-as-bot] Warning:`（Bot 認証失敗によるフォールバック警告）が出ていないか確認してください。
  - エージェントが `gh-as-bot.mjs` / `git-as-bot.mjs` を経由せず `gh` や `git` を直接呼び出したり、GitHub MCP ツールを使っていないか確認してください（[SKILL.md](./skills/idd-implement/SKILL.md) では両ラッパーの優先使用を指定しています）。
- **GitHub Project の `Status` が `In Progress` や `In Review` に更新されない**
  - **個人（`User`）リポジトリの場合**: GitHub App の Installation Access Token では個人所有の Projects v2 にアクセスできないため、`update-project-status.mjs` はローカルの `gh` CLI を使用します。`project` スコープが不足している場合は `gh auth refresh -s project` を実行してください。
  - **Organization リポジトリの場合**: GitHub App に **Organization permissions → Projects: `Read and write`** が設定され、Organization 側で承認（**Accept new permissions**）されているか確認してください。
  - **非ブロッキングな挙動**: リポジトリが Projects v2 を使用していない場合、Issue が公開中の Project に未登録の場合、または `Status` に `In Progress` が存在しない場合、`update-project-status.mjs` は通知や警告を出して終了コード `0` で終了し、実装を続行します。`Status` に `In Review` が存在しない場合は、警告なしで PR 作成後の更新をスキップします。
