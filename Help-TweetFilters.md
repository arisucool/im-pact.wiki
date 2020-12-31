# ツイートフィルタ

収集したツイートから投稿対象ツイートを抽出するためのフィルタです。

これらのフィルタは、各トピックにおいて使用できます。複数のフィルタを組み合わせることも可能です。

また、フィルタの仕組みは柔軟に設計されており、 [npm (im-pact-filter-*)](https://www.npmjs.com/search?q=im-pact-filter-) でフィルタを入手したり、独自のフィルタを開発して公開することも可能です。


## フィルタの一覧

以下に既存 (または開発予定) のフィルタの一覧を挙げます。


<table>
    <tr>
        <th>フィルタ名</th>
        <th>概要</th>
        <th>適用対象</th>
        <th>永続化</th>
        <th>定期処理</th>
        <th>設定項目</th>
    </tr>
    <tr>
        <th><a href="https://www.npmjs.com/package/@arisucool/im-pact-filter-tf-illust-image-classification" target="_blank">TfIllustImageClassicationFilter</a></th>
        <td>Tensorflow によるイラスト判定フィルタ</td>
        <td>画像</td>
        <td>×</td>
        <td>×</td>
        <td>-</td>
    </tr>
    <tr>
        <th>TweetRTsFilter</th>
        <td>ツイートのリツイート数によるフィルタ</td>
        <td>ツイートのRT数</td>
        <td>×</td>
        <td>×</td>
        <td>-</td>
    </tr>
    <tr>
        <th>TweetLikesFilter</th>
        <td>ツイートのいいね数によるフィルタ</td>
        <td>ツイートのいいね数</td>
        <td>×</td>
        <td>×</td>
        <td>-</td>
    </tr>
    <tr>
        <th>TweetAuthorProfileBayesianFilter</th>
        <td>ツイートした人のプロフィールに対するベイジアンフィルタ</td>
        <td>ツイートしたユーザのプロフィール</td>
        <td>◯</td>
        <td>×</td>
        <td>
            <ul>
                <li>しきい値　(小数)</li>
            </ul>
        </td>
    </tr>
    <tr>
        <th>RetweetAuthorProfileBayesianFilter</th>
        <td></td>
        <td>リツイートしたユーザのプロフィール</td>
        <td>◯</td>
        <td>×</td>
        <td>
            <ul>
                <li>しきい値　(小数)</li>
            </ul>
        </td>
    </tr>
    <tr>
        <th>TweetTextRegExpFilter</th>
        <td>ツイートの本文に対する正規表現によるフィルタ</td>
        <td>ツイートの本文</td>
        <td>×</td>
        <td>×</td>
        <td>
            <ul>
                <li>正規表現パターン　(文字列)</li>
            </ul>
        </td>
    </tr>
    <tr>
        <th>FoloweeProfileBayesianFilter</th>
        <td>フォロイーのプロフィールから◯◯Pっぽさを学び、ツイートを分類するベイジアンフィルタ</td>
        <td>ツイート(およびリツイート)したユーザのプロフィール</td>
        <td>◯</td>
        <td>◯</td>
        <td>
            <ul>
                <li>#TODO</li>
            </ul>
        </td>
    </tr>
    <tr>
        <th>FoloweeReactionPercentageFilter</th>
        <td>当該ツイートを RT または いいねしたユーザのうち、フォロイーが何割以上いるかを元にツイートを分類するフィルタ</td>
        <td>ツイートのリツイートまたはいいね</td>
        <td>◯</td>
        <td>◯</td>
        <td>
            <ul>
                <li>#TODO</li>
            </ul>
        </td>
    </tr>
</table>


----


## フィルタの開発・公開について

パッケージを開発する際は、`npm init` コマンドでプロジェクトを作成し、パッケージ名 `im-pact-filter-***` (*** の部分は自由) のとおりに命名してください。
開発したパッケージは、npm にて公開できます。

 #TODO


----


[Home](Home)