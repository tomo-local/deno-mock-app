# Deno Mock App

Deno と [Fresh](https://fresh.deno.dev/) で作ったモックアプリです。ポケモンの一覧と詳細を表示します。

## 使い方

アプリは `src/` にあります。

```bash
cd src
deno task start
```

## タスク

| コマンド | 説明 |
|----------|------|
| `deno task start` | 開発サーバーを起動(変更を監視) |
| `deno task check` | フォーマット・lint・型チェック |
| `deno task build` | ビルド |
| `deno task preview` | ビルド結果を起動 |

## 構成

| フォルダー | 内容 |
|------------|------|
| `src/routes/` | ページと API |
| `src/islands/` | ブラウザーで動くコンポーネント(`PokemonView` など) |
| `src/components/` | 共通のコンポーネント |
| `.github/workflows/` | CI と Deno Deploy へのデプロイ |
