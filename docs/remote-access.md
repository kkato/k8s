# 自宅 LAN 外からのアクセス（Cloudflare Tunnel + WARP）

外出先から nuc01〜05 に SSH / kubectl で入るための経路。自宅 LAN `192.168.10.0/24` を Cloudflare Tunnel で公開し、Mac の WARP クライアント経由で LAN の IP に直接つなぐ。

cloudflared は k8s の外（各 NUC の systemd）で動かす。クラスタが壊れても NUC に入って直せるようにするため。同じトンネルを 5 台すべてで動かすので、1 台でも生きていれば届く。

```mermaid
flowchart TB
  mac["Mac（WARP ON）<br/>ssh 192.168.10.113 / kubectl"]
  enroll{"WARP に登録済みの端末か"}
  split{"宛先が<br/>192.168.10.0/24 か"}
  tunnel{"トンネル nuc<br/>（nuc01〜05 の cloudflared）"}
  target["LAN 内の宛先<br/>例: nuc03:22, nuc01:6443"]
  deny1["接続できない"]
  deny2["WARP を通らない<br/>（通常のインターネットへ）"]
  down["届かない"]

  mac --> enroll
  enroll -->|"未登録 → 拒否"| deny1
  enroll -->|登録済み| split
  split -->|"範囲外"| deny2
  split -->|範囲内| tunnel
  tunnel -->|"5 台とも停止"| down
  tunnel -->|"生きている NUC が中継"| target

  classDef normal fill:#e8f0fe,stroke:#5b7fc4
  classDef fail fill:#ffe0e0,stroke:#d04040
  class mac,enroll,split,tunnel,target normal
  class deny1,deny2,down fail
```

## セットアップ手順

### 1. トンネルを作る（Zero Trust ダッシュボード）

1. Networks → Tunnels → Create a tunnel → Cloudflared。名前は `nuc`
2. 表示されるインストールコマンドからトークン（`eyJ...`）を控える
3. Private Networks タブで `192.168.10.0/24` を追加する

### 2. 各 NUC に cloudflared を入れる（nuc01〜05 で実行）

```bash
curl -fsSL https://pkg.cloudflare.com/cloudflared.repo | sudo tee /etc/yum.repos.d/cloudflared.repo
sudo dnf install -y cloudflared
sudo cloudflared service install <トークン>
systemctl status cloudflared
```

外向きの通信だけで動くので、ルーターや firewalld の穴あけは不要。ダッシュボードの Tunnels 画面で Connectors が 5 台分 HEALTHY になれば完了。

### 3. WARP クライアントの設定（Zero Trust ダッシュボード）

1. Settings → WARP Client → Device enrollment permissions で、自分のメールアドレスだけを許可するルールを作る
2. チームとリソース → デバイス → あなたのデバイス で、Mac に適用されているプロファイル名を確認する。`Default` とは限らない（初期設定時に自動で作られた `Onboarding Device profile: ...` が優先されていることがある）。Mac が一覧にない場合は、先に手順 4-1 のログインを済ませる
3. デバイスプロファイル タブでそのプロファイルを開き、プロファイル設定を編集 → スプリット トンネル を **Include**（IP とドメインを含める）モードにし、`192.168.10.0/24` だけを入れて保存する（それ以外の通信は WARP を通らない）

### 4. Mac の設定

1. Cloudflare One (WARP) クライアントを入れ、Zero Trust のチーム名でログインする
2. WARP をつなぎ直して、プロファイルの設定を取得させる（保存しただけでは、すぐに反映されないことがある）

```bash
warp-cli disconnect && sleep 2 && warp-cli connect
warp-cli settings | grep -iA3 -E '(include|exclude) mode'  # Include mode と 192.168.10.0/24 が出ること
```

3. WARP を ON にしたまま確認する

```bash
route -n get 192.168.10.113 | grep interface  # utun* なら WARP 経由、en0 なら LAN 直結
ssh 192.168.10.113
kubectl get nodes
```

自宅の Wi-Fi では WARP を通らなくても SSH / kubectl が成功するので、経路も必ず見る。最後にスマホのテザリングでも試す。

kubeconfig の接続先は LAN の IP（`https://192.168.10.111:6443`）のままでよい。

## 注意点

- 自宅にいるときに WARP を ON にすると、LAN 内の通信も Cloudflare を回る。自宅では OFF にする
- LAN 内のすべての機器（ルーター等も含む）に外から届く。WARP に登録できる端末を自分だけに絞っておくこと
- トンネルのトークンを持っていれば誰でもこのトンネルにつなげるので、漏れたらダッシュボードで作り直す
