---
sources:
  S1:
    name: "git-lfs-s3-proxy"
    version: "8cb8d7b"
    url: "https://github.com/twilligon/git-lfs-s3-proxy"
    checked: "2026-12-17"
  S2:
    name: "GitLFSシステム構成設計書(Unity向け)"
    url: "https://app.notion.com/p/2ddf2fd6925e80558af7d02aebca43b3"
    checked: "2026-12-17"
  S3:
    name: "Cloudflare R2: Authentication"
    url: "https://developers.cloudflare.com/r2/api/tokens/"
    checked: "2026-12-17"
  S4:
    name: "Cloudflare Workers: Migrate from Pages to Workers"
    url: "https://developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/"
    checked: "2026-12-17"
  S5:
    name: "Cloudflare Workers: workers.dev"
    url: "https://developers.cloudflare.com/workers/configuration/routing/workers-dev/"
    checked: "2026-12-21"
---

# R2とプロキシの使い方の理由

[判断ファイル](../references/s3-proxy.md)

## 答え方の理由

### 0. 判断全体

- （知見）「1. 概要」の節は、GitHub LFS のストレージと帯域のコストを抑えるために、Cloudflare Workers と R2 で代替の基盤を作るとしている。（出典：S2）

### 1. 流れは、プロキシが署名付きURLを返し、実体は手元とストレージが直接やりとりする

1. （知見）「4. データフロー」の節は、Worker は本体を中継せず、署名付きURLだけを返すとしている。（出典：S2）
2. （知見）コードの署名の期限は 3600 秒で、実体の名前は、LFSの oid（SHA-256）をそのまま使う。（出典：S1）

### 2. プロキシは自分で立て、公開の共用のものを使わない

1. （知見）README の「Optional: Deploy your own instance of the proxy」の節は、プロキシが鍵とバケットを見るので、悪意のあるものは中身を読み書きできるとし、プロキシは状態を持たないとしている。（出典：S1）

### 3. Cloudflare Workers に、引数で設定を補って出す

1. （知見）wrangler 4.175.0 で、元のリポジトリのまま `deploy --dry-run` をすると失敗し、引数で補うと通った。（実測：2026-12-17〜2026-12-17・2件）
2. （知見）Pages から Workers への移し方が案内されていて、Workers にしか無い機能がある。（出典：S4）
3. （原因）新しいアカウントに wrangler 4.176.0 で出すと、サブドメインが無くて止まった。エラー文のURLは404で、Workers & Pages のページでサブドメインを確かめてから出すと通った。（発生日：2026-12-21）
4. （知見）「Configure `workers.dev`」の節は、サブドメインを Workers & Pages のページで変えるとしている。（出典：S5）

### 4. バケットは、リポジトリごとに1つ作る

1. （知見）「Object Read & Write」の権限は、バケットを選んで絞れる。（出典：S3）

### 5. URLは、`https://<プロキシ>/<R2のエンドポイント>/<バケット>` で組み立てる

1. （知見）README の「Find your LFS server URL」の節に形がある。（出典：S1）
2. （知見）場所を限ったバケットには、その場所のエンドポイントからしかつなげない。（出典：S3）

### 6. ロックは使えないので、`.lfsconfig` で確かめるのをやめさせる

1. （知見）コードは、`/objects/batch` で終わらないURLに404を返す。（出典：S1）
2. （知見）`.lfsconfig` に `lfs.locksverify=false` を書くと、ロックを確かめに行かなかった。書かないと `/locks/verify` に行き、404を受けて、手元の設定に `false` を書いた。（実測：2026-12-17〜2026-12-17・2件）

### 7. GitLab では、GitLab 側のLFSを無効にする

1. （知見）README の「GitLab: Disable built-in LFS」の節にある。（出典：S1）

## 判断定数の理由

なし
