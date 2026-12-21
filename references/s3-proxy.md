# R2とプロキシの使い方

## 扱うこと

Cloudflare R2 をLFSのサーバーとして使うとき、プロキシとバケットをどう用意し、`.lfsconfig` のURLをどう組み立てるか

## 答え方

### 0. 判断全体

R2 は、LFSのAPIを話さないので、間にプロキシ（[git-lfs-s3-proxy](https://github.com/twilligon/git-lfs-s3-proxy)）を置くときに、次のとおりにする。費用と1ファイルの上限は、この判断では答えない（→ [R2の費用と上限](server-limits.md)）。鍵をどう渡すかは、この判断では答えない（→ [鍵の渡し方](credentials.md)）。

### 1. 流れは、プロキシが署名付きURLを返し、実体は手元とストレージが直接やりとりする

| 場所 | 持つもの |
|---|---|
| gitのリモート（GitHub など） | ポインタ（約130バイトのテキスト）と `.lfsconfig`・`.gitattributes` |
| プロキシ（Cloudflare Workers） | 何も持たない。受け取った鍵で、1時間だけ使える署名付きURLを作る |
| ストレージ（R2） | 実体。名前は、中身の SHA-256 |

実体はプロキシを通らないので、プロキシの大きさの制限は、ファイルの大きさに効かない。

### 2. プロキシは自分で立て、公開の共用のものを使わない

プロキシには、ストレージの鍵がそのまま渡る。`git-lfs-s3-proxy.pages.dev` のような共用のものを使わず、自分のアカウントに立てる。プロキシは何も持たないので、1つを、いくつものリポジトリとバケットで共用してよい。リポジトリごとに立て直さない。

### 3. Cloudflare Workers に、引数で設定を補って出す

Cloudflare Workers には、`wrangler deploy` で出す。元のリポジトリには `wrangler.toml` が無く、そのまま出すと「Could not detect a directory containing static files」で失敗する。スクリプトの名前・Worker の名前・互換の日付を、引数か `wrangler.toml` で補う。新しく作るなら、Cloudflare が新しい機能を足している Workers にし、元の説明にある Pages にしなくてよい。すでに Pages で動いているものは、そのまま使ってよい。

初めて Workers を使うアカウントには、公開に使う workers.dev のサブドメインが無く、`wrangler deploy` が「You need to register a workers.dev subdomain」で止まる。先に、ダッシュボードの Workers & Pages のページで、サブドメインがあるかを確かめる。エラー文にある登録のページ（`/workers/onboarding`）は開けないので、案内しない。サブドメインはアカウント全体で1つを共用するので、AIエージェントが名前を決めずに、指示者に決めてもらう。

### 4. バケットは、リポジトリごとに1つ作る

バケットは、リポジトリごとに分ける。R2 の鍵の権限はバケットの単位で絞るので、1つのバケットを共用すると、1つの鍵で全部のリポジトリの実体を読み書きできる。実体の名前はハッシュだけなので、共用したあとに、どのリポジトリのものかを名前で見分けて消すこともできない。

### 5. URLは、`https://<プロキシ>/<R2のエンドポイント>/<バケット>` で組み立てる

R2 のエンドポイントは `<アカウントID>.r2.cloudflarestorage.com`。場所を限って（EU など）作ったバケットは、エンドポイントも `<アカウントID>.eu.r2.cloudflarestorage.com` のように変わる。エンドポイントの前に `https://` を重ねない。

### 6. ロックは使えないので、`.lfsconfig` で確かめるのをやめさせる

このプロキシは、LFSのロック（`git lfs lock`）に応えない。`.lfsconfig` に `lfs.locksverify=false` を書く。書かないと、pushのときにロックを確かめに行く。メンバーごとに `git config` させない。同じバイナリを2人で同時に変えないようにするのは、ロックの代わりに、担当を決めるなどの運用で行う。

### 7. GitLab では、GitLab 側のLFSを無効にする

GitLab は、自分のサーバーに実体の無いポインタを含むpushを拒む。プロジェクトの設定で、LFSを無効にする。GitHub では要らない。

## 判断定数

なし

## 未決

なし

## 求める材料

| 材料 | 種類 | 必須 | 形 | 無いとき |
|---|---|---|---|---|
| R2 のエンドポイント | 取り決め | ○ | `<アカウントID>.r2.cloudflarestorage.com` | 判断できない |
| すでに自分で立てたプロキシがあるか | 取り決め | — | あれば、そのホスト名 | 無いとして、答え方2・3を当てはめる |
| gitのリモートの置き場 | 取り決め | — | `GitHub`/`GitLab` など | 答え方7を、条件のまま伝える |

## 計算

なし

## 道具

答え方3：Cloudflare にログインしてから（`npx wrangler login`）、次を実行する。`--dry-run` を付けると、出さずに確かめられる。

```bash
git clone https://github.com/twilligon/git-lfs-s3-proxy.git
cd git-lfs-s3-proxy && npm install
npx wrangler deploy _worker.js --name git-lfs-s3-proxy --compatibility-date 2024-12-01
```

答え方4：`npx wrangler r2 bucket create <バケット>`。

答え方6：`git config -f .lfsconfig lfs.locksverify false`。
