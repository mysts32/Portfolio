# 衣装予報

## アプリ概要

Next.jsとSupabase、Gemini APIを用いて、天気・気温・降水確率などの情報をもとに、AIがその日に適した服装を提案するWebアプリです。

「今日何を着ればいいか分からない」という悩みを解決することを目的としています。

## サイトイメージ

ホーム画面の画像を掲載予定です。

## サイトURL

https://ishou-yohou.vercel.app/

## 使用技術

- フロントエンド：Next.js（React）、TypeScript
- バックエンド：Next.js
- データベース：PostgreSQL（Supabase）
- 認証：Supabase Auth
- 天気情報：Open-Meteo API
- AI：Google Gemini API
- デプロイ：Vercel
- バージョン管理：Git、GitHub
- 開発環境：VS Code

## 設計ドキュメント

詳細設計時のワイヤーフレーム、ER図、ワークフロー図の画像はdocsディレクトリに格納しています。

[こちらからアクセス](docs/)

## 機能一覧

- 地域設定機能
- 天気情報取得機能
- 最高気温・最低気温表示機能
- 朝・昼・夜の気温表示機能
- AIによる服装提案機能
  - Gemini APIを使用
- AIによる提案理由表示機能
- 降水確率表示機能
- お気に入り地域管理機能
  - お気に入り地域の登録
  - お気に入り地域の取得
  - お気に入り地域の削除
- ユーザー認証機能
  - 新規登録
  - ログイン
  - ログアウト

## テスト・修正の設計及び実施書
[テスト・修正の設計及び実施書_Googleスプレッドシート](https://docs.google.com/spreadsheets/d/1ph7XaLu4a2k_kDBEpj_ySTBPETJvg5143ZMk5G90DUA/edit?usp=sharing)

## アプリの改善案
[アプリの改善案_Googleスプレッドシート](https://docs.google.com/spreadsheets/d/1fgynpBKhx8zaNkMweeYVQl52bP6Z8dJZOmmY8MHXjQM/edit?usp=sharing)

## 備考
[ESLintの実行結果_GitHub Actions](https://github.com/aihat9161/PortfolioExample_Next.js_BlogAppWorX_ENGINEER-CLASS/actions/runs/14956271682/job/42012343864)

- 活用した生成AIとその用途
  - ChatGPT：要件定義、設計、各種リサーチ
  - v0：アプリのモック作成
  - GitHub Copilot Chat：ローカル環境でのコードの修正相談

- リファクタリングの規則
  - 2つ以上のファイルで使う、行数が10以上のUIコンポーネントはcomponentsフォルダに移行
  - 2つ以上のファイルで使う、行数が10以上の関数はlibフォルダに移行
  - 変数名で2つ以上の単語が入る場合は、「isPublished」のように二つ目以降の単語の頭を大文字とする
