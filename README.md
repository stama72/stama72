# 佐野 環（Tamaki Sano）

早稲田大学 政治経済学部 経済学科の1年生です。  

業務と技術の両方が分かるエンジニアを目指しています。  

現在は[早稲田情報技研・WINC](https://github.com/winc1980)を中心に活動し、web/モバイル開発に取り組んでいます。

## プロジェクト

### WINC BOT：サークルの問い合わせ対応BOT
- **課題:** 新入生からの問い合わせはLINEとInstagramに届くのに、管理画面を開けるのが一部のメンバーだけで、返信がその人たちに偏っていました。
- **できること:** LINEとInstagramのDMに、Discordのフォーラムから返信できます。相談者ごとにスレッドを分け、対応状況をタグで管理します。よくある質問への自動返信と、入会フォームの内容をNotionに記録する機能もあります。
- **担当:** 一人で、企画、設計から実装、デプロイまで
- **技術:** TypeScript, Hono, discord.js, LINE Messaging API, Instagram API, Notion API / Render
- **状況:** Renderで稼働中。リポジトリは非公開です。

### [わせジュール](https://github.com/Aozora-Studio/wasedule)：早稲田生向けの時間割アプリ
- **概要:** MAU1.8万超の早稲田生向けの時間割アプリです。サークルが開発、保守を担っています。
- **担当:** チームメンバーとして、バグ修正、機能開発
- **主な作業:** 大学院生への対応（シラバス検索・空き教室検索・設定への大学院の追加）、ホームウィジェット・シラバスパーサー・学バス時刻表の不具合修正
- **技術:** Flutter, Dart, Riverpod, Firebase, Supabase

### [Waseda Transportation](https://github.com/stama72/waseda-transportation)：授業に間に合う電車がわかるダッシュボード
- **概要:** サークルの学習会で行った4週間のチーム対抗開発の作品です。公共交通オープンデータ（ODPT）を使い、授業に間に合う電車までの残り時間や遅延を表示します。
- **結果:** 6チーム中1位、個人MVP
- **担当:** データ取得処理の共通化（getJson、useOdptカスタムフック）、時刻表からの列車位置の推定、CIとVercelへのデプロイ
- **技術:** React, TypeScript, Vite, Tailwind CSS / Vercel

### [Learning Mentor](https://github.com/winc1980/learning-mentor)：コードを書かずに説明するAIメンター
- **背景:** AIにコードを書かせた初心者は、あとで説明も修正もできなくなりがちです。
- **できること:** Claude CodeやCodexなどのコーディングエージェント向けのプロンプト集です。説明、レビュー、エラー調査の手伝いはしますが、コードは代わりに書きません。
- **担当:** 一人で開発
- **技術:** プロンプト設計, Python, TypeScript, Bun

### [GeoVisula](https://geovisula-frontend.onrender.com/)：国どうしの関係を描く地図
- 国と国の関係を線で表し、その線を編集できる地図のWebアプリ
- 一人で開発 / React, FastAPI, PostgreSQL, Mapbox / Render, Supabase

## スキル
- メイン言語 / バックグラウンド

  Java 
  
- 個人開発で使用

  TypeScript / Python / SQL / Dart / C#  
  React / Hono / FastAPI / Flutter
  
- 学習経験あり

	C・C++
- コーディングエージェント

  Claude code / Antigravity / Orca

- 基本情報技術者

## 趣味 / その他
- Minecraftのサーバー運営経験(Java / MySQL)
- 8年以上の株式投資経験
