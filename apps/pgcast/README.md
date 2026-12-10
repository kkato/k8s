# pgcast

PostgreSQL の機能を毎朝ひとつ、VOICEVOX の対話音声で解説する Podcast を配信する。

- RSS: `https://pgcast.kkato.app/feed.xml`
- 台本は Claude のクラウド定期タスクが平日 6:00 に [kkato/pgcast](https://github.com/kkato/pgcast) の `claude/episodes` ブランチへ push する。
- pgcast は 30 分ごとに新しい台本を取得し、サイドカーの VOICEVOX ENGINE で音声にして PVC `pgcast-data` に保存する。
- Cloudflare Tunnel による HTTPS 配信。RSS と音声の両方に Basic 認証が必要。

## 管理

Argo CD が `resources/` を自動反映する。イメージは kkato/pgcast の GitHub Actions で GHCR へ作成し、Deployment のタグをコミット SHA に固定する。

初回デプロイ前に Secret `pgcast-http-auth` を作成する。キーは `PGCAST_HTTP_USER` と `PGCAST_HTTP_PASSWORD`。認証情報は Git に含めない。

```sh
kubectl -n pgcast create secret generic pgcast-http-auth \
  --from-literal=PGCAST_HTTP_USER=<user> --from-literal=PGCAST_HTTP_PASSWORD=<password>
kubectl -n pgcast logs deployment/pgcast -c pgcast --tail=100
kubectl -n pgcast get pods,pvc,svc
```

設定は `resources/configmap.yaml` を編集して push し、Argo CD の同期後に `kubectl -n pgcast rollout restart deployment/pgcast` で反映する。

VOICEVOX ENGINE は起動に 1 分ほどかかる。pgcast は起動を待ってから台本を処理する。10 分の回で音声化に数分かかる。
