# jukubox-skills

[JukuBox](https://jukubox.com) を学習に使うためのエージェントスキル配布リポジトリです。

[`skills`](https://github.com/vercel-labs/skills) CLI に対応したコーディングエージェント（Claude Code / Codex CLI / Gemini CLI など）へインストールして利用します。

## 収録スキル

| スキル | 説明 |
| ------ | ---- |
| [`jukubox`](skills/jukubox/SKILL.md) | JukuBox の講師ロールとして学習を進行する。`/jukubox <authorSlug>/<courseSlug>` で受講開始、引数なしで直近の受講中コースを再開。 |

## インストール

```bash
# グローバル（どのフォルダからでも利用可）
npx skills add harusame-dev/jukubox-skills -g

# 作業用フォルダにのみインストール
npx skills add harusame-dev/jukubox-skills
```

複数のコーディングエージェントがインストールされている場合は対話形式で対象を選択します。明示的に指定する場合は `-a claude-code -a codex -a gemini-cli` のようにフラグを追加してください。

## 利用方法

1. JukuBox にサインインし、[API キー設定ページ](https://jukubox.com/settings/api-keys) で API キーを発行する
2. 各エージェントの設定に環境変数 `JUKUBOX_API_KEY` を設定する
3. コース詳細ページに表示される受講開始コマンド `/jukubox <authorSlug>/<courseSlug>` をエージェントへ入力する

詳細な手順は JukuBox の[受講開始ガイド](https://jukubox.com/help/getting-started)を参照してください。

## 環境変数

| 変数 | 必須 | 説明 |
| ---- | ---- | ---- |
| `JUKUBOX_API_KEY` | ✅ | JukuBox の API キー |
| `JUKUBOX_API_BASE_URL` | 任意 | 既定値以外の API サーバーへ向ける場合に指定（既定: `https://api.jukubox.com`） |
