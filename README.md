# PlayerSynchronizer
Supabaseにプレイヤーデータを同期します

## FSLinkへの統合について

本プラグインの処理（ログイン時のプレイヤー行作成、access_log記録、退出時のlast_logout_location更新）は、FSLinkに統合されました（freeserverproject/FSLink PR #5）。

FSLink側の統合版をデプロイする際は、本プラグインを停止してください。同じイベントを両プラグインが記録すると、access_logの二重記録などが起こります。
