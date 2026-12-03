# idd-changelog

[English](./README.md) | [日本語](./README.ja.md)

リポジトリの **GitHub Pull Request・Issue・Git タグ・GitHub Release** から、`CHANGELOG.md` を新規作成または差分追記するスキル（[`SKILL.md`](./SKILL.md)）です。[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) 形式に準拠し、各項目への GitHub Issue / PR リンク、リリースタグによるバージョン記載、およびリリース済みかどうかのステータス表示を備えます。

作成された `CHANGELOG.md` は人間向けの変更履歴としてだけでなく、**AI エージェント（`idd-issue`・`idd-clarify`・`idd-implement` 等）が過去の改修経緯と参照すべき Issue / PR を素早く辿るためのリファレンス**も兼ねます。

---

## 使い方・プロンプト例

AI コーディングエージェント上で `/idd-changelog` と入力するか、自然文で `idd-changelog` の利用を指示してください。

### 1. `CHANGELOG.md` を新規作成または差分更新する

```text
/idd-changelog
```

```text
idd-changelog を使って、GitHub の Issue・PR・リリースタグから CHANGELOG.md を作成／更新してください
```

*（すでに `CHANGELOG.md` が存在する場合は、記載されている最新の日付・タグを自動検出し、過去履歴を保持したまま最新日付以降の差分のみを追記・昇格します。）*

### 2. 日本語で `CHANGELOG.md` を作成・更新する

```text
/idd-changelog 前回更新以降にマージされた PR とクローズされた Issue から、日本語で CHANGELOG.md を差分更新してください
```

### 3. 全履歴から `CHANGELOG.md` を最初から作り直す

```text
/idd-changelog すべてのリリースタグ・マージ済み PR・クローズ済み Issue から CHANGELOG.md を最初から再生成してください
```

### 4. リリース前の未リリース項目整理・リリース状態確認に使う

```text
/idd-changelog 未リリースの PR と Issue を Unreleased に整理し、既存タグが GitHub Release として公開済みかも反映してください
```

---

## 実行フローの概要

1. **環境確認と既存 `CHANGELOG.md` の解析**: `gh auth status` とリポジトリ情報（`gh repo view`）を確認し、既存の `CHANGELOG.md` がある場合は最新の日付・最新タグ・`[Unreleased]` の記載内容・記載済み PR / Issue 番号を抽出します。
2. **GitHub / Git 情報の収集**: Git タグ（`git tag`）、GitHub Release（`gh release list`）、マージ済み PR（`gh pr list --state merged`）、完了クローズ済み Issue（`gh issue list --state closed`）を取得します（差分更新時は最新日付以降を対象とします）。
3. **リリースタグ紐づけ・リリース状態判定・重複排除**: 各 PR / Issue を含まれるリリースタグ（未含入なら `[Unreleased]`）へ分類し、タグごとにリリース状態（`Released` / `Pre-release` / `Draft release` / `Tagged only`）を判定します。PR と紐づく Issue は 1 項目にまとめて両方のリンクを付与し、既出項目は重複を排除します（新規タグに入った `[Unreleased]` 項目は新バージョンへ昇格します）。
4. **Keep a Changelog 形式での整形（AI 参照向け記述）**: `Added` / `Changed` / `Deprecated` / `Removed` / `Fixed` / `Security` に分類し、領域・機能名がわかりやすい説明とクリック可能な `[PR #N](...)` / `[Issue #M](...)` リンク、およびファイル末尾の比較・リリース参照リンクを生成します。
5. **ファイル更新と結果検証**: 過去履歴を壊さずに `CHANGELOG.md` を作成・更新し（勝手な `git commit` / `git push` / `git tag` は行いません）、更新サマリーを報告します。

---

## 前提条件とポイント

- **前提条件**:
  - **GitHub CLI (`gh`)** が `gh auth login` で認証済みであること
  - 対象の GitHub リポジトリに紐づくローカル Git リポジトリ内で実行すること
- **GitHub 側は読み取り専用（ローカル `gh` のみ使用）**: `gh-as-bot.mjs` や GitHub App Bot は使用せず、GitHub 上の Issue・PR・Release・タグを変更しません。
- **既存履歴を壊さない差分追記**: 既存の `CHANGELOG.md` がある場合は最新日付以降の差分のみを追記・昇格し、過去の記載や手動編集を保持します（明示的に全再生成を指定した場合を除く）。
- **リリース済みかどうかが一目でわかる表記**: 公開済み GitHub Release（`Released`）、`Pre-release`、`Draft release`、タグのみ未公開（`Tagged only`）、未リリース（`Unreleased`）を明確に区別して記載します。
- **他スキルとの連携（AI リファレンス活用）**: `idd-issue`・`idd-clarify`・`idd-implement` は、リポジトリに `CHANGELOG.md` が存在する場合にそれを参照し、過去の改修履歴や関連する Issue / PR を踏まえて要件整理・仕様確認・実装を行います。
- **安全なローカル編集**: 変更対象は `CHANGELOG.md` のみで、コミット・タグ作成・プッシュはユーザーからの明示的指示がない限り実行しません。

---

## セットアップ・詳細ドキュメント

プラグイン全体のインストール方法（Google Antigravity グローバルプラグイン、`git subtree` によるプロジェクト単位導入）や `idd-issue`・`idd-clarify`・`idd-implement` との連携については、本体リポジトリの README を参照してください。

- [本体 README（日本語）](https://github.com/sawarame/idd-skills/blob/main/README.ja.md)
- [スキル定義（`SKILL.md`）](./SKILL.md)
