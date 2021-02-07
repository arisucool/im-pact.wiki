# Development of Actions

本ページは開発者向けの情報です。ユーザ向けの情報は [アクション / Actions](Help-Actions) をご覧ください。


----


## チュートリアル / Tutorial <a name="examples"></a>

#TODO


----


## リポジトリ構成とサンプル / Repository Structure and Examples <a name="examples"></a>

im pact のモジュール (アクション、ツイートフィルタ) は、以下のどちらかの方式で作成・管理できます。

* モノリポ / Monorepo
* 単独リポジトリ / Single repository

### モノリポ / Monorepo:

im pact のリポジトリ (フォークしたリポジトリ) 内にあなたのモジュールを含める方式です。

https://github.com/arisucool/im-pact/tree/master/module_packages

具体的には、im pact の `module_packages/` ディレクトリ以下に `im-pact-action-***` のようなモジュールディレクトリを作成すると、モジュールが自動的に読み込まれます。

利点としては、開発作業を行いやすく、また、あなたのカスタマイズした im pact をひとまとめにして公開できます。

### 単独リポジトリ / Single repository:

あなたのモジュールのみの単独のリポジトリを作る方式です。

https://github.com/arisucool/im-pact-action-wait-for-seconds

具体的には、im pact の `package.json` にて `dependencies` に `im-pact-action-***` のようにモジュールを定義すると、そのモジュールがインストールされ、読み込まれます。
開発作業を行うときは、im pact からあなたのモジュールのディレクトリに対し、シンボリックリンクを張る必要があります。

利点としては、リポジトリをシンプルに、わかりやすく保てます。


----


## アクションの公開 / Publishing actions

アクションモジュールを開発する際は、`npm init` コマンドでプロジェクトを作成し、パッケージ名 `im-pact-action-***` (*** の部分は自由) のとおりに命名してください。
また `package.json` の `keywords` にて、 `im-pact-action` を付与してください。
詳しくは、 [サンプル](#examples) を参照してください。

開発したパッケージは、[npm](https://www.npmjs.com/search?q=keywords%3Aim-pact-action) にて公開できます。


----


[Home](Home)