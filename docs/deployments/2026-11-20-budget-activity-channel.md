# 2026-11-20 予算通知の本番反映

2026-11-20 15時15分（日本時間）に本番稼働と通知先への送信を確認した。反映前は11月3日の `d8051e9` が稼働しており、通知機能のコードと `Discord__BudgetActivityChannelId` の設定が未反映だった。

## 反映した版と投稿先

| 項目 | 値 |
|---|---|
| ソース | `ef67eafa3af02fc76e9382a173f7af193bda50d0` |
| ブランチ | `feat/budget-activity-channel` |
| ホスト | `casru-core-services-vm` |
| コンテナ | `casru-budget-bot` |
| イメージ | `casru/budget-bot:budget-activity-ef67eafa3af0` |
| イメージID | `sha256:73eba2a3f858c6257b8e7c3d4341db85e3dc1aa3c28f8d5ac379e5bb9f6c6e85` |
| アプリDLL SHA-256 | `b1946a1efdeff7270dd9848399e6fe7d5ce26fb62848bc5952c75c99aee7d17e` |
| 投稿先 | `#bot投稿用`（`1564952469107245207`） |

申請作成、申請承認、申請却下、追加予算の付与、管理者による収支の直接入力が保存されると、実行者・班・金額・操作結果を投稿する。申請には申請ID、収支には会計年度と履歴IDを付ける。承認・却下はスラッシュコマンドと申請詳細画面の両方に対応している。[運用資料](../operations.md#チャンネルへの予算通知)

本番のCompose構成は `/home/casru/casru-compose/budget-bot/compose.json` にあり、`budget` サービスへ `Discord__BudgetActivityChannelId` を追加した。設定値は `${Discord__BudgetActivityChannelId-1564952469107245207}` として環境変数から変更できる。反映時には実行コンテナへ渡った値を確認した。

## 検証

- このソースのPostgreSQL統合テストを含む全194件は11月9日に成功している。反映直前の再実行では通常テスト191件が成功し、PostgreSQLの接続指定を必要とする2つのテスト定義はスキップされた。
- 本番で使っていた47個の依存DLLとローカルの依存DLLが一致し、アプリDLLを更新した候補イメージを作成した。検証用プログラムと候補イメージのアプリ・依存DLL全48個も一致した。
- 起動後のConnected、Ready、Globalコマンド登録完了を確認した。実行中のアプリDLLと候補のSHA-256が一致した。
- 本番と同じBotトークン・チャンネル設定・通知サービスを使って、接続確認用の投稿が指定チャンネルに届くことを確認した。検証用投稿は受信確認後に削除した。
- 再起動回数は0、起動ログのエラーは0だった。DBコンテナはhealthyで、起動時刻は `2026-10-29T04:38:13.378348135Z` だった。

## 復旧情報

旧Compose構成、更新後構成、旧イメージ名、反映スクリプト、ビルドログ、通知確認ログ、稼働確認結果を本番ホストの `/root/casru-budget-activity-ef67eafa3af0-fof7zkq4` に保存した。

旧イメージは `casru/budget-bot:budget-commands-d8051e945010`、イメージIDは `sha256:97b9cba3da0d2abd654606c24a84e2b0904183dd0b63aaf2cd12245db0ddbe55`。切り戻しは保存したCompose構成と既存の環境変数を使って `budget` サービスを再作成し、Readyとコマンド登録完了を確認する。
