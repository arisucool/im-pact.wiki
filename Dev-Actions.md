# Development of Actions

本ページは開発者向けの情報です。ユーザ向けの情報は [アクション / Actions](Help-Actions) をご覧ください。


----


## チュートリアル / Tutorial <a name="examples"></a>

#TODO


----


## サンプル / Examples <a name="examples"></a>

* モノリポ / Monorepo: https://github.com/arisucool/im-pact/tree/master/module_packages
* 単一リポジトリ / Single repository: https://github.com/arisucool/im-pact-action-wait-for-seconds


----


## アクションの公開 / Publishing actions

アクションモジュールを開発する際は、`npm init` コマンドでプロジェクトを作成し、パッケージ名 `im-pact-action-***` (*** の部分は自由) のとおりに命名してください。
また `package.json` の `keywords` にて、 `im-pact-action` を付与してください。
詳しくは、 [サンプル](#examples) を参照してください。

開発したパッケージは、[npm](https://www.npmjs.com/search?q=keywords%3Aim-pact-action) にて公開できます。


----


[Home](Home)