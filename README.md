## 🚨 開発中断中

- 共通化に時間をかけるのは個人開発プロジェクトを複数開発後
- 収益が出た時目たら
- プロジェクトが育ってきてパターンがわかってきてから  
  のような状態になってからで良い。 一旦は最低限の最適化でアプリを動かすようにする

**プログラムを目的化するのではなく、事業開発を目的にするべき**

> Next.js における API 通信を標準化したいタイミングで以下を確認しながら標準化を作成していくこと

## Next.js API Fetch 標準化プロジェクト

Next.js における API の Fetch 関連を標準化するためにプロジェクトです。  
以下 2 つのプロジェクトを参考に Next.js 向けに標準化処理を記述します。  
[typescript x react x fetch](https://github.com/kandalog/react-api-common-fetch)  
[javascript x react x axios](https://github.com/kandalog/react-api-common-axios)

## プロジェクトの意義

- 上記 2 つは Next.js の fetch を利用していないため no-cache 等が反映されていない
- Response や validation message の表示など Next.js(src dir あり)に fit していない
- 上記 ts version は型情報に不足がある

このプロジェクトを通じて next.js での fetch 共通化がコピペで実装できることで今後の個人開発が楽になる

## ローカル環境構築方法

```
1 clone this repository

2 cp .env.sample ./.docker/frontend/.env

3 cd frontend && npm ci

4 docker compose up -d

5 open http://localhost:3000 (open commandがない場合は手動で開く)
```
