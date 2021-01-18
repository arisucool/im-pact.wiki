# アクション


## アクションの一覧

以下に既存 (または開発予定) のアクションの一覧を挙げます。


<table>
    <tr>
        <th>アクション名</th>
        <th>カテゴリ</th>
        <th>概要</th>
        <th>設定項目</th>
    </tr>
    <tr>
        <th>ApprovalOnDiscordAction</th>
        <th>待機・承認系</th>
        <td>ツイートを Discord へ投稿し、次のアクションへ遷移するか承認を得るアクション</td>
        <td>#TODO</td>
    </tr>
    <tr>
        <th>WaitForScheduleAction</th>
        <th>待機・承認系</th>
        <td>指定したスケジュールになったら次のアクションへ遷移するアクション</td>
        <td><ul><li>一回あたりの受け入れ件数</li></ul></td>
    </tr>
    <tr>
        <th>WaitForSecondsAction</th>
        <th>待機・承認系</th>
        <td>指定した時間が経過したら次のアクションへ遷移するアクション</td>
        <td>#TODO</td>
    </tr>
    <tr>
        <th>RetweetAction</th>
        <th>投稿系</th>
        <td>ツイートをリツイートするアクション</td>
        <td>#TODO</td>
    </tr>
    <tr>
        <th>PostToDiscordAction</th>
        <th>投稿系</th>
        <td>ツイートを Discord へ投稿するアクション</td>
        <td>#TODO</td>
    </tr>
    <tr>
        <th>PostToIFTTTAction</th>
        <th>投稿系</th>
        <td>ツイートを IFTTT Webhook へ投稿するアクション</td>
        <td>#TODO</td>
    </tr>
</table>


----


## アクションの開発・公開について

パッケージを開発する際は、`npm init` コマンドでプロジェクトを作成し、パッケージ名 `im-pact-action-***` (*** の部分は自由) のとおりに命名してください。
開発したパッケージは、npm にて公開できます。

 #TODO


----


[Home](Home)