im pact by arisu.cool 🍓 の Wiki へようこそ。
この Wiki では、im pact の使用(運用)や開発に必要な情報を提供します。


----


# im pact について　

im pact (イン パクト) は、Twitter のツイートを収集するクローラおよびボットです。

<table><tr><td>
<h3>2020年12月現在、再開発中</h3>
im pact は、2020年5月より Twitter の <a href="https://twitter.com/arisu_illust">@arisu_illust</a> にてテスト運用しております。<br>
元々、OSS プロジェクトとしてソースコードを公開する予定でしたが、<br>
根本的に使いやすくするため、公開に先立って、2020年冬より基礎部分から作り直しています。<br>
リリースまでいましばらくお待ちください。
</td></tr></table>

im pact は、柔軟に設計されており、各自でサーバにモジュールをインストールしたり、開発したりすることで、拡張が容易に行えます。
皆さんのアイデア次第で、 Twitter ボット以外にも幅広いユースケースで利用いただけます。

以下に一例を挙げます。

* 担当アイドルに関するイラストの収集・自動RT
    * 自動RTではなく、Discord などに自動投稿することも可能です。またギャラリーページを実装すれば、単に眺めることも可能でしょう。
    * 運用例: [@arisu_illust](https://twitter.com/arisu_illust)
* 担当アイドルに関するトレンドワードの集計・グラフ化
* デレマス総選挙ツイートの集計
* ...

もちろん、アイマス以外への活用も可能です。 [ユースケース](Help-UseCases) もご覧ください。


----


# ドキュメント

## 運用される方へ
- [スタートガイド / Start Guide for Users](Help-StartGuide)　--　はじめての使い方、基本的な概念の説明など
- [アクション / Actions](Help-Actions)　--　使用可能なアクションの一覧、独自のアクションの実装方法
- [ツイートフィルタ / Tweet Filters](Help-TweetFilters)　--　使用可能なツイートフィルタの一覧、独自のツイートフィルタの実装方法
- [ユースケース / Usecases](Help-Usecases)　　--　利用用途の一例 / Some example of use cases and precautions.
- [よくある質問と回答 / FAQ](Help-FAQ)　　--　よくある (？) 質問と回答

## 開発される方へ / For Developers
- [Start Guide for Developers](Dev-StartGuide)  --  Let's start here :)
- [Development of Actions](Dev-Actions) 
- [Development of Tweet Filters](Dev-TweetFilters)
- [Words](Dev-Words)



----