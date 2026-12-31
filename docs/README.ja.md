<p align="center"><img src="media/icon.svg" width="92" alt=""></p>

<h1 align="center">Andy</h1>

<h3 align="center">スマホをAIエージェントにしました</h3>

<p align="center">
  AndroidスマホをAI化するアプリです。<br>
  頼めば、ほかのアプリを代わりに操作します。
</p>

<p align="center">
  <a href="https://github.com/seobi-ai/andy-ai/releases/latest"><img src="media/download-ja.png" height="54" alt="APKをダウンロード"></a>
</p>

<p align="center"><sub>アプリは無料 · 広告なし · Android 8.0以降<br>ChatGPT Plus・Pro、またはAPIキーが必要です</sub></p>

<p align="center"><a href="../README.md">English</a> · <a href="README.ko.md">한국어</a> · 日本語 · <a href="README.zh-CN.md">简体中文</a></p>

<p align="center">
  <a href="https://andy-ai.app/ja/#films">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (max-width: 600px)" srcset="media/hero-ja-tall-still.webp">
      <source media="(prefers-reduced-motion: reduce)" srcset="media/hero-ja-still.webp">
      <source media="(max-width: 600px)" srcset="media/hero-ja-tall.webp">
      <img src="media/hero-ja.webp" width="832" alt="パークスロープでの60ドルのデートを頼むと、AndyがMuse、ChatGPT、Claudeを順番に開いて質問を入力し、答えをひとつのプランにまとめる画面">
    </picture>
  </a>
</p>

<p align="center"><sub>AndyがほかのAIアプリを3つ順番に操作して質問し、答えをひとつにまとめます。<br>韓国語のスマホで撮った実際の録画を短くしました。アプリは日本語にも対応しています。</sub></p>

<p align="center"><a href="#はじめ方">インストール方法</a> · <a href="https://andy-ai.app/ja/#films">動画</a></p>

## できること

目標は<b>スマホの100% AI化</b>です。

### ほかのアプリの操作

頼むと、スマホのアプリを開いて画面を直接操作します。

- 上の動画のように、ほかのAIアプリも操作します。
- 決まったメニューはなく、うまくいった作業は手順を覚えておきます。

どれも私が実際に頼んだことです。

<p align="center">
  <picture><source media="(prefers-reduced-motion: reduce)" srcset="media/map-ja-still.webp"><img src="media/map-ja.webp" width="400" alt="AndyがGoogleマップでブランチの店を探し、広告を飛ばして評価4.8の店と週末の営業時間を確認する画面"></picture>
  <picture><source media="(prefers-reduced-motion: reduce)" srcset="media/msg-ja-still.webp"><img src="media/msg-ja.webp" width="400" alt="AndyがTelegramでメッセージを送信する画面"></picture>
  <picture><source media="(prefers-reduced-motion: reduce)" srcset="media/chk-ja-still.webp"><img src="media/chk-ja.webp" width="400" alt="Andyがアプリの中から出席チェックを探してポイントを受け取る画面"></picture>
  <picture><source media="(prefers-reduced-motion: reduce)" srcset="media/gift-ja-still.webp"><img src="media/gift-ja.webp" width="400" alt="Andyがトークから届いたギフト券を探し、登録画面に番号を入力して、最後のタップを利用者に任せる画面"></picture>
</p>

<p align="center"><sub>こちらも実際の録画です（一部は韓国のアプリ）。<br>ギフト券の最後のタップとパスワードは自分で操作しました。</sub></p>

### Andy自体の機能

- <b>自動録音</b><br>近くで話し声がすると録音を始めます。
- <b>自動家計簿</b><br>決済の通知が届くと記録します。今は韓国のカードと銀行だけに対応しています。
- <b>予定の整理</b><br>予約の通知から、カレンダーに入れる予定を見つけます。
- <b>自動実行</b><br>決めた時間や場所で、お知らせや要約を届けます。
- <b>スマホの機能</b><br>アラーム、連絡先、位置情報、ライトを直接扱います。

自動録音、自動家計簿、予定の整理は、<b>オンにするまで動きません</b>。<br>
ほかの人の声は、同意を得てから録音してください。

<p align="center">
  <picture><source media="(prefers-reduced-motion: reduce)" srcset="media/rec-ja-still.webp"><img src="media/rec-ja.webp" width="400" alt="声が聞こえるとAndyが自動で録音を始めて保存する画面。初期設定はオフ"></picture>
</p>

## はじめ方

### 1. [APK](https://github.com/seobi-ai/andy-ai/releases/latest)（ARM64）をインストールします

Google Playは、AIがスマホを自分で操作することを制限しています。そのため、アプリのファイル（APK）を直接インストールします。

- <b>Galaxyですぐにブロックされ、OKボタンしか出ないときは、</b><br>設定 → セキュリティおよびプライバシー → <b>自動ブロッカー</b>を一時的にオフにし、インストールしたらすぐにオンに戻します。
- <b>アプリのスキャンを勧められたら、</b><br><b>アプリをスキャン</b>を押します。GoogleがAndyを確認し、結果を表示します。
- <b>Playプロテクトにブロックされたら、</b><br>Playストアのプロフィール → Playプロテクト → 設定でアプリのスキャンを一時的にオフにし、インストールしたらすぐにオンに戻します。

> <b>なぜブロックされる？</b><br>
> AndyはスマホをAI化するアプリなので、画面の操作から通知まで、スマホの機能を幅広く使います。<br>
> Playストア以外から入れたアプリがこうした機能を使うと、Playプロテクトが自動でブロックすることがあります。<br>
> 何をオンにするかは自分で選べます。 [Googleの説明](https://developers.google.com/android/play-protect/warning-dev-guidance?hl=ja)

### 2. 使うAIを接続します

ChatGPT（Plus・Pro）にログインするか、OpenAIまたはClaudeのAPIキーを入力します。

### 3. 「Andy 画面操作」をオンにします

Andyが画面を見て代わりに操作できるようになります。<br>
設定画面はAndyが開きます。

<b>スイッチがグレーなら</b><br>一度タップし、Andyのアイコンを長押しして、アプリ情報 → ⋮ → <b>制限付き設定を許可</b>の順に選びます。

あとはこう頼んでみてください。

> 「Googleマップで近くのブランチにいい店を探して。」

## プライバシー・安全・料金

### データ

- <b>保存</b><br>Andyにはサーバーがありません。<br>会話と録音はスマホの中に保存され、利用状況も収集しません。<br>Googleのバックアップがオンなら、会話や一部の録音、通知の記録なども含まれることがあります。
- <b>接続したAI</b><br>お願いしたことを進めるために、お願いした内容と、Andyが読み取った画面、連絡先、位置情報などを、自分で接続したAI（ChatGPT、Claude）に直接送ります。<br>作った私も見ることはできません。<br>ほかのアプリの通知の読み取りを許可すると、頼んでいなくても一部の通知が送られることがあります。これは設定でオフにできます。<br><a href="https://andy-ai.app/apk/privacy/">プライバシーポリシー</a>（韓国語）

### 安全

- <b>権限</b><br>必要なのは、画面の読み取りと操作、Andyの通知の表示だけです。ほかは任意です。
- <b>確認</b><br>支払い、送金、危険な削除の前には確認を求めますが、メッセージの送信前には求めません。<br><b>確認</b>モードなら、すべて確認を求めます。
- <b>パスワード</b><br>パスワードや認証コードは代わりに入力しません。
- <b>停止</b><br>画面に2回触れると一時停止します。

### 料金

- Andyは手数料を取りません。
- ChatGPTは自分のプランの利用枠を使い、APIキーは使った分だけ料金がかかります。

## しくみ

接続したAIが作業ごとに合った方法を選び、Andyが終わるまで続けて実行します。

- <b>スマホの機能</b><br>カレンダー、連絡先、アラーム、位置情報は、アプリを開かずに直接使います。
- <b>接続したサービス</b><br>NotionやTodoistなどを接続しておけば、そのアプリを開かずに使えます。
- <b>画面の操作</b><br>アプリでしかできないことは、画面を読み取り、必要ならスクリーンショットも見ながら、タップや入力をします。
- <b>記憶</b><br>教えた好みと、うまくいった作業の手順を覚えておきます。

インストール後は、パソコンもroot化も不要です。

## 著作権

© 2026 Seobi. All rights reserved.

- Andyのアプリ、ロゴ、キャラクター、このページの文章と動画の権利はSeobiに帰属します。
- アプリは誰でも無料でインストールして使えますが、許可なく改変したり再配布したりすることはできません。
- アプリに含まれるオープンソースの部品には、それぞれのライセンスが適用されます。
- 動画に映るほかのアプリの名前と画面の権利は、各社に帰属します。

---

<sub>自分のデータがどこへ行くのか心配で、自分用に作ったアプリです。<br>
OpenClawとHermes Agentから着想を得た独立プロジェクトで、ここに出てくるサービスとは提携していません。<br>
質問や不具合は<a href="https://github.com/seobi-ai/andy-ai/issues">Issues</a>へお寄せください。 公式サイト：<a href="https://andy-ai.app/ja/">andy-ai.app/ja</a></sub>

<p align="center">
  <a href="https://github.com/seobi-ai/andy-ai/releases/latest"><img src="media/download-ja.png" height="54" alt="APKをダウンロード"></a>
</p>
