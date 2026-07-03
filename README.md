# GitHub と Codex の連携入門

この README は、GitHub 上のリポジトリで OpenAI Codex を使うときの全体像を、はじめて触る人にもわかるように整理したものです。

Codex は、コードを読んだり、修正案を作ったり、レビューしたりできるコーディングエージェントです。GitHub と連携すると、ローカル PC だけでなく、プルリクエストや CI/CD の流れの中でも Codex を使えるようになります。

## まず押さえる全体像

GitHub 連携には、大きく分けて 3 つの使い方があります。

| 使い方 | 何ができるか | 向いている場面 |
| --- | --- | --- |
| Codex web / Codex cloud | GitHub リポジトリを Codex に接続し、作業を依頼して PR 作成まで進められる | 機能追加、バグ修正、調査などを Codex に任せたいとき |
| GitHub PR レビュー | PR コメントで `@codex review` と書くと、Codex が差分をレビューする | 人間のレビュー前に重大な問題を見つけたいとき |
| Codex GitHub Action | GitHub Actions のワークフローから Codex を実行する | CI の中で定型レビュー、リリース準備、移行作業を自動化したいとき |

どれか 1 つだけを選ぶ必要はありません。たとえば、普段は PR で `@codex review` を使い、重要なリポジトリでは GitHub Actions で自動チェックも走らせる、という組み合わせもできます。

## 1. Codex と GitHub を接続する

Codex が GitHub リポジトリを扱うには、まず GitHub アカウントや対象リポジトリへのアクセス設定が必要です。

基本の流れは次のとおりです。

1. コードを GitHub のリポジトリに push する。
2. [Codex](https://chatgpt.com/codex) を開く。
3. GitHub との接続を設定する。
4. Codex に使わせたい organization や repository を許可する。
5. 必要に応じて Codex cloud の environment を作成する。

会社やチームの ChatGPT ワークスペースを使っている場合は、管理者側で Codex cloud や GitHub Connector の利用が許可されている必要があります。

## 2. PR で Codex にレビューしてもらう

一番わかりやすい使い方は、GitHub のプルリクエストで Codex にレビューを依頼する方法です。

PR のコメント欄に次のように書きます。

```text
@codex review
```

すると Codex は PR の差分を読み、リポジトリのルールを考慮しながらレビューします。GitHub 上では、重大度の高い問題に絞ってコメントするため、レビュー欄が細かい指摘で埋まりにくいのが特徴です。

レビュー観点を指定したい場合は、コメントに目的を足します。

```text
@codex review for security regressions
```

Codex の指摘を受けて、そのまま修正も依頼できます。

```text
@codex fix the P1 issue
```

この場合、Codex は PR の文脈を使って cloud task を開始し、権限があればブランチへ修正を反映できます。

## 3. 自動レビューを有効にする

毎回 `@codex review` と書くのが手間な場合は、自動レビューを使えます。

流れは次のとおりです。

1. Codex cloud を対象リポジトリで使える状態にする。
2. [Codex の code review 設定](https://chatgpt.com/codex/settings/code-review) を開く。
3. 対象リポジトリで Code review を有効にする。
4. 必要なら Automatic reviews を有効にする。

自動レビューを有効にすると、新しい PR がレビュー対象になったときに Codex が自動でレビューを投稿します。

## 4. AGENTS.md で Codex にプロジェクトのルールを伝える

Codex は、リポジトリ内の `AGENTS.md` を読んでから作業できます。つまり、チームの開発ルールやレビュー観点をファイルとして置いておくと、Codex のレビューや修正がプロジェクトに合いやすくなります。

たとえば、リポジトリ直下に次のような `AGENTS.md` を置きます。

```md
# AGENTS.md

## Repository expectations

- 変更後は関連するテストを実行する。
- public API の挙動を変える場合は README か docs を更新する。
- 依存パッケージを追加する前に理由を説明する。

## Review guidelines

- 認証や認可の抜け漏れを重点的に確認する。
- 個人情報やシークレットをログに出していないか確認する。
- エラー処理が利用者にとってわかりやすいか確認する。
```

特に GitHub の Codex code review では、`Review guidelines` のようなレビュー方針を書いておくと、Codex が PR 差分を見るときの観点として使えます。

## 5. GitHub Actions から Codex を実行する

GitHub Actions で Codex を使うと、CI の中で定型的なチェックやレビューを自動化できます。OpenAI 公式の GitHub Action として `openai/codex-action@v1` が用意されています。

最小イメージは次のような形です。

```yaml
name: Codex PR Review

on:
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  codex:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
      issues: write
    steps:
      - uses: actions/checkout@v5
        with:
          fetch-depth: 0

      - name: Run Codex
        uses: openai/codex-action@v1
        with:
          openai-api-key: ${{ secrets.OPENAI_API_KEY }}
          prompt: |
            この pull request の差分をレビューしてください。
            重大なバグ、セキュリティリスク、テスト不足を優先して指摘してください。
```

実運用では、長い prompt を `.github/codex/prompts/review.md` のようなファイルに切り出すと管理しやすくなります。

```text
.github/
  workflows/
    codex-review.yml
  codex/
    prompts/
      review.md
```

## 6. セキュリティで気をつけること

Codex はコードや PR の内容を読むため、権限設計が大切です。

特に GitHub Actions で使う場合は、次を意識します。

- `OPENAI_API_KEY` は GitHub Secrets に保存する。
- API キーを job 全体の環境変数として広く渡さない。
- workflow の `permissions` は必要最小限にする。
- 外部 contributor の PR から無条件に強い権限で実行しない。
- PR 本文やコメントを prompt に入れる場合は、プロンプトインジェクションに注意する。
- Codex の指摘や修正は、最終的に人間が確認してから merge する。

Codex は便利ですが、チームのレビュープロセスやブランチ保護を置き換えるものではありません。人間のレビューを助ける追加の目として使うのが安全です。

## 7. このリポジトリで次にやるとよいこと

このリポジトリで Codex 連携を試すなら、次の順番がおすすめです。

1. `README.md` を commit して GitHub に push する。
2. `AGENTS.md` を追加して、Codex に守ってほしいルールを書く。
3. GitHub で PR を作り、コメントに `@codex review` と書いて試す。
4. 慣れてきたら GitHub Actions で `openai/codex-action@v1` を使う。

小さく始めるなら、まずは PR コメントで `@codex review` から試すのが一番わかりやすいです。

## 参考リンク

この README は、2026-07-03 時点の OpenAI 公式 Codex manual をもとに整理しています。

- [Codex](https://chatgpt.com/codex)
- [Codex code review settings](https://chatgpt.com/codex/settings/code-review)
- [OpenAI Codex: GitHub integration](https://developers.openai.com/codex/integrations/github)
- [OpenAI Codex: GitHub Action](https://developers.openai.com/codex/github-action)
- [OpenAI Codex: AGENTS.md guide](https://developers.openai.com/codex/guides/agents-md)
- [openai/codex-action](https://github.com/openai/codex-action)
