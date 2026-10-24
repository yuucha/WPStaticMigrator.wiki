# 脱WordPress — 静的HTMLへの移行ガイド

## はじめに

私は「#脱WordPress」という考え方を広めたいと思っています。

WordPressは優れたCMSですが、すべてのWebサイトに必要とは限りません。

特に、企業案内やサービス紹介など、更新頻度の低いホームページであっても、WordPress本体、PHP、テーマ、プラグインの継続的なアップデートが必要です。

セキュリティを維持するために、更新のたびに互換性や動作を確認しなければなりません。

**情報を公開することが主な目的なら、静的HTMLへの移行も選択肢の一つです。**

WordPressを否定するのではなく、本当に必要な仕組みだけを残す。それが「#脱WordPress」の考え方です。

## 1. 静的HTML化のメリット

WordPressを静的HTMLへ移行すると、公開サーバーでWordPressやPHPを実行する必要がなくなります。

主なメリットは次のとおりです。

- **セキュリティリスクの軽減**：公開環境からPHPやWordPressの実行機能を取り除ける
- **保守負担の軽減**：WordPress本体やプラグインの更新作業が不要になる
- **シンプルな構成**：HTML、CSS、JavaScript、画像を中心にサイトを運用できる
- **既存デザインの活用**：現在のホームページの外観をできるだけ維持できる
- **ホスティングの自由度**：一般的な静的Webホスティングを利用できる

ただし、静的HTMLでもブラウザ側のJavaScriptや外部サービスなどのセキュリティ管理は必要です。

## 2. どんなサイトに向いている？

### 静的HTML化に向いているサイト

- 更新頻度の低い企業ホームページ
- 会社案内・店舗案内
- 製品やサービスの紹介サイト
- 過去の記事を公開している情報サイト
- 制作会社との保守契約が終了したサイト
- WordPressやPHPのアップデートが難しいサイト

### 別途検討が必要なサイト

- 会員ログインが必要なサイト
- ECサイト
- WordPressの検索機能を利用しているサイト
- 予約システムやデータベースを利用するサイト
- 頻繁にコンテンツを更新するサイト

お問い合わせフォームなどの機能は、外部サービスへの置き換えなどを検討する必要があります。

## 3. [WP Static Migrator](https://github.com/yuucha/WPStaticMigrator)とは？

[WP Static Migrator](https://github.com/yuucha/WPStaticMigrator) は、公開中のWordPressサイトを静的HTMLへ移行するためのオープンソースツールです。

**WordPressの管理画面へのアクセスは不要です。**

公開されているWebサイトのURLからHTML、CSS、JavaScript、画像などを取得し、編集可能なHTMLソースと公開用の静的ファイルを生成します。

制作会社と連絡が取れない場合や、WordPressの管理者アカウントが分からない場合でも、公開中のページを取得して移行を進められる可能性があります。

ただし、ログインが必要なページや、公開されていないコンテンツは取得できません。

現在のバージョンは **v0.1.0（実験的なMVP）** です。移行結果は必ず確認してください。

## 4. WP Static Migratorを使った移行手順

基本的な流れはシンプルです。

### STEP 1：WP Static Migratorをインストール

GitHubから、お使いのOSに対応したアプリを入手します。

- macOS：Apple Silicon搭載Mac、macOS 14以降
- Windows：Windows 10 / 11

[[GitHubリポジトリ・ダウンロード案内](https://github.com/yuucha/WPStaticMigrator)](https://github.com/yuucha/WPStaticMigrator)

### STEP 2：WordPressサイトのURLを指定

静的HTMLへ移行したいWordPressサイトの公開URLを指定します。

例：

`https://example.com/`

WordPressの管理画面にログインする必要はありません。

### STEP 3：「すべて実行」ボタンを押す

アプリの「すべて実行」ボタンを押します。

サイトの取得、静的HTMLの生成、リンクなどの検証をまとめて実行します。

ページ数やサイト構成によって処理時間は異なります。

### STEP 4：「起動」ボタンで確認する

「起動」ボタンを押して、手元のパソコンで生成したサイトを確認します。

元のWordPressサイトと比較しながら、次の点を確認してください。

- ページが正しく表示されるか
- 画像やデザインが再現されているか
- メニューや内部リンクが動作するか
- スマートフォンでも問題なく表示されるか
- フォームやその他の機能に問題がないか

変換結果に問題がある場合は、設定やHTMLを修正して再生成します。

### STEP 5：Webサーバーに公開する

確認が完了したら、生成された `dist/` 内の静的ファイルをWebサーバーに配置します。

HTTPS、URL構造、リダイレクト、SEO設定などを確認し、新しいサイトへの切り替えを行います。

**元のWordPressは、新サイトの動作を十分に確認するまで停止・削除しないでください。**

## 5. 移行後の構成

### WordPressで運用する場合

```text
閲覧者
  ↓
Webサーバー
  ↓
PHP / WordPress
  ↓
データベース
```

### 静的HTMLへ移行した場合

```text
閲覧者
  ↓
Webサーバー
  ↓
HTML / CSS / JavaScript / 画像
```

静的HTML化することで、公開サイトの構成をシンプルにできます。

## 6. 移行前に知っておきたいこと

WP Static Migratorは、公開中のWebページを取得して静的サイトを生成するツールです。

そのため、すべてのWordPressサイトを完全に再現できるわけではありません。

特に、JavaScriptで動的に生成されるコンテンツ、フォーム、検索、会員機能、EC機能などには別途対応が必要です。

また、静的HTML化は、稼働中のWordPressやPHPの脆弱性を直接修正するものではありません。移行が完了するまでは、必要なセキュリティ対策を継続してください。

利用にあたっては、自分が所有・管理しているサイト、または移行の許可を得たサイトを対象にしてください。

## 7. #脱WordPress を広めたい

WordPressが必要なサイトもあれば、必要のないサイトもあります。

大切なのは、Webサイトの目的に合った仕組みを選ぶことです。

私は、更新頻度の低い企業サイトが、PHPやプラグインの更新問題に悩み続ける必要はないと考えています。

静的HTMLという選択肢をもっと多くの人に知ってもらいたい。

そして、WordPressの保守に困っている方が、自分たちのWebサイトの運用方法を見直すきっかけになればと思います。

この考え方に共感いただける方は、ぜひXなどで **#脱WordPress** を使って、経験や意見、移行事例を共有してください。

---

## 関連リンク

- [[WP Static Migrator — GitHub](https://github.com/yuucha/WPStaticMigrator)](https://github.com/yuucha/WPStaticMigrator)
- [[GitHub Issues — 不具合報告・機能提案](https://github.com/yuucha/WPStaticMigrator/issues)](https://github.com/yuucha/WPStaticMigrator/issues)

**Keep your website. Leave WordPress behind.**

#脱WordPress