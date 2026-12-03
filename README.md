# VOXEL FRONTIER

ブラウザで遊べるボクセルゲームです。HTML、CSS、JavaScript、PNGテクスチャはGitで管理しています。元のリリース情報は [README.txt](README.txt) を参照してください。

## ローカルで起動

リポジトリ直下で `python3 -m http.server 3000` を実行し、WebGL対応ブラウザで http://localhost:3000/ を開きます。Three.jsはCDNから読み込むため、インターネット接続が必要です。

## Cloudflare Pages

リポジトリ直下の `index.html` がゲームの入口です。リポジトリ直下を公開する静的サイト構成で、ビルドコマンドや依存パッケージのインストールは不要です。`css/`、`js/`、`assets/` は相対パスで読み込まれます。

## 更新履歴

- 2026-12-03 — Cloudflare PagesとGitHubの接続を復旧。`main` への反映を起点に自動デプロイを確認するため、この履歴を追記しました。
